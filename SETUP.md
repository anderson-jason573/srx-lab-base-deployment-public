# Setup Guide

Step-by-step instructions for setting up this lab from a completely blank slate.

> **Lab topology:** Even on a fresh install, this lab is built to a specific design. Before starting, review [`srx lab design.html`](srx%20lab%20design.html) in this repo for the full topology diagram, IP addressing scheme, and design rationale. The configuration files and playbook are generated from that design — understanding it will help you troubleshoot and customize.

---

## Prerequisites

### Software — install these first

- **[Claude Code](https://claude.ai/code)** — CLI or desktop app
- **[uv](https://docs.astral.sh/uv/getting-started/installation/)** — Python package manager (`curl -LsSf https://astral.sh/uv/install.sh | sh`)
- **Git**
- **Python 3.11+**

### Proxmox

A running Proxmox VE instance (tested on PVE 8.x) reachable from the machine running Claude Code.

### Disk images

Obtain these before starting Phase 1. Upload both to Proxmox storage (**your node → local storage → ISO Images**) before proceeding.

| Image | Version | Source |
|---|---|---|
| vSRX | 23.2R2.21 (qcow2) | [Juniper Downloads](https://support.juniper.net/support/downloads/) — free Juniper account required |
| CSR1000v | IOS-XE 17.3 | [Cisco Software Download](https://software.cisco.com/) — Cisco account with entitlement required |

---

## Step 1 — Create a working directory

All repos live under one parent directory. This keeps MCP config paths predictable. The examples in this guide use `~/homelab` — substitute your preferred path throughout.

```bash
mkdir ~/homelab
cd ~/homelab
```

---

## Step 2 — Clone all repositories

```bash
# This lab
git clone https://github.com/anderson-jason573/srx-lab-base-deployment.git

# Proxmox MCP server
git clone https://github.com/RekklesNA/ProxmoxMCP-Plus.git

# Junos MCP server
git clone https://github.com/Juniper/junos-mcp-server.git

# Scrapli MCP server (for CSR1 management)
git clone https://github.com/carlmontanari/scrapli-mcp.git
```

---

## Step 3 — Install MCP server dependencies

Each MCP server runs in its own Python virtual environment.

### ProxmoxMCP-Plus

```bash
cd ~/homelab/ProxmoxMCP-Plus
uv venv proxmoxmcp-venv
uv pip install -e . --python proxmoxmcp-venv/bin/python
cd ~/homelab
```

Verify: `~/homelab/ProxmoxMCP-Plus/proxmoxmcp-venv/bin/proxmox-mcp --help` should print usage.

### junos-mcp-server

```bash
cd ~/homelab/junos-mcp-server
uv venv junosmcp-venv
uv pip install -e . --python junosmcp-venv/bin/python
cd ~/homelab
```

### scrapli-mcp

```bash
cd ~/homelab/scrapli-mcp
uv venv scrapli-venv
uv pip install -r requirements.txt --python scrapli-venv/bin/python
uv pip install python-dotenv --python scrapli-venv/bin/python
cd ~/homelab
```

The upstream scrapli-mcp is a generic template. Replace `main.py` with the version below, which adds `.env`-based credential loading and the `execute_ssh_config` tool required by this lab:

```python
import logging
import os
from pathlib import Path
from typing import Any

from dotenv import load_dotenv
from mcp.server.fastmcp import FastMCP
from mcp.server.fastmcp.prompts import base

from scrapli import AsyncScrapli

load_dotenv(Path(__file__).parent / ".env")

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger('scrapli-mcp')

mcp = FastMCP("scrapli-mcp")

_CSR1 = {
    "host": "172.27.1.53",
    "auth_username": os.environ["USERNAME"],
    "auth_password": os.environ["PASSWORD"],
    "auth_secondary": "",
    "auth_strict_key": False,
    "platform": "cisco_iosxe",
    "transport": "asyncssh",
}

HOSTS = {
    "csr1": _CSR1,
    "172.27.1.53": _CSR1,
}

@mcp.resource("hosts://")
def get_hosts() -> dict[str, Any]:
    return HOSTS

@mcp.resource("hosts://{host}")
def get_host(host: str) -> tuple[bool, dict[str, Any]]:
    host_params = HOSTS.get(host)
    if host_params is None:
        return False, {}
    return True, host_params

@mcp.tool()
async def execute_ssh_command(host: str, command: str) -> tuple[bool, str]:
    host_params = HOSTS.get(host)
    if host_params is None:
        return False, f"unknown host {host}"
    async with AsyncScrapli(**host_params) as conn:
        result = await conn.send_command(command)
        if result.failed:
            return False, f"command failed with output {result.result}"
        return True, result.result

@mcp.tool()
async def execute_ssh_config(host: str, commands: list[str]) -> tuple[bool, str]:
    """Send configuration commands to a device (handles configure terminal / end automatically)."""
    host_params = HOSTS.get(host)
    if host_params is None:
        return False, f"unknown host {host}"
    async with AsyncScrapli(**host_params) as conn:
        result = await conn.send_configs(commands)
        failed = [r for r in result if r.failed]
        if failed:
            return False, f"config failed: {'; '.join(r.result for r in failed)}"
        return True, "\n".join(r.result for r in result)

@mcp.prompt()
def execute_ssh_command(command: str) -> list[base.Message]:
    return [
        base.UserMessage("I want to execute this command"),
        base.UserMessage(command),
        base.AssistantMessage("I'll execute that for you"),
    ]

if __name__ == "__main__":
    mcp.run()
```

> If your CSR1 management IP differs from `172.27.1.53`, update the `"host"` value in `_CSR1` before proceeding.

---

## Step 4 — Create the Proxmox API token

In the Proxmox web UI:

1. Go to **Datacenter → Permissions → API Tokens**
2. Click **Add**, select user `root@pam`, set token ID to `claude-token`, uncheck **Privilege Separation**
3. Copy the token value — it is only shown once

---

## Step 5 — Create the Proxmox network bridges

In the Proxmox web UI on your node:

1. Go to **your node → System → Network → Create → Linux Bridge**
2. Create two bridges. Leave the bridge ports field blank (internal only, no physical port):

| Name | Purpose |
|---|---|
| `sw1` | SRX WAN interfaces + CSR1 GigabitEthernet2–5 |
| `sw2` | SRX LAN interfaces |

3. Click **Apply Configuration** when done.

---

## Step 6 — Generate the SSH keypair

Claude authenticates to vSRX devices using an SSH key. Generate a dedicated keypair:

```bash
ssh-keygen -t ed25519 -C "claude@homelab" -f ~/.ssh/id_ed25519
```

Leave the passphrase **blank** — the MCP server cannot interactively enter one.

The public key (`~/.ssh/id_ed25519.pub`) gets embedded into the srx-v23.2R2.21-golden image during Phase 2 of the deployment. The private key path goes into `devices.json`.

---

## Step 7 — Create the secret files

These files hold credentials and are excluded from git. Create them manually.

### `~/homelab/ProxmoxMCP-Plus/config.json`

Start from the example included in the repo:

```bash
cp ~/homelab/ProxmoxMCP-Plus/proxmox-config/config.example.json \
   ~/homelab/ProxmoxMCP-Plus/config.json
```

Edit `config.json` and fill in your values:

```json
{
  "proxmox": {
    "host": "YOUR_PROXMOX_IP",
    "port": 8006,
    "verify_ssl": false,
    "service": "PVE"
  },
  "auth": {
    "user": "root@pam",
    "token_name": "claude-token",
    "token_value": "YOUR_TOKEN_VALUE"
  },
  "logging": {
    "level": "INFO"
  },
  "mcp": {
    "transport": "stdio"
  },
  "security": {
    "dev_mode": true
  }
}
```

### `~/homelab/junos-mcp-server/devices.json`

Create this file empty for now. The playbook will tell you exactly when to add entries and what they should contain. Start with:

```json
{}
```

### `~/homelab/scrapli-mcp/.env`

Create this file with the credentials you will set on csr-golden during Phase 2:

```
USERNAME=cisco
PASSWORD=your_chosen_password
```

---

## Step 8 — Configure Claude Code MCP entries

Create `~/homelab/.mcp.json` with the following content. Replace `YOUR_USER` with your actual username throughout (e.g., `john` if your home directory is `/home/john`):

```json
{
  "mcpServers": {
    "proxmox": {
      "type": "stdio",
      "command": "/home/YOUR_USER/homelab/ProxmoxMCP-Plus/proxmoxmcp-venv/bin/proxmox-mcp",
      "env": {
        "PROXMOX_MCP_CONFIG": "/home/YOUR_USER/homelab/ProxmoxMCP-Plus/config.json"
      }
    },
    "junos": {
      "type": "stdio",
      "command": "/home/YOUR_USER/homelab/junos-mcp-server/junosmcp-venv/bin/python",
      "args": [
        "/home/YOUR_USER/homelab/junos-mcp-server/jmcp.py",
        "-f", "/home/YOUR_USER/homelab/junos-mcp-server/devices.json",
        "-t", "stdio"
      ]
    },
    "scrapli": {
      "type": "stdio",
      "command": "/home/YOUR_USER/homelab/scrapli-mcp/scrapli-venv/bin/python",
      "args": ["/home/YOUR_USER/homelab/scrapli-mcp/main.py"]
    }
  }
}
```

> **Important:** This `.mcp.json` must live in the directory you open Claude Code from — `~/homelab/` in this guide. Claude Code discovers it automatically when launched from that directory.

Open Claude Code from `~/homelab/` and confirm all three MCP servers show as connected before continuing.

---

## Step 9 — Verify your IP addressing

The lab assumes this management network layout:

| Device | IP |
|---|---|
| Default gateway | 172.27.1.1 |
| srx-v23.2R2.21-golden (temporary, Phase 2 only) | 172.27.1.111 |
| srx01–srx04 | 172.27.1.50–52, 172.27.1.54 |
| csr1 | 172.27.1.53 |

If your management subnet is different, you will need to update addresses in `configurations/srx01–04.conf`, `configurations/csr1.conf`, `playbook.md`, and `scrapli-mcp/main.py` before running the lab.

---

## Step 10 — Customize for your environment

The playbook and configuration files were written for a specific machine. Make the following substitutions so the automation points at your environment.

### 10a — Proxmox node name

Find your node name in the Proxmox web UI. It appears under **Datacenter** in the left sidebar. Open `playbook.md` and replace every occurrence of `server2`:

```bash
grep -n "server2" ~/homelab/golden-lab-deployment/playbook.md
```

### 10b — File paths

The playbook contains absolute paths to `devices.json` and `scrapli-mcp/.env`. Replace every occurrence of `/home/claude/homelab-automation/` with your actual base path (e.g., `/home/YOUR_USER/homelab/`):

```bash
grep -n "/home/claude/" ~/homelab/golden-lab-deployment/playbook.md
```

### 10c — SSH public key

The playbook and all four SRX configuration files contain the original author's SSH public key. Replace it with yours.

Get your public key:
```bash
cat ~/.ssh/id_ed25519.pub
```

Find every occurrence of the old key:
```bash
grep -rn "AAAAC3NzaC1lZDI1NTE5AAAAIKyy" ~/homelab/golden-lab-deployment/
```

Replace it in:
- `playbook.md` (appears in the Phase 2 bootstrap steps)
- `configurations/srx01.conf` through `configurations/srx04.conf`

### 10d — Local DNS (optional)

The SRX configs include `172.27.1.200` as a local resolver. If you don't have one at that address, remove those lines from each `configurations/srx0X.conf`:

```bash
grep -n "172.27.1.200" ~/homelab/golden-lab-deployment/configurations/*.conf
```

---

## Ready

Open Claude Code from `~/homelab/` and run:

```
/loop deploy lab
```

Claude will check the current Proxmox inventory, start from the earliest incomplete phase, and run to completion. See `README.md` for a full overview of what each phase does.

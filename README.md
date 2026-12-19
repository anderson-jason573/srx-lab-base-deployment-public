# Golden Lab Deployment

Base SRX topology built from golden VM images on Proxmox. Used as a reusable foundation for any SRX lab scenario.

**New to this repo?** Start with [SETUP.md](SETUP.md) — it walks through everything you need to install and configure before the lab will run.

---

## What This Lab Builds

A fully automated network lab running on Proxmox with:

- **4x Juniper vSRX firewalls** (srx01–srx04) — each on its own WAN link and LAN segment
- **1x Cisco CSR1000v router** (csr1) — hub router connecting all four SRX WAN links
- **4x Ubuntu VMs** (ubuntu1–ubuntu4) — one behind each SRX on the LAN side

All devices are cloned from golden images and fully configured via Claude Code using MCP automation — no manual CLI work required after initial bootstrap.

---

## Lab Topology

```
         [csr1]  172.27.1.53
        /  |  |  \
  10.0.0   |  |   10.0.3
   /       |  |       \
[srx01] [srx02] [srx03] [srx04]
   |       |       |       |
[ubuntu1][ubuntu2][ubuntu3][ubuntu4]
```

Each SRX has:
- `fxp0` — management (172.27.1.50–52 for srx01–03, 172.27.1.54 for srx04; csr1 uses .53)
- `ge-0/0/0` — WAN P2P link to CSR1 (10.0.0–3.0/30)
- `ge-0/0/1` — LAN segment (192.168.1–4.0/24)

---

## How Deployment Works

Deployment is fully automated via `/loop deploy lab`. Claude reads the current Proxmox inventory, determines which phase to start from, and runs to completion with no prompts.

There are three phases:

### Phase 1 — Seed Images (one-time, manual)

Raw disk images imported into Proxmox as blank, unconfigured VMs:

| VM ID | Name | What it is |
|-------|------|------------|
| 112 | vsrx-original-v23.2R2.21 | Blank vSRX 23.2R2 qcow2 disk |
| 111 | csr-original | Blank CSR1000v IOS-XE 17.3 disk |

These are never booted or modified. They exist only as cloning sources.

Each VM must have the correct NICs assigned before anything is cloned from it. `vsrx-original-v23.2R2.21` needs 3 NICs: `fxp0` (management on `vmbr0`), `ge-0/0/0` (WAN on `sw1`), and `ge-0/0/1` (LAN on `sw2`). The bridge assignments propagate through every clone — no per-VM adjustment needed later.

### Phase 2 — Golden Images (one-time, semi-automated)

Golden images are bootstrapped from the seeds. They contain the base configuration that every lab VM inherits.

| VM ID | Name | What it is |
|-------|------|------------|
| 122 | srx-v23.2R2.21-golden | vSRX with SSH, NETCONF, base security policy |
| 121 | csr-golden | CSR1 with SSH, management IP, local credentials |

**Building srx-v23.2R2.21-golden** requires a short console session (Proxmox GUI) to set the root password and management IP before SSH/NETCONF is reachable. After that, Claude pushes the rest of the config automatically via the Junos MCP server. The VM is then shut down and converted to a Proxmox template.

**Building csr-golden** similarly requires a console bootstrap to configure the management interface and enable SSH, after which Claude verifies connectivity via Scrapli MCP. The VM is then shut down and left untouched.

### Phase 3 — Lab Deployment (fully automated)

With golden images in place, Claude deploys the full lab:

1. Clones all 9 VMs in parallel from the golden images
2. Waits 15 minutes for Proxmox config locks to release
3. Starts all VMs
4. Pushes per-device Junos configs to each SRX one at a time (to avoid IP conflicts during bootstrap)
5. Pushes the full CSR1 config via Scrapli
6. Waits for all devices to stabilize
7. Verifies WAN and LAN connectivity with pings from every device

---

## MCP Servers Used

This project uses three MCP servers running inside Claude Code:

| MCP Server | Purpose | Protocol |
|---|---|---|
| **ProxmoxMCP-Plus** | VM lifecycle — clone, start, stop, snapshot | Proxmox REST API |
| **junos-mcp-server** | Junos config push and operational commands | SSH / NETCONF |
| **scrapli-mcp** | IOS-XE config push and show commands | SSH |

---

## Credential and Secret Management

Credentials are never hardcoded in playbooks, config files, or version-controlled files.

### `.env` files

The CSR1 password is stored in `/home/claude/homelab-automation/scrapli-mcp/.env`. Claude reads this file at deploy time and uses the value — it is never written into any configuration file or committed to git.

All three MCP server directories have `.gitignore` entries that explicitly exclude `.env` files, `devices.json`, `config.json`, and SSH keys from version control.

### `devices.json` (Junos MCP)

The Junos MCP server uses a `devices.json` file to define SRX connection targets. This file contains IP addresses, usernames, and auth method. It is excluded from git via `.gitignore`.

Authentication uses an **SSH key pair** for all SRX connections in production:

```json
"auth": {
    "type": "ssh_key",
    "private_key_path": "/home/claude/.ssh/id_ed25519"
}
```

The private key lives at `/home/claude/.ssh/id_ed25519` and is never committed. The corresponding public key is embedded in the srx-v23.2R2.21-golden image at build time.

### `config.json` (Proxmox MCP)

The Proxmox MCP server uses a `config.json` file containing the Proxmox API token. This file is excluded from git via `.gitignore` in the ProxmoxMCP-Plus directory.

### SSH keys

SSH keys (`id_ed25519`, `id_rsa`, `*.pem`, `*.key`) are explicitly excluded from all MCP server `.gitignore` files. The lab uses a dedicated keypair (`claude@homelab`) that was generated for this project.

### Summary of what is and is not in git

| Item | In git? |
|---|---|
| Junos configs (`configurations/*.conf`) | Yes — no passwords or private keys. They do carry the author's SSH **public** key: replace it with yours (SETUP.md, 10c) |
| Playbook (`playbook.md`) | Yes — references `.env` by path, never by value |
| `.env` files | No — excluded by `.gitignore` |
| `devices.json` | No — excluded by `.gitignore` |
| `config.json` (Proxmox token) | No — excluded by `.gitignore` |
| SSH private keys | No — excluded by `.gitignore` |
| Proxmox job database (`*.sqlite3`) | No — excluded by `.gitignore` |

---

## File Layout

```
srx-lab-base-deployment-public/
├── README.md               # This file
├── SETUP.md                # What to install and change before the first run
├── srx lab design.html     # Lab design page
├── playbook.md             # Full step-by-step instructions for Claude
└── configurations/
    ├── srx01.conf          # Per-device Junos set-format config
    ├── srx02.conf
    ├── srx03.conf
    ├── srx04.conf
    └── csr1.conf           # IOS-XE config for CSR1
```

---

## Running the Lab

```
/loop deploy lab
```

Claude will check the current Proxmox inventory and start from the earliest incomplete phase. If the golden images already exist, Phase 3 completes in roughly 45–60 minutes end-to-end with no interaction required.

If either golden image is missing, Claude will pause at the console bootstrap steps and provide the exact commands to enter before continuing.

**New to this repo?** See [SETUP.md](SETUP.md) for everything you need to do before running this command — MCP server installation, secret file templates, Proxmox prerequisites, and SSH key generation.

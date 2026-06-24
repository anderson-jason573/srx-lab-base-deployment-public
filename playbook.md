# Lab Playbook

> **To deploy the lab, run `/loop deploy lab`** — Claude checks the current Proxmox inventory, starts at the earliest incomplete phase, and runs fully autonomously to a verified, running lab with no prompts needed.

Single entry point for building and deploying the base SRX lab topology. Claude checks the current Proxmox inventory and executes only the phases needed to reach a running lab.

---

## Instructions for Claude

### How to use this document
1. Run `get_vms` via Proxmox MCP to get the current inventory.
2. Compare against the Inventory Reference below.
3. Start at the earliest incomplete phase and work forward.

### What you can do autonomously
- Clone, start, stop, and shut down VMs via Proxmox MCP (`node: server2`)
- Edit and reload `devices.json` at `/home/claude/homelab-automation/junos-mcp-server/devices.json`
- Push SRX configs via Junos MCP (`mcp__junos__load_and_commit_config`)
- Push CSR1 config via Scrapli MCP (`mcp__scrapli__execute_ssh_config`, host `csr1`)

### What requires Jason
- **Console bootstrap** — vSRX and CSR1 require console input before SSH/NETCONF is available. At each bootstrap step, provide Jason the exact commands to enter and wait for confirmation before proceeding.
- **Mark as template** — no MCP tool exists for this. After shutting down a completed VM, tell Jason to right-click it in the Proxmox GUI → Convert to Template, and wait for confirmation.

### Config files
Located in `configurations/` relative to this file:
- `configurations/srx01.conf` through `configurations/srx04.conf`
- `configurations/csr1.conf`

Read the relevant file before pushing config.

### Credentials
- **SRX root password:** set interactively at console — must match the entry in `devices.json`
- **SRX SSH public key:** `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKyy+Kus66MN/SBHSj5lsyVBRwY5ViMJRfoRPkEvyLZ5 claude@homelab`
- **CSR1 credentials:** `cisco` / read password from `/home/claude/homelab-automation/scrapli-mcp/.env`

---

## Inventory Reference

### Seed Images — never modify or delete

| VM ID | Name | Purpose |
|-------|------|---------|
| 112 | vsrx-original-v23.2R2.21 | Blank vSRX disk image |
| 111 | csr-original | Blank CSR1000v disk image |

### Golden Images — bootstrapped bases, never modify or delete

| VM ID | Name | Purpose |
|-------|------|---------|
| 122 | srx-v23.2R2.21-golden | Base-configured vSRX — source for SRX templates |
| 121 | csr-golden | Bootstrap-configured CSR1 — source for CSR1 lab VM |

### Templates — cloned from goldens, fully configured

| VM ID | Name | vCPU | RAM |
|-------|------|------|-----|
| 130 | ubuntu1-template | 1 | 4 GB |
| 131 | ubuntu2-template | 1 | 4 GB |
| 132 | ubuntu3-template | 1 | 4 GB |
| 133 | ubuntu4-template | 1 | 4 GB |

### Lab VMs — cloned at deploy time, IDs start at 150

| VM ID | Name | Source | Mgmt IP |
|-------|------|--------|---------|
| 150 | srx01 | srx-v23.2R2.21-golden (122) | 172.27.1.50 |
| 151 | srx02 | srx-v23.2R2.21-golden (122) | 172.27.1.51 |
| 152 | srx03 | srx-v23.2R2.21-golden (122) | 172.27.1.52 |
| 153 | srx04 | srx-v23.2R2.21-golden (122) | 172.27.1.54 |
| 154 | ubuntu1 | ubuntu1-template (130) | — |
| 155 | ubuntu2 | ubuntu2-template (131) | — |
| 156 | ubuntu3 | ubuntu3-template (132) | — |
| 157 | ubuntu4 | ubuntu4-template (133) | — |
| 158 | csr1 | csr-golden (121) | 172.27.1.53 |

---

## Phase 1: Seed Images

**Check:** Are VMs 112 and 111 present?
- Both present → skip to Phase 2
- Either missing → manual rebuild required (see below)

### NIC prerequisites — do this before building vsrx-original-v23.2R2.21

vsrx-original-v23.2R2.21 must have 3 NICs. This propagates through the clone chain to all lab VMs.

| NIC | Junos Interface | Purpose | Bridge |
|-----|----------------|---------|--------|
| net0 | fxp0 | Management | vmbr0 |
| net1 | ge-0/0/0 | WAN (P2P to CSR1) | see below |
| net2 | ge-0/0/1 | LAN (trust zone) | see below |

Each SRX lab VM needs its ge-0/0/0 on a dedicated bridge shared with the corresponding CSR1 WAN interface. These bridges must be created in Proxmox before deployment (Network → Linux Bridge, no physical port — internal only):

| Bridge | Connected to |
|--------|-------------|
| sw1 | All SRX ge-0/0/0 WAN interfaces + CSR1 GigabitEthernet2–5 |
| sw2 | All SRX ge-0/0/1 LAN interfaces |

For vsrx-original-v23.2R2.21, net1 → sw1, net2 → sw2. This propagates to all clones — no per-VM bridge adjustment needed after cloning.

### Rebuild vsrx-original-v23.2R2.21 (VM 112) — manual

1. In Proxmox GUI, create a new VM: ID 112, name `vsrx-original-v23.2R2.21`, 2 vCPU, 8 GB RAM.
2. Import the vSRX 23.2R2.21 qcow2 as the disk.
3. Add 3 NICs total: net0 on vmbr0 (mgmt), net1 and net2 on placeholder bridges.
4. Do not boot. Do not configure.

### Rebuild csr-original (VM 111) — manual

1. In Proxmox GUI, create a new VM: ID 111, name `csr-original`, 2 vCPU, 8 GB RAM.
2. Import the CSR1000v IOS-XE 17.3 disk image. Assign 5 NICs: GigabitEthernet1 on vmbr0 (mgmt), GigabitEthernet2–5 for WAN links. Match bridge assignments from Proxmox GUI.
3. Do not boot. Do not configure.

---

## Phase 2: Golden Images

**Check:** Are VMs 122 and 121 present?
- Both present → skip to Phase 3
- 122 missing → build srx-v23.2R2.21-golden
- 121 missing → build csr-golden

### Build srx-v23.2R2.21-golden (VM 122)

1. Clone `vsrx-original-v23.2R2.21` (112) → VM 122, name `srx-v23.2R2.21-golden`. Full clone.
2. Wait 5 minutes for the config lock to release, then boot VM 122.
3. Connect via Proxmox console. Log in as `root` (no password on a fresh vSRX). Enter:
   ```
   configure
   set system root-authentication plain-text-password
   set interfaces fxp0 unit 0 family inet address 172.27.1.111/24
   set routing-options static route 0.0.0.0/0 next-hop 172.27.1.1
   set system services ssh root-login allow
   commit
   ```
4. Tell Jason to SSH into `172.27.1.111` from his own machine and run:
   ```
   configure
   set system root-authentication ssh-ed25519 "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKyy+Kus66MN/SBHSj5lsyVBRwY5ViMJRfoRPkEvyLZ5 claude@homelab"
   set system services netconf ssh
   commit
   ```
5. Add the following entry to `devices.json` and reload via `mcp__junos__reload_devices`:
   ```json
   "srx-v23.2R2.21-golden": {
       "ip": "172.27.1.111",
       "port": 22,
       "username": "root",
       "auth": {
           "type": "ssh_key",
           "private_key_path": "/home/claude/.ssh/id_ed25519"
       }
   }
   ```
6. Push the shared base config via `mcp__junos__load_and_commit_config` to device `srx-v23.2R2.21-golden`:
   ```
   set system host-name srx-v23.2R2.21-golden
   set system services ssh root-login allow
   set system services netconf ssh
   set system services web-management http interface fxp0.0
   set system services web-management https system-generated-certificate
   set system services web-management https interface fxp0.0
   set system time-zone America/Denver
   set system name-server 9.9.9.9
   set system name-server 1.1.1.1
   set system name-server 8.8.8.8
   set system name-server 172.27.1.200
   set system syslog file interactive-commands interactive-commands any
   set system syslog file messages any any
   set system syslog file messages authorization info
   set system license autoupdate url https://ae1.juniper.net/junos/key_retrieval
   set security pki ca-profile ISRG_Root_X1 ca-identity ISRG_Root_X1
   set security pki ca-profile ISRG_Root_X1 pre-load
   set security pki ca-profile Lets_Encrypt ca-identity Lets_Encrypt
   set security pki ca-profile Lets_Encrypt enrollment url https://acme-v02.api.letsencrypt.org/directory
   set security screen ids-option untrust-screen icmp ping-death
   set security screen ids-option untrust-screen ip source-route-option
   set security screen ids-option untrust-screen ip tear-drop
   set security screen ids-option untrust-screen tcp syn-flood alarm-threshold 1024
   set security screen ids-option untrust-screen tcp syn-flood attack-threshold 200
   set security screen ids-option untrust-screen tcp syn-flood source-threshold 1024
   set security screen ids-option untrust-screen tcp syn-flood destination-threshold 2048
   set security screen ids-option untrust-screen tcp syn-flood queue-size 2000
   set security screen ids-option untrust-screen tcp syn-flood timeout 20
   set security screen ids-option untrust-screen tcp land
   set security policies from-zone trust to-zone trust policy default-permit match source-address any
   set security policies from-zone trust to-zone trust policy default-permit match destination-address any
   set security policies from-zone trust to-zone trust policy default-permit match application any
   set security policies from-zone trust to-zone trust policy default-permit then permit
   set security policies from-zone trust to-zone untrust policy default-permit match source-address any
   set security policies from-zone trust to-zone untrust policy default-permit match destination-address any
   set security policies from-zone trust to-zone untrust policy default-permit match application any
   set security policies from-zone trust to-zone untrust policy default-permit then permit
   set security policies pre-id-default-policy then log session-close
   set security zones security-zone trust tcp-rst
   set security zones security-zone trust host-inbound-traffic system-services all
   set security zones security-zone untrust screen untrust-screen
   set security zones security-zone untrust host-inbound-traffic system-services ping
   ```
   > Do not include `set system root-authentication` lines — already set at console and blocked by `block.cfg`.
   > Do not include zone interface bindings — Junos rejects these until interfaces have IP config, which happens in Phase 3.
7. Shut down VM 122. Mark as template in Proxmox GUI.
8. Remove the `srx-v23.2R2.21-golden` entry from `devices.json` and reload.

### Build csr-golden (VM 121)

1. Clone `csr-original` (111) → VM 121, name `csr-golden`. Full clone.
2. Boot VM 121 and connect via Proxmox console.
3. Enter the following bootstrap config. The password is in `/home/claude/homelab-automation/scrapli-mcp/.env`:
   ```
   conf t
   hostname csr-golden
   ip domain name enterprise.home.arpa
   !
   interface GigabitEthernet1
    description Management - vmbr0
    ip address 172.27.1.53 255.255.255.0
    negotiation auto
    no mop enabled
    no mop sysid
    no shutdown
   !
   ip route 0.0.0.0 0.0.0.0 172.27.1.1
   !
   username cisco privilege 15 secret <password from .env>
   crypto key generate rsa modulus 2048
   ip ssh version 2
   ip ssh time-out 60
   ip ssh authentication-retries 2
   !
   line vty 0 4
    login local
    transport input ssh
   !
   end
   write
   ```
4. Verify SSH via Scrapli MCP (`show ip interface brief` — GigabitEthernet1 up/up, all others unconfigured).
5. Shut down VM 121. Do not touch it again.

---

## Phase 3: Deploy Lab

**Check:** Are lab VMs 150–158 already present?
- All present and running → lab is already deployed
- None present → proceed
- Some present → clone, configure, and start only the missing ones

### 1. Clone all VMs

Clone in parallel:

| Source | Source ID | Clone Name | Clone ID |
|--------|-----------|------------|----------|
| srx-v23.2R2.21-golden | 122 | srx01 | 150 |
| srx-v23.2R2.21-golden | 122 | srx02 | 151 |
| srx-v23.2R2.21-golden | 122 | srx03 | 152 |
| srx-v23.2R2.21-golden | 122 | srx04 | 153 |
| ubuntu1-template | 130 | ubuntu1 | 154 |
| ubuntu2-template | 131 | ubuntu2 | 155 |
| ubuntu3-template | 132 | ubuntu3 | 156 |
| ubuntu4-template | 133 | ubuntu4 | 157 |
| csr-golden | 121 | csr1 | 158 |

### 2. Wait 15 minutes

Allow config locks to release before starting any VMs.

### 3. Start all VMs

Start 150–158 in parallel.

### 4. Push SRX configs

SRX VMs boot at `172.27.1.111` (inherited from srx-v23.2R2.21-golden). Push one at a time to avoid IP conflicts. For each SRX:

1. Start the VM. Wait 5 minutes for it to boot (do not ask Jason — just wait and retry on timeout).
2. Add a temporary `srx-current` entry to `devices.json` pointing to `172.27.1.111` and reload.
3. Push the full per-device config from `configurations/srx0X.conf` via `mcp__junos__load_and_commit_config` (skip `root-authentication` lines — blocked by block.cfg, already set in image).
4. Delete the stale `172.27.1.111` address via the VM's new IP entry in `devices.json`.
5. Start the next SRX VM and repeat. Leave previously configured VMs running.

| VM ID | Name | Config file | Target fxp0 IP | devices.json key |
|-------|------|-------------|----------------|-----------------|
| 150 | srx01 | srx01.conf | 172.27.1.50 | srx01 |
| 151 | srx02 | srx02.conf | 172.27.1.51 | srx02 |
| 152 | srx03 | srx03.conf | 172.27.1.52 | srx03 |
| 153 | srx04 | srx04.conf | 172.27.1.54 | srx04 |

After all 4 are configured and shut down, start them all in parallel.

### 5. Push CSR1 config

Wait for VM 158 to boot (allow ~3 minutes), then push the full config from `configurations/csr1.conf` via `mcp__scrapli__execute_ssh_config` (host `csr1`). Run `write memory` after.

### 6. Wait 10 minutes

Allow all VMs to fully boot. The lab is ready.

### 7. Verify connectivity

**WAN links — ping each SRX WAN peer from CSR1 and from each SRX:**

From CSR1 (via `mcp__scrapli__execute_ssh_command`, host `csr1`):
```
ping 10.0.0.2 repeat 5
ping 10.0.1.2 repeat 5
ping 10.0.2.2 repeat 5
ping 10.0.3.2 repeat 5
```

From each SRX (via `mcp__junos__execute_junos_command`):
```
srx01: ping 10.0.0.1 count 5
srx02: ping 10.0.1.1 count 5
srx03: ping 10.0.2.1 count 5
srx04: ping 10.0.3.1 count 5
```

**LAN links — ping each Ubuntu VM from its local SRX LAN interface:**

From each SRX (via `mcp__junos__execute_junos_command`):
```
srx01: ping 192.168.1.10 count 5
srx02: ping 192.168.2.10 count 5
srx03: ping 192.168.3.10 count 5
srx04: ping 192.168.4.10 count 5
```

**Inter-SRX routing — each SRX reaches srx01's WAN IP through CSR1:**

This confirms the per-SRX static routes (`10.0.0.0/30 next-hop <local CSR1>`) and CSR1's connected routes work end-to-end, rather than just the directly-connected /30 links.

From each SRX (via `mcp__junos__execute_junos_command`):
```
srx02: ping 10.0.0.2 count 5
srx03: ping 10.0.0.2 count 5
srx04: ping 10.0.0.2 count 5
```

Replies should arrive with **TTL 63** (decremented once from 64) — proof the traffic transits CSR1 rather than taking a flat L2 path.

All pings should show 5/5 (0% packet loss). Report any failures to Jason.

---

## WAN Topology Reference

| SRX | SRX WAN Interface | SRX WAN IP | CSR1 Interface | CSR1 IP |
|-----|-------------------|------------|----------------|---------|
| srx01 | ge-0/0/0 | 10.0.0.2/30 | GigabitEthernet2 | 10.0.0.1 |
| srx02 | ge-0/0/0 | 10.0.1.2/30 | GigabitEthernet3 | 10.0.1.1 |
| srx03 | ge-0/0/0 | 10.0.2.2/30 | GigabitEthernet4 | 10.0.2.1 |
| srx04 | ge-0/0/0 | 10.0.3.2/30 | GigabitEthernet5 | 10.0.3.1 |

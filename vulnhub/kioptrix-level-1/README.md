# Kioptrix Level X — Penetration Test & CTF Write-up

> **Kill Chain:** `Host Discovery` -> `Scanning & Enumeration` -> `Initial Foothold` -> `Privilege Escalation` -> `Root`

> **Executive Summary:** Replace this line with a 1–2 sentence summary of the root cause, exploitation chain, and final impact.

## Contents

- [Target Metadata](#target-metadata)
- [1. Intro and Attack Surface](#1-intro-and-attack-surface)
- [2. Footprinting and Host Discovery](#2-footprinting-and-host-discovery)
- [3. Scanning and Enumeration](#3-scanning-and-enumeration)
- [4. Rabbit Holes and Dead Ends](#4-rabbit-holes-and-dead-ends)
- [5. Exploitation (Initial Foothold)](#5-exploitation-initial-foothold)
- [6. Privilege Escalation](#6-privilege-escalation)
- [7. Flags and Proof](#7-flags-and-proof)
- [8. Remediation (AppSec and Engineering)](#8-remediation-appsec-and-engineering)
- [9. Learnings and Takeaways](#9-learnings-and-takeaways)
- [Evidence and Screenshots Index](#evidence-and-screenshots-index)

## Target Metadata

| Field | Details |
| :--- | :--- |
| Platform | VulnHub (Isolated Lab) |
| Target IP | `192.168.x.x` |
| Attacker IP | `192.168.x.y` |
| Operating System | Linux (Kernel and distro TBD) |
| Difficulty | Beginner / Intermediate |
| Time Spent | `0h 00m` |
| Key Skills | `Nmap`, `enum4linux`, `Enumeration`, `Exploitation`, `PrivEsc`, `Remediation` |
| Status | Rooted |

## 1. Intro and Attack Surface

- **Objective:** Gain low-privilege access and escalate to `root` while recording repeatable reasoning.
- **Initial Hypothesis:** Legacy lab images often expose outdated daemons, weak authentication, or unpatched local binaries.
- **Scope:** Isolated host-only lab network only; no external or unauthorized targets.

## 2. Footprinting and Host Discovery

- **Goal:** Verify reachability and identify the target IP before active service probing.
- **Observations:** Note MAC vendor, TTL, and subnet behavior.

```bash
ip addr show
sudo arp-scan --localnet
```

<details>
<summary>Screenshot: Host Discovery (add ./assets/01-discovery.png when ready)</summary>

<!-- Uncomment after adding ./assets/01-discovery.png -->
<!-- ![Host discovery output](./assets/01-discovery.png) -->

`Pending upload: ./assets/01-discovery.png`

</details>

## 3. Scanning and Enumeration

### Port and Service Scan (Nmap)

```bash
nmap -p- --min-rate=1000 -T4 192.168.x.x
nmap -sC -sV -p 22,80,139,445 192.168.x.x
```

| Port | Protocol | State | Service | Version / Banner | Priority | Notes / Scripts |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 22 | TCP | open | ssh | OpenSSH (TBD) | Low | Check later if creds/keys appear |
| 80 | TCP | open | http | Apache (TBD) | High | Headers, directories, vhosts |
| 139 | TCP | open | netbios-ssn | Samba (TBD) | High | SMB / NetBIOS enumeration |
| 445 | TCP | open | microsoft-ds | Samba (TBD) | High | Shares, signing, CVE check |

### SMB & NetBIOS Enumeration (`enum4linux`)

```bash
enum4linux -a 192.168.x.x
smbclient -L //192.168.x.x -N
```

| Category | Key / Field | Discovered Value | Access / Permissions | Exploitation Relevance |
| :--- | :--- | :--- | :--- | :--- |
| Workgroup / Domain | `WORKGROUP` / Domain | `TBD` | N/A | Confirm realm/naming |
| OS Info | Samba / OS Version | `TBD` | Anonymous / Auth | Map against known CVEs |
| Shares | Share Name | `IPC$`, `ADMIN$`, `TBD` | None / Read / Write | Check readable configs or dumps |
| Users | RID / Username | `TBD` | Enumerated | Candidate SSH/SMB/app logins |
| Password Policy | Min Length / Lockout | `TBD` | N/A | Assess brute-force viability |

### Targeted Web and Service Enumeration

```bash
curl -I [http://192.168.](http://192.168.)x.x
gobuster dir -u [http://192.168.](http://192.168.)x.x -w /usr/share/wordlists/dirb/common.txt
```

> [!NOTE]
> **Attacker Thought Process:** Document why you prioritized one service over another, which banners looked anomalous, and what you deferred.

<details>
<summary>Screenshot: Service Enumeration (add ./assets/02-enumeration.png when ready)</summary>

<!-- Uncomment after adding ./assets/02-enumeration.png -->
<!-- ![Service enumeration output](./assets/02-enumeration.png) -->

`Pending upload: ./assets/02-enumeration.png`

</details>

## 4. Rabbit Holes and Dead Ends

- **Attempt 1:** Describe the exploit, wordlist, or CVE that did not apply and why (version mismatch, missing module, auth wall).
- **Attempt 2:** Describe the second dead end and the exact artifact that prompted a pivot.

## 5. Exploitation (Initial Foothold)

- **Vulnerability Class:** State the weakness (for example, legacy service RCE, command injection, or SQL injection).
- **Root Cause:** Explain in 1–2 sentences why the target was vulnerable.
- **Execution Steps:**
  1. Start a listener or prepare the exploit script without unverified flags.
  2. Send the trigger or payload and verify interactive stability.
  3. Upgrade the shell to a full TTY if needed.

```bash
nc -lvnp 4444
```

```text
whoami && id && hostname
```

<details>
<summary>Screenshot: Initial Foothold Shell (add ./assets/03-foothold.png when ready)</summary>

<!-- Uncomment after adding ./assets/03-foothold.png -->
<!-- ![Initial foothold shell](./assets/03-foothold.png) -->

`Pending upload: ./assets/03-foothold.png`

</details>

## 6. Privilege Escalation

- **Local Enumeration:** Capture kernel build, `sudo -l`, SUID/SGID binaries, cron jobs, and writable paths.

```bash
uname -a
sudo -l
find / -perm -4000 -type f 2>/dev/null
ls -la /etc/cron*
```

- **Escalation Path:** Explain how the local weakness chained into `root`.

```text
id
```

<details>
<summary>Screenshot: Root Proof (add ./assets/04-root.png when ready)</summary>

<!-- Uncomment after adding ./assets/04-root.png -->
<!-- ![Root privilege escalation proof](./assets/04-root.png) -->

`Pending upload: ./assets/04-root.png`

</details>

## 7. Flags and Proof

| Flag Type | Location / Path | Spoiler Control |
| :--- | :--- | :--- |
| User / Foothold | `/home/<user>/user.txt` or `N/A` | <details><summary>Click to reveal user flag</summary>`FLAG{replace_with_user_flag}`</details> |
| Root / System | `/root/root.txt` or `N/A` | <details><summary>Click to reveal root flag</summary>`FLAG{replace_with_root_flag}`</details> |

## 8. Remediation (AppSec and Engineering)

- **Patching and Lifecycle:** Upgrade vulnerable packages or migrate off unsupported OS releases.
- **Configuration Hardening:** Disable unused services, restrict admin interfaces to trusted subnets, and remove unnecessary SUID permissions.
- **Application Layer:** Enforce strict input validation, parameterized queries, and safe command execution APIs.
- **Detection Signal:** Name one log source, audit event, or SIEM rule that flags this activity.

## 9. Learnings and Takeaways

- **Mental Trigger:** Whenever I see `<service or artifact>`, I immediately check `<enumeration step>`.
- **Command or Flag:** Record one concrete syntax takeaway.
- **Next Box Adjustment:** Record one habit to tighten on the next Kioptrix level.

## Evidence and Screenshots Index

| Asset File | Phase | Tool / Source | Redacted | Summary |
| :--- | :--- | :--- | :--- | :--- |
| `./assets/01-discovery.png` | Footprinting | `arp-scan` | Yes / No | Target IP and MAC confirmation |
| `./assets/02-enumeration.png` | Enumeration | `nmap` / `enum4linux` | Yes / No | Open ports, shares, and OS banners |
| `./assets/03-foothold.png` | Exploitation | `nc` / exploit | Yes / No | Initial low-privilege shell |
| `./assets/04-root.png` | PrivEsc | `id` / `uname` | Yes / No | Root privileges confirmed |

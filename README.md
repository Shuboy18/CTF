<div align="center">

# 🚩 CTF & Offensive Security Vault

**Branch-per-target exploitation logs, attacker reasoning, and root-cause remediation**

[![Repo](https://img.shields.io/badge/repo-Shuboy18%2Fctf-0d1117?style=for-the-badge&logo=github)](https://github.com/Shuboy18/ctf)
[![Workflow](https://img.shields.io/badge/strategy-branch--per--machine-1f6feb?style=for-the-badge&logo=git)](#branch-architecture)
[![Focus](https://img.shields.io/badge/focus-VAPT%20%7C%20AppSec%20%7C%20PrivEsc-da3633?style=for-the-badge&logo=kalilinux)](#methodology)
[![License](https://img.shields.io/badge/notes-educational%20lab-238636?style=for-the-badge)](#scope--ethics)

</div>

> **Signal over spoilers.** Every branch isolates one target machine or challenge so commit history stays readable, diffable, and easy to audit during technical interviews.

---

## Branch Architecture

| Branch | Target | Track | Status | Write-up |
| :--- | :--- | :--- | :---: | :--- |
| `main` | Vault Index & Standards | Meta | `Active` | You are here |
| `ctf/kioptrix-level-1` | Kioptrix: Level 1 | Boot2Root / Linux | `In Progress` | `kioptrix-level-1.md` |

---

## Methodology

```text
Recon & Attack Surface ──▶ Hypothesis & Rabbit Holes ──▶ Foothold ──▶ PrivEsc ──▶ Patch & Verify
```

1. **Footprinting & Enumeration:** Service versions, banners, exposed routes, and assumptions before firing exploits.
2. **Dead Ends Kept:** Failed hypotheses and rabbit holes stay in the notes to show real triage discipline.
3. **Exploitation & Escalation:** Minimal, reproducible steps with exact preconditions.
4. **Remediation:** Config fixes, version upgrades, and developer-level controls (AppSec/DevSecOps lens).

---

## Scope & Ethics

All targets in this repository are authorized lab VMs, training platforms, and intentionally vulnerable environments. Nothing here is intended for unauthorized systems.

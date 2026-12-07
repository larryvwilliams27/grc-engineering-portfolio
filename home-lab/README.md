# Home Lab: GRC Engineering

Hands-on lab for GRC as Code: build, harden, automate and monitor a Linux server, with each step mapped to NIST SP 800-53 controls.

## Environment
| Item | Detail |
|---|---|
| Host | MacBook Pro (M5 Pro) |
| Hypervisor | UTM (QEMU) |
| Guest | Ubuntu Server 26.04.1 LTS, arm64 (`lab01`) |

## Evidence log: Week 1
| Date | Control | Activity | Evidence |
|---|---|---|---|
| 2026-11-29 | SI-7 | Verified the Ubuntu ISO against its published SHA-256 | `shasum -a 256 --check` returned OK |
| 2026-11-29 | CM-7 | Minimal install: no extra snaps, no host shared folder | Installer choices |
| 2026-11-29 | SI-2 | Applied all updates after install | `apt upgrade`; no reboot required |
| 2026-11-29 | IA-2, IA-5 | Ed25519 SSH key with passphrase; key-based login | `ssh lab01` works with no password |
| 2026-11-29 | IA-3 | Checked GitHub's SSH host key against the published fingerprint | Fingerprint matched |

## Evidence log: Week 2
| Date | Control | Activity | Evidence |
|---|---|---|---|
| 2026-12-06 | AC-2, AC-6 | Created testuser with no sudo; verified with sudo -l -U | "not allowed to run sudo" |
| 2026-12-06 | AC-3 | Granted read by role: auditors group, chmod 640 | testuser read file only after group added |
| 2026-12-06 | CM-7 | Reviewed 19 running services | Candidates to remove: ModemManager, multipathd, udisks2 |
| 2026-12-06 | SC-7(5) | ufw deny incoming; SSH only from 192.168.64.0/24 | nmap: 999 closed before, 999 filtered after |
| 2026-12-06 | AU-2 | Firewall logging on | UFW BLOCK entries match the nmap scan source |
| 2026-12-06 | AU-8 | FINDING: clock 3.6 days slow after VM pauses; fixed | chronyc makestep; makestep 1 -1 |

## Known gaps (planned fixes)
- SSH password login still on (AC-17). Fix in Week 3.
- ESM not on for universe packages (SI-2). Under review.
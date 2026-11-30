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

## Known gaps (planned fixes)
- SSH password login still on (AC-17). Fix in Week 3.
- ESM not on for universe packages (SI-2). Under review.
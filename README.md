# Active Directory Lab

Hands-on Windows Server and Active Directory lab, built from scratch in VMware Workstation as part of my move into Identity & Access Management.

**Status:** In progress

## Lab environment
| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| OS | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| Server name | DC01 |
| Domain | ajet.lab (planned) |
| Resources | 4 GB RAM, 2 CPUs, 30 GB dynamic disk |

## Progress
- [x] Created the VM and installed Windows Server 2025
- [x] Reached the Server Manager desktop
- [x] Renamed the server to DC01
- [x] Set a static IP
- [x] Installed the AD DS role
- [x] Promoted the server to a domain controller
- [ ] Created OUs, users and security groups
- [ ] Practised helpdesk tasks: password resets, lockouts, group changes
- [ ] Set a password policy with Group Policy

## Troubleshooting log
- **Installed Server Core by mistake.** The first install had no desktop because I picked the edition without "(Desktop Experience)". I deleted the VM and rebuilt it with the right edition.
- **VM landed on the EFI boot menu.** It hadn't booted from the ISO yet. I fixed it by attaching the ISO and booting from the CD/DVD drive.

## Screenshots
See the `screenshots/` folder.

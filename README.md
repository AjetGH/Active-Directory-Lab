# Active Directory Lab

Hands-on Windows Server and Active Directory lab, built from scratch in VMware Workstation as part of my move into Identity & Access Management.

**Status:** Completed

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
- [x] Created OUs, users and security groups
- [x] Practiced helpdesk tasks: password resets, lockouts, group changes
- [x] Set a password policy with Group Policy

## Troubleshooting log

| Problem | Cause | Fix |
|---|---|---|
| Installed Server Core with no desktop | Picked the edition without "(Desktop Experience)" during setup | Deleted the VM to free disk space and rebuilt it with Desktop Experience |
| New VM landed on the EFI boot menu | VM hadn't booted from the Windows ISO yet | Attached the ISO and booted from the CD/DVD drive |
| Server Manager showed no roles after promoting the server | Server Manager display was lagging after the restart | Verified the domain from PowerShell with `Get-ADDomain` |
| User creation failed with a password policy error | Password contained part of the username, which breaks the default AD complexity rule | Chose a longer password with no name fragments, typed it in Notepad first and pasted it |
| `net use` printed help text instead of failing a login | A space in the test password split it into an extra argument | Re-ran the command with no space in the password |
| Several PowerShell commands failed with parsing errors | Typos: a space after a dash (`- AsPlainText`) and the wrong character (`=Filter`, `=eq`) | Copy-pasted commands and moved the script into a saved .ps1 file |
| Bulk onboarding created users but not group memberships | The `Add-ADGroupMember` line was split across two lines | Re-added members from the CSV with a one-line command, then verified with `Get-ADGroupMember` |
| Access review found a disabled account still in GRP-Finance | Account was created disabled after a failed password attempt | Reset the password, enabled the account and re-ran the check |

## Screenshots
See the `screenshots/` folder.

## What I learned
- Built a Windows Server domain controller (ajet.lab) from scratch in VMware, and learned how a domain centralizes identities and logins instead of each computer keeping its own accounts.
- Organized users into OUs and security groups and granted access through groups (GRP-Finance, GRP-IT) instead of to individuals. This is role-based access control, and it makes onboarding and offboarding faster and less error-prone.
- Handled the full joiner-mover-leaver lifecycle through helpdesk tickets: created a new hire, moved a user between departments and removed his old access, and disabled a leaver without deleting the account so there's an audit trail. Removing old access on a role change prevents privilege creep.
- Automated onboarding of 8 users from a CSV file with PowerShell, and learned to verify every script with a follow-up command.
- Ran an access review that found a disabled account still in a group, then fixed and re-verified it. Reviews catch problems that day-to-day tickets miss.
- Set an account lockout threshold and a stronger password policy through Group Policy, and tested both. I learned that a policy isn't finished until you've confirmed it applies (with gpupdate /force and Get-ADDefaultDomainPasswordPolicy).
- When Server Manager showed no roles after promotion, I verified the domain from the command line with Get-ADDomain instead of assuming it had failed.

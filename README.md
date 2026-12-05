# AD Home Lab #1 — Help Desk / Break-Fix

A self-built Active Directory lab run across two evenings in a VMware Workstation environment: one Windows Server 2022 domain controller (`DC01`) and one Windows 11 client, used to practice the help desk and break/fix tasks an entry-level IT support or sysadmin role actually involves — account resets, GPOs, lockouts, delegation, DNS, DHCP, and a couple of real failures that weren't scripted in.

Screenshots are organized below by task, each named `NN_MM-DD_HHMM.png` (or `.jpg` for the full-res captures) in the order they happened.

---

## 0. Initial Build — Server Install, Local Admin Reset, AD DS Promotion, OU/Group Structure, Sales Share
**Wed 12/2, ~7:17 PM – 9:22 PM** · [`screenshots/00_initial_build/`](screenshots/00_initial_build)

- Mounted the Windows Server 2022 Evaluation ISO and began Setup on the DC VM.
- Used Shift+F10 during Setup to drop to a command prompt, ran `diskpart` to locate and letter the OS volume.
- Swapped `utilman.exe` for `cmd.exe` on that volume so the accessibility icon on the lock screen would pop a SYSTEM-level command prompt after first boot — used this to set a known local Administrator password (`net user Administrator ********`) rather than relying on OOBE.
- Promoted the server to a domain controller — Server Manager showed 0 roles before, AD DS + DNS after.
- Built out the OU structure (Sales, IT, Helpdesk, Global, Security) and created Sales/IT/Helpdesk security groups.
- Tried to delete the Helpdesk OU, blocked by *"You do not have sufficient privileges to delete Helpdesk, or this object is protected from accidental deletion"* — worked around it instead of disabling protection.
- Added Mary Johnson to the Sales group.
- Created the Sales folder, shared it, and configured both share permissions (Everyone: Full Control/Change/Read) and NTFS permissions (SYSTEM, Administrators, Users – Read & execute, Creator Owner).
- Later that evening, hit a real domain sign-in failure on the Win11 client (*"we can't sign you in with this credential because your domain isn't available"*) — traced to the DC itself holding an APIPA address (lost its DHCP lease). Ran `ipconfig /renew` (failed: *"unable to contact your DHCP server"*), then set a static IP (`192.168.205.10`) and ran `ipconfig /registerdns`. The client was still intermittently failing to reach the domain as of the last screenshot that night — left as an open item from setup night.

## 1. GPO Drive Mapping
**Thu 12/3, 6:23 PM – 6:47 PM** · [`screenshots/01_drive_mapping/`](screenshots/01_drive_mapping)

Built a Group Policy Object to map a network drive to the Sales share for members of the Sales group, and verified it applied on the client.

## 2. Account Lockout Policy
**Thu 12/3, 6:48 PM – 6:55 PM** · [`screenshots/02_lockout/`](screenshots/02_lockout)

Configured an Account Lockout Policy via GPO, then triggered and cleared a real lockout to confirm the policy actually fires and that unlocking a user works end to end.

## 3. Delegation of Control
**Thu 12/3, 7:13 PM – 7:16 PM** · [`screenshots/03_delegation/`](screenshots/03_delegation)

Used the Delegation of Control wizard to hand off a scoped set of AD permissions (e.g. password resets) to a helpdesk-level account, instead of handing out Domain Admin.

## 4. Time Sync Break/Fix
**Thu 12/3, 7:40 PM – 8:06 PM** · [`screenshots/04_time_sync/`](screenshots/04_time_sync)

Broke and then fixed time synchronization between the DC and client using `w32tm`, since AD authentication (Kerberos) depends on clocks staying within a few minutes of each other.

## 5. DNS Break/Fix
**Thu 12/3, 8:14 PM – 8:19 PM** · [`screenshots/05_dns/`](screenshots/05_dns)

Broke and repaired DNS resolution on the client against the DC's DNS role, the kind of "I can't reach anything on the domain" ticket that's almost always a DNS problem in disguise.

## 6. DHCP Role Install + Break/Fix
**Thu 12/3, 8:47 PM – 9:06 PM (session ran through ~9:26 PM)** · [`screenshots/06_dhcp/`](screenshots/06_dhcp)

Installed and configured the DHCP role on the DC, built a scope, and worked through break/fix scenarios on it — directly related to the real DHCP lease failure hit back on setup night (Section 0).

## Extra: Windows 11 Client Build + Cleanup
**Wed 12/2 ~6:58 PM, and Thu 12/3 ~5:00 AM – 6:08 AM & ~3:51 PM** · [`screenshots/09_extra_client_notes/`](screenshots/09_extra_client_notes)

Screenshots of standing up and maintaining the Windows 11 client VM: joining it to the `LAB` domain, repeating the Shift+F10 / `diskpart` / `utilman.exe` local-admin-reset technique on the client itself (hit a couple of path errors before getting it right), verifying the Sales share was reachable from the client, and later restoring `utilman.exe` back to normal and confirming the fix with a before/after check of the lock screen's accessibility menu. Kept separate from the numbered sections above since it's supporting client-side work rather than a single discrete task.

---

## Stack

- VMware Workstation
- Windows Server 2022 (Evaluation) — domain controller, AD DS + DNS + DHCP
- Windows 11 Enterprise (Evaluation) — domain-joined client
- Roles/features: AD DS, DNS, DHCP, Group Policy, Delegation of Control

## Why this lab

Hands-on practice with the AD administration tasks that come up constantly in help desk and junior sysadmin roles, documented well enough to walk through in an interview.

# Active Directory IAM Lab

A home lab that builds a small company domain (`corp.local`) and implements core identity and access management (IAM) practices: role-based access with AGDLP, and joiner/mover/leaver lifecycle management. PowerShell automation is planned.

**Status:** In progress. Domain, groups, permissions, and access tests are done. The mover and leaver tests are done. PowerShell scripts are next.

## What this demonstrates
- Active Directory domain setup and OU design
- Role-based access control using AGDLP (Accounts → Global groups → Domain Local groups → Permissions)
- Testing access, not just configuring it (works vs. denied)
- Least privilege: NTFS permissions go only to domain local groups
- Troubleshooting a real domain-join problem (DNS, firewall, clock skew)
- Joiner / Mover / Leaver lifecycle management *(in progress)*

## Lab environment
| Component | Details |
|---|---|
| Hypervisor | VirtualBox |
| Domain controller | Windows Server 2025 (Standard Evaluation), static IP `192.168.50.110` |
| Client | Windows 11 Enterprise (Evaluation), joined to `corp.local` |
| Network | VirtualBox NAT Network `Labnet` (`192.168.50.0/24`), DC is the client's DNS server |
| Domain | `corp.local` |

All names and data in this repo are fictional.

## Architecture
**OUs:** Finance, HR, IT, Sales, Groups

**Global groups (who people are):** `GG-IT-USERS`, `GG-HR-Users`, `GG-Sales-Users`, `GG-Finance-Users`

**Domain local groups (what access they get):** `DL-IT-Share-Modify`, `DL-Finance-Share-Modify`

**Shared folders:** `C:\Shares\Company\IT` and `C:\Shares\Company\Finance`, shared as `\\192.168.50.110\Shares`

**Design rule:** NTFS permissions are granted only to domain local groups. Users and global groups never get direct folder permissions. The SMB share allows Authenticated Users, and NTFS does the real restricting.

## Build log

### 0. Server and client
- **What I did:** Installed Active Directory Domain Services and DNS on Windows Server 2025, and joined a Windows 11 client to the domain.
- **Screenshots:**
  - ![Server Manager showing AD DS and DNS roles](screenshots/00-server-manager-ad-ds-dns.png)
  - ![Client sign-in screen for the CORP domain](screenshots/00-client-domain-login.png)

### 1. Domain and OU structure
- **What I did:** Created the `corp.local` domain and department OUs (Finance, HR, IT, Sales) plus a Groups OU.
- **Screenshot:** ![OU structure in Active Directory Users and Computers](screenshots/01-ou-structure.png)

### 2. Global groups and users
- **What I did:** Created one global group per department and added users to them.
- **Screenshot:** ![Global groups in the Groups OU](screenshots/02-global-groups.png)

### 3. Domain local groups and nesting (AGDLP)
- **What I did:** Created a domain local group per shared folder and nested the global groups inside them.
- **Screenshots:**
  - ![DL-IT-Share-Modify contains GG-IT-USERS](screenshots/03-dl-group-members.png)
  - ![DL-Finance-Share-Modify contains GG-Finance-Users](screenshots/03b-dl-finance-members.png)

### 4. File share and NTFS permissions
- **What I did:** Created the Company, IT, and Finance folders, disabled inheritance, removed broad groups such as Authenticated Users, and granted Modify only to the matching domain local group (plus Administrators and SYSTEM).
- **Screenshots:**
  - ![NTFS permissions on the IT folder](screenshots/04a-ntfs-it-permissions.png)
  - ![NTFS permissions on the Finance folder](screenshots/04b-ntfs-finance-permissions.png)
- **Problems and fixes:** Authenticated Users had inherited Read access on the department folders, so I disabled inheritance and removed it. I also had to create the SMB share (`Shares`) before the client could reach the folders.

### 5. Access test (works vs. denied)
- **What I did:** Signed in to the domain-joined client as an IT user (`corp\scott.summers`), opened the IT folder and created a file, then tried the Finance folder.
- **Result:** IT opened and allowed a new file. Finance returned "Access denied." Access came only from group membership.
- **Screenshots:**
  - ![Scott opens IT and creates a file](screenshots/05a-scott-it-access-works.png)
  - ![Scott denied on Finance](screenshots/05b-scott-finance-access-denied.png)
  - ![whoami shows corp\scott.summers](screenshots/05c-whoami-scott.png)

### 6. Mover test
- **What I did:** Moved a user (Ash Ketchum) from IT to Sales by changing global group membership only, with no direct permissions touched.
- **Gap found:** Ash was added to `GG-Sales-Users`, but the IT group membership was never removed, so he still had IT access. A PowerShell check (`Get-ADUser -Properties MemberOf`) showed him in both groups. This is the kind of access creep a mover process is meant to prevent.
- **Fix:** Removed him from `GG-IT-USERS` with `Remove-ADGroupMember`, then re-checked his membership.
- **Result:** After signing in fresh as Ash, the IT folder returned "Access denied." `whoami` confirmed the session was `corp\ash.ketchum`.
- **Screenshots:**
  - ![Ash in the IT group](screenshots/06a-mover-before-ash-in-it-group.png)
  - ![Ash in the Sales group](screenshots/06b-mover-after-ash-in-sales-group.png)
  - ![IT group now empty](screenshots/06c-it-group-now-empty.png)
  - ![Ash is still in both groups](screenshots/06d-ash-memberof-before-fix.png)
  - ![Remove-ADGroupMember and re-check, only Sales remains](screenshots/06e-ash-memberof-after-fix.png)
  - ![Ash denied on the IT folder](screenshots/06f-ash-it-access-denied.png)
  - ![whoami shows corp\ash.ketchum](screenshots/06g-whoami-ash.png)

### 7. Leaver process
- **What I did:** Offboarded a test user (Johnny Storm) from PowerShell: disabled the account, removed his group membership, moved him to a `Disabled Users` OU, and reset his password so the old one can't be used.
- **Commands:** `Disable-ADAccount`, `Remove-ADGroupMember`, `Move-ADObject`, `Set-ADAccountPassword -Reset`
- **Before:** Account enabled, member of `GG-Finance-Users`, in the Finance OU.
- **After:** Account disabled, no group memberships, password reset (`PasswordLastSet` updated), and the account sits in `OU=Disabled Users`.
- **Screenshots:**
  - ![Disabled Users OU created](screenshots/07a-disabled-users-ou.png)
  - ![Leaver before: enabled, in Finance group](screenshots/07b-leaver-before.png)
  - ![Leaver after: disabled, no groups, moved to Disabled Users](screenshots/07c-leaver-after.png)
- **Problems and fixes:** The OU was first created with a lowercase name, so I renamed it with `Rename-ADObject`. A few commands failed on typos (a missing dash on `-Members`, a misspelled cmdlet, and a period where a comma belongs in the OU path), and I fixed each from the error message.

### 8. PowerShell automation
- **Plan:** Scripts for joiner (from CSV), mover, and leaver.
- **Status:** Not done yet.

## Troubleshooting notes
**Client could not resolve `corp.local`.**
- Symptom: `nslookup corp.local` timed out on the client, even though the client's DNS pointed at the domain controller.
- Diagnosis: `Test-NetConnection 192.168.50.110 -Port 53` failed from the client, while DNS worked on the server itself. Turning the server firewall off as a test made DNS work, which showed the firewall was blocking DNS from the client.
- Other fixes: Set a static IP and the right DNS forwarder on the server, and matched the client and server clocks, because Kerberos fails when clocks drift.
- Follow-up: Replace the "firewall off" test setting with targeted allow rules.

## Lessons learned
- Group membership changes only apply after the user signs out and back in (new access token).
- A folder needs both a network share and NTFS permissions. The share lets people reach it, and NTFS decides who can open what.
- If a client can't find the domain, test DNS reachability first. Check DNS settings, then test port 53, then check the firewall.
- Domain sign-in depends on matching clocks.
- Offboarding is more than disabling: remove access, move to a holding OU, and reset the password. Verify the result with `Get-ADUser -Properties MemberOf, Enabled, PasswordLastSet`.
- A mover has two steps: add the new access and remove the old. Verify with `Get-ADUser -Properties MemberOf` instead of assuming.
- Typos in group names are easy to make, so rename and re-check after creating groups.
- Renaming a group in the GUI can leave the pre-Windows 2000 name unchanged. Check both names, and verify with `Get-ADGroup` and `Get-ADGroupMember`.

## Next steps
- [x] Rename `GG-Fiance` to `GG-Finance-Users` and retake the groups screenshot
- [x] Finish the Ash mover test on the client
- [x] Leaver test with a Disabled Users OU
- [ ] PowerShell joiner, mover, and leaver scripts
- [ ] Replace the firewall-off setting with targeted firewall rules
- [ ] Sync to Microsoft Entra ID, then SSO and a Conditional Access MFA policy
- [ ] Stale account report script (no logon in 90 days)

## Repo structure
```
Active-Directory-IAM-Lab/
├── README.md
├── screenshots/
└── scripts/
```

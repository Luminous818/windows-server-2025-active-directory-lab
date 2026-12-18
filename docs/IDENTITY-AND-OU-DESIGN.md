# Identity and OU design

## Status and objective

**Not Started.** No AD forest, OU, user, or group has been verified. This is a proposed design for a small lab using synthetic identities. Example domain `corp.adlab.test` is not an observed setting.

The objective is to organize lab identities and endpoints for delegated administration, policy targeting, and least-privilege access. OUs are directory containers used for delegation and policy scope; security groups represent roles and permissions.

## Proposed OU structure

```text
corp.adlab.test (example only)
└── ADLab
    ├── Users
    │   ├── Standard
    │   └── Admins
    ├── Groups
    ├── Workstations
    ├── MemberServers
    ├── ServiceAccounts
    └── DisabledAccounts
```

Retain the built-in **Domain Controllers** OU and default containers. Do not move domain controllers out of their default OU. The layout is a proposal; actual distinguished names depend on the chosen domain.

## Identity and group standards

- Use fictional identities only (examples: `lab.user01`, `lab.admin01`); never use the owner's personal account.
- Separate administrative and standard-use accounts. A standard test user must not be a member of Domain Admins, Enterprise Admins, or local Administrators.
- Create descriptive security groups and assign rights to groups, not directly to individual users where practical.
- For a file-share exercise, demonstrate AGDLP: **Accounts → Global groups → Domain Local groups → Permissions**.
- Use unique lab-only passwords supplied securely. Never embed credentials or print them to logs.
- Use managed service accounts where a compatible service requires an identity; do not use a normal user as a service identity by default.

## GUI-first workflow

**Target:** management session on the Server VM or an authorized domain-joined management host. **Privilege:** delegated directory administration appropriate to the task.

1. In Active Directory Users and Computers, create the `ADLab` OU and children after confirming the domain.
2. Create role-based security groups under `Groups`, choosing scope and category for the intended resource access.
3. Create fictional standard users under `Users\Standard`; create a separate admin identity only if required.
4. Add standard users to role groups. Review privileged group membership before and after.
5. Place the client computer object under `Workstations` after the domain join, if it was created elsewhere.
6. Record exact names and membership using sanitized evidence.

**Expected (not observed):** the planned OUs and groups exist, test users are synthetic, standard identities have no privileged membership, and the Domain Controllers OU remains intact.

## PowerShell examples

All commands below are **NOT EXECUTED**. They create directory objects and require the AD PowerShell module and suitable delegated rights. Confirm the actual distinguished name, uniqueness, and intended objects before use; these examples are not idempotent.

```powershell
# NOT EXECUTED — proposed example; Server VM or management host, elevated/delegated AD session.
$DomainDN = "DC=corp,DC=adlab,DC=test"
New-ADOrganizationalUnit -Name "ADLab" -Path $DomainDN
New-ADOrganizationalUnit -Name "Users" -Path "OU=ADLab,$DomainDN"
New-ADOrganizationalUnit -Name "Groups" -Path "OU=ADLab,$DomainDN"
New-ADOrganizationalUnit -Name "Workstations" -Path "OU=ADLab,$DomainDN"

New-ADGroup `
    -Name "GG-Lab-Standard-Users" `
    -SamAccountName "GG-Lab-Standard-Users" `
    -GroupCategory Security `
    -GroupScope Global `
    -Path "OU=Groups,OU=ADLab,$DomainDN"
```

The user-creation example leaves the account disabled. It prompts securely rather than embedding a password; review AD attributes and policy before any later enablement:

```powershell
# NOT EXECUTED — creates one disabled fictional user; standard delegated directory rights required.
$Password = Read-Host "Enter a unique lab-only password" -AsSecureString
New-ADUser `
    -Name "Lab User 01" `
    -SamAccountName "lab.user01" `
    -UserPrincipalName "lab.user01@corp.adlab.test" `
    -Path "OU=Users,OU=ADLab,DC=corp,DC=adlab,DC=test" `
    -AccountPassword $Password `
    -Enabled $false
Remove-Variable Password
```

## Verification, errors, rollback, and evidence

Read-only checks ( **NOT EXECUTED** ):

```powershell
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
Get-ADGroup -Identity "GG-Lab-Standard-Users" -Properties GroupScope, GroupCategory
Get-ADPrincipalGroupMembership -Identity "lab.user01" | Select-Object Name
```

**Expected (not observed):** object paths and memberships match the approved design; standard user has no privileged membership. **Common errors:** incorrect domain DN, duplicate sAMAccountName, inadequate delegated rights, or incorrect OU path. Stop and capture the error; do not create duplicate objects. **Rollback:** deletion or disabling of directory objects is a consequential change; require owner approval, check dependencies, and use a documented recovery plan. **Evidence:** sanitized OU tree, group scope, synthetic account, and membership checks; redact identifiers as needed.

# User and group management

> **Maintained design:** use [IDENTITY-AND-OU-DESIGN.md](IDENTITY-AND-OU-DESIGN.md) as the current OU and group proposal. The older `OU=Lab` examples below are not in sync with that canonical design; do not run them as written.

## Status and design

No OU, user, or security-group configuration has been evidenced. The layout and PowerShell commands here are proposed examples and have **not been executed**.

Use OUs to delegate administration and link policy, not as a substitute for security groups. Assign permissions to role-based security groups and add users to the least-privileged group required for a task. Keep privileged administration identities separate from daily-use accounts. Use synthetic lab users only.

## Proposed OU structure

```text
corp.adlab.test (proposed)
├── OU=Lab
│   ├── OU=Users
│   ├── OU=Workstations
│   ├── OU=Security-Groups
│   └── OU=Service-Accounts
└── Built-in containers (retain defaults unless there is a documented reason to change)
```

An OU for service accounts is organizational only; use managed service accounts where the workload supports them. Do not move domain controllers out of the default `Domain Controllers` OU without a reviewed design.

## Proposed group model

Create role-based security groups such as `GG-Lab-Users` and `GG-Workstation-Admins`. Prefer domain-local groups for resource permissions where appropriate and global groups for user-role membership. Avoid adding test users to Domain Admins. Document membership, purpose, owner, and review date.

## Safe example commands

The examples below are **NOT EXECUTED**. Run only after verifying the actual domain and OU distinguished names. They create directory objects; choose unique synthetic names and review each command first.

```powershell
# NOT EXECUTED — proposed examples; create an OU and a role-based security group.
New-ADOrganizationalUnit -Name "Lab" -Path "DC=corp,DC=adlab,DC=test"
New-ADOrganizationalUnit -Name "Users" -Path "OU=Lab,DC=corp,DC=adlab,DC=test"
New-ADOrganizationalUnit -Name "Security-Groups" -Path "OU=Lab,DC=corp,DC=adlab,DC=test"

New-ADGroup `
    -Name "GG-Lab-Users" `
    -SamAccountName "GG-Lab-Users" `
    -GroupCategory Security `
    -GroupScope Global `
    -Path "OU=Security-Groups,OU=Lab,DC=corp,DC=adlab,DC=test"
```

Create accounts with unique synthetic identifiers and a strong, lab-only password supplied securely at runtime. Do not embed a plaintext password in a script, command history, repository, or screenshot.

```powershell
# NOT EXECUTED — proposed example; prompts for a secure password and creates one disabled user.
$Password = Read-Host "Enter a unique lab-only password" -AsSecureString
New-ADUser `
    -Name "Alex Example" `
    -SamAccountName "alex.example" `
    -UserPrincipalName "alex.example@corp.adlab.test" `
    -Path "OU=Users,OU=Lab,DC=corp,DC=adlab,DC=test" `
    -AccountPassword $Password `
    -Enabled $false
```

The example deliberately leaves the account disabled. Review attributes, enable only when needed, and avoid using real names or email addresses. Clear the variable when finished; PowerShell secure strings do not replace safe credential handling.

## Validation

Use read-only `Get-ADOrganizationalUnit`, `Get-ADGroup`, and `Get-ADUser` queries to confirm actual objects and group membership. Record only synthetic test data in evidence. Confirm that non-administrative users do not receive elevated privileges and that group membership matches the documented role.

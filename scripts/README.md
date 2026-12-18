# Scripts

No lab automation scripts are present yet. Planned candidates, after the actual environment is inventoried, are:

- `Test-LabPrerequisites.ps1` — read-only collection of host/guest values the caller explicitly supplies or can safely query.
- `Test-ADLabHealth.ps1` — read-only AD DS, DNS, and client checks with clear prerequisites.
- Later, optional configuration/evidence scripts only when repeated manual work is understood and safe.

Every future script must document purpose, supported OS, target VM, prerequisites, required privileges, parameters, usage, expected output, validation, side effects, error handling, and rollback. Use readable, parameterized PowerShell; make configuration idempotent where practical; support preview/`-WhatIf` when suitable. Never silently change the system or embed secrets.

Require explicit owner confirmation for destructive changes, directory deletion/demotion, network/firewall changes, or baseline application. Do not use `Invoke-Expression`, encoded commands, obfuscation, or unverified remote scripts. Test only on disposable lab VMs; do not claim scripts or Pester tests ran without actual Windows/module-backed results.

Do not commit VM files, exported credentials, secrets, or logs containing sensitive data.

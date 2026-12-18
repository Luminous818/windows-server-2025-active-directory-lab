# Security hardening

## Status and scope

**Not Started.** No security setting or baseline application is verified. This is a staged plan for a disposable, isolated lab, not a compliance certification or claim of hardened state.

## Core controls

- Keep the domain controller on a private Internal Network; no Bridged networking or exposed AD ports.
- Keep Windows Firewall and Microsoft Defender enabled and updated.
- Install updates from trusted sources; record edition, build, and update state.
- Separate administrative and standard identities; minimize privileged group membership.
- Use synthetic lab accounts, unique lab-only secrets, and least privilege.
- Keep domain controller single-homed in the baseline design.
- Keep audit logging enabled and review relevant events during controlled tests.
- Protect snapshots and backups as sensitive: they can contain credentials and system state. A VM snapshot is not an AD-aware backup.
- Store DSRM credentials securely outside the repository.

## Verification examples

The examples are **NOT EXECUTED** and query the local machine; run in the correct Server or Client VM. Some properties may require elevation:

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
```

**Expected (not observed):** firewall profiles and Defender protections remain enabled, and actual OS details are recorded. Command output is not proof of comprehensive security.

## Optional Windows Server 2025 OSConfig baseline

The `SecurityBaseline/WindowsServer/2025/DomainController` scenario is optional and impactful. It can change firewall, SMB, authentication, auditing, lockout, and remote-session behavior. Do **not** apply automatically.

Before any application: review current Microsoft Learn guidance, confirm the applicable module/version and scenario, document intended changes, take a recovery snapshot, plan restart and possible access impact, obtain explicit owner approval, and validate both compliance and AD/DNS/client functionality afterward. The owner performs the change; this repository does not run it.

Do not apply the OSConfig **MemberServer** or **WorkgroupMember** baseline to a domain controller. Do not apply the OSConfig Windows LAPS **MemberServer** scenario to the DC. Windows LAPS as a product has separate role/platform guidance; evaluate it separately against current Microsoft documentation.

## Common errors, rollback, and evidence

**Common errors:** mistaking expected defaults for observed controls; a policy or baseline disrupting remote access or AD services; or collecting evidence with sensitive identifiers. Never disable a control to suppress an error.

**Rollback:** baseline application or firewall changes require explicit owner approval and a documented recovery plan. Review the current OSConfig rollback procedure and restore point before use; do not assume removing a package reverses every policy. Re-run security and functional tests after rollback.

**Evidence:** sanitized firewall/Defender status, OS/update state, privileged membership review, audit checks, and—only if baseline is approved and applied—module/scenario version, before/after state, compliance output, restart, and post-change functional checks.

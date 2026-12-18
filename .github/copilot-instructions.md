# Repository instructions

## Project facts

This repository documents an isolated Windows Server 2025 Active Directory lab in Oracle VirtualBox. The owner-provided project instructions confirm that Windows Server 2025 has been installed in VirtualBox. Edition, build, VM resources, current networking, and all later configuration are unverified unless supported by evidence committed here.

Never claim AD DS, DNS, a forest/domain, OUs, users, groups, GPOs, a joined client, security hardening, tests, or screenshots exist without actual evidence. Treat `corp.adlab.test`, `DC01`, `CORP`, `CLIENT01`, `ADLAB-INT`, and `10.10.10.0/24` as proposed examples only. Mark unknown values `TBD`.

## Safety and technical scope

- Target Windows Server 2025 and consult current Microsoft Learn and Oracle VirtualBox documentation for version-sensitive procedures.
- Prefer a private VirtualBox **Internal Network** with one adapter per VM. Do not use Bridged networking. Keep the domain controller single-homed.
- Temporary NAT may be used for planned maintenance only while the VM is shut down; restore Internal Network and reverify isolation afterward.
- Domain clients must use the AD DNS server for domain discovery. Do not configure public DNS directly on domain clients.
- Keep Windows Firewall and Microsoft Defender enabled. Use least privilege and fictional identities.
- Keep Default Domain Policy and Default Domain Controllers Policy minimally changed. Document GPO scope, precedence, filtering, and rollback.
- Treat the Windows Server 2025 OSConfig DomainController baseline as optional and impactful. Require current documentation review, snapshot, restart plan, explicit owner approval, and post-change verification. Do not apply MemberServer/WorkgroupMember baseline scenarios to a DC.
- Do not apply the OSConfig Windows LAPS MemberServer scenario to a DC; assess Windows LAPS separately using current role-specific guidance.

## Commands and changes

- Clearly state target VM, privilege level, side effects, and whether a command is read-only.
- All examples must be labeled **NOT EXECUTED** unless actual owner-run evidence supports another status.
- Prefer read-only diagnostics before configuration. Never use obfuscated/encoded commands, `Invoke-Expression`, or unverified remote scripts.
- Never hard-code passwords, DSRM secrets, tokens, private keys, or recovery material. Use secure prompts.
- Require explicit owner approval before destructive AD changes, deletion/demotion, network/firewall changes, or security-baseline application.
- Never claim to have operated the owner's VirtualBox guest. The owner runs guest commands and supplies real outputs.

## Documentation and workflow

For practical tasks document objective, assumptions, prerequisites, target, procedure, expected result, validation, common errors, rollback, and evidence. Keep expected and observed results separate.

Inspect existing content before editing and preserve LICENSE and valid owner material. Keep links valid, values consistent, and project statuses tied to evidence. Review all changed files and security-sensitive content before committing. Do not add credentials, VM disks, unredacted logs, or fabricated evidence.

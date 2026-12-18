# AD DS and DNS deployment

## Status

**Not Started.** Windows Server 2025 installation in VirtualBox is owner-confirmed; no evidence verifies edition/build or any AD DS, forest, DNS, or domain-controller configuration. Every PowerShell command below is **NOT EXECUTED** and is an illustrative example for a future isolated lab.

## Objective and prerequisites

Install AD DS and DNS on one Windows Server 2025 VM and create a new forest only after the owner confirms the final domain and network values.

Prerequisites:

- Server edition/build and evaluation/license terms verified.
- Server VM single-homed on the private VirtualBox Internal Network; not Bridged.
- Stable, conflict-free static lab address chosen and recorded; gateway blank for the isolated segment.
- Local Administrator access, current updates, and recovery snapshot/plan.
- Owner confirms proposed domain, NetBIOS name, and host name.
- Current Windows Server 2025 Microsoft documentation reviewed.

All unknown values are `TBD`. Example identity settings only: server `DC01`, DNS domain `corp.adlab.test`, NetBIOS `CORP`.

## 1. Prepare the server

**Target:** Server VM. **Elevation:** local Administrator / elevated PowerShell for rename and network changes.

1. In Server Manager, verify product edition and OS build; install updates through a planned maintenance method.
2. Rename the server before promotion. The following change causes a restart:

```powershell
# NOT EXECUTED — Server VM, elevated PowerShell; proposed name only; restarts the server.
Rename-Computer -NewName "DC01" -Restart
```

3. Configure the lab NIC with the verified static IP and prefix; leave gateway blank on the isolated network. Set preferred DNS to the server's own verified stable address after the DNS role is available. First inspect the actual adapter with `Get-NetAdapter` and `Get-NetIPConfiguration`; do not copy addresses from examples.
4. Verify hostname, interface, address, prefix, gateway, and DNS. Record observed values in [inventory](LAB-INVENTORY.md).

**Expected (not observed):** hostname and NIC agree with the confirmed inventory. **Common errors:** wrong NIC, subnet conflict, stale adapter, or lost network after changing address. **Rollback:** restore the recorded prior network values; owner approval required.

## 2. Install the AD DS role

**Target:** Server VM. **Elevation:** elevated PowerShell.

```powershell
# NOT EXECUTED — installs the role and management tools on the Server VM.
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# NOT EXECUTED — read-only feature check.
Get-WindowsFeature -Name AD-Domain-Services
Get-Command -Module ADDSDeployment
```

**Expected (not observed):** feature installation reports success and deployment cmdlets are available. Review actual output and feature state; do not infer installation from this example.

## 3. Promote as the first forest domain controller

Promotion creates a new forest and restarts the server. It is a consequential configuration change. Confirm the snapshot/recovery plan, final domain choice, isolation, server identity, and owner approval before proceeding. Read each prerequisite prompt and do not bypass warnings. The cmdlet prompts for a DSRM password; enter a unique secret securely and store it outside GitHub and chat.

```powershell
# NOT EXECUTED — Server VM, elevated PowerShell; creates a forest and restarts.
# Proposed example values only; obtain explicit owner approval before running.
Install-ADDSForest `
    -DomainName "corp.adlab.test" `
    -DomainNetbiosName "CORP" `
    -InstallDNS
```

Windows Server installs DNS as part of this new-forest operation; `-InstallDNS` is explicit here. Do not run against a server that may already be promoted. `corp.adlab.test`, `CORP`, and `DC01` are not verified configuration.

## 4. Verify AD DS and DNS after restart

**Target:** Server VM. **Elevation:** elevated PowerShell for some diagnostic tools.

Commands below are **NOT EXECUTED** read-only verification examples. Substitute the domain if the owner chose another:

```powershell
Get-ADDomain
Get-ADForest
Get-ADDomainController -Filter *
Get-Service NTDS, DNS, Netlogon, KDC, DFSR
dcdiag /v
dcdiag /test:dns /v
Get-DnsServerZone
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.adlab.test
```

**Expected (not observed):** directory queries return actual forest/domain/DC data, required services run, the expected DNS zone exists, host and AD SRV records resolve using the local AD DNS server, and diagnostic output has been reviewed. Capture failures verbatim and investigate before continuing. A command in this guide is not evidence that it passed.

## Common errors and rollback

- **Promotion prerequisite failure:** capture the full error and inspect name resolution, address stability, updates, existing roles, and system state; do not retry speculatively.
- **DNS or DC discovery failure:** confirm the NIC DNS, authoritative zone, service state, time, and SRV records. Do not configure clients to use public DNS for AD discovery.
- **Unexpected existing forest/domain:** stop; do not create another forest or remove objects without an approved plan.
- **Rollback:** forest creation is not safely undone by a generic command. Do not demote or delete a domain controller without explicit owner approval and a documented AD recovery plan. A VM snapshot is not a substitute for AD-aware backup.

## Evidence required

Sanitized evidence: server edition/build, role state, promotion/forest identity, service state, DNS zone and SRV lookup, reviewed `dcdiag` output, date, and VM role. Never capture or publish the DSRM password.

## Join a supported Windows client

**Status:** Not Started. Confirm an edition that supports traditional AD domain join (for example, Windows Pro or Enterprise) before proceeding; Windows Home is not supported for this workflow. Client VM address and availability are TBD.

Prerequisites: client has one adapter on the same Internal Network, a unique approved IP, DNS pointing to the verified DC address, accurate time, and connectivity. Rename the client and confirm DNS before joining. Use a standard delegated account with join rights, not Domain Admin for routine joining.

```powershell
# NOT EXECUTED — Client VM, elevated PowerShell; prompts for join credentials and restarts.
Add-Computer -DomainName "corp.adlab.test" -Credential (Get-Credential) -Restart
```

After restart, use a standard fictional domain user for sign-in and verify from the client (commands are **NOT EXECUTED**):

```powershell
whoami
whoami /upn
nltest /dsgetdc:corp.adlab.test
Test-ComputerSecureChannel -Verbose
Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain
```

Expected (not observed): client is a domain member, discovers the intended DC, and reports a valid secure channel. Move its computer object to the intended Workstations OU after verifying the OU distinguished name. If the join fails, record the exact error, confirm edition, DNS, time, IP, and join permission; do not disable firewall or security controls. Join rollback/removal is an owner-approved change. Evidence must show actual edition, DNS, join state, and standard-user sign-in with sensitive details redacted.

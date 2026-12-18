# Lab inventory

## Status and handling

The supplied project instructions confirm that Windows Server 2025 was installed in VirtualBox. No supporting system output or VM screenshot has been supplied to this repository. All specific machine values below are **TBD** until captured from the actual environment. Do not infer settings from examples elsewhere in this project.

Record only lab-related details. Redact host identity, unrelated network data, public addresses, account names, and sensitive identifiers before publishing.

## Host and virtualization

| Field | Observed value | Evidence / date |
| --- | --- | --- |
| VirtualBox version | TBD | TBD |
| Host OS (relevant version only) | TBD | TBD |
| Host resources available to lab | TBD | TBD |
| Server VM name | TBD | TBD |
| Server VM vCPU / RAM / disk | TBD | TBD |
| Server VM power state | TBD | TBD |
| Snapshot name / purpose / date | TBD | TBD |

## Server VM

| Field | Observed value | Evidence / date |
| --- | --- | --- |
| Windows product / edition | TBD | TBD |
| Windows version / build | TBD | TBD |
| Activation state | TBD | TBD |
| Hostname | TBD | TBD |
| IPv4 / prefix | TBD | TBD |
| Default gateway | TBD | TBD |
| DNS server(s) | TBD | TBD |
| VirtualBox adapter mode / network name | TBD | TBD |
| AD DS feature state | TBD | TBD |
| AD DS / DNS / domain state | Not yet evidenced | TBD |

## Client VM (if available)

| Field | Observed value | Evidence / date |
| --- | --- | --- |
| VM name / OS edition | TBD | TBD |
| Supported domain-join edition confirmed | TBD | TBD |
| Hostname / IPv4 / prefix | TBD | TBD |
| DNS / gateway | TBD | TBD |
| VirtualBox adapter mode / network name | TBD | TBD |
| Domain membership / OU | Not yet evidenced | TBD |

## Read-only collection example

Run inside the Server VM in elevated PowerShell. These commands are **NOT EXECUTED**; review command availability and capture the actual output:

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
hostname
Get-NetIPConfiguration
Get-DnsClientServerAddress
Get-WindowsFeature -Name AD-Domain-Services
```

Do not post complete unredacted output if it contains host identifiers or unrelated adapter details.

## Update procedure

1. Collect observations from VirtualBox and the relevant guest.
2. Record value, collection date, VM, and evidence filename.
3. Use `TBD` where unknown and `Not applicable` only when verified.
4. Keep proposed examples out of observed-value cells.
5. Update roadmap statuses only when an exit gate is met with evidence.

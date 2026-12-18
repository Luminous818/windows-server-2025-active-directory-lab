# Validation and troubleshooting

## Status

**Not Started.** No validation command output or test result is currently in evidence. All commands below are **NOT EXECUTED** examples. Expected observations are targets, not claims.

## Test matrix

Fill actual result, status, date, and evidence file only after running the test in the stated VM. Use `Not Started`, `In Progress`, or `Completed` for project tasks; use `Pass`, `Fail`, or `Blocked` for individual tests once actually run.

| ID | Objective / target | Example command | Expected observation (unverified) | Actual result | Status | Date / evidence |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Server OS / Server VM | `Get-ComputerInfo` | Edition/build recorded | TBD | Not Started | TBD |
| T-02 | AD domain / Server VM | `Get-ADDomain` | Domain metadata returned | TBD | Not Started | TBD |
| T-03 | Forest / Server VM | `Get-ADForest` | Forest metadata returned | TBD | Not Started | TBD |
| T-04 | DC discovery / Server VM | `Get-ADDomainController -Filter *` | Intended DC listed | TBD | Not Started | TBD |
| T-05 | DNS zone / Server VM | `Get-DnsServerZone` | Expected AD zone present | TBD | Not Started | TBD |
| T-06 | AD diagnostics / Server VM | `dcdiag /v` | Output reviewed; issues triaged | TBD | Not Started | TBD |
| T-07 | DNS diagnostics / Server VM | `dcdiag /test:dns /v` | Output reviewed; issues triaged | TBD | Not Started | TBD |
| T-08 | DC locator / Client VM | `nltest /dsgetdc:<verified-domain>` | Intended DC discovered | TBD | Not Started | TBD |
| T-09 | Secure channel / Client VM | `Test-ComputerSecureChannel -Verbose` | Secure channel reports healthy | TBD | Not Started | TBD |
| T-10 | Policy / Client VM | `gpresult /r` | Intended GPO appears in correct scope | TBD | Not Started | TBD |

## Command examples

Run each command only on the indicated VM and replace placeholders with inventory-confirmed values. These commands are **NOT EXECUTED**:

```powershell
# Server VM; elevated PowerShell for diagnostic tools as required.
Get-ADDomain
Get-ADForest
Get-ADDomainController -Filter *
Get-DnsServerZone
dcdiag /v
dcdiag /test:dns /v
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.adlab.test

# Client VM; elevated PowerShell for some checks.
nltest /dsgetdc:corp.adlab.test
Test-ComputerSecureChannel -Verbose
gpresult /r
```

`corp.adlab.test` is a proposed example. Do not claim a test passed because its command appears here.

## Troubleshooting method

1. Record VM, time, exact symptom, recent change, and unedited error text; redact secrets before sharing.
2. Verify VM state, single adapter, Internal Network name, address/prefix, and absence of subnet conflict.
3. Verify client DNS points to the DC; query AD SRV records against that DNS server.
4. Check server services, time synchronization, DNS zone/records, and relevant event logs.
5. For domain join, confirm supported client edition, DNS, time, credentials, and join permission.
6. For missing policy, verify client OU, GPO link and enabled state, security filtering, inheritance, and resultant `gpresult`.
7. Change one item at a time only after identifying a cause; repeat the relevant test and record results.

Do not disable firewall, Defender, or auditing as a generic troubleshooting step. Avoid password spraying, destructive lockout testing, malware, or testing outside the lab.

## Common errors, rollback, and evidence

Likely causes include incorrect NIC/DNS settings, an unsupported client edition, duplicate IPs, time skew, incorrect OU placement, policy filtering, or unresolved AD DS prerequisites. Capture exact errors and request targeted help rather than applying speculative fixes.

Before a change, record its prior state and rollback. Changes to domain promotion, network, firewall, baseline, deletion, or demotion require owner approval. For each completed test, retain sanitized actual output and update the matrix with date, status, and evidence filename.

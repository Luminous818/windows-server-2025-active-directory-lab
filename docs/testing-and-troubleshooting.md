# Testing and troubleshooting

> **Maintained guide:** use [VALIDATION-AND-TROUBLESHOOTING.md](VALIDATION-AND-TROUBLESHOOTING.md) and its test matrix as the current validation record. The examples below are unexecuted and not test results.

## Status

No test results or troubleshooting records have been provided. All commands below are **NOT EXECUTED** examples. Expected observations are targets for a future lab run, not claimed results.

## Validation sequence

Run checks in order and record actual outputs, date, VM role, and relevant configuration. Redact sensitive details before adding evidence.

| Check | Example | Expected observation (not yet verified) |
| --- | --- | --- |
| IP configuration | `ipconfig /all` | Lab NIC has the approved address; client DNS points to the DC |
| Domain DNS lookup | `nslookup corp.adlab.test` | The configured lab DNS server responds for the chosen domain |
| DC discovery | `nltest /dsgetdc:corp.adlab.test` | A domain controller is discovered, if domain and DNS are configured |
| AD module/domain | `Get-ADDomain` | Domain metadata is returned from the domain context |
| Secure channel | `Test-ComputerSecureChannel -Verbose` | The joined client reports a valid secure channel |
| Group Policy | `gpresult /r` | Expected applied GPOs appear for the intended user/computer scope |
| Name resolution | `Resolve-DnsName _ldap._tcp.dc._msdcs.corp.adlab.test -Type SRV` | AD service records resolve through the lab DNS server |

Every command here is **NOT EXECUTED**; substitute the verified domain and client values:

```powershell
# NOT EXECUTED — read-only diagnostics (except policy refresh).
ipconfig /all
nslookup corp.adlab.test
nltest /dsgetdc:corp.adlab.test
Get-ADDomain
Test-ComputerSecureChannel -Verbose
gpresult /r
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.adlab.test -Type SRV
```

`Test-ComputerSecureChannel` may require appropriate context. `gpresult` reflects the current scope and can omit settings not applied to that user or computer. Verify the DNS server queried; a successful public DNS lookup does not prove AD DNS works.

## Security validation

Perform controlled, non-destructive checks only on lab systems: confirm a standard user cannot perform a documented administrative action; verify an intended GPO applies; inspect firewall/Defender status; confirm account policy behavior with a test account; and review relevant security/audit events. Avoid password spraying, destructive lockout testing, malware, or testing against systems outside the lab. If testing lockout behavior, use a single synthetic account, approved thresholds, and a recovery plan.

## Troubleshooting workflow

1. Record the exact symptom, time, VM, recent changes, and error text; do not include passwords or tokens.
2. Verify VM power state, adapter attachment, network mode, and actual IP/prefix.
3. Confirm client DNS points to the DC and that AD SRV records resolve from that DNS server.
4. Check time synchronization, domain-controller services, event logs, and firewall rules.
5. For domain join failures, verify supported Windows edition, correct domain name, DNS, time, and credentials with join permissions.
6. For missing policy, inspect OU placement, GPO link, inheritance, security filtering, replication (if applicable), and `gpresult`.
7. Change one item at a time, validate again, and record the outcome. Revert using a known checkpoint only when it is safe and the checkpoint is current.

## Evidence format

Pair each test with a concise note: test ID, date/time, VM role, preconditions, command or UI path, redacted output, expected result, observed result, and pass/fail/unverified status. Never convert an expected result into a test result without running the check.

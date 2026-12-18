# Master implementation plan

## Project state

Windows Server 2025 installation in VirtualBox is owner-confirmed by the supplied project instructions, but the repository contains no supporting capture or inventory. All other lab configuration remains **Not Started** unless later evidence is added. Do not mark a phase complete based on this plan or on the presence of commands.

## Phase roadmap

| Phase | Status | Exit gate |
| --- | --- | --- |
| 0. Inventory current server VM and VirtualBox network facts | In Progress | Actual values recorded, unknowns explicitly `TBD` |
| 1. Confirm edition/build, updates, and recovery point | Not Started | Edition/build and update state recorded; recovery approach documented |
| 2. Establish isolated VirtualBox Internal Network | Not Started | Both VMs use the same private network; addressing and isolation verified |
| 3. Prepare the single-homed domain controller | Not Started | Actual hostname and static IP/DNS documented and verified |
| 4. Install AD DS, create forest, validate DNS | Not Started | AD, DNS and diagnostics verified; evidence captured |
| 5. Create OUs, synthetic users, and least-privilege groups | Not Started | Objects and memberships verified; Domain Controllers OU retained |
| 6. Join a supported Windows client | Not Started | Domain sign-in, DC discovery, secure channel, and computer object verified |
| 7. Configure and validate scoped Group Policy | Not Started | Intended GPO applies; scope and rollback verified |
| 8. Review core security controls | Not Started | Firewall, Defender, updates, privileges, and audit evidence recorded |
| 9. Complete validation and portfolio evidence | Not Started | Test matrix has actual results and sanitized evidence references |

## Phase 0 — inventory before changes

**Objective:** establish the real starting point without altering the VM.

**Prerequisites / target:** owner access to VirtualBox and the Windows Server VM; run read-only commands inside the Server VM in elevated PowerShell. These commands are **NOT EXECUTED** by this project:

```powershell
# NOT EXECUTED — Server VM, elevated PowerShell; read-only inventory.
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
hostname
Get-NetIPConfiguration
Get-DnsClientServerAddress
Get-WindowsFeature -Name AD-Domain-Services
```

Also record VirtualBox version, VM name, vCPU, RAM, disk size, adapter mode/network name, Windows edition/activation state, IPv4/prefix, gateway, and DNS in [lab inventory](LAB-INVENTORY.md). Do not include host details unrelated to the lab.

**Expected result:** observed values are recorded; unknown values remain `TBD`. **Common issue:** a VM may be powered off or a command may not exist in the current shell; record the exact error, do not infer a value. **Rollback:** none; these are read-only checks. **Evidence:** sanitized VirtualBox settings and command outputs, if available.

## Phases 1–3 — prepare and isolate

**Objective:** confirm OS prerequisites, recovery plan, and a private network before changing server configuration.

**Procedure:** verify edition/build and current licensing/activation terms; plan updates and temporary NAT maintenance only while shut down; record a named recovery snapshot; configure both lab VMs with one adapter each on the same VirtualBox Internal Network. Never use Bridged. Check subnet conflicts before choosing any example address. Follow [network design](NETWORK-DESIGN.md) and [inventory](LAB-INVENTORY.md).

**Expected result:** one single-homed DC and client share an isolated network; actual IP, DNS, gateway, adapter mode, and recovery state are recorded. **Common issue:** wrong Internal Network name or overlapping subnet; compare both VM settings and host/VPN routes before changing anything. **Rollback:** shut down VMs and restore the documented prior adapter configuration; obtain owner confirmation before network changes. **Evidence:** before/after adapter details and read-only IP configuration.

## Phase 4 — AD DS and DNS

**Objective:** install the AD DS role and create the first forest only after the owner confirms the final domain and network values.

**Prerequisites / target:** Server VM, elevated PowerShell, stable private address, tested recovery point, licensing confirmed, and owner approval of the proposed domain. Follow [AD DS deployment](AD-DS-DEPLOYMENT.md). Forest creation is a consequential change; do not run the examples without reviewing the prompts and current Microsoft documentation.

**Expected result:** AD DS and DNS roles, domain/forest metadata, services, forward lookup zone, and required SRV records are observed and validated. **Common issue:** DNS points to the wrong adapter/resolver, time is inaccurate, or prerequisite checks fail. Capture the full relevant error and diagnose before retrying. **Rollback:** do not improvise demotion; restore a supported recovery point only after assessing data loss and AD recovery implications. **Evidence:** sanitized role, domain, DNS, service and diagnostic outputs.

## Phases 5–7 — identity, client, and policy

Follow [identity and OU design](IDENTITY-AND-OU-DESIGN.md), [client join guidance](AD-DS-DEPLOYMENT.md#join-a-supported-windows-client), and [Group Policy](GROUP-POLICY.md). Use fictional identities and least privilege. Verify client edition and DNS before join. Scope test GPOs to a dedicated test OU and understand inheritance, precedence, filtering, and rollback.

**Exit gates:** object placement/membership is verified; standard users are not privileged; the client joins and discovers the DC; `gpresult` and a user-visible behavior confirm the intended policy. **Common issues:** unsupported Windows edition, AD DNS failure, time skew, blocked permissions, wrong OU/GPO link/filter. **Rollback:** remove a test GPO link or restore its documented prior setting; avoid deleting domain objects without explicit owner approval. **Evidence:** OU/groups, client membership, policy scope and resultant policy, with identifiers redacted.

## Phases 8–9 — hardening, validation, and portfolio

Follow [security hardening](SECURITY-HARDENING.md), [validation](VALIDATION-AND-TROUBLESHOOTING.md), and [evidence guidance](EVIDENCE-AND-PORTFOLIO.md). Keep Microsoft Defender and Windows Firewall enabled. The OSConfig DomainController baseline is optional and impactful; it requires current documentation review, an owner-approved change plan, snapshot, restart plan, and post-change functional/security validation. It is not part of the baseline task.

**Final acceptance:** each applicable test has an observed result, status, date, and evidence filename; no expected result is represented as observed; security evidence is sanitized; unresolved problems are described accurately. **Rollback:** use the specific control's documented rollback, with owner authorization for consequential changes. **Evidence:** actual sanitized screenshots and logs; no fabricated captures or results.

## Operational guardrails

- Every PowerShell example is **NOT EXECUTED** unless clearly labeled otherwise with real evidence.
- The owner executes all guest operations; this repository work has not operated the VM.
- Require explicit owner approval before deletion, demotion, destructive AD changes, network/firewall changes, or baseline application.
- Never store secrets in source control. Keep the Default Domain Policy and Default Domain Controllers Policy minimally changed.

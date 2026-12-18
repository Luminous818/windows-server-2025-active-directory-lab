# Windows Server 2025 Active Directory Lab

An evidence-based portfolio project for building an isolated Windows Server 2025 Active Directory lab in Oracle VirtualBox. The planned work covers AD DS, DNS, identity and OU design, a supported Windows client, Group Policy, defensive configuration, validation, and troubleshooting.

## Current status

**In Progress — inventory and preparation.** The owner-provided project instructions confirm Windows Server 2025 has been installed in VirtualBox. The repository does not yet contain evidence that independently verifies the installation details. Edition, build, VM resources, network, IP settings, and activation state are **TBD**. AD DS, DNS, a forest/domain, OUs, users, groups, GPOs, a domain-joined client, and security-baseline work are **Not Started** and must not be reported as deployed.

All commands in this repository are examples unless specifically marked as owner-run and verified with evidence. Examples have **not been executed** by this project. The owner operates the VirtualBox guest and supplies real results; no guest operations are implied here.

## Objectives

- Inventory and maintain a safe, isolated VirtualBox lab.
- Install and validate AD DS and AD-integrated DNS on Windows Server 2025.
- Create a documented OU structure, fictional test users, and least-privilege groups.
- Join a supported Windows Pro or Enterprise client, if available.
- Apply narrowly scoped Group Policy and validate policy scope and rollback.
- Maintain Windows Firewall and Microsoft Defender, and collect sanitized evidence.
- Publish a concise portfolio case study based only on observed results.

## Proposed architecture

The basic design uses one single-homed Windows Server 2025 domain controller VM and one Windows client VM on the same VirtualBox **Internal Network**. Internal Network isolates VM-to-VM traffic and provides neither host access nor Internet access by default. Bridged networking is out of scope. Use temporary NAT only for planned maintenance while the VM is shut down, then restore Internal Network and re-verify isolation.

| Component | Proposed example only | Actual value |
| --- | --- | --- |
| Server name | `DC01` | TBD |
| AD DNS domain | `corp.adlab.test` | TBD |
| NetBIOS domain | `CORP` | TBD |
| Client name | `CLIENT01` | TBD |
| VirtualBox network | `ADLAB-INT` (Internal Network) | TBD |
| Private subnet | `10.10.10.0/24` | TBD; check for conflicts |
| DC / client addresses | `10.10.10.10` / `10.10.10.20` | TBD |
| Gateway | Blank on the isolated network | TBD |
| Client DNS | DC's verified static address | TBD |

These are proposed values, not verified settings. See [network design](docs/NETWORK-DESIGN.md) before assigning actual values.

## Roadmap

| Work item | Status |
| --- | --- |
| Install Windows Server 2025 in VirtualBox (owner-confirmed; details not yet evidenced) | Completed |
| Record actual VM, OS, and network inventory | In Progress |
| Confirm isolation, maintenance plan, and recovery snapshot | Not Started |
| Configure the server name and private lab network | Not Started |
| Install AD DS, promote the first domain controller, and validate DNS | Not Started |
| Create OUs, fictional users, and least-privilege groups | Not Started |
| Join and validate a supported Windows client | Not Started |
| Configure and validate scoped Group Policy | Not Started |
| Complete defensive checks and publish sanitized evidence | Not Started |

`Completed` applies only to the owner-confirmed Windows Server installation activity; it does not mean AD is deployed. See the [master implementation plan](docs/MASTER-IMPLEMENTATION-PLAN.md) for phase gates.

## Repository map

| Area | Guide |
| --- | --- |
| Phase plan and gates | [Master implementation plan](docs/MASTER-IMPLEMENTATION-PLAN.md) |
| Actual environment record | [Lab inventory](docs/LAB-INVENTORY.md) |
| Network isolation and addressing | [Network design](docs/NETWORK-DESIGN.md) |
| Server installation, AD DS, and DNS | [AD DS deployment](docs/AD-DS-DEPLOYMENT.md) |
| OUs, users, and groups | [Identity and OU design](docs/IDENTITY-AND-OU-DESIGN.md) |
| Policy scope and rollback | [Group Policy](docs/GROUP-POLICY.md) |
| Defensive controls | [Security hardening](docs/SECURITY-HARDENING.md) |
| Test matrix and troubleshooting | [Validation and troubleshooting](docs/VALIDATION-AND-TROUBLESHOOTING.md) |
| Evidence and portfolio | [Evidence and portfolio](docs/EVIDENCE-AND-PORTFOLIO.md) |
| Technical references | [Research references](docs/RESEARCH-REFERENCES.md) |
| Screenshots, diagrams, scripts | [Screenshot guide](evidence/screenshots/README.md), [diagram guide](evidence/diagrams/README.md), [scripts guide](scripts/README.md) |

Short topic entry points are also available: [lab overview](docs/lab-overview.md), [network design](docs/network-design.md), [AD DS deployment](docs/active-directory-deployment.md), [user and group management](docs/user-and-group-management.md), [Group Policy](docs/group-policy.md), [security configuration](docs/security-configuration.md), and [testing and troubleshooting](docs/testing-and-troubleshooting.md).

## Evidence and safety

No AD deployment, domain-join, GPO, security-baseline, or test evidence is present yet. Record actual outputs only after the owner runs the steps, keep expected and observed results separate, and redact usernames, host details, IPs, account identifiers, and sensitive event content when appropriate. Never commit passwords, DSRM secrets, recovery keys, tokens, private keys, VM disks, or unredacted logs.

Consult current vendor documentation before version-sensitive changes. Preserve Windows Firewall and Microsoft Defender. Do not apply a security baseline or make destructive AD/network changes without documented review, a recovery plan, and explicit owner approval.

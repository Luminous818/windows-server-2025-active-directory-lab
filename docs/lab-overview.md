# Lab overview

## Purpose and objectives

This portfolio project documents a practical Windows Server 2025 Active Directory lab in Oracle VirtualBox. Its objectives are to:

- Build and maintain an isolated virtual network.
- Install and validate AD DS and AD-integrated DNS.
- Create an OU hierarchy, fictional users, and least-privilege security groups.
- Join a supported Windows client and test Group Policy scope and rollback.
- Maintain foundational security controls, troubleshoot methodically, and collect sanitized evidence.

## Current state

The owner-provided project instructions confirm that Windows Server 2025 was installed in VirtualBox. The repository has no evidence confirming its edition, build, VM resources, activation, or network settings. AD DS, DNS, a forest/domain, directory objects, GPOs, a joined client, security-baseline work, and validation are **Not Started** unless later verified with actual evidence.

All configuration below is proposed; names and addresses are examples, not observations. Do not report the AD environment as deployed until evidence verifies it.

## Proposed architecture

The baseline design uses one single-homed Windows Server 2025 domain controller and one Windows client, each with one adapter attached to the same VirtualBox **Internal Network**. Internal Network allows VM-to-VM traffic but provides neither host access nor Internet access by default. Bridged networking is prohibited for this lab. Use temporary NAT only for a planned maintenance window while the VM is shut down, then restore Internal Network and reverify isolation.

| Component | Proposed example | Actual value |
| --- | --- | --- |
| Server name | `DC01` | TBD |
| AD DNS domain / NetBIOS | `corp.adlab.test` / `CORP` | TBD |
| Client name | `CLIENT01` | TBD |
| VirtualBox Internal Network | `ADLAB-INT` | TBD |
| Private IPv4 subnet | `10.10.10.0/24` | TBD; check for conflicts |
| DC / client address | `10.10.10.10` / `10.10.10.20` | TBD |
| Isolated-network gateway | Blank | TBD |
| Client DNS | Verified DC address | TBD |

These are proposals only. Confirm subnet availability and actual VirtualBox settings before use. See [NETWORK-DESIGN.md](NETWORK-DESIGN.md).

## Project roadmap

| Work item | Status |
| --- | --- |
| Install Windows Server 2025 in VirtualBox (owner-confirmed; details not yet evidenced) | Completed |
| Record actual VM, OS, and network inventory | In Progress |
| Confirm isolation, maintenance plan, and recovery snapshot | Not Started |
| Configure server name and private lab network | Not Started |
| Install AD DS, create the forest, and validate DNS | Not Started |
| Create OUs, fictional users, and least-privilege groups | Not Started |
| Join and validate a supported Windows client | Not Started |
| Configure and validate scoped Group Policy | Not Started |
| Complete defensive checks and publish sanitized evidence | Not Started |

`Completed` applies only to the owner-confirmed Windows Server installation activity and is not evidence that AD is deployed.

## Documentation map

- [Master implementation plan](MASTER-IMPLEMENTATION-PLAN.md)
- [Lab inventory](LAB-INVENTORY.md)
- [Network design](NETWORK-DESIGN.md)
- [AD DS deployment](AD-DS-DEPLOYMENT.md)
- [Identity and OU design](IDENTITY-AND-OU-DESIGN.md)
- [Group Policy](GROUP-POLICY.md)
- [Security hardening](SECURITY-HARDENING.md)
- [Validation and troubleshooting](VALIDATION-AND-TROUBLESHOOTING.md)
- [Evidence and portfolio](EVIDENCE-AND-PORTFOLIO.md)
- [Research references](RESEARCH-REFERENCES.md)
- [Screenshot guide](../evidence/screenshots/README.md), [diagram guide](../evidence/diagrams/README.md), and [scripts guide](../scripts/README.md)

Short-form topic guides: [network design](network-design.md), [AD deployment](active-directory-deployment.md), [user and group management](user-and-group-management.md), [Group Policy](group-policy.md), [security configuration](security-configuration.md), and [testing and troubleshooting](testing-and-troubleshooting.md).

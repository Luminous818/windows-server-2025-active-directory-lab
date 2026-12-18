# Evidence and portfolio

## Current evidence state

The repository currently has no screenshots, VM configuration captures, command outputs, AD objects, policy results, or test evidence. The owner-provided instructions confirm only that Windows Server 2025 was installed in VirtualBox; the details are not independently verified here.

## Evidence plan

Capture genuine evidence only after performing the relevant lab task. Suggested order:

1. VirtualBox server VM settings and isolated adapter.
2. Windows Server edition/build and actual hostname/network settings.
3. AD DS role and domain-controller identity.
4. DNS zone and SRV lookup; reviewed `dcdiag` output.
5. OU hierarchy, fictional test user, group scope, and membership.
6. Supported client edition, domain membership, and standard-user sign-in.
7. GPO link and settings, security filtering, resultant `gpresult`, observed policy effect.
8. Firewall/Defender and security validation; OSConfig evidence only if separately approved and applied.

Use descriptive filenames such as `E-01-virtualbox-server-settings.png`, `E-02-server-build.png`, and later numbered files that correspond to actual captures. Do not create placeholder screenshots or name a file as if a test passed when it has not.

## Redaction and integrity

- Redact passwords, DSRM/recovery secrets, product keys, tokens, private keys, personal accounts, public IPs, unrelated host details, and sensitive event content.
- Use only fictional identities in directory evidence.
- Crop irrelevant details without altering technical meaning; review metadata for host/user identifiers.
- Never add VM disk images, credential exports, unredacted logs, or protected files.
- State capture date, VM role, objective, observed result, and redactions.
- Separate expected results from actual observations; retain a test as unverified until supported by evidence.

## Portfolio case-study outline

When lab evidence exists, summarize: objective and scope; actual isolated architecture; implementation decisions; AD/DNS, identity, client, and policy outcomes; security controls; test method and observed results; troubleshooting and rollback; limitations and next steps. Do not overstate skills, compliance, or project status.

## Evidence locations

- [Screenshot collection guide](../evidence/screenshots/README.md)
- [Diagram collection guide](../evidence/diagrams/README.md)
- [Validation matrix](VALIDATION-AND-TROUBLESHOOTING.md)

Expected project outcome is a documented, defensively configured lab. It is not currently verified as deployed.

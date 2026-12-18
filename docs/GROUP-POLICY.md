# Group Policy

## Status and objective

**Not Started.** No GPO configuration or resultant policy evidence exists. This guide describes a proposed, low-risk test workflow; all commands are **NOT EXECUTED**.

The objective is to create a narrowly scoped workstation policy, validate its application and effect on a domain-joined test client, and demonstrate safe rollback.

## Scope and design

- Keep changes to **Default Domain Policy** and **Default Domain Controllers Policy** minimal. Do not use either as a general workstation baseline.
- Create a purpose-specific test GPO, such as `GPO-Workstation-Baseline`, and link it only to the `Workstations` OU after confirming the client's actual OU.
- Add a user GPO only when there is a specific, justified user setting and a suitable test target.
- Document each setting's policy path, value, rationale, target, expected effect, and rollback.
- Review link enabled state, inheritance, precedence, WMI filtering, and security filtering. Read and Apply Group Policy permissions both matter.
- Group Policy is processed through local, site, domain, and OU scopes; later applicable policy can win where settings conflict, subject to link order, enforcement, inheritance blocking, and filtering. Verify resultant policy rather than assuming scope.
- Domain password and lockout policy normally applies at domain scope; Fine-Grained Password Policies have their own precedence and target groups/users. Document the actual mechanism.

## GUI procedure

**Target:** Server VM or authorized domain-joined management host with Group Policy Management. **Privilege:** delegated GPO creation/link rights.

1. Confirm the client computer object is in the intended Workstations OU.
2. Create `GPO-Workstation-Baseline` and configure only reviewed, low-risk settings.
3. Link it to the Workstations OU; record link order and enabled state.
4. Review inheritance, security filtering and Read/Apply permissions for the test client.
5. On the client, refresh policy and generate a resultant report. Confirm the GPO and setting, then test the user-visible behavior.
6. To roll back, first record current state; unlink or disable the test GPO or restore the documented prior setting, refresh policy, and verify the prior behavior.

Do not disable Defender, Windows Firewall, UAC, or auditing to make a policy test pass.

## PowerShell validation examples

These are **NOT EXECUTED**. `gpupdate /force` initiates policy processing and may require sign-out/restart; it is not a read-only query.

```powershell
# NOT EXECUTED — Client VM, standard user or elevated session as required; refreshes policy.
gpupdate /force

# NOT EXECUTED — Client VM; resultant policy for current context.
gpresult /r
gpresult /h "$env:TEMP\gpresult.html"
```

Protect and redact the generated report before sharing. It can disclose usernames, domain structure, and policy details.

## Expected result, troubleshooting, evidence

**Expected (not observed):** the intended GPO appears in the correct computer/user scope and its setting is effective on the test client.

**Common errors:** wrong OU, disabled/unlinked GPO, security filtering lacks Apply, slow/failed DNS or replication, conflicting policy, or report generated under a different user context. Check object location, links, inheritance, permissions, `gpresult`, DNS, and relevant event logs before changing settings.

**Rollback:** unlink/disable the lab GPO and refresh; restore any previous setting and verify. Do not edit default policies or change domain password settings without explicit review and approval.

**Evidence:** GPO name, link/OU, setting path/value, filtering, sanitized `gpresult`, user-visible result, and rollback observation if performed.

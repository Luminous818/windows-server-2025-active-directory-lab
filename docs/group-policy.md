# Group Policy

> **Maintained guide:** see [GROUP-POLICY.md](GROUP-POLICY.md) for the current policy scope, filtering, precedence, rollback, and evidence requirements. No policy has been verified as deployed.

## Status

No Group Policy Objects (GPOs) have been evidenced as configured or tested. The design below is proposed; all commands are **not executed**.

## Proposed policy approach

1. Keep the Default Domain Policy focused on domain-wide account policy, and change it only with a documented reason.
2. Create separate, narrowly scoped GPOs for user and workstation baselines; link them to the intended OUs after reviewing inheritance.
3. Begin with low-risk settings that can be validated and reverted. Test on a dedicated client OU before broadening scope.
4. Configure password and account-lockout policy according to current Microsoft guidance and the lab's documented learning goals. Avoid copying arbitrary thresholds into a real organization.
5. Evaluate Microsoft security baselines for the actual OS version; document deviations and compatibility impact.

Potential test policies include a descriptive legal notice, controlled Windows Update settings, audit policy, and screen-lock behavior. Do not disable Defender, Windows Firewall, or security auditing to make a test appear successful.

## GUI workflow

On a management host with Group Policy Management installed:

1. Create a GPO with a purpose-specific name, for example `GPO-Lab-Workstation-Baseline`.
2. Configure one reviewed setting at a time and record the policy path, selected value, and rationale.
3. Link the GPO only to the test OU containing the lab client.
4. Confirm inheritance, filtering, and security scope; avoid broad `Authenticated Users` changes without understanding their effect.
5. Apply policy on the test client and verify both resultant policy and the expected user experience.

## Policy refresh and validation examples

The following commands are **NOT EXECUTED** and are intended for a domain-joined lab client. `gpupdate /force` initiates policy processing; `gpresult` reports the resulting scope.

```powershell
# NOT EXECUTED — run in the lab client context; gpupdate triggers a policy refresh.
gpupdate /force
gpresult /r
gpresult /h "$env:TEMP\gpresult.html"
```

`gpupdate /force` triggers policy refresh and may prompt or require a sign-out/restart for some settings. Treat it as an operational change, even though it does not edit the GPO itself. Inspect resultant policy and Group Policy operational logs; do not claim success based only on a command completing.

## Evidence

Capture the GPO name, link location, relevant setting path/value, `gpresult` output with sensitive details redacted, and a client-side observation that demonstrates the policy effect. Include the test date and VM role. See the [screenshot guide](../evidence/screenshots/README.md).

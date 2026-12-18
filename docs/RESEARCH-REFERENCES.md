# Research references

Use current vendor documentation when performing version-sensitive tasks. Links below are primary Microsoft Learn or Oracle VirtualBox references supplied for this project. They are references to consult; they were **not independently fetched or revalidated during this documentation session** because external documentation requests were unavailable.

## AD DS, DNS, and identity

- [Install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [Install-ADDSForest PowerShell reference — Windows Server 2025](https://learn.microsoft.com/en-us/powershell/module/addsdeployment/install-addsforest?view=windowsserver2025-ps)
- [DNS and AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/dns-and-ad-ds)
- [Best practices for DNS client settings](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)
- [Understanding the Active Directory logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [Delegate administration by using OU objects](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/delegating-administration-by-using-ou-objects)
- [Join a computer to a domain](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain)

## Group Policy and security

- [Group Policy overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [Group Policy Management Console](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-management-console)
- [Best practices for securing Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory)
- [Configure security baselines with Windows Server 2025 OSConfig](https://learn.microsoft.com/en-us/windows-server/security/osconfig/osconfig-how-to-configure-security-baselines)
- [Windows LAPS overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)

## Platform and virtualization

- [Windows Server 2025 Evaluation Center](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025)
- [Oracle VirtualBox User Manual](https://www.virtualbox.org/manual/)

## Research notes

- Confirm product editions, lifecycle/licensing terms, cmdlet parameters, and OSConfig scenario applicability at execution time.
- Traditional AD domain joining requires a supported Windows client edition, such as Pro or Enterprise; verify the exact edition on the client.
- DNS is fundamental to AD domain-controller discovery. Clients must use the AD DNS server for domain resolution, not a public resolver directly.
- OSConfig baseline application can affect access and services; it is optional and requires a separately approved change and verification plan.
- Record the documentation page, relevant section, access date, and any version-specific choice when a guide changes based on research.

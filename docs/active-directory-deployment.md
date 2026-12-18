# Active Directory deployment

> **Maintained guide:** use [AD-DS-DEPLOYMENT.md](AD-DS-DEPLOYMENT.md) for the authoritative deployment instructions. The notes below are an earlier draft; follow the maintained guide to avoid duplicated procedures.

## Status

No installation or promotion evidence is present. Every setting and command below is a proposed example and has **not been executed**. Do not treat this guide as proof of deployment.

## Prerequisites

1. Confirm hardware resources, VirtualBox version, Windows Server 2025 media source, and evaluation/license terms.
2. Create the private VirtualBox Internal Network described in [NETWORK-DESIGN.md](NETWORK-DESIGN.md); verify the subnet does not conflict with the host, VPN, or other VM networks.
3. Create a Windows Server VM connected to that network. Use a checkpoint before role installation, but do not treat snapshots as a backup.
4. Install Windows Server from authorized media, select the intended edition/installation option, set a unique lab-local Administrator password, install updates, and record the actual OS build.
5. Configure a static address on the lab NIC using values checked against the actual VirtualBox network. Example values shown here remain proposals.

## Install Server and configure the host name

Install Windows Server through the supported installer. After installation, verify the OS edition/build and rename the machine to `DC01` only if that proposed name is chosen. A rename requires restart and should happen before domain controller promotion.

```powershell
# NOT EXECUTED — proposed example; changes the computer name and restarts Windows.
Rename-Computer -NewName "DC01" -Restart
```

If configuring a static IP, use the actual adapter alias and approved address after inspecting the VM. Do not copy an address blindly:

```powershell
# NOT EXECUTED — proposed example; inspect the adapter first and replace example values.
Get-NetAdapter
# Set-NetIPConfiguration is intentionally omitted: confirm interface, prefix, and gateway
# from the actual lab design before applying any static network changes.
```

## Install AD DS and promote to a domain controller

In an elevated PowerShell session on the lab server, install the AD DS role and management tools. The following forest promotion creates a new forest and reboots the server. It is an irreversible-impacting lab configuration change; verify the domain name, isolated network, backups/checkpoint, and licensing before running. The AD DS deployment cmdlet prompts for Directory Services Restore Mode (DSRM) credentials when omitted; choose a unique, securely stored lab-only password.

```powershell
# NOT EXECUTED — proposed example; installs the AD DS role.
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# NOT EXECUTED — proposed example; creates a new forest and restarts the server.
Install-ADDSForest `
    -DomainName "corp.adlab.test" `
    -DomainNetbiosName "CORP" `
    -InstallDNS
```

`corp.adlab.test`, `CORP`, and `DC01` are proposed values only. Verify current Microsoft documentation for supported Windows Server 2025 deployment options before execution.

## DNS configuration

The promotion workflow above requests DNS installation. After restart, verify the DNS role, server service, forward lookup zone, and AD-integrated service records. Set the server's lab NIC DNS to its own verified static address. On the client, set DNS to the domain controller's verified address. Do not configure clients to use public DNS directly for AD name resolution.

If internet name resolution is needed, configure DNS forwarders on the server only after validating the isolated network and documenting the selected upstream. Verify both AD records and allowed external resolution. Never infer successful DNS setup from the promotion command alone.

## Join a Windows client

Use a supported Windows edition that allows domain joining; Windows Home does not provide the standard AD domain-join capability. Take a checkpoint, confirm that the client resolves the domain controller through the lab DNS server, and use an authorized lab account with permission to join computers. The following command prompts for credentials and restarts:

```powershell
# NOT EXECUTED — proposed example; requires working lab DNS and restarts the client.
Add-Computer -DomainName "corp.adlab.test" -Credential (Get-Credential) -Restart
```

The domain and computer name are examples; check the actual edition, DNS settings, clock synchronization, and domain name first. After restart, sign in with a lab test account and verify the computer account and secure channel.

## Verification and evidence

Use the read-only checks in [testing and troubleshooting](testing-and-troubleshooting.md). Capture sanitized evidence of the OS/build, role installation, domain/forest identity, DNS records, and successful client join. Do not publish passwords, recovery credentials, tokens, or unredacted personal information.

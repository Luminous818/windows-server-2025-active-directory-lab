# Network design

## Objective and current state

Design an isolated path for domain traffic between the Windows Server VM and a supported Windows client. The actual VirtualBox adapter mode, network name, addresses, DNS, and client availability are **TBD**. The only owner-confirmed activity is Windows Server 2025 installation in VirtualBox.

## Proposed topology

```text
Server VM (single adapter) ──┐
                             ├── VirtualBox Internal Network: ADLAB-INT (example only)
Client VM (single adapter) ──┘

Host and physical LAN: not attached to this Internal Network
Internet: unavailable by default
```

Use the **same exact Internal Network name** on each VM. Internal Network provides VM-to-VM networking and no host access or Internet access by default. Do not use Bridged mode. Keep the DC single-homed. The example network name and all addresses below are proposed only.

| Device | Example IPv4 | Mask | Gateway | DNS |
| --- | --- | --- | --- | --- |
| DC / proposed `DC01` | `10.10.10.10` | `255.255.255.0` | Blank | Its own stable address |
| Client / proposed `CLIENT01` | `10.10.10.20` | `255.255.255.0` | Blank | DC's verified address |

Before using `10.10.10.0/24`, check for conflicts with the host, VPN, and other VM networks. Actual subnet and adapter names remain `TBD`. Do not assign illustrative addresses without confirming the chosen design.

## Procedure and expected result

**Prerequisites:** both VMs shut down; actual subnet chosen; owner approval to change VM networking; recovery plan recorded.

1. In VirtualBox VM settings, select one network adapter per VM and attach each to **Internal Network** with the same verified name.
2. Confirm Bridged is not selected. Keep the DC on one adapter for the baseline design.
3. Start the server and inspect its adapter and current address; do not configure static settings until the interface and subnet are verified.
4. Assign unique addresses only after the subnet and DHCP behavior are understood. Leave gateway blank on the isolated segment.
5. Configure the client DNS resolver to the DC's verified stable address after AD DNS is available.
6. Verify connectivity and name resolution from each VM and record actual results.

**Expected (not observed):** both guests can communicate over the isolated network; client uses the DC for DNS; neither is bridged to the physical LAN.

Read-only diagnostics, **NOT EXECUTED**:

```powershell
# Run in the relevant Server or Client VM; ordinary PowerShell is sufficient.
Get-NetIPConfiguration
Get-DnsClientServerAddress
Test-NetConnection -ComputerName <verified-peer-address>
```

Replace the placeholder with a verified lab address. Do not interpret a failed ping alone as proof that the network is down; ICMP may be filtered. Use DNS and service-level tests as appropriate.

## Temporary maintenance access

Internal Network has no Internet by default. If updates or evaluation activation require Internet, use a planned temporary maintenance window: shut down the VM, switch its single adapter to NAT, perform approved maintenance, shut it down again, restore the same Internal Network, then verify IP, DNS, connectivity, and isolation. Do not add a second DC adapter as a shortcut. Never bridge the DC. The owner must execute and document this process.

## Troubleshooting

- **VMs cannot communicate:** verify power state, adapter enabled state, exact Internal Network name, subnet/prefix, and duplicate addresses.
- **Domain discovery fails:** confirm the client DNS points only to the AD DNS server for domain resolution; check SRV records and time.
- **Unexpected Internet/LAN access:** stop and inspect adapter modes; do not proceed with promotion while isolation is uncertain.
- **Address conflict:** stop using the address, select a non-overlapping private subnet, update all dependent records, and re-validate.

Do not disable firewall controls to conceal connectivity failures. Get owner approval before changing network settings.

## Rollback and evidence

Rollback means shut down the VM and restore the documented prior adapter configuration; network changes require owner confirmation. Capture sanitized VirtualBox adapter settings, topology diagram, actual NIC values, and test outputs. Mark diagrams as proposed until those values are observed.

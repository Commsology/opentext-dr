# Plan DR for VPC servers with OpenText Availability

Design cross-region disaster recovery for IBM Cloud VPC virtual servers with OpenText Availability, for workloads with an RPO of seconds and an RTO of minutes.

<!-- evidence: none -->

!!! note "About this guide"
    commsology publishes this guide. It is a design for OpenText Availability, a product from OpenText, on IBM Cloud. The design was not built or tested. IBM, OpenText and Red Hat did not write or review it, and none of them endorses or supports it. The technical statements come from the OpenText, IBM Cloud and Red Hat documentation linked on this page.

This guide covers what is specific to cross-region disaster recovery from one VPC to another. The agent, the Replication Console, supported operating systems, ports and encryption, network failover modes, DNS update, replication mechanics and sizing are the same in every architecture. They are in [Design DR on IBM Cloud with OpenText Availability](opentext-availability-overview.md). Read that overview first.

For sources on premises or in another public cloud, see [Plan hybrid DR to VPC with OpenText Availability](opentext-availability-vpc-hybrid-guide.md). For ROVS targets, see [Plan ROVS disaster recovery with OpenText Availability](opentext-availability-rove-guide.md) or [Plan hybrid ROVS recovery with OpenText Availability](opentext-availability-rove-hybrid-guide.md).

## Cross-region VPC-to-VPC topology

Source workloads run on VPC VSIs in one IBM Cloud region, for example `us-south`. OpenText Availability replicates them to target VSIs in a VPC in a different region, for example `us-east`. Each VPC has its own subnets, and IBM Cloud Transit Gateway connects the two VPCs.

![Cross-region VPC-to-VPC disaster recovery. Source VSIs with the OpenText agent in a production VPC replicate through Transit Gateway to target VSIs in a DR VPC. The Replication Console in the DR VPC manages jobs over TCP 6325. At failover the target updates DNS to point the source hostname at the target.](images/opentext-availability-vpc-guide.drawio.svg)

[Download the editable diagram](images/opentext-availability-vpc-guide.drawio.svg). Bold items are the design; the numbers match the key.

1. Source virtual server instances (VSIs), each running the OpenText agent.
2. Target VSIs in the DR region, running and receiving the write stream.
3. Transit Gateway, which carries the replication ports between the two VPCs.
4. The Replication Console, a Windows host that manages jobs over TCP 6325 and is not in the data path.

On failover, the DNS records for the source hostnames are repointed to the target IP addresses.

Three points are specific to this topology:

* **Transit Gateway connectivity.** Transit Gateway must let the source and target subnets route to each other. Security groups and network ACLs on both sides must permit the OpenText Availability ports listed in the [overview](opentext-availability-overview.md#network-and-encryption-requirements).
* **Address-space planning.** If the source and target VPCs share a CIDR range, the target VSI cannot take over the source IP at failover. Use separate CIDR ranges with a DNS cutover, or a reserved-IP scheme that survives failover. See [Source-IP retention](#source-ip-retention).
* **Cross-region snapshot recovery point.** Cross-region snapshot copies of the target's boot and data volumes give a second recovery point inside the DR region. They use Block Storage for VPC snapshots, which IBM documents in [About Block Storage for VPC snapshots](https://cloud.ibm.com/docs/vpc?topic=vpc-snapshots-vpc-about).

## Terms used in this page

- **Agent:** the OpenText Availability software inside each guest operating system. It captures writes and sends them to the target.
- **Replication Console:** the OpenText management program that creates and runs protection jobs and failover.
- **RPO (recovery point objective):** how much recent data you can lose.
- **RTO (recovery time objective):** how long recovery takes.
- **Hot and Warm:** disaster recovery patterns in which a running target exists in steady state. Hot is full size. Warm is smaller and is resized at failover.
- **Failover, test failover, failback:** moving work to the target, rehearsing that move, and returning to the source.
- **VSI (virtual server instance):** a virtual machine in an IBM Cloud VPC.
- **Transit Gateway:** the IBM Cloud service that connects VPCs, clusters and other networks.
- **Network failover modes:** the two ways OpenText Availability redirects clients at failover. Apply source network configuration moves the source IP address to the target. Retain target network configuration with DNS update keeps the target's address and changes DNS.
- **A and PTR records:** DNS records that map a hostname to an IP address (A) and an IP address back to a hostname (PTR).
- **IP spoofing check:** the VPC control that drops outbound packets whose source address is not assigned to the sending network interface.
- **Full Server job:** an OpenText Availability job that protects a whole server: operating system, system state, applications and data.

## When to use OpenText Availability

IBM Cloud-native data protection and OpenText Availability suit different workload tiers. The left column of the table follows the IBM Cloud documentation of [snapshots](https://cloud.ibm.com/docs/vpc?topic=vpc-snapshots-vpc-about) and [Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about). The right column follows the OpenText [Windows][otw] and [Linux][otl] User's Guides.

| Capability | IBM Cloud VPC Block Storage Snapshots / Backup for VPC | OpenText Availability |
| ---------- | ------------------------------------------------------ | --------------------- |
| Replication model | Scheduled, policy-based volume snapshots | Continuous, byte-level, real-time |
| Typical RPO | Minutes to hours, set by the snapshot schedule | Seconds, set by network latency |
| Typical RTO | Minutes to hours, including snapshot restore and instance provisioning | Minutes for full-server failover |
| Application awareness | Crash-consistent only | Application-aware for Microsoft SQL Server |
| Failover automation | Manual restore workflow | Heartbeat-driven automatic failover, optional test failover, automated failback |
| Identity preservation | New volumes, manual reattach | The target assumes the source hostname and system state, and keeps its own IP address |
| Workload tier fit | Tier-2 and tier-3 with relaxed RPO and RTO | Tier-1 with strict RPO and RTO |

The two can run together. Native snapshots cover routine recovery for all workloads. OpenText Availability covers the tier-1 workloads that need an RPO of seconds and identity-preserving failover.

The general cases in which not to use OpenText Availability are in the [overview](opentext-availability-overview.md#when-not-to-use-opentext-availability). On VPC, tier-2 and tier-3 workloads are simpler and cheaper to recover with Block Storage snapshots or Backup for VPC.

## Network failover on VPC

The overview describes the two [network failover modes](opentext-availability-overview.md#network-failover-modes). For a cross-region VPC-to-VPC topology, the supported mode is **retain target network configuration with DNS update**. At cutover, the target keeps its own VPC-assigned IP addresses, and the overview describes the rest of the sequence.

### Why apply source network configuration is restricted on VPC

In the *apply source network configuration* mode, the target operating system claims the source's IP address on its own adapter and sends a gratuitous ARP, so that the local network segment directs traffic to the target. The mode is designed for a LAN in which source and target share a subnet and a layer-2 broadcast domain. Three constraints stop it from working across subnets, zones or regions on VPC:

* **Subnets are zone-scoped.** A subnet exists in one zone of one VPC. An IP from one subnet cannot be advertised on an interface in a different subnet. A cross-region DR design cannot move the source IP onto a target adapter in a different subnet.
* **Hypervisor anti-spoofing.** Even if the target OS adds the source IP, the VPC IP spoofing check drops outbound packets whose source IP is not assigned to the target interface. The exceptions are an IP that is a secondary or reserved IP on that interface, and an interface with `allow_ip_spoofing` enabled.
* **No layer-2 broadcast between VPC subnets.** A gratuitous ARP is a layer-2 broadcast. It does not cross routers, so it has no effect across VPC subnets.

The mode therefore works on VPC only for a same-subnet, same-zone active/passive pair. That is a high-availability arrangement, not a cross-region DR design. For source-IP retention across regions, see [Source-IP retention](#source-ip-retention).

### DNS update on VPC

The two DNS update paths and the TTL guidance are in [DNS update at failover](opentext-availability-overview.md#dns-update-at-failover) in the overview. On VPC, IBM Cloud DNS Services private zones are one of the scripted-update targets. The DNS service the target writes to must be reachable from the DR side; see [Supporting services on the DR side](#supporting-services-on-the-dr-side).

## Source-IP retention

DNS cutover is the usual path. Where a workload needs its source IP after failover across regions, the *apply source network configuration* mode combines with three VPC platform patterns:

* A reserved IP with a matching CIDR range in the DR-region VPC.
* Pre-reserving the source IP on the target interface.
* Transit Gateway route advertisement controlled so that the source CIDR is not announced between regions in steady state.

The mechanics of each pattern are outside the scope of this guide.

## Target VSI prerequisites

OpenText Availability does not provision target VSIs on VPC. The auto-provisioning job types need hypervisor access that VPC does not expose. You pre-provision the target VSI and bring it to a known state before you create any replication job. The target runs for the whole life of the protection so that it can receive the live replication stream. This is the main operating cost of the design.

### Target VSI build

* **Operating system match.** Source and target run the same OS family and major version. Service pack and patch level can differ. Cross-version pairings, including Windows Server 2012 with 2012 R2, are not supported.
* **Locale, language and time zone.** Match the regional settings of the target to the source, so that application data, log timestamps and certificate validity behave the same after failover.
* **Profile sizing.** Size the target at or above the source CPU core count and within plus or minus 25 percent of source memory for Full Server jobs. The [overview](opentext-availability-overview.md#sizing-and-rightsizing) has the sizing rules. For the resize-at-failover option, see [Rightsizing on VPC](#rightsizing-on-vpc).
* **Storage.** Target volumes hold the protected file set, the Full Server staging area (14 to 26 GB on Windows; per mount point under `/dtstaging` on Linux) and the replication queue. On Linux, snapshot support needs the relevant volumes to be on Logical Volume Manager.
* **Networking.** The target has a static primary IP from a VPC subnet. Full Server reverse protection does not work with DHCP-assigned target addressing. Security groups, network ACLs and any firewall in the path permit the OpenText ports in both directions between the source and target subnets. They also permit TCP port 53 from the target to any DNS server that the failover updates.
* **Time synchronization.** The target uses NTP or the IBM Cloud time service, so that the clocks of source and target stay within five minutes of UTC.

### Agent, console and licensing

* **Agent.** Install the agent on source and target at the same version. You can push-install it from the Replication Console or install it manually.
* **Replication Console.** Place the console in the **DR region**, not next to the protected workloads. Back up its local data file with [Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about). Automatic failover continues without a reachable console. Only planned cutover, test failover and job management after failover need one.
* **Licensing.** Activate a licence on source and target before you create a job. The agent caches the licence, so cutover does not depend on an activation server.

### Pre-staged services on the target

OpenText Availability replicates only the file set that the job selects. Operating system features, drivers and services that belong to the source OS image but sit outside that file set are not sent. They must already exist on the target before failover. Examples:

* Protocol stacks and network services, such as VPN clients, Microsoft Routing and Remote Access Service (RRAS), and third-party network filter drivers.
* ODBC and OLE DB drivers that replicated applications need but that are installed outside the protected paths.
* Windows roles and features, for example Internet Information Services, and Linux daemons that the failed-over workload expects on the host OS.
* Domain membership. If the source is domain-joined, join the target to the same Active Directory domain in advance, so that failover completes without an interactive join.
* Security tooling that the customer mandates, such as endpoint detection, antivirus and configuration-management agents. These run independently on source and target.

Anything whose removal would stop the source OS from booting or the application from starting must already be on the target. The replicated file set delivers user data, application files and configuration. The target OS image carries everything else.

### Supporting services on the DR side

Failover must succeed when the source region is unreachable. The services that the recovered workload depends on therefore exist on the DR side:

* **Active Directory.** At cutover, the target takes over the machine-account identity of the source from the applied system state. Kerberos and identity checks need a domain controller that the DR side can reach. **Active Directory must be present in the DR region**, through DR-region domain controllers or controllers replicated into the region. It must not live only in the source region.
* **DNS.** On the DNS-update path, the target writes the updated A and PTR records to the authoritative DNS server at cutover. **The DNS service that the target writes to must be reachable from the DR side**, and it must not be hosted only in the source region.

The same applies to every other supporting service; see [Considerations and limitations](opentext-availability-overview.md#considerations-and-limitations) in the overview.

## Failover on this topology

![OpenText Availability operational states. A protected source replicates to its target. A failover trigger moves work to the target. Reverse replication then protects the former target, and a planned failback cutover returns work to the source. A test failover creates an isolated test copy from the protected state.](images/opentext-availability-vpc-guide-states.drawio.svg)

[Download the editable diagram](images/opentext-availability-vpc-guide-states.drawio.svg). Bold items are the design; the numbers match the key.

1. Protected: the source replicates to the target.
2. Test failover: a test copy comes up on an isolated network while replication continues.
3. Failed over: the target runs as production.
4. Reverse protected: the former target replicates back to the repaired source.

OpenText Availability supports live failover, test failover, reverse protection and failback. The [overview](opentext-availability-overview.md#failover-test-failover-failback-and-reverse-protection) describes the general mechanics. On a cross-region VPC-to-VPC topology:

* **Live failover.** It uses *retain target network configuration with DNS update*. The target keeps its own VPC IP, and DNS repoints the source hostname.
* **Reverse protection and failback.** They use the same DNS-update model. During reverse protection, the former source is rebuilt as the new target and gets its own IP from its subnet. No IP address moves. At failback, the same mechanism and scripts, with source and target reversed, update DNS again to point the protected hostname at the original IP. If the original source was decommissioned, for example after a deliberate migration to VPC, failback does not happen and DNS stays pointed at the VPC target. Reverse protection does not work with DHCP-assigned target addressing or with domain controller targets.

## Rightsizing on VPC

The sizing in the [overview](opentext-availability-overview.md#sizing-and-rightsizing) is the requirement after failover: the profile the target must run on when it serves production traffic. During replication, the target can run on a smaller profile. For example, it can run on `bx2-2x8` and be resized to the source-matched `bx2-32x128` as part of the failover sequence, before the workload serves production. This trades added RTO for lower compute cost during the protection window. The saving depends on the size difference between the two profiles. Storage and Backup for VPC costs do not change, because they depend on volume size, not on profile. The overview lists the checks to make before you adopt the pattern.

**Resize mechanics.** IBM Cloud documents a resize as three actions: stop the VSI, change its profile, and start it again. Data on the boot and data volumes is kept, RAM is wiped, and private IPs, floating IPs, vNICs and security groups are kept. When the resize goes to a smaller profile, the storage bandwidth of the instance must be at least 500 MBps below the preallocated bandwidth of the target profile, or the resize fails. See [Resizing a virtual server instance](https://cloud.ibm.com/docs/vpc?topic=vpc-resizing-an-instance). Neither IBM nor OpenText publishes the added downtime for stop, profile change, start, operating system boot and agent start. Measure it in a drill. For bring-your-own-licence operating systems, ask the OS vendor whether the resize triggers a re-activation.

**Orchestration patterns.** A script on the target cannot stop its own VSI and survive. Resize automation therefore uses an external orchestrator or a manual runbook step:

* **Manual resize for a planned cutover.** The operator resizes the target as the first step of a planned failover or DR drill, then starts the cutover from the Replication Console. This is the simplest path and the usual entry point.
* **External orchestrator for an unplanned failover.** A worker in the DR region triggers on the failover signal and stops, resizes and starts the target before the OpenText failover proceeds. The worker can be an automation pipeline, a scheduled function or an IBM Cloud Code Engine job. Place it in the DR region, protect its IAM credentials, and make its actions idempotent.
* **Hybrid.** Manual for a planned cutover and an orchestrator for an unplanned failover. If the orchestrator fails, the target stays on the small profile, and the workload runs degraded but available until the operator applies the resize.

## Design requirements

The design decisions this guide states for cross-region VPC-to-VPC protection, each with its reason.

### Network failover and DNS

The table lists the design requirements for network failover and DNS.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-VNF-REQD-001` | Use *retain target network configuration with DNS update* for the cross-region VPC-to-VPC topology. | • A VPC subnet exists in one zone of one VPC, and an IP from one subnet cannot be advertised on an interface in a different subnet.<br>• The VPC IP-spoofing check drops outbound packets whose source IP is not assigned to the target interface, unless the IP is a secondary or reserved IP on it or `allow_ip_spoofing` is enabled.<br>• Gratuitous ARP is a layer-2 broadcast and does not traverse routers, so it has no effect across VPC subnets. | The target keeps its own VPC IP and reboots once at cutover. Clients reconnect by hostname; only DNS-resolved clients reconnect automatically. *Apply source network configuration* is feasible only for a same-subnet, same-zone active/passive pair. |
| `OTA-VNF-REQD-002` | Use the scripted DNS update when the native Microsoft DNS updater does not apply. | • The native updater is not supported for Windows Server Core sources, workgroup sources or non-Microsoft DNS. | The script runs under a defined service account on the target at cutover and is idempotent. |
| `OTA-VNF-REQD-003` | Set the TTL on the protected A and PTR records to 30 to 60 seconds well before a failover is needed. | • The effective RTO of a DNS cutover is the target reboot time plus the time stale records take to expire from caches.<br>• IBM Cloud DNS Services and most external resolvers default to 3600 seconds, which would dominate the RTO. | Where the TTL cannot be lowered, the expected DNS delay is written in the recovery runbook. Some legacy client libraries and Java runtimes ignore the TTL and are restarted in the runbook. |

### Supporting services

The table lists the design requirements for supporting services.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-VDS-REQD-001` | Provide Active Directory in the DR region, through DR-region domain controllers or domain controllers replicated into the region. | • At cutover the target inherits the source's machine-account identity from the applied system state.<br>• Kerberos and identity verification need a domain controller reachable from the DR side.<br>• Failover must succeed when the source region is unreachable. | Domain controllers exist in the DR region and not only in the source region. |
| `OTA-VDS-REQD-002` | Make the DNS service the target writes to reachable from the DR side. | • For the DNS-update path, the target must reach the authoritative DNS server at cutover to write the A and PTR records.<br>• Failover must succeed when the source region is unreachable. | The DNS service is not hosted only in the source region. |

### Target servers

The table lists the design requirements for target VSIs.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-VTG-REQD-001` | Pre-provision each target VSI and bring it to a known state before creating any replication job. | • The auto-provisioning job types need hypervisor access that VPC does not expose. | The target runs continuously for the lifetime of the protection. This is the principal operating cost of the design. |
| `OTA-VTG-REQD-002` | Build each target on the same OS family and major version as its source. | • Cross-version pairings, including Windows Server 2012 with 2012 R2, are not supported. | Service pack and patch level can differ. |
| `OTA-VTG-REQD-003` | Give each target a static primary IP from a VPC subnet. | • DHCP-assigned target addressing is not compatible with Full Server reverse protection. | DHCP is not used on targets. |
| `OTA-VTG-REQD-004` | Run the same agent version on source and target. | • Source and target versions must match. | Agent upgrades are planned for both ends of a job. |
| `OTA-VTG-REQD-005` | Install on the target the operating system features, drivers and services that live outside the protected file set. | • The agent replicates only the file set selected in the job.<br>• What lives outside that file set is not transmitted. | Anything that would stop the source OS booting or the application starting, if removed, is present on the target. A domain-joined source has its target pre-joined to the same domain. |

## Next steps

* Read the other architectures: [VPC virtual servers (from on-premises or other cloud)](opentext-availability-vpc-hybrid-guide.md), [Red Hat OpenShift Virtualization (cross-region)](opentext-availability-rove-guide.md) and [Red Hat OpenShift Virtualization (from on-premises or other cloud)](opentext-availability-rove-hybrid-guide.md).
* [Designing resilience for IBM Cloud VPC virtual servers](https://cloud.ibm.com/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design)

## References

* [Designing resilience for IBM Cloud VPC virtual servers](https://cloud.ibm.com/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design)
* [About Block Storage for VPC snapshots](https://cloud.ibm.com/docs/vpc?topic=vpc-snapshots-vpc-about)
* [About Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about)
* [Resizing a virtual server instance](https://cloud.ibm.com/docs/vpc?topic=vpc-resizing-an-instance)
* [About Transit Gateway](https://cloud.ibm.com/docs/transit-gateway?topic=transit-gateway-about)
* [About Direct Link](https://cloud.ibm.com/docs/dl?topic=dl-dl-about)
* [OpenText Availability product page](https://cybersecurity.opentext.com/products/continuity-compliance/availability/)
* [OpenText Availability for Windows User's Guide][otw]
* [OpenText Availability for Linux User's Guide][otl]
* [OpenText Availability and Migrate Installation, Licensing, and Activation Guide](https://download.doubletake.com/_download/8.5/8.5.4.0/Docs/OpenText/InstallLicenseActivate/InstallationLicensingAndActivation.pdf)

[otw]: https://download.doubletake.com/_download/Documentation/8.5/8.5.8.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf
[otl]: https://download.doubletake.com/_download/8.5/8.5.3.0/Docs/Availability/Linux/AvailabilityLinuxUsersGuide.pdf

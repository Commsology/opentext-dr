# Plan DR for VPC servers with OpenText Availability

Design cross-region disaster recovery for IBM Cloud VPC virtual servers with OpenText Availability, for workloads with an RPO of seconds and an RTO of minutes.


!!! note "About this guide"
    commsology publishes this guide. It is a design for OpenText Availability, a product from OpenText, on IBM Cloud. The design was not built or tested.

    IBM, OpenText and Red Hat did not write or review it, and none of them endorses or supports it. The technical statements use the OpenText, IBM Cloud and Red Hat documentation linked on this page, but that documentation does not confirm every statement.

    The OpenText statements were checked against version 8.5.7 of the Windows and Linux User's Guides. The statements that those guides do not cover were then searched for in these documents:

    * **OpenText product documentation, version 8.5.12:** the User's Guides for [Windows](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf) and [Linux](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Availability/Linux/AvailabilityLinuxUsersGuide.pdf), the [Reference Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Reference/ReferenceGuide.pdf), the [PowerShell Scripting Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/PowerShell/PowerShellScriptingGuide.pdf), and the [Installation, Licensing, and Activation Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/InstallLicenseActivate/InstallationLicensingAndActivation.pdf). The Carbonite Migrate for Windows User's Guide, version 8.5.3, was also read.
    * **OpenText marketing material:** the [2022 data sheet](https://www.opentext.com/assets/documents/en-US/pdf/opentext-ds-availability-en.pdf), the [product page](https://cybersecurity.opentext.com/products/continuity-compliance/availability/), a [June 2025 blog](https://cybersecurity.opentext.com/blog/whats-new-at-opentext-cybersecurity-in-june-2025/), a 2023 sales presentation, and two 2020 Carbonite Availability papers, the [technical overview](https://prod-cms.carbonite.com/globalassets/resource-media/whitepaper/pdf-files/carbonite_availability_technical_overview_eb.pdf) and the [failover feature sheet](https://prod-cms.carbonite.com/globalassets/resource-media/datasheet/pdf-files/carbonite-failover-and-failback-fs.pdf).
    * **Other material:** a Carbonite document of migration scenarios, OpenText's [account login page](https://cybersecurity.opentext.com/account-login/carbonite/), and pages from Microsoft, KubeVirt and IBM Cloud.
    * **Material about other OpenText products:** the Migrate product page and a Migrate white paper, a 2022 data sheet and a 2020 guide for Carbonite Recover, a reseller's page about OpenText Recover, and the data sheet and solution overview of OpenText Cloud Disaster Recovery.

    Some statements are in none of these documents. The 8.5.12 guides were not used to check the other statements again. The links in the rest of this page open other versions of the User's Guides, 8.5.8.0 for Windows and 8.5.3.0 for Linux, which were not checked.

Only what is specific to cross-region disaster recovery from one VPC to another is here. The agent, the Replication Console, supported operating systems, ports and encryption, network failover modes, DNS update, replication mechanics and sizing are the same in every architecture. They are in [Design DR on IBM Cloud with OpenText Availability](opentext-availability-overview.md). Read that overview first.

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
- **IP spoofing check:** the VPC control that drops outbound packets whose source address is not assigned to the sending network interface.

## When to use OpenText Availability

IBM Cloud-native data protection and OpenText Availability suit different workload tiers.

The left column of the table follows the IBM Cloud documentation of [snapshots](https://cloud.ibm.com/docs/vpc?topic=vpc-snapshots-vpc-about) and [Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about). The right column follows the OpenText [Windows][otw] and [Linux][otl] User's Guides. The RPO and RTO figures in that column come from OpenText's marketing material, because the User's Guides give none. The workload tier is this design's judgement.

| Capability | IBM Cloud VPC Block Storage Snapshots / Backup for VPC | OpenText Availability |
| ---------- | ------------------------------------------------------ | --------------------- |
| Replication model | Scheduled, policy-based volume snapshots | Continuous, byte-level, real-time |
| Typical RPO | Minutes to hours, set by the snapshot schedule | Seconds (marketing figure) |
| Typical RTO | Minutes to hours, including snapshot restore and instance provisioning | Minutes (marketing figure) |
| Application awareness | Crash-consistent only | Application-aware for Microsoft SQL Server |
| Failover automation | Manual restore workflow | Automatic or user-started failover, test failover (not for files and folders jobs), failback started from the console or with PowerShell |
| Identity preservation | New volumes, manual reattach | The target assumes the source hostname and system state, and keeps its own IP address |
| Workload tier fit | Tier-2 and tier-3 with relaxed RPO and RTO | Tier-1 with strict RPO and RTO |

The two can run together. Native snapshots cover routine recovery for all workloads. OpenText Availability covers the tier-1 workloads that need an RPO of seconds and identity-preserving failover.

The general cases in which not to use OpenText Availability are in the [overview](opentext-availability-overview.md#when-not-to-use-opentext-availability). On VPC, tier-2 and tier-3 workloads are simpler and cheaper to recover with Block Storage snapshots or Backup for VPC.

## Network failover on VPC

The overview describes the two [network failover modes](opentext-availability-overview.md#network-failover-modes). For a cross-region VPC-to-VPC topology, the supported mode is **retain target network configuration with DNS update**. At cutover, the target keeps its own VPC-assigned IP addresses, and the overview describes the rest of the sequence.

### Why apply source network configuration is restricted on VPC

In the *apply source network configuration* mode, the target operating system claims the source's IP address on its own adapter and sends a gratuitous ARP. The local network segment then directs traffic to the target. OpenText says to select this option when the target is on the same subnet as the source, which is typical of a LAN. It says not to use it in a WAN environment unless a VPN puts both on the same subnet; without one, the routers are reconfigured to move the source's subnet.

!!! note
    OpenText's documentation does not confirm that the target sends a gratuitous ARP. The partial evidence is one Linux event in the [Reference Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Reference/ReferenceGuide.pdf), "Broadcasted new MAC address %1 for IP address %2". The guide does not use the term gratuitous ARP, does not say when the event occurs, and lists no such event for Windows.

Three constraints stop it from working across subnets, zones or regions on VPC:

* **Subnets are zone-scoped.** A subnet exists in one zone of one VPC. An IP from one subnet cannot be advertised on an interface in a different subnet. A cross-region DR design cannot move the source IP onto a target adapter in a different subnet.
* **Hypervisor anti-spoofing.** Even if the target OS adds the source IP, the VPC IP spoofing check drops outbound packets whose source IP is not assigned to the target interface. The exceptions are an IP that is a secondary or reserved IP on that interface, and an interface with `allow_ip_spoofing` enabled.
* **No layer-2 broadcast between VPC subnets.** A gratuitous ARP is a layer-2 broadcast. It does not cross routers, so it has no effect across VPC subnets.

The mode therefore works on VPC only for a same-subnet, same-zone active/passive pair. That is a high-availability arrangement, not a cross-region DR design. For source-IP retention across regions, see [Source-IP retention](#source-ip-retention).

### DNS update on VPC

The two DNS update paths and the TTL guidance are in [DNS update at failover](opentext-availability-overview.md#dns-update-at-failover) in the overview. On VPC, IBM Cloud DNS Services private zones are one of the scripted-update targets. The DNS service the target writes to must be reachable from the DR side; see [Supporting services on the DR side](#supporting-services-on-the-dr-side).

## Source-IP retention

DNS cutover is the usual path. Where a workload needs its source IP after failover across regions, use one of the patterns that the overview lists in [Source-IP retention](opentext-availability-overview.md#source-ip-retention):

* A reserved IP with a matching CIDR range in the DR-region VPC.
* `allow_ip_spoofing` on the target interface.

The third pattern, a same-subnet pair, does not cross regions. With either of the two, control the Transit Gateway route advertisements so that the source CIDR is not announced between regions in steady state. The mechanics of each pattern are outside the scope of this guide.

## Target VSI prerequisites

OpenText Availability does not provision target VSIs on VPC. The auto-provisioning job types need hypervisor access that VPC does not expose. You pre-provision the target VSI and bring it to a known state before you create any replication job.

The target runs for the whole life of the protection so that it can receive the live replication stream. This is the main operating cost of the design.

### Target VSI build

* **Operating system match.** Source and target meet the [operating system match](opentext-availability-overview.md#supported-workloads-and-operating-systems). Service pack and patch level can differ. Windows Server 2012 with 2012 R2 is not supported.
* **Language.** On Windows, source and target run the same localized version of Windows.
* **Profile sizing.** Size the target at or above the source CPU core count and within plus or minus 25 percent of source memory for Full Server jobs, which protect a whole server. For the sizing rules, see [Sizing and rightsizing](opentext-availability-overview.md#sizing-and-rightsizing). For the resize-at-failover option, see [Rightsizing on VPC](#rightsizing-on-vpc).
* **Storage.** Target volumes hold the protected file set, the Full Server staging area (at least 14 to 26 GB on Windows for a clean installation; per mount point under `/dtstaging` on Linux) and the replication queue. On Linux, snapshot support needs the relevant volumes to be on Logical Volume Manager.
* **Networking.** The target has a static primary IP from a VPC subnet. On Windows, Full Server reverse protection does not work when a server only supports DHCP. Security groups, network ACLs and any firewall in the path permit the OpenText ports in both directions between the source and target subnets. They also permit DNS on port 53 from the target to any DNS server that the failover updates.
* **Time synchronization.** The target uses NTP or the IBM Cloud time service, so that the clocks of source and target stay within a few minutes of each other. On Windows, a skew of more than five minutes causes OpenText Availability errors.

### Agent, console and licensing

* **Agent.** Install the agent on source and target. Use the same version, which reverse protection requires. You can push-install it from the Replication Console or install it manually.
* **Replication Console.** Place the console in the **DR region**, not next to the protected workloads. Back up its local data file with [Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about). With the job option *Wait for user to initiate failover* off, the target can fail over automatically. With it on, you start failover yourself. Planned cutover, test failover and job changes use the console or PowerShell.
* **Licensing.** Every source needs a licence key before you create a job. Target licensing depends on the source licence, so ask OpenText. Activation, if needed, is due within 14 days. Failover without reverse protection loses the target's activated licence. For cutover without internet access, see [Agent architecture](opentext-availability-overview.md#agent-architecture).

### Pre-staged services on the target

A Full Server job replicates the system state, including the files of the operating system and applications, and applies it to the target. Prepare these before failover:

* **Protocol stacks.** On Windows, OpenText Availability cannot add protocol stacks and specific installations to a target during failover. Pre-install VPN and communication stacks, and services such as Microsoft Routing and Remote Access Service (RRAS) on the target.
* **Linux drivers.** Install on the source any drivers that the target needs after failover, for example network drivers.
* **Unneeded software.** OpenText says to uninstall applications and operating system features that are not needed from both source and target.
* **Domain membership.** If the source is domain-joined, join the target to the same Active Directory domain in advance.
* **Security tooling.** Windows servers that run Symantec anti-virus need the same version on source and target, or the target can fail to boot.

The Windows User's Guide says that failover removes the functionality that the target hosted before.

### Supporting services on the DR side

Failover must succeed when the source region is unreachable. The services that the recovered workload depends on therefore exist on the DR side:

* **Active Directory.** Failover applies the source's system state, so this design expects the target to take over the source's machine account. OpenText does not mention it. Kerberos and identity checks need a domain controller reachable from the DR side. **Active Directory must be present in the DR region**, through DR-region domain controllers or controllers replicated into the region.
* **DNS.** On the DNS-update path, the target writes the updated A records (hostname to IP address) and PTR records (IP address to hostname) to the authoritative DNS server at cutover. **The DNS service that the target writes to must be reachable from the DR side**, and it must not be hosted only in the source region.

The same applies to every other supporting service; see [Considerations and limitations](opentext-availability-overview.md#considerations-and-limitations) in the overview.

## Failover on this topology

![OpenText Availability operational states. A protected source replicates to its target. A failover trigger moves work to the target. Reverse replication then protects the former target, and a planned failback cutover returns work to the source. A test failover creates an isolated test copy from the protected state.](images/opentext-availability-vpc-guide-states.drawio.svg)

[Download the editable diagram](images/opentext-availability-vpc-guide-states.drawio.svg). Bold items are the design; the numbers match the key.

1. Protected: the source replicates to the target.
2. Test failover: a test copy comes up on an isolated network while replication continues.
3. Failed over: the target runs as production.
4. Reverse protected: the former target replicates back to the repaired source.

OpenText Availability supports live failover, test failover, reverse protection and failback. For the general mechanics, see [Failover, test failover, failback, and reverse protection](opentext-availability-overview.md#failover-test-failover-failback-and-reverse-protection). On a cross-region VPC-to-VPC topology:

* **Live failover.** It uses *retain target network configuration with DNS update*. The target keeps its own VPC IP, and DNS repoints the source hostname.
* **Reverse protection and failback.** They use the same DNS-update model. During reverse protection, the original source hardware takes on the target identity and gets its own IP from its subnet. No IP address moves. At failback, the same mechanism and scripts, with source and target reversed, update DNS again to point the protected hostname at the original IP. If the original source was decommissioned, for example after a deliberate migration to VPC, failback does not happen and DNS stays pointed at the VPC target. On Windows, reverse protection does not work when a server only supports DHCP or when the source is a domain controller. A target cannot be a domain controller.

## Rightsizing on VPC

The sizing in the [overview](opentext-availability-overview.md#sizing-and-rightsizing) is the requirement after failover: the profile the target must run on when it serves production traffic. During replication, the target can run on a smaller profile. For example, it can run on `bx2-2x8` and be resized to the source-matched `bx2-32x128` as part of the failover sequence, before the workload serves production.

This trades added RTO for lower compute cost during the protection window. The saving depends on the size difference between the two profiles. Storage and Backup for VPC costs do not change, because they depend on volume size, not on profile. The overview lists the checks to make before you adopt the pattern.

**Resize mechanics.** IBM Cloud documents a resize as three actions: stop the VSI, change its profile, and start it again. Data on the boot and data volumes is kept, RAM is wiped, and private IPs, floating IPs, vNICs and security groups are kept. When the resize goes to a smaller profile, the storage bandwidth of the instance must be at least 500 MBps below the preallocated bandwidth of the target profile, or the resize fails. See [Resizing a virtual server instance](https://cloud.ibm.com/docs/vpc?topic=vpc-resizing-an-instance). IBM does not publish the added downtime for stop, profile change, start, operating system boot and agent start, and the OpenText User's Guides do not give it. Measure it in a drill. For bring-your-own-licence operating systems, ask the OS vendor whether the resize triggers a re-activation.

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
| `OTA-VNF-REQD-002` | Use the scripted DNS update when the native Microsoft DNS updater does not apply. | • The native updater is a Windows feature. It is not supported for Windows Server Core sources, workgroup sources or non-Microsoft DNS. | The script runs under a defined service account on the target at cutover and is idempotent. |
| `OTA-VNF-REQD-003` | Set the TTL on the protected A and PTR records to 30 to 60 seconds well before a failover is needed. | • A client can keep using the old address until its cached record expires.<br>• IBM Cloud DNS Services and most external resolvers default to 3600 seconds, which can hold clients on the old address for an hour. | Where the TTL cannot be lowered, the expected DNS delay is written in the recovery runbook. Some legacy client libraries and Java runtimes ignore the TTL and are restarted in the runbook. |

### Supporting services

The table lists the design requirements for supporting services.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-VDS-REQD-001` | Provide Active Directory in the DR region, through DR-region domain controllers or domain controllers replicated into the region. | • Failover applies the source's system state, so this design expects the target to take over the source's machine account.<br>• Kerberos and identity verification need a domain controller reachable from the DR side.<br>• Failover must succeed when the source region is unreachable. | Domain controllers exist in the DR region and not only in the source region. |
| `OTA-VDS-REQD-002` | Make the DNS service the target writes to reachable from the DR side. | • For the DNS-update path, the target must reach the authoritative DNS server at cutover to write the A and PTR records.<br>• Failover must succeed when the source region is unreachable. | The DNS service is not hosted only in the source region. |

### Target servers

The table lists the design requirements for target VSIs.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-VTG-REQD-001` | Pre-provision each target VSI and bring it to a known state before creating any replication job. | • The auto-provisioning job types need hypervisor access that VPC does not expose. | The target runs continuously for the lifetime of the protection. This is the principal operating cost of the design. |
| `OTA-VTG-REQD-002` | Build each target on the same Windows version, or Linux distribution and major version, as its source. | • Cross-version pairings, including Windows Server 2012 with 2012 R2, are not supported. | Service pack and patch level can differ. |
| `OTA-VTG-REQD-003` | Give each target a static primary IP from a VPC subnet. | • OpenText requires static IP addressing.<br>• On Windows, a server that only supports DHCP cannot use Full Server reverse protection. | DHCP is not used on targets. |
| `OTA-VTG-REQD-004` | Run the same agent version on source and target. | • Reverse protection requires the same version on source and target. | Agent upgrades are planned for both ends of a job. |
| `OTA-VTG-REQD-005` | Prepare the source and target for a Full Server failover before creating the job. | • During a Windows failover, OpenText cannot add protocol stacks and specific installations to a target.<br>• A Full Server job applies the source system state to the target. | Protocol stacks are pre-installed on a Windows target. A Linux source has the drivers that the target needs. A domain-joined source has its target pre-joined to the same domain. |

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
* [OpenText Availability and Migrate Installation, Licensing, and Activation Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/InstallLicenseActivate/InstallationLicensingAndActivation.pdf)

[otw]: https://download.doubletake.com/_download/Documentation/8.5/8.5.8.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf
[otl]: https://download.doubletake.com/_download/8.5/8.5.3.0/Docs/Availability/Linux/AvailabilityLinuxUsersGuide.pdf

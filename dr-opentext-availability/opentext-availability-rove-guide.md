# Plan ROVS disaster recovery with OpenText Availability

Design cross-region disaster recovery for KubeVirt virtual machines on Red Hat OpenShift Virtualization on IBM Cloud (ROVS) with OpenText Availability agents.


!!! note "About this guide"
    commsology publishes this guide. It is a design for OpenText Availability, a product from OpenText, on IBM Cloud. The design was not built or tested.

    IBM, OpenText and Red Hat did not write or review it, and none of them endorses or supports it. The technical statements use the OpenText, IBM Cloud and Red Hat documentation linked on this page, but that documentation does not confirm every statement.

    The OpenText statements were checked against version 8.5.7 of the Windows and Linux User's Guides. The statements that those guides do not cover were then searched for in these documents:

    * **OpenText product documentation, version 8.5.12:** the User's Guides for [Windows](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf) and [Linux](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Availability/Linux/AvailabilityLinuxUsersGuide.pdf), the [Reference Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Reference/ReferenceGuide.pdf), the [PowerShell Scripting Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/PowerShell/PowerShellScriptingGuide.pdf), and the [Installation, Licensing, and Activation Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/InstallLicenseActivate/InstallationLicensingAndActivation.pdf). The Carbonite Migrate for Windows User's Guide, version 8.5.3, was also read.
    * **OpenText marketing material:** the [2022 data sheet](https://www.opentext.com/assets/documents/en-US/pdf/opentext-ds-availability-en.pdf), the [product page](https://cybersecurity.opentext.com/products/continuity-compliance/availability/), a [June 2025 blog](https://cybersecurity.opentext.com/blog/whats-new-at-opentext-cybersecurity-in-june-2025/), a 2023 sales presentation, and two 2020 Carbonite Availability papers, the [technical overview](https://prod-cms.carbonite.com/globalassets/resource-media/whitepaper/pdf-files/carbonite_availability_technical_overview_eb.pdf) and the [failover feature sheet](https://prod-cms.carbonite.com/globalassets/resource-media/datasheet/pdf-files/carbonite-failover-and-failback-fs.pdf).
    * **Other material:** a Carbonite document of migration scenarios, OpenText's [account login page](https://cybersecurity.opentext.com/account-login/carbonite/), and pages from Microsoft, KubeVirt and IBM Cloud.
    * **Material about other OpenText products:** the Migrate product page and a Migrate white paper, a 2022 data sheet and a 2020 guide for Carbonite Recover, a reseller's page about OpenText Recover, and the data sheet and solution overview of OpenText Cloud Disaster Recovery.

    Some statements are in none of these documents. The 8.5.12 guides were not used to check the other statements again. The links in the rest of this page open other versions of the User's Guides, 8.5.8.0 for Windows and 8.5.3.0 for Linux, which were not checked.

OpenText Availability works at the operating system level, not the hypervisor level. The User's Guides describe protection of physical and virtual servers. This design treats a KubeVirt VM on OpenShift Virtualization as one of those virtual servers, with the agent inside the guest OS.

This guide treats two offerings as the same for DR, and "ROVS" covers both. One is the managed offering, Red Hat OpenShift Virtualization Service on IBM Cloud. The other is Red Hat OpenShift on IBM Cloud (ROKS) with the OpenShift Virtualization operator on a bare-metal worker pool.

The OpenText Availability [Windows][otw] and [Linux][otl] User's Guides do not mention KubeVirt or OpenShift Virtualization. Neither guide states a support position for a KubeVirt virtual machine as a failover target. Confirm OpenText's support position for failover into a KubeVirt VM before you rely on this architecture for tier-1 workloads.

Only what is specific to cross-region DR between ROVS clusters is here. The agent, console, ports, failover modes, DNS update, replication mechanics and sizing are the same in every architecture. They are in [Design DR on IBM Cloud with OpenText Availability](opentext-availability-overview.md). Read that overview first.

For VPC targets, see [Plan DR for VPC servers with OpenText Availability](opentext-availability-vpc-guide.md). For sources on premises or in another cloud, see [Plan hybrid ROVS recovery with OpenText Availability](opentext-availability-rove-hybrid-guide.md).

## Cross-region ROVS-to-ROVS topology

Source KubeVirt VMs run on a production ROVS cluster in one IBM Cloud region. OpenText Availability replicates them to target KubeVirt VMs on a ROVS cluster in a DR region.

![Cross-region ROVS disaster recovery. Source KubeVirt virtual machines with the OpenText agent on a production ROVS cluster replicate over Transit Gateway to target virtual machines on a DR ROVS cluster. The Replication Console in the DR region manages jobs over TCP 6325.](images/opentext-availability-rove-guide.drawio.svg)

[Download the editable diagram](images/opentext-availability-rove-guide.drawio.svg). Bold items are the design; the numbers match the key.

1. Source KubeVirt virtual machines on the production cluster, each running the OpenText agent.
2. Target KubeVirt virtual machines on the DR cluster, running and receiving the write stream.
3. IBM Cloud Transit Gateway, which connects the secondary networks of the two clusters.
4. The Replication Console, a Windows host that manages jobs over TCP 6325 and is not in the data path.

The design has four parts:

* **Source KubeVirt VMs** in the production cluster. Each runs the agent inside its guest OS.
* **Target KubeVirt VMs** in the DR-region cluster. Each is pre-provisioned with the same guest operating system version as its source and has the agent installed. Target VMs run continuously (`runStrategy: Always`) to receive the replication stream. It replaces `spec.running`, which [KubeVirt has deprecated](https://kubevirt.io/user-guide/compute/run_strategies/).
* **The Replication Console**, a Windows host that manages jobs over TCP 6325. It is not in the data path. See [Replication Console placement on ROVS](#replication-console-placement-on-rovs).
* **Cross-region connectivity** between the OVN-Kubernetes secondary networks of the two clusters (UserDefinedNetwork or localnet), routed across IBM Cloud Transit Gateway. The agent ports must cross this path in both directions between the protected source and target VMs.

This design expects the agent to run inside the KubeVirt guest the same way it runs on bare metal, a VPC VSI or another hypervisor. KubeVirt presents virtio storage and network devices to the guest. The agent's replication works at the file system level of the guest OS, not at the level of those devices. OpenText's guides list no KubeVirt or OpenShift API access and no ServiceAccount permissions, so this design assumes that the agent needs neither.

The agent is software inside the guest, so it should not see the VirtualMachine custom resource (CR), the underlying pod, the libvirt domain or the virt-launcher container. The Linux kernel rules in the [overview](opentext-availability-overview.md#agent-architecture) apply to the guest kernel, not to the kernel of an OpenShift worker node.

The agent decides OS support, not KubeVirt; see [Supported workloads and operating systems](opentext-availability-overview.md#supported-workloads-and-operating-systems). The guests that this architecture protects are those in the overlap between the OpenShift Virtualization guest matrix and the OpenText Availability OS list.

Full Server jobs, which protect a whole server, need the source and target guests to meet the [operating system match](opentext-availability-overview.md#supported-workloads-and-operating-systems). The Full Server to Hyper-V and Full Server to ESX job types need hypervisor-level API access that ROVS does not expose. For ROVS targets, use the Full Server job type and pre-provision the target KubeVirt VM.

## Terms used in this page

- **Agent:** the OpenText Availability software inside each guest operating system. It captures writes and sends them to the target.
- **Replication Console:** the OpenText management program that creates and runs protection jobs and failover.
- **RPO (recovery point objective):** how much recent data you can lose.
- **RTO (recovery time objective):** how long recovery takes.
- **Hot and Warm:** disaster recovery patterns in which a running target exists in steady state. Hot is full size. Warm is smaller and is resized at failover.
- **Failover, test failover, failback:** moving work to the target, rehearsing that move, and returning to the source.
- **ROVS:** Red Hat OpenShift Virtualization on IBM Cloud, including OpenShift on IBM Cloud with the OpenShift Virtualization operator.
- **KubeVirt:** the Kubernetes add-on, packaged as OpenShift Virtualization, that runs virtual machines as pods on a cluster.
- **NetworkAttachmentDefinition:** a Kubernetes object that defines a secondary network a pod or virtual machine can attach to, including how it gets IP addresses.
- **OVN-Kubernetes:** the network plug-in of Red Hat OpenShift. It provides the secondary networks (UserDefinedNetwork and localnet) that virtual machines use.

## Coming from VMware SRM or KubeVirt-native backup tools?

The table maps the most common concepts to OpenText Availability. Use it to translate a VMware Site Recovery Manager (SRM) design. It also serves a design built on KubeVirt-native backup tools (Kasten K10, Trilio for Kubernetes, OpenShift API for Data Protection with Velero). The mapping is approximate and meant for orientation.

| Source-tool concept | OpenText Availability equivalent | Notes |
| ------------------- | -------------------------------- | ----- |
| SRM Protection Group | A set of Full Server jobs that share a failover plan and cutover order | Each protected VM has its own job. The operator runbook groups the jobs. OpenText describes write order between one source and one target only, so do not treat the jobs as a consistency boundary across VMs. |
| SRM Recovery Plan | Operator runbook plus OpenText pre- and post-failover scripts | The failover order, cutover hooks and validation steps are in the runbook and in the script settings of each job. |
| SRM array-based replication or vSphere Replication | Continuous, byte-level, OS-level replication | Replication is OS-level and independent of the hypervisor. The data path needs no OpenShift or KubeVirt API access. |
| Kasten K10, Trilio or OADP application snapshot | Rolling snapshots on the target (VSS on Windows, LVM on Linux) | OpenText's guides describe no Kubernetes-aware application snapshots. The product replicates the guest file system. Snapshots are taken inside the target guest OS under the configured retention policy. |
| Test failover from a snapshot | Test failover machine | A separate KubeVirt VM, distinct from the live target, receives a mirror of a snapshot from the target and reboots. It keeps its own networking, which isolates it, and on Windows its own identity. The live replication stream is not affected. |
| Reverse replication and failback | Reverse protection and failback | After cutover, the former source can be paired as the new target without rebuilding the OS, using identity data staged at job creation. |

## When to use OpenText Availability on ROVS

Kubernetes-native data protection and OpenText Availability suit different workload tiers. The right column of the table follows the OpenText [Windows][otw] and [Linux][otl] User's Guides. The RPO and RTO figures in that column come from OpenText's marketing material, because the User's Guides give none. The workload tier is this design's judgement.

| Capability | Kubernetes-native backup (Kasten, Trilio, OADP) | OpenText Availability |
| ---------- | ----------------------------------------------- | --------------------- |
| Replication model | Scheduled application or volume snapshots | Continuous, byte-level, real-time |
| Typical RPO | Minutes to hours, set by the snapshot schedule | Seconds (marketing figure) |
| Typical RTO | Minutes to hours, including restore and VM provisioning | Minutes (marketing figure) |
| Application awareness | Application hooks at snapshot time | Application-aware for Microsoft SQL Server |
| Failover automation | Restore workflow, operator-driven | Automatic or user-started failover, test failover (not for files and folders jobs), failback started from the console or with PowerShell |
| Identity preservation | New VM, manual reattach | The target assumes the source hostname, optionally the IP, and the system state |
| Workload tier fit | Tier-2 and tier-3 with relaxed RPO and RTO | Tier-1 KubeVirt VMs with strict RPO and RTO |
| What it does not protect | Workloads for which a periodic snapshot is not enough | Container workloads, cluster-state objects, and configuration drift outside the protected file set |

The two can run together. Kubernetes-native backup covers routine restore of stateful workloads and application-aware snapshots. OpenText Availability covers the tier-1 KubeVirt VMs that need an RPO of seconds and identity-preserving failover.

The general cases in which not to use OpenText Availability are in the [overview](opentext-availability-overview.md#when-not-to-use-opentext-availability). Three more cases apply on ROVS:

* Tier-2 and tier-3 workloads are simpler and cheaper to recover with Kubernetes-native backup or [Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about).
* For DR that stores its copies in object storage, use a Kubernetes-native backup tool against IBM Cloud Object Storage.
* The workload is container or Kubernetes-native state with no backing virtual machine. OpenText Availability replicates the guest OS of a VM. Use Kubernetes-native backup or replication for container workloads.

OpenText does not provision KubeVirt VMs through the OpenShift API, and the target ROVS cluster must exist and be healthy before you can create a job.

## Replication Console placement on ROVS

The overview describes the Replication Console requirements and its recovery pattern; see [Replication Console architecture](opentext-availability-overview.md#replication-console-architecture). ROVS adds one decision: where the console host sits relative to the cluster it manages. The table compares the two placements.

| Placement | Trade-offs |
| --------- | ---------- |
| **A. Windows VSI in an adjacent IBM Cloud VPC** | The console lives outside the ROVS clusters it manages, as in the VPC-to-VPC pattern. Its availability does not depend on the OpenShift control plane on either side. It needs routing from the subnet of the VSI into the OVN-Kubernetes secondary networks of both clusters for TCP 6325. Protect the console host with [Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about). This suits most deployments. |
| **B. Windows KubeVirt VM in the DR-region ROVS cluster** | The console sits with the target VMs on the same secondary network, so console-to-agent traffic needs no cross-environment routing. Its availability depends on the health of the DR cluster. With the job option *Wait for user to initiate failover* off, failover does not wait for the console. Protect the PVC of the console host with the CSI snapshot controller on the configured storage class. |

In both placements, the target can fail over automatically when *Wait for user to initiate failover* is off. If the option is on, failover waits until you start it in the console or with PowerShell. During a console outage, the operator drives a planned cutover, test failover or job change with the OpenText PowerShell cmdlets, or waits until the console host is restored.

## ROVS networking

The overview has the agent's port set and the encryption feature; see [Network and encryption requirements](opentext-availability-overview.md#network-and-encryption-requirements). On ROVS, five points apply:

* **Secondary networks.** Guest-to-guest replication traffic flows over an OVN-Kubernetes secondary network (UserDefinedNetwork or localnet). The NetworkPolicy or MultiNetworkPolicy in the source and target namespaces must permit the agent ports. A default-deny policy must explicitly allow the agent ports between the protected VMs.
* **Cross-region underlay.** Cross-region replication traffic crosses IBM Cloud Transit Gateway between the underlays that carry the secondary networks of the two clusters. The Transit Gateway connections and any VPC route advertisements must include the underlay CIDRs.
* **Static address on the secondary NIC of the target VM.** The secondary NetworkAttachmentDefinition of the target VM provides a stable IP, reserved or pinned and not rotated by DHCP. Reverse protection and failback need the target identity to stay consistent across the protection window.
* **DNS reachability for cutover.** For a DNS-based cutover, the target VM must reach the authoritative DNS service that holds the protected zones, from the network of the DR-region cluster. See [DNS update on ROVS](#dns-update-on-rovs).
* **Time synchronization.** Source and target guest clocks stay within a few minutes of each other. Use NTP from inside each guest. Do not rely only on the KubeVirt host time source.

## Network failover mode for ROVS targets

The overview describes the two [network failover modes](opentext-availability-overview.md#network-failover-modes). On ROVS, the supported mode for cross-region DR is **retain target network configuration with DNS update**. A same-cluster active/passive pair can use *apply source network configuration*. A cross-cluster design cannot use it directly without a source-IP retention pattern (see [Source-IP retention patterns on ROVS](#source-ip-retention-patterns-on-rovs)).

At cutover, the target VM keeps the IP addresses that its NetworkAttachmentDefinition assigned, and no IP address moves between source and target guests. OpenText Availability applies the source's system state, hostname and, for SQL jobs, instance identity to the target. On Windows, it can also update the source's DNS A and PTR records, so that clients that resolve the source hostname reach the target VM's IP.

The target guest reboots once to apply the source system state. The reboot happens inside the guest, while the KubeVirt pod, libvirt domain and virt-launcher container keep running. Clients reconnect by hostname, not by IP. Any application, integration or monitoring system that hardcodes the source IP must be updated separately.

### DNS update on ROVS

The two DNS update paths in [DNS update at failover](opentext-availability-overview.md#dns-update-at-failover) apply on ROVS. The cluster adds these points:

* **Native Microsoft DNS**, a Windows feature, needs source and target to be domain-joined, and needs WMI and DCOM connectivity from the target to the DNS servers. The egress of the target VM must reach the DNS servers on port 53. The path runs through the OVN-Kubernetes secondary network underlay, through Transit Gateway if the DNS servers are in another region, and through any cluster egress firewall.
* **Scripted update** covers IBM Cloud DNS Services, BIND, Infoblox, records that the ExternalDNS operator manages, and other resolvers. Pre- and post-failover scripts run inside the target guest at cutover and call the API of the resolver. Stage the IAM API key or other credentials on the target before failover. A Kubernetes Secret mounted into the guest at boot through cloud-init is one way to do this.

Set the TTLs of the protected A and PTR records to 30 to 60 seconds well before any planned failover. After a cutover, clients and resolvers can keep using the old address until their cached records expire.

### Why apply source network configuration is restricted on ROVS

In the *apply source network configuration* mode, the target guest claims the source's IP and sends a gratuitous ARP broadcast. The User's Guides say to select this mode when source and target share a subnet. Their WAN case is in the [VPC guide](opentext-availability-vpc-guide.md#why-apply-source-network-configuration-is-restricted-on-vpc).

!!! note
    OpenText's documentation does not confirm that a ROVS target guest would send a gratuitous ARP. A single Linux event message is the only partial evidence, and the [VPC guide](opentext-availability-vpc-guide.md#why-apply-source-network-configuration-is-restricted-on-vpc) quotes it.

Three independent constraints stop it from working across clusters or zones on ROVS:

* **NetworkAttachmentDefinitions bind IPs to a CIDR.** The IP on the secondary NIC of a KubeVirt VM comes from the IPAM pool of the NetworkAttachmentDefinition, which is bound to an OVN-Kubernetes UserDefinedNetwork or localnet CIDR. Adding the source IP inside the guest OS does not register that IP with OVN-Kubernetes, so return traffic does not arrive.
* **OVN-Kubernetes port security.** OVN-Kubernetes drops packets whose source IP or MAC does not match the address registered on that logical port. You can disable it for a port, but that weakens the security of the whole cluster.
* **No layer-2 broadcast between secondary networks across clusters.** A gratuitous ARP does not cross the boundary between the OVN-Kubernetes overlay and the underlay, let alone Transit Gateway.

The mode therefore works on ROVS only for a same-cluster, same-secondary-network active/passive pair. That is a high-availability arrangement, not a DR design. For every other ROVS topology, use *retain target network configuration with DNS update* or one of the [source-IP retention patterns](#source-ip-retention-patterns-on-rovs).

## Source-IP retention patterns on ROVS

DNS cutover is the usual path. Where a workload needs its source IP after failover, four retention patterns exist:

* A same-secondary-network active/passive pair.
* A reserved IP with a matching NetworkAttachmentDefinition CIDR.
* Port security disabled on the target NetworkAttachmentDefinition.
* Application-layer indirection.

They are similar to the VPC patterns in [Source-IP retention](opentext-availability-overview.md#source-ip-retention) in the overview. They apply at the NetworkAttachmentDefinition and OVN-Kubernetes layer instead of the VPC subnet and VNI layer. Cross-region prefix advertisement for the underlay CIDR follows the same model as VPC-to-VPC.

The retention designs take more operational effort than DNS cutover, and they suit only the workloads that need IP-level retention. The cluster-side mechanics of each pattern are outside the scope of this guide.

## Target VM prerequisites

OpenText Availability does not provision target VMs in ROVS. The operator creates and maintains the target VirtualMachine CRs and their PersistentVolumeClaims for the whole protection window. Pre-provision the target VirtualMachine CR and bring it to a known state before you create any replication job.

The target VM runs for the whole life of the protection so that the agent can receive the live replication stream. This is the main operating cost of the design.

### Target VM build

* **Operating system match.** The base disk image of the target's DataVolume gives a guest that pairs with the source under the OS support matrix. A Windows target runs the same localized version of Windows as its source.
* **VM resource sizing.** OpenText says that source and target should have at least the same number of processors, and that target memory should be within 25 percent (plus or minus) of the source. Set `spec.template.spec.domain.cpu.cores` and `domain.memory.guest` to meet that. For the resize-at-failover option, see [Rightsizing on ROVS](#rightsizing-on-rovs).
* **Storage.** DataVolumes or PVCs hold the protected file set, the Full Server staging area (at least 14 to 26 GB on Windows for a clean installation, depending on the Windows Server version; per mount point under `/dtstaging` on Linux) and the replication queue. The StorageClass provides Container Storage Interface (CSI) snapshot support, so that a cluster-side CSI VolumeSnapshot of the target persistent volume claim (PVC) is available as an extra recovery point. On Linux, in-guest snapshot support needs the relevant volumes to be on Logical Volume Manager, not Btrfs. Use a StorageClass with enough IOPS and throughput, such as OpenShift Data Foundation or another supported CSI provider, and validate it under representative write rates.
* **Networking.** A NetworkAttachmentDefinition provides the secondary network that the target VM uses for replication and for client traffic after failover. It gives a stable IP from its IPAM pool, reserved and not rotated by DHCP. A NetworkPolicy or MultiNetworkPolicy on the target namespace permits the agent ports in both directions to the source namespace.
* **Time synchronization.** Synchronize the guest clock of the target with NTP from inside the guest. Do not rely only on the `chrony`-based host-time service of KubeVirt. On Windows, a clock skew of more than five minutes between the servers, relative to UTC, causes OpenText Availability errors.

### Agent, console and licensing

* **Agent.** Install the agent on source and target. Reverse protection requires the same version on both. You can push-install it from the Replication Console, or install it manually with the platform installer. For the fastest provisioning, add the agent to the base disk image of the target VM's DataVolume, or install it through cloud-init at first boot.
* **Replication Console.** A Windows host that reaches both source and target VMs over TCP 6325, placed as in [Replication Console placement on ROVS](#replication-console-placement-on-rovs).
* **Licensing.** Every source guest needs a licence key before you create a job. If a key needs activation, you have 14 days to activate it. Whether the target guest needs its own key depends on the source licence. Ask OpenText what your key covers, for guests on KubeVirt or anywhere else. If a Full Server job has no reverse protection, failover loses the activated licence of the target.

!!! note
    OpenText's documentation does not confirm that the agent can come from a base disk image or be installed through cloud-init. The [Installation, Licensing, and Activation Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/InstallLicenseActivate/InstallationLicensingAndActivation.pdf) documents an unattended installation on Windows and an `.rpm` installation on Linux, and says that an activation key is specific to one server. It does not say that an agent in a copied image works. Prove either route on a test target before you rely on it.

### Pre-staged services on the target

A Full Server job replicates the system state, including the operating system and applications. On Windows, it cannot add protocol stacks and specific installations to a target during failover. The preparation is the same as for any architecture; see [Pre-staged services on the target](opentext-availability-vpc-guide.md#pre-staged-services-on-the-target) in the VPC guide.

ROVS adds **cluster-side dependencies** that the recovered workload calls at run time. They must exist on the DR cluster:

* The container registry that holds the base images for downstream automation.
* Cluster-wide ConfigMaps and Secrets that the cloud-init or post-boot scripts of the recovered workload reference.
* ServiceAccounts and RoleBindings that the workload uses for in-cluster API calls.
* OpenShift Routes and Services that front the protected VMs.

These are cluster-state objects, not guest-OS objects, so OpenText does not replicate them. They belong to the build of the DR-region cluster and not to the per-job DR configuration. Maintain them with GitOps reconciliation or an independent cluster-state backup tool.

## Cluster cardinality

Cardinality is how many clusters recover into one DR cluster.

A ROVS cluster has a unit cost, so the relationship between source and target clusters is a decision, not a default. The table compares the two options.

| Cardinality | Trade-offs |
| ----------- | ---------- |
| **One-to-one** | One production cluster recovers into one DR cluster. The DR cluster is sized to host the protected VMs of a single source. |
| **Many-to-one** | Several production clusters recover into one shared DR cluster. The DR-region cost per protected workload is lower. Capacity planning is harder: size the DR cluster for the worst-case concurrent failover, or document a staggered failover plan with sequencing. Job names and the operator runbook keep the sources logically separate, so that no one confuses the sources during a real event. |

## Replication and snapshots on ROVS

The initial mirror, continuous replication, queueing, compression and bandwidth controls are in [Replication and recovery mechanics](opentext-availability-overview.md#replication-and-recovery-mechanics) in the overview. This design expects the agent to work the same way inside the guest on every host platform. Three notes apply to storage and snapshots on ROVS:

* **State of the target VM.** The target KubeVirt VM has `runStrategy: Always`, and the agent receives the source write stream continuously, but the VM does not serve the protected workload. The staging-folder model applies: `C:\Staging-SSM` on Windows and `/dtstaging` on Linux. With reverse protection on, OpenText Availability stores a copy of the target's system state on the source server, so that a reverse can bring the target identity back.
* **In-guest snapshots.** OpenText takes snapshots inside the guest. On Windows it uses Volume Shadow Copy Service (VSS), which keeps at most 64 client-accessible or 512 non-client-accessible snapshots. On Linux it uses Logical Volume Manager (LVM) on source and target, and you cannot fail over to a snapshot of a Full Server job. Test failover on Linux needs `/` or `/opt/dbtk/var/lib` of the source on LVM, and all data volumes on LVM. It does not support Btrfs. This design expects both to work the same way inside a KubeVirt guest.
* **CSI snapshots.** A cluster-side CSI VolumeSnapshot of the target PVC gives an extra recovery point. It protects against guest-level corruption and accidental deletion of the OpenText staging area. It needs a StorageClass with CSI snapshot support, for example OpenShift Data Foundation. It complements the in-guest rolling snapshots that OpenText takes on the target, and it does not replace them.

## Failover on ROVS

The overview describes live failover, test failover, reverse protection and failback; see [Failover, test failover, failback, and reverse protection](opentext-availability-overview.md#failover-test-failover-failback-and-reverse-protection). Where the chosen pattern needs VM lifecycle steps, the operator runbook surrounds the OpenText steps with `oc` commands. Three points are specific to ROVS:

* **The guest reboots inside the running pod.** In a Hot-pattern failover, the target VM already runs at source-matched size. OpenText reboots the guest inside the running pod to apply the source system state and identity. The KubeVirt pod, libvirt domain and virt-launcher container keep their state and survive the reboot. On VPC the VSI itself reboots and can briefly disappear from VPC API queries. In a Warm-pattern failover, the operator patches the target VirtualMachine CR to source-matched sizing and restarts the VM before starting the cutover. See [Rightsizing on ROVS](#rightsizing-on-rovs).
* **Test failover uses a separate VM.** A third KubeVirt VM, distinct from the live target, is provisioned by the operator. It has PVCs that match the production target and a NetworkAttachmentDefinition on a dedicated, isolated test secondary network. It receives a mirror of a snapshot from the target, reboots, and is validated while the live replication stream continues. It keeps its own networking, and on Windows its own identity. After validation, delete the test VirtualMachine CR and its PVCs.
* **DR-side independence.** No source-side service is in the cutover path. The licence conditions in the [overview](opentext-availability-overview.md#failover-test-failover-failback-and-reverse-protection) carry over. So do the Active Directory and DNS requirements in [Supporting services on the DR side](opentext-availability-vpc-guide.md#supporting-services-on-the-dr-side). The cutover does not call the OpenShift control plane, because the guest reboot starts from inside the guest. Operator-driven runbook steps, such as the Warm-pattern resize, scaling after failover and validation queries, do need a healthy DR-region control plane. Treat the availability of the DR-region OpenShift control plane as a prerequisite for those steps.

## Sizing and rightsizing on ROVS

The overview gives the per-guest sizing requirements; see [Sizing and rightsizing](opentext-availability-overview.md#sizing-and-rightsizing). Two points apply on ROVS:

* **Pod overhead.** Each KubeVirt VM runs inside a pod with libvirt and virt-launcher overhead. The Red Hat OpenShift Virtualization documentation for your version gives its size. Add it to the capacity budget of the worker node. Do not subtract it from the allocation of the guest.
* **Worker node scheduling.** Target VMs that resize at failover need worker nodes with headroom for the resized VM after `oc patch`. Worker-pool autoscaling can supply it, but node provisioning adds RTO if the headroom is not reserved in advance.

### Rightsizing on ROVS

Rightsizing is the smaller running form of the **Warm** pattern. The OpenText User's Guides do not give the CPU or memory that a target needs while it only receives the stream. Smaller `domain.cpu.cores` and `domain.memory.guest` values can be enough for low-change workloads.

Run the target with smaller allocations during replication, and resize to source-matched values as part of the failover sequence. The overview lists the checks to make before you adopt the pattern.

**Resize mechanics.** Increasing `domain.cpu.cores` or `domain.memory.guest` on a KubeVirt VM needs a VM restart. Live migration with resize is limited on KubeVirt, and this pattern does not use it. The sequence is:

1. Change `domain.cpu.cores` and `domain.memory.guest` on the VirtualMachine.
2. Stop the VM and start it.
3. Wait until the guest accepts connections and the agent is ready.
4. Start the OpenText failover.

Check the field names and the restart behaviour against the Red Hat OpenShift Virtualization documentation for your cluster version before you write the runbook. This guide has not run these steps. Red Hat does not publish the added downtime for stop, restart, operating system boot and agent start, and the OpenText User's Guides do not give it. Measure it in a drill.

**Orchestration.** A script inside the target guest cannot stop and resize its own VM and survive. Resize automation therefore runs outside the target VM, for example as an IBM Cloud Code Engine job, an OpenShift CronJob in a management namespace, or an automation pipeline. Stage the IAM and OpenShift credentials of the orchestrator in the DR region.

## Considerations and limitations

The general limits are in [Considerations and limitations](opentext-availability-overview.md#considerations-and-limitations) in the overview. Three more apply on ROVS:

* **No provisioning of target VMs.** The operator pre-creates the target VirtualMachine CRs, and they run continuously. The Pilot Light pattern is not available.
* **No OpenText support statement for KubeVirt targets.** See the second paragraph of this guide.
* **Cluster-state objects are not protected.** OpenShift Routes, Services, ConfigMaps, Secrets, ServiceAccounts and other cluster-state objects must be on the DR cluster before failover. See [Pre-staged services on the target](#pre-staged-services-on-the-target).

## Design requirements

The design decisions this guide states for cross-region ROVS-to-ROVS protection, each with its reason.

### Network

The table lists the design requirements for the network.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-RNF-REQD-001` | Use *retain target network configuration with DNS update* for cross-region DR between ROVS clusters. | • A NetworkAttachmentDefinition binds the IP on a VM's secondary NIC to a CIDR, and adding the source IP in the guest does not register it with OVN-Kubernetes, so return traffic does not arrive.<br>• OVN-Kubernetes drops packets whose source IP or MAC does not match the registered address on that logical port.<br>• Gratuitous ARP does not traverse the OVN-Kubernetes overlay-to-underlay boundary or Transit Gateway. | The target VM keeps the IP from its NetworkAttachmentDefinition, and clients reconnect by hostname. *Apply source network configuration* is feasible only for a same-cluster, same-secondary-network active/passive pair. |
| `OTA-RNF-REQD-002` | Give the target VM's secondary NIC a stable, reserved or pinned IP from its NetworkAttachmentDefinition. | • Reverse protection and failback rely on the target's identity staying consistent across the protection window. | DHCP-rotated addresses are not used. |
| `OTA-RNF-REQD-003` | Permit the agent ports in the NetworkPolicy or MultiNetworkPolicy of both the source and the target namespaces. | • Replication traffic flows over an OVN-Kubernetes secondary network.<br>• Default-deny policies block the agent ports unless they are allowed explicitly. | The policies name the agent ports between the protected VMs. |
| `OTA-RNF-REQD-004` | Synchronize each guest clock with NTP from inside the guest. | • On Windows, a skew of more than five minutes between the servers, relative to UTC, causes OpenText Availability errors. | The design does not rely solely on the KubeVirt host time source. |

### Target VMs

The table lists the design requirements for target VMs.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-RTG-REQD-001` | Pre-create each target VirtualMachine with `runStrategy: Always` before creating any replication job. | • OpenText does not auto-provision target VMs in ROVS.<br>• The agent receives the live replication stream only while the VM runs. | The target runs continuously for the lifetime of the protection. This is the principal operating cost of the design. |
| `OTA-RTG-REQD-002` | Use a StorageClass with CSI snapshot support for the target volumes. | • A cluster-side CSI VolumeSnapshot of the target PVC is an additional recovery point against guest-level corruption or accidental deletion of the staging area. | The snapshot complements the in-guest rolling snapshots and does not replace them. |
| `OTA-RTG-REQD-003` | Build the cluster-side dependencies of the recovered workload into the DR-region cluster. | • The registry, ConfigMaps and Secrets, ServiceAccounts, RoleBindings, Routes and Services are cluster-state objects.<br>• OpenText does not replicate them. | They are part of the DR-region cluster build and not of the per-job configuration. |

## Next steps

* Read the other architectures: [VPC virtual servers (cross-region)](opentext-availability-vpc-guide.md), [VPC virtual servers (from on-premises or other cloud)](opentext-availability-vpc-hybrid-guide.md) and [Red Hat OpenShift Virtualization (from on-premises or other cloud)](opentext-availability-rove-hybrid-guide.md).
* [Designing resilience for IBM Cloud VPC virtual servers](https://cloud.ibm.com/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design)

## References

* [About OpenShift Virtualization](https://docs.openshift.com/container-platform/latest/virt/about_virt/about-virt.html)
* [OVN-Kubernetes UserDefinedNetwork documentation](https://docs.openshift.com/container-platform/latest/networking/multiple_networks/configuring-additional-network.html)
* [About Transit Gateway](https://cloud.ibm.com/docs/transit-gateway?topic=transit-gateway-about)
* [Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about)
* [OpenText Availability product page](https://cybersecurity.opentext.com/products/continuity-compliance/availability/)
* [OpenText Availability for Windows User's Guide][otw]
* [OpenText Availability for Linux User's Guide][otl]

[otw]: https://download.doubletake.com/_download/Documentation/8.5/8.5.8.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf
[otl]: https://download.doubletake.com/_download/8.5/8.5.3.0/Docs/Availability/Linux/AvailabilityLinuxUsersGuide.pdf

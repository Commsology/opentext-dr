# Plan ROVS disaster recovery with OpenText Availability

Design cross-region disaster recovery for KubeVirt virtual machines on Red Hat OpenShift Virtualization on IBM Cloud (ROVS) with OpenText Availability agents.

<!-- evidence: none -->

!!! note "About this guide"
    commsology publishes this guide. It is a design for OpenText Availability, a product from OpenText, on IBM Cloud. The design was not built or tested. IBM, OpenText and Red Hat did not write or review it, and none of them endorses or supports it. The technical statements come from the OpenText, IBM Cloud and Red Hat documentation linked on this page.

OpenText Availability works at the operating system level, not the hypervisor level. The agent runs inside the guest OS and replicates the guest file system, whatever hosts the guest, including a KubeVirt VM on OpenShift Virtualization. This guide treats two offerings as the same for DR: Red Hat OpenShift Virtualization Service on IBM Cloud (the managed offering), and Red Hat OpenShift on IBM Cloud (ROKS) with the OpenShift Virtualization operator on a bare-metal worker pool. "ROVS" covers both.

The OpenText Availability [Windows][otw] and [Linux][otl] User's Guides do not mention KubeVirt or OpenShift Virtualization. No OpenText document states a support position for a KubeVirt virtual machine as a failover target. Confirm OpenText's support position for failover into a KubeVirt VM before you rely on this architecture for tier-1 workloads.

This guide covers what is specific to cross-region DR between ROVS clusters. The agent, console, ports, failover modes, DNS update, replication mechanics and sizing are the same in every architecture. They are in [Design DR on IBM Cloud with OpenText Availability](opentext-availability-overview.md). Read that overview first.

For VPC targets, see [Plan DR for VPC servers with OpenText Availability](opentext-availability-vpc-guide.md). For sources on premises or in another cloud, see [Plan hybrid ROVS recovery with OpenText Availability](opentext-availability-rove-hybrid-guide.md).

## Cross-region ROVS-to-ROVS topology

Source KubeVirt VMs run on a production ROVS cluster in one IBM Cloud region. OpenText Availability replicates them to target KubeVirt VMs on a ROVS cluster in a DR region.

![Cross-region ROVS disaster recovery. Source KubeVirt virtual machines with the OpenText agent on a production ROVS cluster replicate over Transit Gateway to target virtual machines on a DR ROVS cluster. The Replication Console in the DR region manages jobs over TCP 6325.](images/opentext-availability-rove-guide.drawio.svg)

[Download the editable diagram](images/opentext-availability-rove-guide.drawio.svg). Bold items are the design; the numbers match the key.

1. Source KubeVirt virtual machines on the production cluster, each running the OpenText agent.
2. Target KubeVirt virtual machines on the DR cluster, running and receiving the write stream.
3. Transit Gateway between the secondary networks of the two clusters.
4. The Replication Console, a Windows host that manages jobs over TCP 6325 and is not in the data path.

The design has four parts:

* **Source KubeVirt VMs** in the production cluster. Each runs the agent inside its guest OS.
* **Target KubeVirt VMs** in the DR-region cluster. Each is pre-provisioned with the same guest OS family and version as its source and has the agent installed. Target VMs run continuously (`running: true`) to receive the replication stream.
* **The Replication Console**, a Windows host that manages jobs over TCP 6325. It is not in the data path. See [Replication Console placement on ROVS](#replication-console-placement-on-rovs).
* **Cross-region connectivity** between the OVN-Kubernetes secondary networks of the two clusters (UserDefinedNetwork or localnet), routed across IBM Cloud Transit Gateway. The agent ports must cross this path in both directions between the protected source and target VMs.

The agent runs inside the KubeVirt guest the same way it runs on bare metal, a VPC VSI or another hypervisor. KubeVirt presents standard virtio storage and network devices to the guest, and the kernel-mode driver of the agent attaches to them through the guest OS in the usual way. The agent does not call the KubeVirt or OpenShift API and needs no ServiceAccount permissions. It does not see the VirtualMachine custom resource (CR), the underlying pod, the libvirt domain or the virt-launcher container. The Linux kernel certification schedule in the [overview](opentext-availability-overview.md#agent-architecture) applies to the guest kernel, not to the kernel of an OpenShift worker node.

The agent decides OS support, not KubeVirt; see [Supported workloads and operating systems](opentext-availability-overview.md#supported-workloads-and-operating-systems). The guests that this architecture protects are those in the overlap between the OpenShift Virtualization guest matrix and the OpenText Availability OS list. For Full Server jobs, source and target guests run the same OS family and major version. The Full Server to Hyper-V and Full Server to ESX job types need hypervisor-level API access that ROVS does not expose. For ROVS targets, use the Full Server job type and pre-provision the target KubeVirt VM.

## Terms used in this page

- **Agent:** the OpenText Availability software inside each guest operating system. It captures writes and sends them to the target.
- **Replication Console:** the OpenText management program that creates and runs protection jobs and failover.
- **RPO (recovery point objective):** how much recent data you can lose.
- **RTO (recovery time objective):** how long recovery takes.
- **Hot and Warm:** disaster recovery patterns in which a running target exists in steady state. Hot is full size. Warm is smaller and is resized at failover.
- **Failover, test failover, failback:** moving work to the target, rehearsing that move, and returning to the source.
- **ROVS:** Red Hat OpenShift Virtualization on IBM Cloud, including OpenShift on IBM Cloud with the OpenShift Virtualization operator.
- **Transit Gateway:** the IBM Cloud service that connects VPCs, clusters and other networks.
- **KubeVirt:** the Kubernetes add-on, packaged as OpenShift Virtualization, that runs virtual machines as pods on a cluster.
- **NetworkAttachmentDefinition:** a Kubernetes object that defines a secondary network a pod or virtual machine can attach to, including how it gets IP addresses.
- **OVN-Kubernetes:** the network plug-in of Red Hat OpenShift. It provides the secondary networks (UserDefinedNetwork and localnet) that virtual machines use.
- **CSI (Container Storage Interface):** the Kubernetes interface that storage drivers use. A CSI VolumeSnapshot is a snapshot of a persistent volume claim (PVC).
- **Full Server job:** an OpenText Availability job that protects a whole server: operating system, system state, applications and data.
- **Network failover modes:** the two ways OpenText Availability redirects clients at failover. Apply source network configuration moves the source IP address to the target. Retain target network configuration with DNS update keeps the target's address and changes DNS.
- **Cardinality:** how many clusters recover into one DR cluster.

## Coming from VMware SRM or KubeVirt-native backup tools?

If you are translating a VMware Site Recovery Manager (SRM) design, or a design built on KubeVirt-native backup tools (Kasten K10, Trilio for Kubernetes, OpenShift API for Data Protection with Velero), the table maps the most common concepts to OpenText Availability. The mapping is approximate and meant for orientation.

| Source-tool concept | OpenText Availability equivalent | Notes |
| ------------------- | -------------------------------- | ----- |
| SRM Protection Group | A set of Full Server jobs that share a failover plan and cutover order | Each protected VM has its own job. The operator runbook groups the jobs. They are not a write-ordered consistency boundary across VMs. |
| SRM Recovery Plan | Operator runbook plus OpenText pre- and post-failover scripts | The failover order, cutover hooks and validation steps are in the runbook and in the script settings of each job. |
| SRM array-based replication or vSphere Replication | Continuous, byte-level, OS-level replication | Replication is OS-level and independent of the hypervisor. The data path needs no OpenShift or KubeVirt API access. |
| Kasten K10, Trilio or OADP application snapshot | Rolling snapshots on the target (VSS on Windows, LVM on Linux) | OpenText does not take Kubernetes-aware application snapshots. It replicates the guest file system. Snapshots are taken inside the target guest OS under the configured retention policy. |
| Test failover from a snapshot | Test failover machine | A separate KubeVirt VM, distinct from the live target, receives a snapshot mirror and reboots into the source identity on an isolated test network. The live replication stream is not affected. |
| Reverse replication and automated failback | Reverse protection and failback | After cutover, the former source can be paired as the new target without rebuilding the OS, using identity data staged at job creation. |

## When to use OpenText Availability on ROVS

Kubernetes-native data protection and OpenText Availability suit different workload tiers. The right column of the table follows the OpenText [Windows][otw] and [Linux][otl] User's Guides.

| Capability | Kubernetes-native backup (Kasten, Trilio, OADP) | OpenText Availability |
| ---------- | ----------------------------------------------- | --------------------- |
| Replication model | Scheduled application or volume snapshots | Continuous, byte-level, real-time |
| Typical RPO | Minutes to hours, set by the snapshot schedule | Seconds, set by network latency |
| Typical RTO | Minutes to hours, including restore and VM provisioning | Minutes for full-server failover |
| Application awareness | Application hooks at snapshot time | Application-aware for Microsoft SQL Server |
| Failover automation | Restore workflow, operator-driven | Heartbeat-driven automatic failover, optional test failover, automated failback |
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
| **B. Windows KubeVirt VM in the DR-region ROVS cluster** | The console sits with the target VMs on the same secondary network, so console-to-agent traffic needs no cross-environment routing. Its availability depends on the health of the DR cluster. Failover does not depend on the console, because heartbeat-driven cutover continues without it. Protect the PVC of the console host with the CSI snapshot controller on the configured storage class. |

In both placements, heartbeat-driven automatic failover continues whether or not the console is reachable. During a console outage, the operator cannot drive planned cutover, test failover or job changes until the console host is restored.

## ROVS networking

The overview has the agent's port set and the encryption feature; see [Network and encryption requirements](opentext-availability-overview.md#network-and-encryption-requirements). On ROVS, five points apply:

* **Secondary networks.** Guest-to-guest replication traffic flows over an OVN-Kubernetes secondary network (UserDefinedNetwork or localnet). The NetworkPolicy or MultiNetworkPolicy in the source and target namespaces must permit the agent ports. A default-deny policy must explicitly allow the agent ports between the protected VMs.
* **Cross-region underlay.** Cross-region replication traffic crosses IBM Cloud Transit Gateway between the underlays that carry the secondary networks of the two clusters. The Transit Gateway connections and any VPC route advertisements must include the underlay CIDRs.
* **Static address on the secondary NIC of the target VM.** The secondary NetworkAttachmentDefinition of the target VM provides a stable IP, reserved or pinned and not rotated by DHCP. Reverse protection and failback need the target identity to stay consistent across the protection window.
* **DNS reachability for cutover.** For a DNS-based cutover, the target VM must reach the authoritative DNS service that holds the protected zones, from the network of the DR-region cluster. See [DNS update on ROVS](#dns-update-on-rovs).
* **Time synchronization.** Source and target guests stay within five minutes of UTC. Use NTP from inside each guest. Do not rely only on the KubeVirt host time source.

## Network failover mode for ROVS targets

The overview describes the two [network failover modes](opentext-availability-overview.md#network-failover-modes). On ROVS, the supported mode for cross-region DR is **retain target network configuration with DNS update**. A same-cluster active/passive pair can use *apply source network configuration*. A cross-cluster design cannot use it directly without a source-IP retention pattern (see [Source-IP retention patterns on ROVS](#source-ip-retention-patterns-on-rovs)).

At cutover, the target VM keeps the IP addresses that its NetworkAttachmentDefinition assigned, and no IP address moves between source and target guests. OpenText Availability applies the source's system state, hostname and, for SQL jobs, instance identity to the target. It updates the source's NetBIOS name and its DNS A and PTR records, so that clients that resolve the source hostname reach the target VM's IP. The target guest reboots once to apply the source system state. The reboot happens inside the guest, while the KubeVirt pod, libvirt domain and virt-launcher container keep running. Clients reconnect by hostname, not by IP. Any application, integration or monitoring system that hardcodes the source IP must be updated separately.

### DNS update on ROVS

The two DNS update paths in [DNS update at failover](opentext-availability-overview.md#dns-update-at-failover) apply on ROVS. The cluster adds these points:

* **Native Microsoft DNS** for Active Directory-integrated zones needs source and target to be domain-joined, and needs WMI and DCOM connectivity from the target to the DNS servers. The egress of the target VM must reach the DNS servers on TCP 53. The path runs through the OVN-Kubernetes secondary network underlay, through Transit Gateway if the DNS servers are in another region, and through any cluster egress firewall.
* **Scripted update** covers IBM Cloud DNS Services, BIND, Infoblox, records that the ExternalDNS operator manages, and other resolvers. Pre- and post-failover scripts run inside the target guest at cutover and call the API of the resolver. Stage the IAM API key or other credentials on the target before failover. A Kubernetes Secret mounted into the guest at boot through cloud-init is one way to do this.

Set the TTLs of the protected A and PTR records to 30 to 60 seconds well before any planned failover. The effective RTO of a DNS cutover includes the time that stale records take to expire from client and resolver caches.

### Why apply source network configuration is restricted on ROVS

In the *apply source network configuration* mode, the target guest claims the source's IP and sends a gratuitous ARP broadcast. The mode is designed for a source and target on the same layer-2 segment. Three independent constraints stop it from working across clusters or zones on ROVS:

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

They are similar to the VPC patterns in [Source-IP retention](opentext-availability-overview.md#source-ip-retention) in the overview. They apply at the NetworkAttachmentDefinition and OVN-Kubernetes layer instead of the VPC subnet and VNI layer. Cross-region prefix advertisement for the underlay CIDR follows the same model as VPC-to-VPC. The retention designs take more operational effort than DNS cutover, and they suit only the workloads that need IP-level retention. The cluster-side mechanics of each pattern are outside the scope of this guide.

## Target VM prerequisites

OpenText Availability does not provision target VMs in ROVS. The operator creates and maintains the target VirtualMachine CRs and their PersistentVolumeClaims for the whole protection window. Pre-provision the target VirtualMachine CR and bring it to a known state before you create any replication job. The target VM runs for the whole life of the protection so that the agent can receive the live replication stream. This is the main operating cost of the design.

### Target VM build

* **Operating system match.** The base disk image of the target's DataVolume gives a guest that pairs with the source under the OS support matrix. Locale, language and time zone match the source.
* **VM resource sizing.** `spec.template.spec.domain.cpu.cores` matches or exceeds the source CPU. `domain.memory.guest` is within plus or minus 25 percent of source memory. For the resize-at-failover option, see [Rightsizing on ROVS](#rightsizing-on-rovs).
* **Storage.** DataVolumes or PVCs hold the protected file set, the Full Server staging area (14 to 26 GB on Windows depending on the Windows Server version; per mount point under `/dtstaging` on Linux) and the replication queue. The StorageClass provides CSI snapshot support, so that a cluster-side CSI VolumeSnapshot of the target PVC is available as an extra recovery point. On Linux, in-guest snapshot support needs the relevant volumes to be on Logical Volume Manager, not Btrfs. Use a StorageClass with enough IOPS and throughput, such as OpenShift Data Foundation or another supported CSI provider, and validate it under representative write rates.
* **Networking.** A NetworkAttachmentDefinition provides the secondary network that the target VM uses for replication and for client traffic after failover. It gives a stable IP from its IPAM pool, reserved and not rotated by DHCP. A NetworkPolicy or MultiNetworkPolicy on the target namespace permits the agent ports in both directions to the source namespace.
* **Time synchronization.** Synchronize the guest clock of the target with NTP from inside the guest. Do not rely only on the `chrony`-based host-time service of KubeVirt. OpenText Availability tolerates a skew of only five minutes from UTC, and silent host-time drift causes job validation failures.

### Agent, console and licensing

* **Agent.** Install the agent on source and target at the same version. You can push-install it from the Replication Console, or install it manually with the platform installer. For the fastest provisioning, add the agent to the base disk image of the target VM's DataVolume, or install it through cloud-init at first boot.
* **Replication Console.** A Windows host that reaches both source and target VMs over TCP 6325, placed as in [Replication Console placement on ROVS](#replication-console-placement-on-rovs).
* **Licensing.** Activate a licence on source and target guests before you create a job. A per-source-server perpetual licence uses one source slot and one target slot from the same key. This holds whether the protected guests live on KubeVirt, a VPC VSI, on premises or in another cloud.

### Pre-staged services on the target

OpenText Availability replicates only the file set that the job selects. Operating system features, drivers and services outside that file set must exist on the target before failover. The list is the same as for any architecture; see [Pre-staged services on the target](opentext-availability-vpc-guide.md#pre-staged-services-on-the-target) in the VPC guide.

ROVS adds **cluster-side dependencies** that the recovered workload calls at run time. They must exist on the DR cluster:

* The container registry that holds the base images for downstream automation.
* Cluster-wide ConfigMaps and Secrets that the cloud-init or post-boot scripts of the recovered workload reference.
* ServiceAccounts and RoleBindings that the workload uses for in-cluster API calls.
* OpenShift Routes and Services that front the protected VMs.

These are cluster-state objects, not guest-OS objects, so OpenText does not replicate them. They belong to the build of the DR-region cluster and not to the per-job DR configuration. Maintain them with GitOps reconciliation or an independent cluster-state backup tool.

## Cluster cardinality

A ROVS cluster has a unit cost, so the relationship between source and target clusters is a decision, not a default. The table compares the two options.

| Cardinality | Trade-offs |
| ----------- | ---------- |
| **One-to-one** | One production cluster recovers into one DR cluster. The DR cluster is sized to host the protected VMs of a single source. |
| **Many-to-one** | Several production clusters recover into one shared DR cluster. The DR-region cost per protected workload is lower. Capacity planning is harder: size the DR cluster for the worst-case concurrent failover, or document a staggered failover plan with sequencing. Job names and the operator runbook keep the sources logically separate, so that no one confuses the sources during a real event. |

## Replication and snapshots on ROVS

The initial mirror, continuous replication, queueing, compression and bandwidth controls are in [Replication and recovery mechanics](opentext-availability-overview.md#replication-and-recovery-mechanics) in the overview. The agent works the same way inside the guest on every host platform. Three notes apply to storage and snapshots on ROVS:

* **State of the target VM.** The target KubeVirt VM is `running: true`, and the agent receives the source write stream continuously, but the VM does not serve the protected workload. The staging-folder model applies: `C:\Staging-SSM` on Windows and `/dtstaging` on Linux. The target identity from before failover stays on disk, so that reverse protection and failback work.
* **In-guest snapshots.** OpenText takes snapshots inside the guest. On Windows it uses Volume Shadow Copy Service (VSS), with up to 64 client-accessible snapshots per volume. On Linux it uses Logical Volume Manager (LVM), and the root volume of the target guest or the OpenText data volume must be on LVM, not Btrfs. Both work the same way inside a KubeVirt guest.
* **CSI snapshots.** A cluster-side CSI VolumeSnapshot of the target PVC gives an extra recovery point. It protects against guest-level corruption and accidental deletion of the OpenText staging area. It needs a StorageClass with CSI snapshot support, for example OpenShift Data Foundation. It complements the in-guest rolling snapshots that OpenText uses for ransomware and corruption rollback, and it does not replace them.

## Failover on ROVS

The overview describes live failover, test failover, reverse protection and failback; see [Failover, test failover, failback, and reverse protection](opentext-availability-overview.md#failover-test-failover-failback-and-reverse-protection). Where the chosen pattern needs VM lifecycle steps, the operator runbook surrounds the OpenText steps with `oc` commands. Three points are specific to ROVS:

* **The guest reboots inside the running pod.** In a Hot-pattern failover, the target VM already runs at source-matched size. OpenText reboots the guest inside the running pod to apply the source system state and identity. The KubeVirt pod, libvirt domain and virt-launcher container keep their state and survive the reboot. On VPC the VSI itself reboots and can briefly disappear from VPC API queries. In a Warm-pattern failover, the operator patches the target VirtualMachine CR to source-matched sizing and restarts the VM before starting the cutover. See [Rightsizing on ROVS](#rightsizing-on-rovs).
* **Test failover uses a separate VM.** A third KubeVirt VM, distinct from the live target, is provisioned by the operator. It has PVCs that match the production target and a NetworkAttachmentDefinition on a dedicated, isolated test secondary network. It receives a snapshot mirror, reboots into the source identity, and is validated while the live replication stream continues. After validation, delete the test VirtualMachine CR and its PVCs.
* **DR-side independence.** No source-side service is in the cutover path. The cached licence in the [overview](opentext-availability-overview.md#failover-test-failover-failback-and-reverse-protection) carries over. So do the Active Directory and DNS requirements in [Supporting services on the DR side](opentext-availability-vpc-guide.md#supporting-services-on-the-dr-side). The cutover does not call the OpenShift control plane, because the guest reboot starts from inside the guest. Operator-driven runbook steps, such as the Warm-pattern resize, scaling after failover and validation queries, do need a healthy DR-region control plane. Treat the availability of the DR-region OpenShift control plane as a prerequisite for those steps.

## Sizing and rightsizing on ROVS

The overview gives the per-guest sizing requirements; see [Sizing and rightsizing](opentext-availability-overview.md#sizing-and-rightsizing). Two points apply on ROVS:

* **Pod overhead.** Each KubeVirt VM runs inside a pod with libvirt and virt-launcher overhead. The Red Hat OpenShift Virtualization documentation for your version gives its size. Add it to the capacity budget of the worker node. Do not subtract it from the allocation of the guest.
* **Worker node scheduling.** Target VMs that resize at failover need worker nodes with headroom for the resized VM after `oc patch`. Worker-pool autoscaling can supply it, but node provisioning adds RTO if the headroom is not reserved in advance.

### Rightsizing on ROVS

Rightsizing is the smaller running form of the **Warm** pattern. OpenText documentation does not give the CPU or memory that a target needs while it only receives the stream. Smaller `domain.cpu.cores` and `domain.memory.guest` values can be enough for low-change workloads. Run the target with smaller allocations during replication, and resize to source-matched values as part of the failover sequence. The overview lists the checks to make before you adopt the pattern.

**Resize mechanics.** Increasing `domain.cpu.cores` or `domain.memory.guest` on a KubeVirt VM needs a VM restart. Live migration with resize is limited on KubeVirt, and this pattern does not use it. The sequence is:

1. Change `domain.cpu.cores` and `domain.memory.guest` on the VirtualMachine.
2. Stop the VM and start it.
3. Wait until the guest accepts connections and the agent is ready.
4. Start the OpenText failover.

Check the field names and the restart behaviour against the Red Hat OpenShift Virtualization documentation for your cluster version before you write the runbook. This guide has not run these steps. Neither OpenText nor Red Hat publishes the added downtime for stop, restart, operating system boot and agent start. Measure it in a drill.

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
| `OTA-RNF-REQD-004` | Synchronize each guest clock with NTP from inside the guest. | • OpenText Availability tolerates only a five-minute skew from UTC.<br>• Silent host-time drift produces job validation failures. | The design does not rely solely on the KubeVirt host time source. |

### Target VMs

The table lists the design requirements for target VMs.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-RTG-REQD-001` | Pre-create each target VirtualMachine as `running: true` before creating any replication job. | • OpenText does not auto-provision target VMs in ROVS.<br>• The agent receives the live replication stream only while the VM runs. | The target runs continuously for the lifetime of the protection. This is the principal operating cost of the design. |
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

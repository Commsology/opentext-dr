# Plan hybrid ROVS recovery with OpenText Availability

Design disaster recovery from on premises or another cloud to KubeVirt VMs on OpenShift Virtualization on IBM Cloud with OpenText Availability.


!!! note "About this guide"
    commsology publishes this guide. It is a design for OpenText Availability, a product from OpenText, on IBM Cloud. The design was not built or tested.

    IBM, OpenText and Red Hat did not write or review it, and none of them endorses or supports it. The technical statements use the OpenText, IBM Cloud and Red Hat documentation linked on this page, but that documentation does not confirm every statement.

    The OpenText statements were checked against version 8.5.7 of the Windows and Linux User's Guides. The statements that those guides do not cover were then searched for in these documents:

    * **OpenText product documentation, version 8.5.12:** the User's Guides for [Windows](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf) and [Linux](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Availability/Linux/AvailabilityLinuxUsersGuide.pdf), the [Reference Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Reference/ReferenceGuide.pdf), the [PowerShell Scripting Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/PowerShell/PowerShellScriptingGuide.pdf), and the [Installation, Licensing, and Activation Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/InstallLicenseActivate/InstallationLicensingAndActivation.pdf). The Carbonite Migrate for Windows User's Guide, version 8.5.3, was also read.
    * **OpenText marketing material:** the [2022 data sheet](https://www.opentext.com/assets/documents/en-US/pdf/opentext-ds-availability-en.pdf), the [product page](https://cybersecurity.opentext.com/products/continuity-compliance/availability/), a [June 2025 blog](https://cybersecurity.opentext.com/blog/whats-new-at-opentext-cybersecurity-in-june-2025/), a 2023 sales presentation, and two 2020 Carbonite Availability papers, the [technical overview](https://prod-cms.carbonite.com/globalassets/resource-media/whitepaper/pdf-files/carbonite_availability_technical_overview_eb.pdf) and the [failover feature sheet](https://prod-cms.carbonite.com/globalassets/resource-media/datasheet/pdf-files/carbonite-failover-and-failback-fs.pdf).
    * **Other material:** a Carbonite document of migration scenarios, OpenText's [account login page](https://cybersecurity.opentext.com/account-login/carbonite/), and pages from Microsoft, KubeVirt and IBM Cloud.
    * **Material about other OpenText products:** the Migrate product page and a Migrate white paper, a 2022 data sheet and a 2020 guide for Carbonite Recover, a reseller's page about OpenText Recover, and the data sheet and solution overview of OpenText Cloud Disaster Recovery.

    Some statements are in none of these documents. The 8.5.12 guides were not used to check the other statements again. The links in the rest of this page open other versions of the User's Guides, 8.5.8.0 for Windows and 8.5.3.0 for Linux, which were not checked.

The source is on premises or in another public cloud, and the target is a KubeVirt virtual machine on a ROVS cluster. The agent runs inside the source guest operating system, wherever the source runs. That can be a physical server, VMware vSphere, Hyper-V, KVM, OpenStack, or a virtual machine in AWS, Azure or GCP.

The guide treats two offerings as the same for DR, and "ROVS" covers both. One is the managed offering, Red Hat OpenShift Virtualization Service on IBM Cloud. The other is Red Hat OpenShift on IBM Cloud (ROKS) with the OpenShift Virtualization operator on a bare-metal worker pool.

The OpenText Availability [Windows][otw] and [Linux][otl] User's Guides do not mention KubeVirt or OpenShift Virtualization. Neither guide states a support position for a KubeVirt virtual machine as a failover target.

The design that every architecture shares is in [Design DR on IBM Cloud with OpenText Availability](opentext-availability-overview.md). That includes the agent, console, ports, failover modes, DNS update and sizing. It also includes the hybrid topics, which are connectivity options, initial mirror, link outages, cardinality and source-side requirements. This guide adds only what differs for a ROVS target.

For the cross-region ROVS architecture, see [Plan ROVS disaster recovery with OpenText Availability](opentext-availability-rove-guide.md). For VPC VSI targets, see [Plan DR for VPC servers with OpenText Availability](opentext-availability-vpc-guide.md) or [Plan hybrid DR to VPC with OpenText Availability](opentext-availability-vpc-hybrid-guide.md).

## Architecture overview

![Hybrid disaster recovery to ROVS. Source servers on premises or in another cloud, each with the OpenText agent, replicate over a Direct Link or IPsec VPN to target KubeVirt virtual machines on a ROVS cluster in the DR region. The Replication Console reaches the targets and each source agent over TCP 6325.](images/opentext-availability-rove-hybrid-guide.drawio.svg)

[Download the editable diagram](images/opentext-availability-rove-hybrid-guide.drawio.svg). Bold items are the design; the numbers match the key.

1. Source servers on premises or in another cloud, each running the OpenText agent.
2. Target KubeVirt virtual machines on the ROVS cluster, running and receiving the write stream.
3. The interconnect, a Direct Link (a private network connection to IBM Cloud) or an IPsec VPN (an encrypted tunnel over the internet), carrying the replication stream.
4. The Replication Console in the DR region, which manages jobs over TCP 6325.

The design has four parts:

* **Source machines** in the production environment. Each runs the OpenText agent inside its guest OS.
* **Target KubeVirt VMs** in the DR-region ROVS cluster. Each is pre-provisioned with the same guest operating system version as its source and has the agent installed. Target VMs run continuously (`runStrategy: Always`) to receive the replication stream. It replaces `spec.running`, which [KubeVirt has deprecated](https://kubevirt.io/user-guide/compute/run_strategies/).
* **The Replication Console**, a Windows host that manages jobs by connecting to each agent over TCP 6325. It is not in the data path, so this design expects replication to continue when the console is lost. See [Replication Console placement](#replication-console-placement).
* **Cross-environment connectivity** from the source environment to the DR region. It carries the agent-to-agent replication stream. See [Hybrid sources: connectivity](opentext-availability-overview.md#hybrid-sources-connectivity) in the overview.

OpenText Availability does not provision KubeVirt VMs in ROVS. The operator creates and maintains the target VirtualMachine CRs and their PVCs for the whole protection window. The lifecycle of the source machines, such as vSphere VM management or AWS EC2 lifecycle, is also operator-driven and outside OpenText.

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

## When to use OpenText Availability hybrid to ROVS

OpenText Availability complements the data protection that the source environment already has, such as vSphere snapshots, Hyper-V Replica, AWS Backup and Azure Backup. It also complements Kubernetes-native data protection on the DR side. Use this architecture when:

* The source workloads are virtual machines with a reachable guest file system, and the source environment has no DR target in IBM Cloud. The OpenText agent bridges the two environments.
* The workload tier needs an RPO of seconds and an RTO of minutes. Source-native snapshot and backup tools usually give coarser RPO.
* The DR landing zone is a ROVS cluster on IBM Cloud, not VPC virtual servers. For VPC targets, see the [hybrid VPC guide](opentext-availability-vpc-hybrid-guide.md).
* One product must span several source environments, for example VMware on premises plus a small Azure footprint recovering into one DR target, without separate tooling for each source environment. The agent runs the same way in each source.

The general cases in which not to use OpenText Availability are in the [overview](opentext-availability-overview.md#when-not-to-use-opentext-availability). Two more cases apply here:

* The workload is container or Kubernetes-native state with no backing virtual machine. OpenText Availability replicates the guest OS of a VM. Use Kubernetes-native backup or replication for container workloads.
* The WAN bandwidth between the source environment and IBM Cloud cannot carry the change rate of the workload, so the continuously replicating target falls behind. See [Hybrid sources: connectivity](opentext-availability-overview.md#hybrid-sources-connectivity).

The operator pre-creates the target VirtualMachine CRs, and they run continuously.

## Replication Console placement

A hybrid topology has the same two console placements as the cross-region ROVS architecture. The console goes on a Windows VSI in an adjacent IBM Cloud VPC, or on a Windows KubeVirt VM in the DR-region ROVS cluster. See [Replication Console placement on ROVS](opentext-availability-rove-guide.md#replication-console-placement-on-rovs).

In a hybrid topology, the console must also reach each source agent on TCP 6325 over the same connectivity that carries replication traffic. Place the console in the IBM Cloud DR region, not next to the source environment. When the source environment fails, a console there becomes unreachable, and a console that cannot be reached cannot drive a planned cutover.

## Cross-environment connectivity on ROVS

The connectivity options, their trade-offs, egress charges, and the firewall and encryption rules are in the overview; see [Hybrid sources: connectivity](opentext-availability-overview.md#hybrid-sources-connectivity). On ROVS, the agent ports must also cross the interconnect to reach the KubeVirt guest.

Two rules apply on the IBM Cloud side. Ingress rules on the underlay subnets of the DR-region ROVS cluster must permit the agent ports inbound from the source environment. Any MultiNetworkPolicy on the target namespace must permit them too.

## Initial mirror on ROVS

The initial mirror is the first copy of the protected data to the target, made before the agent streams new writes.

The initial mirror and the three patterns that shorten it are in [Hybrid sources: initial mirror over a constrained link](opentext-availability-overview.md#hybrid-sources-initial-mirror-over-a-constrained-link) in the overview. On ROVS, a pre-seed restores a recent backup of the source onto the DataVolume of the target before you create the job. A one-time bulk image transfer into the DataVolume can use `dd`, `qemu-img` or vendor-specific tooling. OpenText does not describe an image transfer, so test it first.

## Network failover and DNS update

The supported mode for cross-environment DR to ROVS is **retain target network configuration with DNS update**, as in the cross-region ROVS architecture. See [Network failover mode for ROVS targets](opentext-availability-rove-guide.md#network-failover-mode-for-rovs-targets) for the behaviour at failover, the DNS update paths and the restrictions on *apply source network configuration*.

The protected hostnames are often held in a corporate DNS service, such as on-premises Active Directory DNS, BIND or Infoblox, reachable across the cross-environment connectivity. The post-failover script that updates DNS runs on the target VM in IBM Cloud. If the DNS service sits on the source side, the script's route to it must still be open at failover, even when the rest of the source environment is unreachable.

Often the equivalent records are created in a resolver on the IBM Cloud side and updated at failover, so that the cutover does not depend on source-side DNS. The resolver is either Microsoft DNS on a domain controller in the DR region or IBM Cloud DNS Services.

## Source-IP retention on ROVS

Source-IP retention works as in the cross-region ROVS architecture: NetworkAttachmentDefinition CIDR matching, reserved IPs, OVN-Kubernetes port security and application-layer indirection. The substitutions are in [Source-IP retention patterns on ROVS](opentext-availability-rove-guide.md#source-ip-retention-patterns-on-rovs).

The retained source CIDR originates outside IBM Cloud. The route announcements between the source environment and IBM Cloud must therefore leave the retained CIDRs out in steady state, not only the announcements between two IBM Cloud regions. The retained CIDRs become routable on the DR side only at failover. The overview names the enforcement point for Direct Link and for VPN in [Hybrid sources: requirements on the source side](opentext-availability-overview.md#hybrid-sources-requirements-on-the-source-side).

## Target VM prerequisites

The target VM prerequisites are the same as in the cross-region ROVS architecture, because OpenText does not provision KubeVirt VMs wherever the source runs. [Target VM prerequisites](opentext-availability-rove-guide.md#target-vm-prerequisites) in that guide covers the VirtualMachine CR, DataVolume and PVC, NetworkAttachmentDefinition, NetworkPolicy, storage class, agent installation, console and licensing. In summary:

* The target VirtualMachine CR is pre-created and runs continuously (`runStrategy: Always`), so that the agent can receive the live replication stream.
* DataVolume or PVC disks hold the source disks, the Full Server staging area and the replication queue. They sit on a StorageClass, such as OpenShift Data Foundation, with the IOPS, throughput and CSI snapshot support that the workload needs.
* A NetworkAttachmentDefinition on an OVN-Kubernetes secondary network gives the target NIC a stable, reserved IP, not rotated by DHCP.
* The agent is in the base image or is installed through cloud-init at first boot, at the same version as on the source, which reverse protection requires. OpenText's documentation confirms neither installation route, so read the note on [agent installation](opentext-availability-rove-guide.md#agent-console-and-licensing) first.

Two points are specific to hybrid designs:

* **Source-to-target image compatibility.** The base image of the target VM's DataVolume must give a guest that pairs with the source under the OS match requirement. A source on vSphere or another hypervisor can have different drivers installed from the virtio drivers that KubeVirt presents. A Full Server job applies the source system state to the target at failover, so the source matters too: on Linux, OpenText says to install on the source any drivers that the target needs after failover. Run a test failover and check that the VM boots and runs healthy under KubeVirt.
* **Domain join.** If the source is joined to an on-premises Active Directory or another identity provider, the target VM must be pre-joined to the same domain. That needs a route from the target VM to a domain controller from inside ROVS during the setup before protection starts. If the source-side domain controller is the only one reachable when you create the job, the cross-environment connectivity must already be in place then, not only at failover. A replica domain controller in the DR region removes this dependency.

## Failover, failback and test failover

For the operational modes, which do not change for a hybrid source, see [Failover on ROVS](opentext-availability-rove-guide.md#failover-on-rovs). Three points are specific to hybrid designs:

* **Failover with the source unreachable is the design case.** When the source side has a regional outage, the target holds the only replica of the workload state, because this design gives each source one target. Three properties of the DR side are therefore required, not optional: a licence that works with the source unreachable, Active Directory reachable from the DR side, and DNS reachable from the DR side. For the detail of each one, see [Failover on ROVS](opentext-availability-rove-guide.md#failover-on-rovs). Check that each one is in place before you rely on the architecture.
* **The failback target.** Failback returns the recovered workload to the source environment, or to a rebuilt source if the original was lost. If a new source-side virtual machine is needed, failback is a manual process that does not use reverse protection. For a Windows server, a Full Server to Hyper-V or a Full Server to ESX job can create the new virtual machine. The Linux User's Guide has a Full Server to ESX job and no Full Server to Hyper-V job. For other platforms and physical servers, the operator provisions the new source-side target. When the original source is reused, the reverse-protection mechanism is the same as on VPC and in cross-region ROVS.
* **Test failover runs inside ROVS.** The test failover machine is a third KubeVirt VM in the DR-region cluster, on an isolated test secondary network, built from a target-side snapshot mirror. The test mirror runs from the target to the test machine, and both are in the DR region. This design therefore expects a drill not to use the cross-environment connectivity, and not to need a coordinated cutover window across environments.

## Considerations and limitations

The considerations and limitations of the [cross-region ROVS architecture](opentext-availability-rove-guide.md#considerations-and-limitations) apply here as well. The hybrid-specific points about the link, egress charges, kernel updates and firewall changes are in the overview, under [Hybrid sources: connectivity](opentext-availability-overview.md#hybrid-sources-connectivity) and [Hybrid sources: requirements on the source side](opentext-availability-overview.md#hybrid-sources-requirements-on-the-source-side).

## Design requirements

The design decisions this guide states for hybrid sources replicating to ROVS targets, each with its reason.

### Console and network failover

The table lists the design requirements for the console and network failover.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-XCO-REQD-001` | Place the Replication Console in the IBM Cloud DR region and not alongside the source environment. | • The source side is typically what fails in a real disaster.<br>• A console stranded on the source side cannot drive a planned cutover. | The console reaches each source agent on TCP 6325 over the same connectivity that carries replication traffic. |
| `OTA-XCO-REQD-002` | Use *retain target network configuration with DNS update* for cross-environment DR to ROVS. | • The restrictions on *apply source network configuration* described in the in-cloud ROVS guide apply to a cross-environment design. | The post-failover script runs on the target VM, and its reach into the DNS service that holds the protected hostnames is open at failover even when the rest of the source environment is unreachable. |

### Target VMs

The table lists the design requirements for target VMs.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-XTG-REQD-001` | Validate that each target VM boots and runs healthy under KubeVirt before adding it to a job. | • The source's installed drivers may differ from the virtio drivers KubeVirt presents.<br>• A guest that fails to boot under KubeVirt because of missing drivers is a deployment-time problem to solve before the job is created. | Validation happens before protection starts. On Linux, the drivers that the target needs after failover are installed on the source. |
| `OTA-XTG-REQD-002` | Pre-join the target VM to the source's domain when the source is domain-joined. | • For Windows targets that use the built-in [Microsoft DNS update](opentext-availability-overview.md#dns-update-at-failover), the two servers must share a domain. | The target reaches a domain controller from inside ROVS during the setup window. If the source-side domain controller is the only one reachable, the cross-environment connectivity is in place at job creation and not only at failover. A DR-region replica domain controller removes the dependency. |

## Next steps

* Read the other architectures: [VPC virtual servers (cross-region)](opentext-availability-vpc-guide.md), [VPC virtual servers (from on-premises or other cloud)](opentext-availability-vpc-hybrid-guide.md) and [Red Hat OpenShift Virtualization (cross-region)](opentext-availability-rove-guide.md).
* [Designing resilience for IBM Cloud VPC virtual servers](https://cloud.ibm.com/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design)

## References

* [Designing resilience for IBM Cloud VPC virtual servers](https://cloud.ibm.com/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design)
* [About Direct Link](https://cloud.ibm.com/docs/dl?topic=dl-dl-about)
* [About VPN for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-vpn-overview)
* [About OpenShift Virtualization](https://docs.openshift.com/container-platform/latest/virt/about_virt/about-virt.html)
* [OpenText Availability product page](https://cybersecurity.opentext.com/products/continuity-compliance/availability/)
* [OpenText Availability for Windows User's Guide][otw]
* [OpenText Availability for Linux User's Guide][otl]

[otw]: https://download.doubletake.com/_download/Documentation/8.5/8.5.8.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf
[otl]: https://download.doubletake.com/_download/8.5/8.5.3.0/Docs/Availability/Linux/AvailabilityLinuxUsersGuide.pdf

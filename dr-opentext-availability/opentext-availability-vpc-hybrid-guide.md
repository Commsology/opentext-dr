# Plan hybrid DR to VPC with OpenText Availability

Design disaster recovery from on premises or another cloud to IBM Cloud VPC virtual servers with OpenText Availability, covering links, mirroring and failover.


!!! note "About this guide"
    commsology publishes this guide. It is a design for OpenText Availability, a product from OpenText, on IBM Cloud. The design was not built or tested.

    IBM, OpenText and Red Hat did not write or review it, and none of them endorses or supports it. The technical statements use the OpenText, IBM Cloud and Red Hat documentation linked on this page, but that documentation does not confirm every statement.

    The OpenText statements were checked against version 8.5.7 of the Windows and Linux User's Guides. The statements that those guides do not cover were then searched for in these documents:

    * **OpenText product documentation, version 8.5.12:** the User's Guides for [Windows](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf) and [Linux](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Availability/Linux/AvailabilityLinuxUsersGuide.pdf), the [Reference Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Reference/ReferenceGuide.pdf), the [PowerShell Scripting Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/PowerShell/PowerShellScriptingGuide.pdf), and the [Installation, Licensing, and Activation Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/InstallLicenseActivate/InstallationLicensingAndActivation.pdf). The Carbonite Migrate for Windows User's Guide, version 8.5.3, was also read.
    * **OpenText marketing material:** the [2022 data sheet](https://www.opentext.com/assets/documents/en-US/pdf/opentext-ds-availability-en.pdf), the [product page](https://cybersecurity.opentext.com/products/continuity-compliance/availability/), a [June 2025 blog](https://cybersecurity.opentext.com/blog/whats-new-at-opentext-cybersecurity-in-june-2025/), a 2023 sales presentation, and two 2020 Carbonite Availability papers, the [technical overview](https://prod-cms.carbonite.com/globalassets/resource-media/whitepaper/pdf-files/carbonite_availability_technical_overview_eb.pdf) and the [failover feature sheet](https://prod-cms.carbonite.com/globalassets/resource-media/datasheet/pdf-files/carbonite-failover-and-failback-fs.pdf).
    * **Other material:** a Carbonite document of migration scenarios, OpenText's [account login page](https://cybersecurity.opentext.com/account-login/carbonite/), and pages from Microsoft, KubeVirt and IBM Cloud.
    * **Material about other OpenText products:** the Migrate product page and a Migrate white paper, a 2022 data sheet and a 2020 guide for Carbonite Recover, a reseller's page about OpenText Recover, and the data sheet and solution overview of OpenText Cloud Disaster Recovery.

    Some statements are in none of these documents. The 8.5.12 guides were not used to check the other statements again. The links in the rest of this page open other versions of the User's Guides, 8.5.8.0 for Windows and 8.5.3.0 for Linux, which were not checked.

The source is on premises or in another public cloud, and the target is a pre-provisioned VSI in an IBM Cloud VPC. The agent runs inside the source guest operating system, wherever the source runs. That can be a physical server, VMware vSphere, Hyper-V, KVM, OpenStack, or a virtual machine in AWS, Azure or GCP.

The design therefore applies the same way to every source environment. Source-specific tasks are out of scope. Examples are inventorying a vSphere estate, managing Hyper-V live migration during the protection window, and the networking conventions of the source cloud.

The design that every architecture shares is in [Design DR on IBM Cloud with OpenText Availability](opentext-availability-overview.md). That includes the agent, console, ports, failover modes, DNS update and sizing. It also includes the hybrid topics, which are connectivity options, initial mirror, link outages, cardinality and source-side requirements. This guide adds only what differs for a VPC target.

For the cross-region VPC-to-VPC architecture, see [Plan DR for VPC servers with OpenText Availability](opentext-availability-vpc-guide.md). For ROVS targets, see [Plan ROVS disaster recovery with OpenText Availability](opentext-availability-rove-guide.md) or [Plan hybrid ROVS recovery with OpenText Availability](opentext-availability-rove-hybrid-guide.md).

## Architecture overview

![Hybrid disaster recovery to VPC. Source servers on premises or in another cloud, each with the OpenText agent, replicate over a Direct Link or IPsec VPN to target VSIs in a DR VPC. The Replication Console in the DR VPC reaches the target and each source agent over TCP 6325.](images/opentext-availability-vpc-hybrid-guide.drawio.svg)

[Download the editable diagram](images/opentext-availability-vpc-hybrid-guide.drawio.svg). Bold items are the design; the numbers match the key.

1. Source servers on premises or in another cloud, each running the OpenText agent.
2. Target VPC virtual server instances (VSIs) in the DR region, running and receiving the write stream.
3. The interconnect, a Direct Link or an IPsec VPN, carrying the replication stream.
4. The Replication Console in the DR region, which manages jobs over TCP 6325.

The design has four parts:

* **Source machines** in the production environment. Each runs the OpenText agent inside its guest OS.
* **Target VPC VSIs** in the IBM Cloud DR region. Each is pre-provisioned with the same guest operating system version as its source and has the agent installed. Target VSIs run continuously to receive the replication stream.
* **The Replication Console**, a Windows host that manages jobs by connecting to each agent over TCP 6325. It is not in the data path, so this design expects replication to continue when the console is lost. See [Replication Console placement](#replication-console-placement).
* **Cross-environment connectivity** from the source environment to the DR region. It carries the agent-to-agent replication stream. See [Hybrid sources: connectivity](opentext-availability-overview.md#hybrid-sources-connectivity) in the overview.

The lifecycle of the source machines, such as vSphere VM management or AWS EC2 lifecycle, is operator-driven and outside OpenText. OpenText Availability does not provision target VSIs on VPC either, so the operator manages the target VSI lifecycle.

The DR patterns are the same as in the cross-region VPC architecture: Hot (the default) and the smaller running form of Warm, which uses VPC profile rightsizing. See [DR patterns](opentext-availability-overview.md#dr-patterns) in the overview.

### Replication Console placement

Place the console on a Windows VSI in the DR-region VPC, and back up its installation volume with [Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about). The console mechanics and the resilience pattern are in [Replication Console architecture](opentext-availability-overview.md#replication-console-architecture) in the overview.

Do not place the console next to the source environment. When that environment fails, the console becomes unreachable, and a console that cannot be reached cannot drive a planned cutover. The console must reach each source agent over the same cross-environment connectivity that carries replication traffic, so TCP 6325 is open across the link in addition to the replication ports.

## Terms used in this page

- **Agent:** the OpenText Availability software inside each guest operating system. It captures writes and sends them to the target.
- **Replication Console:** the OpenText management program that creates and runs protection jobs and failover.
- **RPO (recovery point objective):** how much recent data you can lose.
- **RTO (recovery time objective):** how long recovery takes.
- **Hot and Warm:** disaster recovery patterns in which a running target exists in steady state. Hot is full size. Warm is smaller and is resized at failover.
- **Failover, test failover, failback:** moving work to the target, rehearsing that move, and returning to the source.
- **VSI (virtual server instance):** a virtual machine in an IBM Cloud VPC.
- **Direct Link:** the IBM Cloud service that gives a private network connection between a customer network and IBM Cloud.
- **IPsec VPN:** an encrypted tunnel over the internet between a customer network and an IBM Cloud VPC.
- **Network failover modes:** the two ways OpenText Availability redirects clients at failover. Apply source network configuration moves the source IP address to the target. Retain target network configuration with DNS update keeps the target's address and changes DNS.

## When to use OpenText Availability hybrid to VPC

OpenText Availability complements the data protection that the source environment already has, such as vSphere snapshots, Hyper-V Replica, AWS Backup and Azure Backup. It also complements IBM Cloud-native data protection on the DR side. Use this architecture when:

* The source workloads are virtual machines with a reachable guest file system, and the source environment has no DR target in IBM Cloud. The OpenText agent bridges the two environments.
* The workload tier needs an RPO of seconds and an RTO of minutes. Source-native snapshot and backup tools usually give coarser RPO.
* The DR landing zone is a VPC VSI, not a ROVS cluster. For ROVS targets, see the [hybrid ROVS guide](opentext-availability-rove-hybrid-guide.md).
* One product must span several source environments, for example VMware on premises plus a small Azure footprint recovering into one IBM Cloud DR target, without separate tooling for each source environment. The agent runs the same way in each source.

The architecture does not suit container workloads. Use Kubernetes-native tooling for those. It also does not suit an RPO lower than the latency floor of the chosen cross-environment connectivity.

The general cases in which not to use OpenText Availability are in the [overview](opentext-availability-overview.md#when-not-to-use-opentext-availability). One more case applies here. If the WAN bandwidth between the source environment and IBM Cloud cannot carry the change rate of the workload, the continuously replicating target falls behind. See [Hybrid sources: connectivity](opentext-availability-overview.md#hybrid-sources-connectivity).

## Network failover and DNS update on VPC

The supported mode for cross-environment DR to VPC is **retain target network configuration with DNS update**. VPC subnets are zone-scoped, and an IP from one subnet cannot be presented on an interface in another. The *apply source network configuration* mode is therefore limited to a same-subnet active/passive pair and does not apply to a cross-environment design.

For the failover behaviour, see [Network failover modes](opentext-availability-overview.md#network-failover-modes). For the VPC reasons, see [the cross-region VPC guide](opentext-availability-vpc-guide.md#why-apply-source-network-configuration-is-restricted-on-vpc).

The protected hostnames are often held in a corporate DNS service, such as on-premises Active Directory DNS, BIND or Infoblox, reachable across the cross-environment connectivity. The post-failover script that updates DNS runs on the target VSI in IBM Cloud. If the DNS service sits on the source side, the script's route to it must still be open at failover, even when the rest of the source environment is unreachable.

The design avoids this dependency. It creates equivalent DNS records in a resolver on the IBM Cloud side and updates those records at failover. The resolver is either Microsoft DNS on a domain controller VSI in the DR region or IBM Cloud DNS Services.

Set the TTL to 30 to 60 seconds ahead of any planned failover, so that clients drop the old address soon after the cutover. For the two DNS update paths, see [DNS update at failover](opentext-availability-overview.md#dns-update-at-failover).

## Source-IP retention on VPC

Source-IP retention uses the same patterns as the cross-region design. The [overview](opentext-availability-overview.md#source-ip-retention) and the [cross-region VPC guide](opentext-availability-vpc-guide.md#source-ip-retention) list them.

The retained source CIDR originates outside IBM Cloud, in an on-premises data centre or another public cloud. The route announcements between the source environment and IBM Cloud must therefore leave the retained CIDRs out in steady state, not only the announcements between two IBM Cloud regions. The overview names the enforcement point for Direct Link and for VPN in [Hybrid sources: requirements on the source side](opentext-availability-overview.md#hybrid-sources-requirements-on-the-source-side).

## Target VSI prerequisites

OpenText does not provision target VSIs, wherever the source runs. The VSI build, agent installation, console, licensing and pre-staged service requirements are in [Target VSI prerequisites](opentext-availability-vpc-guide.md#target-vsi-prerequisites) in the cross-region VPC guide. The DR region also provides DNS, identity, key management and monitoring, as the [supporting services](opentext-availability-vpc-guide.md#supporting-services-on-the-dr-side) section of that guide describes. The operator writes the failover and failback runbooks, with explicit responsibility for the target VSI lifecycle, identity validation and DNS cutover scripting.

Two points are specific to hybrid designs:

* **Source-to-target image compatibility.** The base image of the target VSI must give a guest that pairs with the source under the OS match requirement. A source on a non-IBM Cloud hypervisor can have different drivers installed from the virtio drivers of a VPC VSI. A Full Server job applies the source system state to the target at failover, so the source matters too: on Linux, OpenText says to install on the source any drivers that the target needs after failover. Run a test failover and check that the VSI boots and runs healthy on VPC.
* **Domain join.** If the source is joined to an on-premises Active Directory or another identity provider, the target VSI must be pre-joined to the same domain. That needs a route from the target VSI to a domain controller during the setup before protection starts. If the source-side domain controller is the only one reachable when you create the job, the cross-environment connectivity must already be in place then, not only at failover. A replica domain controller in the DR region, or a one-way trust to a DR-region forest, removes this dependency.

## Failover, test failover, failback and reverse protection

For the operational modes, see [Failover, test failover, failback, and reverse protection](opentext-availability-overview.md#failover-test-failover-failback-and-reverse-protection). For the operational-states diagram, see [the cross-region VPC guide](opentext-availability-vpc-guide.md#failover-on-this-topology). Three points are specific to hybrid designs:

* **Failover with the source unreachable is the design case.** When the source side has a regional outage, the target holds the only replica of the workload state, because this design gives each source one target. Three properties of the DR side are therefore required, not optional: a licence that works with the source unreachable, Active Directory reachable from the DR side, and DNS reachable from the DR side. The VPC guide describes the licence in [Agent, console and licensing](opentext-availability-vpc-guide.md#agent-console-and-licensing), and Active Directory and DNS in [Supporting services on the DR side](opentext-availability-vpc-guide.md#supporting-services-on-the-dr-side). Check that each one is in place before you rely on the architecture.
* **The failback target.** Failback returns the recovered workload to the source environment, or to a rebuilt source if the original was lost. If a new source-side virtual machine is needed, failback is a manual process that does not use reverse protection. For a Windows server, a Full Server to Hyper-V or a Full Server to ESX job can create the new virtual machine. The Linux User's Guide has a Full Server to ESX job and no Full Server to Hyper-V job. For other platforms and physical servers, the operator provisions the new source-side target. When the original source is reused, the reverse-protection mechanism is the same as in VPC-to-VPC designs.
* **Test failover runs inside IBM Cloud.** The test failover machine is a third VSI in the DR region, on an isolated test subnet, built from a target-side snapshot mirror. The test mirror runs from the target to the test machine, and both are in the DR region. This design therefore expects a drill not to use the cross-environment connectivity, and not to need a coordinated cutover window across environments.

## Sizing on VPC

Per-VSI sizing and the rightsizing of the Warm pattern are in [Sizing and rightsizing](opentext-availability-overview.md#sizing-and-rightsizing) in the overview. The resize steps are in [Rightsizing on VPC](opentext-availability-vpc-guide.md#rightsizing-on-vpc) in the cross-region VPC guide. The source-side agent overhead and the disk queue allocation are in [Hybrid sources: replication behaviour on a hybrid link](opentext-availability-overview.md#hybrid-sources-replication-behaviour-on-a-hybrid-link).

## Design requirements

The design decisions this guide states for hybrid sources replicating to VPC VSI targets, each with its reason.

### Connectivity and console

The table lists the design requirements for connectivity and the console.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-HCN-REQD-001` | Use IBM Cloud Direct Link 2.0 for production replication. | • It is private, low-latency and high-bandwidth connectivity. | An on-premises source needs a physical cross-connect to a customer router. A source in another public cloud connects through the Direct Link partner programme. |
| `OTA-HCN-REQD-002` | Do not use public IPs and NAT for production replication. | • Endpoint exposure increases the attack surface relative to private connectivity. | Public IPs and NAT are for non-production only. |
| `OTA-HCN-REQD-003` | Place the Replication Console on a Windows VSI in the DR-region VPC and protect its installation volume with Backup for VPC. | • The source side is typically what fails in a real disaster.<br>• A console stranded on the source side cannot drive a planned cutover. | The console reaches each source agent on TCP 6325 over the same cross-environment connectivity that carries replication traffic. |

### Network failover

The table lists the design requirements for network failover.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-HFO-REQD-001` | Use *retain target network configuration with DNS update* for cross-environment DR to VPC. | • VPC subnets are zone-scoped, and an IP from one subnet cannot be presented on an interface in another. | The post-failover script runs on the target VSI, and its reach into the DNS service that holds the protected hostnames is open at failover even when the rest of the source environment is unreachable. |
| `OTA-HFO-REQD-002` | Set the TTL on the protected records to 30 to 60 seconds well ahead of any planned failover. | • Clients keep using the old address until their cached records expire. | None. |

### Target servers

The table lists the design requirements for target VSIs.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-HTG-REQD-001` | Validate that each target VSI boots and runs healthy on VPC before adding it to a job. | • The source's installed drivers may differ from the virtio drivers a VPC VSI uses.<br>• A target that fails to boot because of missing drivers is a deployment-time problem to solve before the job is created. | Validation happens before protection starts. On Linux, the drivers that the target needs after failover are installed on the source. |
| `OTA-HTG-REQD-002` | Pre-join the target VSI to the source's domain when the source is domain-joined. | • OpenText's built-in [Microsoft DNS update](opentext-availability-overview.md#dns-update-at-failover) on Windows needs source and target in the same domain. | The target reaches a domain controller from the DR region during the setup window. If the source-side domain controller is the only one reachable, the cross-environment connectivity is in place at job creation and not only at failover. |

## Next steps

* Read the other architectures: [VPC virtual servers (cross-region)](opentext-availability-vpc-guide.md), [Red Hat OpenShift Virtualization (cross-region)](opentext-availability-rove-guide.md) and [Red Hat OpenShift Virtualization (from on-premises or other cloud)](opentext-availability-rove-hybrid-guide.md).
* [Designing resilience for IBM Cloud VPC virtual servers](https://cloud.ibm.com/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design)

## References

* [Designing resilience for IBM Cloud VPC virtual servers](https://cloud.ibm.com/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design)
* [About Direct Link](https://cloud.ibm.com/docs/dl?topic=dl-dl-about)
* [About VPN for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-vpn-overview)
* [Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about)
* [OpenText Availability product page](https://cybersecurity.opentext.com/products/continuity-compliance/availability/)
* [OpenText Availability for Windows User's Guide][otw]
* [OpenText Availability for Linux User's Guide][otl]

[otw]: https://download.doubletake.com/_download/Documentation/8.5/8.5.8.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf
[otl]: https://download.doubletake.com/_download/8.5/8.5.3.0/Docs/Availability/Linux/AvailabilityLinuxUsersGuide.pdf

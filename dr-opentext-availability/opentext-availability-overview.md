# Design DR on IBM Cloud with OpenText Availability

Start here to design disaster recovery on IBM Cloud with OpenText Availability. Read the design that all four guides share, then choose a guide.


!!! note "About this guide"
    commsology publishes this guide. It is a design for OpenText Availability, a product from OpenText, on IBM Cloud. The design was not built or tested.

    IBM, OpenText and Red Hat did not write or review it, and none of them endorses or supports it. The technical statements use the OpenText, IBM Cloud and Red Hat documentation linked on this page, but that documentation does not confirm every statement.

    The OpenText statements were checked against version 8.5.7 of the Windows and Linux User's Guides. The statements that those guides do not cover were then searched for in these documents:

    * **OpenText product documentation, version 8.5.12:** the User's Guides for [Windows](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf) and [Linux](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Availability/Linux/AvailabilityLinuxUsersGuide.pdf), the [Reference Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Reference/ReferenceGuide.pdf), the [PowerShell Scripting Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/PowerShell/PowerShellScriptingGuide.pdf), and the [Installation, Licensing, and Activation Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/InstallLicenseActivate/InstallationLicensingAndActivation.pdf). The Carbonite Migrate for Windows User's Guide, version 8.5.3, was also read.
    * **OpenText marketing material:** the [2022 data sheet](https://www.opentext.com/assets/documents/en-US/pdf/opentext-ds-availability-en.pdf), the [product page](https://cybersecurity.opentext.com/products/continuity-compliance/availability/), a [June 2025 blog](https://cybersecurity.opentext.com/blog/whats-new-at-opentext-cybersecurity-in-june-2025/), a 2023 sales presentation, and two 2020 Carbonite Availability papers, the [technical overview](https://prod-cms.carbonite.com/globalassets/resource-media/whitepaper/pdf-files/carbonite_availability_technical_overview_eb.pdf) and the [failover feature sheet](https://prod-cms.carbonite.com/globalassets/resource-media/datasheet/pdf-files/carbonite-failover-and-failback-fs.pdf).
    * **Other material:** a Carbonite document of migration scenarios, OpenText's [account login page](https://cybersecurity.opentext.com/account-login/carbonite/), and pages from Microsoft, KubeVirt and IBM Cloud.
    * **Material about other OpenText products:** the Migrate product page and a Migrate white paper, a 2022 data sheet and a 2020 guide for Carbonite Recover, a reseller's page about OpenText Recover, and the data sheet and solution overview of OpenText Cloud Disaster Recovery.

    Some statements are in none of these documents. The 8.5.12 guides were not used to check the other statements again. The links in the rest of this page open other versions of the User's Guides, 8.5.8.0 for Windows and 8.5.3.0 for Linux, which were not checked.

OpenText Availability was formerly Carbonite Availability and, before that, Double-Take. It is an agent-based, asynchronous, real-time replication product. It works at the operating system level, not the hypervisor level. The same agent therefore runs on physical servers, on virtual machines on any hypervisor, and on virtual server instances in any cloud.

The agent captures every write at byte level inside the guest operating system and streams it continuously to a running target. At failover, the target takes over the identity of the source.

OpenText Availability is not in the IBM Cloud catalog. You buy licences from OpenText or an OpenText partner, and you install and run the product on your own source and target servers.

## The four architectures

This overview holds the design that every OpenText Availability DR architecture on IBM Cloud shares. Each guide adds only what differs for one combination of source and target. Read this overview first, then the guide for your combination.

* [VPC virtual servers (cross-region)](opentext-availability-vpc-guide.md): source and target are both VPC virtual server instances (VSIs), in two IBM Cloud regions.
* [VPC virtual servers (from on-premises or other cloud)](opentext-availability-vpc-hybrid-guide.md): the source is on premises or in another public cloud, and the target is a VPC VSI.
* [Red Hat OpenShift Virtualization (cross-region)](opentext-availability-rove-guide.md): source and target are KubeVirt virtual machines on ROVS clusters in two regions.
* [Red Hat OpenShift Virtualization (from on-premises or other cloud)](opentext-availability-rove-hybrid-guide.md): the source is external, and the target is a KubeVirt virtual machine on a ROVS cluster.

![Four OpenText Availability disaster recovery architectures. Source VPC virtual servers and ROVS virtual machines in a production region replicate over Transit Gateway to targets in a DR region. Servers on premises or in another cloud replicate over a VPN or Direct Link to a VPC virtual server or a ROVS virtual machine. The Replication Console in the DR region manages jobs and is not in the data path.](images/opentext-availability-overview.drawio.svg)

[Download the editable diagram](images/opentext-availability-overview.drawio.svg). Bold items are the design; the numbers match the key below.

1. VPC virtual servers in one region protected by VPC virtual servers in another region.
2. ROVS virtual machines in one region protected by ROVS virtual machines in another region.
3. Servers on premises or in another cloud, reaching the DR region over an IPsec VPN (an encrypted tunnel over the internet) or IBM Cloud Direct Link (a private network connection).
4. The VPC virtual server target used by the two VPC guides.
5. The ROVS virtual machine target used by the two ROVS guides.
6. The Replication Console, which manages jobs and is not in the replication data path.

## Terms used in this page

- **Agent:** the OpenText Availability software inside each guest operating system. It captures writes and sends them to the target.
- **Replication Console:** the OpenText management program that creates and runs protection jobs and failover.
- **RPO (recovery point objective):** how much recent data you can lose.
- **RTO (recovery time objective):** how long recovery takes.
- **Hot and Warm:** disaster recovery patterns in which a running target exists in steady state. Hot is full size. Warm is smaller and is resized at failover.
- **Failover, test failover, failback:** moving work to the target, rehearsing that move, and returning to the source.
- **ROVS:** Red Hat OpenShift Virtualization on IBM Cloud, including OpenShift on IBM Cloud with the OpenShift Virtualization operator.
- **VSI (virtual server instance):** a virtual machine in an IBM Cloud VPC.
- **Full Server job:** an OpenText Availability job that protects a whole server: operating system, system state, applications and data.
- **Reverse protection:** replication from the recovered target back to the repaired source, so that work can return to the source.

## DR patterns

Disaster-recovery designs use four patterns. They differ in how much exists in the DR region in steady state, from Hot (a full-size copy of the VM runs all the time) to Cold (only backups exist). The pattern does not set the RPO. The way the data is copied sets it: continuous replication, a schedule, or a backup.

OpenText Availability replicates continuously at byte level, and the target must run to apply the source write stream. This design uses Hot and the smaller running form of Warm. The switched-off form of Warm, Pilot Light and Cold are out of scope.

The table shows the four patterns and whether this design uses each one.

| Pattern | What exists in the DR region in steady state | In this design |
| ------- | -------------------------------------------- | --------- |
| Hot | A full-size copy of the VM runs in the DR site all the time, and its data is kept current. Fastest recovery, highest cost. | Yes. Default. The target runs at a source-matched profile and the agent continuously receives the write stream. Failover reboots the target to apply the source system state, and DNS is updated. |
| Warm | A smaller copy of the VM runs in the DR site, or a full copy exists there but is switched off. At failover, you scale it up or power it on. The aim is to minimize compute cost. | Smaller running form: yes, although the OpenText User's Guides do not say that it is supported. The target runs on a smaller profile, large enough to keep up with the stream but not to carry production load, and is resized up at failover. Switched-off form: no. Continuous replication needs a running target. |
| Pilot Light | The VM's data is replicated and kept current, but no VM exists in the DR site. The VMs are built at failover. | No. Continuous replication needs a running target. |
| Cold | Only backups exist, and nothing runs in the DR region in steady state. You build the VMs and restore the backups at failover. Slowest recovery, lowest cost. | No. |

Periodic-sync tools such as RackWare RMM, and backup-driven DR products, can use either form of Warm. A continuous-replication product cannot use the switched-off form, because a stopped target cannot apply a continuous write stream. Only the smaller running form applies here.

## Agent architecture

OpenText Availability installs one agent on every protected machine. The same agent software is installed on the source and on the target. The job decides the role of a server when you create the job, not when you install the agent.

For files and folders jobs, a server can be a source and a target at the same time. Full server jobs do not support that.

The agent has two user-mode services and a kernel-mode driver:

* **User-mode services.** The engine (the Double-Take service on Windows, DT on Linux) transmits the replicated data between source and target, on Windows by default on port 6320. The Double-Take Management Service (jsvc on Linux) creates, monitors and controls jobs, and listens on ports 6325 and 6326. On Windows, failover scripts run by default under the account of the Management Service.
* **Kernel-mode driver.** This is a file-system filter driver on Windows and a loadable kernel module on Linux. It intercepts every write to a protected file at byte level, in commit order, and hands the bytes to the engine. OpenText's data sheet, which is marketing material, says protected production servers see no performance degradation from replication. The product documentation does not say how the driver treats a write while it captures it.

Four characteristics follow from this design:

* **Direct connection.** Source and target talk to each other directly on the replication ports. Any installation can be a source, a target or both, so there is no separate source installer or target installer.
* **Console outside the data path.** The console connects to each agent over TCP 6325 for management only. The services on the source and the target run the job, so this design expects replication to continue when the console is lost. OpenText does not say so.
* **Licence at run time.** An activation key is specific to one server. This design expects an activated licence to need no contact with OpenText at failover, but OpenText does not say so. On Demand is OpenText's subscription licensing for service providers. OpenText hosts it, renews the licences and meters their use online, so the server needs internet access. Test a failover with the source side unreachable.
* **Linux kernel versions.** The Linux User's Guide lists the supported distributions and versions. For every distribution except Ubuntu, the kernel must match the expected kernel for the release. If OpenText Availability has no driver binaries for the running kernel, the driver can be compiled automatically, which needs the `build-essential` package.

## Replication Console architecture

The OpenText Replication Console is the management plane. It is a Windows desktop application. It connects to the agent on each managed server over TCP 6325, polls at a configurable interval, and shows an inventory of servers, jobs and licences.

It is not in the replication data path, so this design expects active jobs to continue when you close the console or lose its host. OpenText's [June 2025 blog](https://cybersecurity.opentext.com/blog/whats-new-at-opentext-cybersecurity-in-june-2025/), which is marketing material, says that version 8.5 service pack 8 adds a web UI. Its first release only shows dashboards and monitors jobs. Jobs can also be managed without the console, through the OpenText PowerShell cmdlets.

The console keeps its server list, credentials and job metadata in a local file on its host. Replication needs no central configuration server: the source and the target keep the connection information themselves. To make the console resilient, run one console host in the DR region and back up the volume that holds the console installation with [Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about).

The target monitors the source and can fail over automatically. If the job option *Wait for user to initiate failover* is on, failover waits until you start it from the console or with PowerShell. During a console outage, the operator drives a planned cutover or a job change with the OpenText PowerShell cmdlets, or waits until the console host is rebuilt. The PowerShell module is installed with OpenText Availability, so another Windows server that has the product can run the cmdlets.

## Supported workloads and operating systems

OpenText Availability protects workloads through jobs. Three job types apply on IBM Cloud.

| Job type | What it protects | Failover behavior |
| -------- | ---------------- | ----------------- |
| Full Server | The entire source server: OS, system state, applications, and data | The target reboots and assumes the source identity: hostname, IP where the network design supports it, and system state. |
| Files and Folders | Selected paths only, with include and exclude rules | There is no system-state failover. The target assumes the network identity of the source. Job options set whether it takes the source's IP addresses or keeps its own. |
| SQL (Windows only) | Microsoft SQL Server instances and databases, with application awareness | The target SQL instance assumes the source database identity at cutover. |

For Full Server jobs, the source and target must run the same operating system: the same Windows version, or the same Linux distribution and major version.

The agent supports Windows Server 2012, 2012 R2, 2016, 2019 and 2022, and listed versions of enterprise Linux distributions. The distributions are RHEL, Rocky, CentOS, Oracle Linux, SLES, Ubuntu LTS, Debian and CloudLinux. The current list is in the [OpenText Availability for Windows User's Guide][otw] and the [Linux User's Guide][otl].

The Full Server to Hyper-V and Full Server to ESX job types need hypervisor access at the target. They do not apply to VPC VSI or KubeVirt targets. For those targets, use a Full Server job with a pre-provisioned target.

## Network and encryption requirements

The replication engine uses a small set of ports between source and target. On Windows the default ports are TCP 6320, 6325 and 6326. On Linux they are 1500, 1505, 1506, 6325 and 6326, over TCP and UDP. The console also needs TCP 6325 to each managed server.

Security groups, network ACLs, and any firewall or Transit Gateway prefix filter in the path must permit these ports. IBM Cloud Transit Gateway is the service that connects VPCs, clusters and other networks.

The agent has three more network requirements:

* It supports IPv4, alone or together with IPv6. IPv6-only configurations are not supported.
* The target needs a static IP.
* On Windows, the server clocks must be within a few minutes of each other, relative to UTC. A skew of more than five minutes causes errors.

OpenText Availability supports AES-256 encryption of the replication stream. You set it per server, not per job, and the Reference Guide gives the default as off. OpenText's data sheet and product page, which are marketing material, say that all transmitted data is encrypted, so check the setting on each server.

Enabling encryption on either end of a job encrypts that job's data on the wire. Enable it where the stream crosses the public internet or a shared interconnect, or where regulation requires demonstrable in-transit encryption.

## Network failover modes

OpenText Availability has two network failover modes:

* **Apply source network configuration to the target.** The source IP addresses move onto the target.
* **Retain target network configuration with DNS update.** The target keeps its own IP, and clients reach it through a DNS change.

IBM Cloud subnets are zone-scoped, and an IP from one subnet cannot be presented on an interface in another. For this reason, **retain target network configuration with DNS update is the supported mode for every topology except a same-subnet active/passive pair**. It is the default for most workloads.

Under this mode, the target keeps its own IP at cutover. For a Full Server job, the target reboots and applies the source's system state, including its name. On Windows, OpenText Availability can also update the source's DNS A records (hostname to IP address) and PTR records (IP address to hostname) to point at the target's IP. On Linux, a script makes the DNS change.

Clients reconnect by hostname, not by IP. Any application, integration or monitoring system that hardcodes the source IP must be updated separately.

## DNS update at failover

DNS changes at failover in one of two ways. The way depends on the operating system and on the resolver that holds the protected hostnames.

### Native Microsoft DNS update

On Windows, OpenText Availability has built-in support for updating Microsoft DNS records at failover. The path applies to Microsoft DNS, on premises or on domain controller servers in the DR region. The built-in updater needs the following:

* Source and target servers are joined to the same Active Directory domain, and their primary DNS suffix matches.
* The target has WMI and DCOM connectivity to every DNS server the job updates. Port 53 is open for DNS from the target to those servers.
* If a reverse-lookup zone is in use, the forward zone is Active Directory-integrated. The [Windows User's Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.8.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf) says that the zone should be set for secure-only updates.
* The DNS service account set in the job can read and change the zone records.

The native updater does not support Windows Server Core sources, workgroup sources or non-Microsoft DNS. For those, and for Linux servers, use the scripted update.

### Scripted DNS update

When the built-in updater does not apply, the DNS change runs through the pre- and post-failover script hooks of OpenText Availability. At cutover, the job runs the script on the target under a defined service account. The script calls the API of the DNS provider to change the A and PTR records. Three patterns are common:

* **IBM Cloud DNS Services (private zones).** A post-failover script calls the [DNS Services API](https://cloud.ibm.com/apidocs/dns-svcs). It points the source hostname's A record at the target's IP and updates the matching PTR record. It authenticates with an IAM API key stored on the target.
* **BIND, Infoblox or another non-Microsoft DNS that you manage.** A post-failover script runs `nsupdate`, calls the provider's REST API, or starts a configuration-management workflow, to make the same record changes.
* **An external DNS provider for internet-facing hostnames.** A post-failover script calls the provider's API. It usually does this together with a floating IP reassignment or a load balancer change, driven from the same script.

Scripts are idempotent. After a partial failure, a retry reaches the correct end state and creates no duplicate or conflicting records.

### TTL and propagation

The time to live (TTL) of a DNS record is how long a resolver can cache it before it asks again. After a cutover, a client can keep using the old address until its cached record expires. Set the TTLs before you need a failover:

* Set the TTL on the protected A and PTR records to 30 to 60 seconds well in advance. IBM Cloud DNS Services and most external resolvers default to 3600 seconds, which can hold clients on the old address for an hour.
* If you cannot lower the TTLs, for example on a shared zone you do not control, write the expected DNS delay in the recovery runbook so the announced RTO is realistic.
* Before a planned failover, lower the TTL further, to 5 or 10 seconds, some hours ahead of the cutover window. Restore it after failback.
* Some legacy client libraries and Java runtimes cache DNS for the life of the process and ignore the TTL. Restart them in the runbook, or put them behind a service IP that follows DNS.

## Source-IP retention

Where a workload needs its source IP after failover, the *apply source network configuration* mode combines with one of three VPC retention patterns:

* **Same-subnet active/passive pair.** The source and target are in one subnet, so this pattern does not reach another zone or region.
* **Reserved IP with a matching CIDR.** A subnet in the DR VPC has the same CIDR range as the source subnet, and the source IP is reserved for the target interface before failover.
* **`allow_ip_spoofing` on the target interface.** The interface can send from an address that is not assigned to it.

Where the retained CIDR spans regions, control the Transit Gateway route advertisements so that the source CIDR is not announced between regions in steady state. The retained address is assumed only at failover. The mechanics of each pattern are outside the scope of these guides.

OpenText Availability replicates from agent to agent, and the target keeps its own IP during steady-state replication. It therefore does not need the NAT and alias bridge that centralized-appliance products use.

## Replication and recovery mechanics

A job starts with an initial mirror that copies the protected data to the target. After that, the kernel driver streams every new write continuously. Memory and disk queues, optional compression and bandwidth throttling absorb network variation. If the disk queue on the source is exhausted, OpenText Availability disconnects the jobs, reconnects them and, if configured, remirrors.

The target runs throughout, at a source-matched or rightsized profile, because a continuous write stream needs a live agent to receive it. Cross-region snapshots of the target volumes give an extra recovery point inside the DR region.

OpenText's marketing material gives an RPO of seconds and an RTO of minutes; its product guides give no figure for either. This design expects network latency and queue depth to set the RPO. Measure the RPO and the RTO in a drill.

## Failover, test failover, failback, and reverse protection

A live failover reboots the target into the source identity and, in DNS-update mode, repoints DNS. A test failover checks a recovered copy in an isolated network. It does not disrupt the production source or the running job. After the source is restored, reverse protection starts replication from the recovered target back to the source, and failback returns the workload.

An activation key is specific to one server, and services on the source and the target run the job. With an activated licence that is not an On Demand licence, this design expects the DR side to complete a failover without the source side or the console. OpenText does not say so, so test it.

## Sizing and rightsizing

The [Windows](https://download.doubletake.com/_download/Documentation/8.5/8.5.8.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf) and [Linux](https://download.doubletake.com/_download/8.5/8.5.3.0/Docs/Availability/Linux/AvailabilityLinuxUsersGuide.pdf) User's Guides say that the source and target should have at least the same number of processors. They also say that target memory should be within 25 percent (plus or minus) of the source. A target with fewer or slower processors, or much less memory, affects performance for users after failover.

To cut steady-state cost, run the target on a smaller profile during replication, large enough to keep up with the stream, and resize it to a source-matched profile during failover. This is the smaller running form of the Warm pattern. Neither IBM, Red Hat nor the OpenText User's Guides give how much the resize adds to the RTO. Measure it in a drill.

The OpenText [Windows][otw] and [Linux][otl] User's Guides state the sizing requirement as a performance constraint after failover. They do not give the CPU a target needs while it only receives the stream, and they do not say whether OpenText supports a smaller target during replication. A written statement from OpenText settles that question. It matters most for workloads that depend on tier-1 vendor support.

Four checks apply before you adopt the pattern on any platform:

* **Replication keeps up on the small profile.** The load of the workload decides this. Low-churn workloads such as file servers, web servers and light database tiers are the likely fit. A heavy database with a high write rate can saturate a small profile and grow the source's replication queue. Validate the pattern under representative load.
* **OpenText support.** Get the written statement from OpenText on a smaller target during replication.
* **RTO impact.** A DR drill measures the real cost of the resize.
* **End-to-end testing.** A configuration that has not run end to end is not ready for production. The runbook covers source unreachable, target stop, resize, target start, agent ready, OpenText failover, workload health check, and a revert path if the resize fails.

The VPC and ROVS guides give the resize steps for each platform.

## Hybrid sources: connectivity

The sections from here to "Hybrid sources: requirements on the source side" apply to the two hybrid guides. The source can be on-premises VMware vSphere, Hyper-V, KVM, OpenStack, bare metal, or a virtual machine in AWS, Azure or GCP. The agent runs inside the source guest operating system, so the same decisions apply to every source.

The network path carries the agent-to-agent replication from the source environment to the DR region. The table lists the three connectivity options.

| Option | Description | When to choose |
| ------ | ----------- | -------------- |
| **IBM Cloud Direct Link 2.0** | Private, low-latency, high-bandwidth connectivity. For on-premises sources, it ends on a customer router through a physical cross-connect. For VMs in another public cloud, it ends through the IBM Cloud Direct Link partner programme. AWS Direct Connect, Azure ExpressRoute and GCP Cloud Interconnect each have partner offerings (Megaport, Equinix Fabric and others) that interconnect with Direct Link. | Production-scale workloads, sustained continuous replication, sensitivity to RPO. A continuous replication stream uses the link all the time, unlike the scheduled copies of periodic-sync products. |
| **Site-to-site VPN** | An IBM Cloud VPN gateway ends on the source-side VPN gateway: an on-premises firewall, AWS VPN gateway, Azure VPN gateway, GCP Cloud VPN or equivalent. | Smaller scale, proof of concept, or where private connectivity is not yet provisioned. Confirm that the throughput ceiling of the VPN gateway absorbs the peak replication change rate plus the initial mirror bandwidth. |
| **Public IPs and NAT** | The source agent and the target agent reach each other over the public internet through each side's NAT and the DR-side floating IPs. OpenText Availability encrypts the transport when you enable its *Encrypt network data* feature. | Non-production only. Endpoint exposure increases the attack surface compared with private connectivity. |

Size the connectivity to absorb the peak source change rate plus the initial mirror bandwidth. Two controls keep the stream inside the available bandwidth: the three compression tiers of the replication engine, and configurable bandwidth throttling. Scheduled throttling moves the bulk of replication into off-peak windows.

For sources in another cloud, **source-cloud egress charges apply to the replication stream**. AWS, Azure and GCP each charge for bytes that leave the source-cloud region. Continuous replication therefore produces a recurring egress bill, in addition to IBM Cloud ingress and interconnect charges. Include source-cloud egress cost as a major operating expense when you size a cross-cloud design.

### Firewall and encryption across the interconnect

The agent ports are the same as in every architecture; see [Network and encryption requirements](#network-and-encryption-requirements). Across the interconnect, the following apply:

* **Source-environment firewall.** The perimeter firewall, security groups or equivalent must permit the agent ports in both directions between the source guest and the target. On AWS, that means security groups on the source subnet plus the VPC route table. On Azure, it means NSG rules plus User Defined Routes. On GCP, it means VPC firewall rules. On premises, it means the perimeter firewall plus any internal segmentation firewall.
* **IBM Cloud-side firewall.** Security groups and network ACLs on the DR side must permit the agent ports inbound from the source environment, over the chosen connectivity option.
* **Both directions open.** Communication between source and target goes in both directions. OpenText says to configure both incoming and outgoing traffic.

Some paths cross the public internet, through the public-IP option or a VPN over the public internet at some hop. On those paths, enable *Encrypt network data* on each protected source or on its target. This adds application-layer AES-256 encryption on top of any transport encryption.

For sources in another public cloud, enable it even when the inter-cloud link already encrypts the transport. It protects against cloud-provider-managed components in the path.

## Hybrid sources: initial mirror over a constrained link

The initial mirror is the first mirror of a job. It brings the protected file set on the target into byte-for-byte consistency with the source. Later events, such as an automatic disconnect, can cause a remirror.

In a cross-region design it runs over the high-bandwidth IBM Cloud backbone and completes in hours. In a hybrid design it runs over the cross-environment link, which usually has less bandwidth and more latency. For an estate of any size, the initial mirror window becomes a material part of the project schedule.

Three patterns reduce the initial mirror time on hybrid links:

* **Pre-seed the target from a recent backup.** Restore a recent backup of the source onto the target's data volume before you create the job. The agent then runs a checksum-difference initial mirror and sends only the bytes that changed since the pre-seed point. This is the most effective pattern when the source already has restorable backups.
* **Pre-seed the target from a one-time bulk image transfer.** If the source has no restorable backups, a one-time image transfer into the target before job creation is expected to give the same checksum-difference benefit. OpenText does not describe this case, so test it first. When the over-the-wire path is impractical for the volume, the transfer can use a shipped offline medium, the IBM Cloud Mass Data Migration appliance.
* **Scheduled bandwidth throttling.** If pre-seeding is not possible, use OpenText bandwidth throttling to push the initial mirror into off-peak windows, so that it does not displace production traffic. RPO during the initial mirror is longer than the steady-state RPO. Write the temporary RPO in the project schedule.

During the initial mirror, the source stays online and serves production traffic. The continuous replication driver captures and queues the writes that happen during the mirror.

## Hybrid sources: replication behaviour on a hybrid link

Continuous replication, queueing, compression, bandwidth control and target-side snapshots work as described in [Replication and recovery mechanics](#replication-and-recovery-mechanics). Two behaviours are specific to hybrid links:

* **An outage of the link.** If the link fails completely, the source agent keeps capturing writes and fills its memory and disk queues up to their configured caps. When the link returns, the source sends the queued data to the target. If the queues fill first, the job disconnects. It then reconnects and, if configured, remirrors to bring the target back into sync. No source data is lost, but nothing reaches the target, so the effective RPO grows to the length of the outage. The disk queue cap is a key sizing parameter. It must hold enough write volume for the longest credible outage, or the outage forces a remirror. On a source with bursty writes, this can mean a large source-side disk allocation for the OpenText queue.
* **Sustained saturation of the link.** When the link runs saturated, the source-side queue grows and the state applied on the target falls behind the state committed on the source. The effective RPO is how far the target is behind, and it grows with the queue. Validate the link against the sustained write rate of the workload, not the average rate.

The agent on the source uses source CPU, plus memory for the queue. On a source that already runs at high utilisation, this competes with production capacity. Include the agent and the queue disk in source-side sizing. The disk queue cap is sized for the longest credible outage, which on a hybrid link can be hours.

## Hybrid sources: source environment cardinality

Cardinality is how many source environments recover into one DR environment.

The source side can be a single site, or a mix of on-premises sites, cloud accounts or both. The number of source environments that recover into one DR environment is a sizing input.

| Cardinality | Trade-offs |
| ----------- | ---------- |
| **One source environment to one DR environment** | The DR environment is sized to host the workloads of one source. This suits a proof of concept and single-tenant designs. |
| **Many source environments to one DR environment (consolidation)** | Several on-premises data centres, mixed hypervisors and source-cloud accounts recover into one IBM Cloud DR landing zone. The DR-region cost per protected workload is lower. Capacity planning covers either the worst-case concurrent failover, where all source environments fail together, or a staggered failover plan in the runbooks with explicit sequencing. Job names keep the source environments logically separate, so that each runbook names the source that a failover applies to. A Full Server job does not support many source servers on one target. |

One Replication Console can manage all source environments. That means less operational work, but one credential boundary across every source. A console per source environment gives clearer credential boundaries and more operational work.

## Hybrid sources: requirements on the source side

A source qualifies when it is a virtual machine or a bare-metal server with a reachable guest file system. The guest, Linux or Windows, must be in the OpenText supported OS list. vSphere VMs, Hyper-V VMs, OpenStack instances, AWS EC2, Azure VMs, GCP VMs and bare-metal servers all qualify. OpenText requires static IP addressing. A Windows server that only supports DHCP, such as an Azure VM, cannot be reversed with a Full Server job.

OS support depends on the agent and the guest OS, not on where the guest runs. For Full Server jobs, source and target must meet the [operating system match](#supported-workloads-and-operating-systems). The hypervisor of the source does not affect that match.

The source side needs the following:

* The agent is installed in each protected source guest. Reverse protection needs the same OpenText Availability version on source and target.
* The kernel-mode driver loads into the running kernel of the source guest. Where external automation drives kernel updates, such as configuration management or vendor-managed cloud images, add a check of the new kernel against the versions that OpenText supports to the kernel-upgrade approval gate, so that a kernel update does not break the protection job unnoticed.
* The firewall rules in [Firewall and encryption across the interconnect](#firewall-and-encryption-across-the-interconnect) are in place, for the whole life of the protection. Where a change board approves firewall changes, write the agent port list and the source-to-target IP relationship in the runbook, so that a later change does not silently break the job.
* Cross-environment connectivity is sufficient for the chosen replication rate and the initial mirror window.
* NTP runs inside each source guest, so that the clocks of source and target stay within a few minutes of each other. Sources in several sites or cloud accounts can use different NTP sources, so check each guest before you add it to a job.
* For source-IP retention, the route advertisements from the source environment to IBM Cloud leave out the retained CIDRs in steady state. The retained CIDRs become routable on the DR side only at failover. The principle is the same as the Transit Gateway filter between two regions. The enforcement point moves to the boundary between the source environment and IBM Cloud. For Direct Link, that means BGP export filters at the customer router or the cloud-partner attachment. For VPN, it means selector or routing-table scoping on the IBM Cloud VPN gateway.

The link is part of the data path, so its health is a DR concern. A degraded link grows the source-side queue and worsens the effective RPO.

## When not to use OpenText Availability

Choose a different approach when:

* The RPO and RTO of the workload are relaxed (tier-2 or tier-3). Native snapshots or backup are simpler and cost less for routine recovery.
* The DR target must be powered off or use no compute in steady state. Continuous replication needs a running target with the agent installed, so the switched-off form of Warm, Pilot Light and Cold are out of scope.
* The guest operating system is not on the supported list, or the target cannot run the agent.
* The workload cannot run an agent in the guest, such as a managed database service, a container runtime or a sealed appliance VM. Use platform-native protection instead.

Each guide adds the cases that are specific to its platform.

## Considerations and limitations

* **Agent in every guest.** OpenText Availability needs an agent inside each protected guest.
* **No IBM Cloud catalog tile.** OpenText licenses the product directly, and OpenText provides product support, not IBM Cloud Support. IBM Cloud Support covers the underlying infrastructure on which the source and target run.
* **Platform services stay outside the product.** OpenText Availability protects application workloads. It does not protect the platform services that those workloads need. Directory, name resolution, certificate authorities, time sources, monitoring endpoints, and application dependencies such as licence servers or key-management services are provisioned in the DR region, or replicated to it, as part of the DR foundation.

## Related products

OpenText Migrate is a companion product that uses the same agent, console and replication engine. It is licensed by term for one-time workload migrations. One possible sequence is to use OpenText Migrate to land an estate in IBM Cloud, and then OpenText Availability for ongoing DR protection of the migrated workloads. The workflow and licence type differ.

OpenText Recover is a managed disaster-recovery service that OpenText operates. These guides cover customer-operated DR and leave OpenText Recover out of scope.

!!! note
    OpenText's documentation does not confirm that OpenText Recover is a managed service. The partial evidence is marketing material for the older name, Carbonite Recover. Its [2022 data sheet](https://prod-cms.carbonite.com/globalassets/resource-media/datasheet/pdf-files/carbonite_recover_ds.pdf) says that "Carbonite handles all infrastructure and maintenance." A [2020 Carbonite guide](https://prod-cms.carbonite.com/globalassets/resource-media/whitepaper/pdf-files/carbonite_recover_draas-features-and-functionality_guide.pdf) sells the managed service as "an add-on to Carbonite Recover software fees".

## Design requirements

The design decisions this overview states, each with its reason. Each architecture guide adds its own table for what differs in that scenario.

### Network

The table lists the design requirements for the network.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-NET-REQD-001` | Use the network failover mode *retain target network configuration with DNS update* for every topology except a same-subnet active/passive pair. | • IBM Cloud subnets are zone-scoped.<br>• An IP from one subnet cannot be presented on an interface in another. | Clients reconnect by hostname. Anything that hardcodes the source IP is updated separately. |
| `OTA-NET-REQD-002` | Give every target server a static IP. | • The agent requires a static IP on the target. | DHCP-assigned target addressing is not used. |
| `OTA-NET-REQD-003` | Enable AES-256 encryption of the replication stream where it crosses the public internet or a shared interconnect, or where regulation requires demonstrable in-transit encryption. | • Encryption is not enabled by default.<br>• It is configured per server, and enabling it on either end of a job encrypts that job's data on the wire. | Set on each server in the job's path. |

### Target servers

The table lists the design requirements for target servers.

| Requirement ID | Design requirement | Justification | Implication |
| -------------- | ------------------ | ------------- | ----------- |
| `OTA-TGT-REQD-001` | Run every target as a live server for as long as the job protects it. | • A continuous write stream needs a live agent to receive it.<br>• A stopped target cannot apply the stream. | The target is a running server with its compute cost. The switched-off form of Warm, Pilot Light and Cold are out of scope. |
| `OTA-TGT-REQD-002` | Pre-provision each target and protect it with a Full Server job. | • The Full Server to Hyper-V and Full Server to ESX job types need hypervisor access at the target.<br>• Those job types do not apply to VPC VSI or KubeVirt targets. | The operator builds and maintains each target. |
| `OTA-TGT-REQD-003` | Match the source operating system on the target for Full Server jobs: the same Windows version, or the same Linux distribution and major version. | • Full Server jobs require the same operating system on source and target. | Each target is built from the source's OS. |
| `OTA-TGT-REQD-004` | Size the target after failover to match or exceed the source CPU and to within plus or minus 25 percent of source memory. | • The [Windows](https://download.doubletake.com/_download/Documentation/8.5/8.5.8.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf) and [Linux](https://download.doubletake.com/_download/8.5/8.5.3.0/Docs/Availability/Linux/AvailabilityLinuxUsersGuide.pdf) User's Guides say the target should have at least as many processors, and memory within 25 percent, of the source.<br>• A smaller target affects performance for users after failover. | The target may run smaller during replication and be resized at failover. The resize adds to the RTO, and OpenText's support position for the version is confirmed first. |

## Next steps

* Read the guide for your combination of source and target, linked under [The four architectures](#the-four-architectures).
* [Designing resilience for IBM Cloud VPC virtual servers](https://cloud.ibm.com/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design)

## References

* [OpenText Availability for Windows User's Guide][otw]
* [OpenText Availability for Linux User's Guide][otl]
* [OpenText Availability and OpenText Migrate PowerShell Scripting Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/PowerShell/PowerShellScriptingGuide.pdf)
* [OpenText Availability and OpenText Migrate Reference Guide](https://download.doubletake.com/_download/Documentation/8.5/8.5.12.0/Reference/ReferenceGuide.pdf)
* [Backup for VPC](https://cloud.ibm.com/docs/vpc?topic=vpc-backup-service-about)

[otw]: https://download.doubletake.com/_download/Documentation/8.5/8.5.8.0/Availability/Windows/AvailabilityWindowsUsersGuide.pdf
[otl]: https://download.doubletake.com/_download/8.5/8.5.3.0/Docs/Availability/Linux/AvailabilityLinuxUsersGuide.pdf

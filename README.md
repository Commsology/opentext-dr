# OpenText Availability on IBM Cloud

Disaster recovery guides for OpenText Availability on IBM Cloud. There are four guides, and an overview that helps you choose between them:

- IBM Cloud Virtual Servers for VPC, replicating from one region to another.
- IBM Cloud Virtual Servers for VPC, replicating from on premises or another cloud.
- Red Hat OpenShift Virtualization on IBM Cloud, replicating from one region to another.
- Red Hat OpenShift Virtualization on IBM Cloud, replicating from on premises or another cloud.

Each guide covers the replication design, the network, failover and failback, sizing and the limits of the design. Each has a diagram.

commsology publishes these guides. This is not an IBM product and not an OpenText product. IBM, Red Hat and OpenText did not write or review the guides, and none of them endorses or supports them.

## Status

The guides describe designs. They have not been built or tested.

The OpenText statements were checked against the OpenText Availability User's Guides for Windows and Linux, version 8.5.7. Statements that those do not cover were searched for in other material, including the version 8.5.12 User's, Reference, PowerShell Scripting, and Installation, Licensing, and Activation Guides. The other sources are IBM Cloud documentation and some Microsoft and KubeVirt pages.

Where a page says so, a statement rests on OpenText marketing material or on the design's own reasoning. Some statements about the platforms have not been checked against vendor documentation.

Three statements are marked as unconfirmed:

- OpenText Recover is a managed service.
- The target sends a gratuitous ARP at failover.
- The agent can be installed from a disk image or through cloud-init.

Check the design against the current OpenText, IBM Cloud and Red Hat documentation before you use it.

## Requirements

The guides are plain Markdown files. Any Markdown viewer reads them. The diagrams are SVG files that you can open in a browser or in draw.io.

To use the designs you need an OpenText Availability licence from OpenText or an OpenText partner. This repository contains no OpenText software and no licence file.

## Read the guides

Start with `dr-opentext-availability/opentext-availability-overview.md`. The same pages, formatted for reading, are at https://www.commsology.com/dr/opentext.

## Contributions

This repository is published from a private source. Pull requests are not accepted, because the next publish would overwrite them. For contact, use the site at https://www.commsology.com.

## Licence

Apache License 2.0. See `LICENSE`.

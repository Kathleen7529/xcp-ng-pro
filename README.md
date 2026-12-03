<h1 align="center">Xcp Ng Pro - Virtualisation Management Console for Windows 10/11</h1>

<p align="center"><i>Xcp Ng Pro is a Windows desktop application for administering XenServer and XCP-ng hosts, pools, and storage from a single console. It is aimed at virtualisation administrators and lab operators who run small to mid-sized hypervisor environments and prefer a native client over a browser tab.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7e57c2?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Xcp Ng Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://kathleen7529.github.io/xcp-ng-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Xcp Ng Pro

Xcp Ng Pro is a virtualisation management platform for XenServer and the open source XCP-ng hypervisor, built and distributed by the XCP-ng project community as a Windows desktop client. Unlike command-line tools such as xe or browser-only consoles, it puts host inventory, pool topology, VM lifecycle, and storage repositories into one native window that stays responsive while you work. Where vendor-locked management stacks tie you to a specific edition, this client speaks the same API across both XenServer and XCP-ng hosts in a mixed fleet.

The program was built for the practical side of running a hypervisor lab or a small production cluster: importing and exporting VMs, moving a running guest between hosts, attaching shared storage, and keeping an eye on pool membership. It sits alongside your console tools rather than replacing them, reading from the same management API, so a change you make in the client shows up when you run xe on the host. Configuration and connection profiles are stored locally on Windows, which makes it easy to switch between a home lab box and an office pool.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | Dual-core x64, 2.0 GHz | Quad-core x64, 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | 1 Gbps NIC, OpenGL 2.0 capable GPU | 10 Gbps NIC, dedicated GPU |
| Storage | 500 MB free disk space | 2 GB free on SSD |
| Hypervisor | XCP-ng 8.x or XenServer 7.x host on the same network | XCP-ng 8.2 pool with shared NFS or iSCSI storage |

## What It Does

* Connects to XenServer and XCP-ng hosts over their management API and lists every VM, template, and network it finds.
* Groups hosts into resource pools and shows pool membership, master election, and per-host capacity in one tree.
* Migrates a running VM from one pool member to another without shutting the guest down, provided shared storage is in place.
* Creates, attaches, and detaches storage repositories across a pool so new disks become available to every host at once.
* Imports OVA and XVA appliances into a pool and exports existing VMs back out to files on the Windows machine.
* Starts, stops, suspends, and snapshots VMs from a right-click menu, with the task queue showing progress as each job completes.
* Displays host CPU, memory, and network counters in a live view so you can spot a host under pressure before it affects guests.

## Why It's Useful

If you have ever tried to manage a XenServer host from the shell while a VM is misbehaving, you know the friction: you type xe commands, wait for output, and hope you typed the UUID correctly. Xcp Ng Pro gives you a list you can click, so the same stop or migrate action takes two seconds and you can see the result in a task pane instead of parsing text.

Live migration is the task that sells it. Moving a running guest between hosts is exactly the kind of operation that is easy to get wrong by hand, and one bad flag can leave a VM paused. The client handles the checks (shared storage present, hosts in the same pool, enough memory on the target) before it starts, so you find out about a blocker up front rather than halfway through.

Storage administration is the other place it earns its keep. Attaching a new NFS repository to a pool usually means running the same command on every host and keeping the UUIDs straight. Here you add it once at the pool level and the client fans it out, then shows you the resulting repository in the storage view so you can confirm every host sees it.

## Getting Started

1. Download the installer from the releases page and run it, accepting the default install path on your system drive.
2. Launch Xcp Ng Pro from the Start menu and choose Add Server on the welcome screen.
3. Enter the management IP or hostname of your XCP-ng or XenServer host, plus a user with pool-admin rights, and tick Save credentials if you want the profile remembered.
4. Click Connect and wait for the host tree to populate. If the host is a pool master, the other members appear underneath it automatically.
5. Select any VM in the tree and press the Start button in the toolbar to confirm you can issue commands, then check the Tasks pane for the completed job.

## Common Tasks

**Migrate a running VM to another host.** Right-click the VM, choose Migrate, pick the target host from the pool list, and confirm. The client checks shared storage and memory headroom before starting the transfer.

**Add a shared storage repository to a pool.** Open the pool node, click Storage, then Add Repository, and choose NFS or iSCSI with the server address and export path. The repository is attached to every member host and appears in the storage list.

**Import an OVA appliance.** Go to File > Import Appliance, browse to the OVA on your Windows disk, pick the destination pool and storage, and press Import. Progress shows in the task queue until the new VM is registered.

**Snapshot a VM before an upgrade.** Select the VM, click Snapshot in the toolbar, give it a name that includes the date, and confirm. The snapshot appears under the VM's snapshot tab and can be reverted from the same menu.

## FAQ

### Can Xcp Ng Pro manage a mixed pool of XenServer and XCP-ng hosts?

It can connect to both types from the same client, but a single resource pool must be homogeneous. Use separate pools per hypervisor family and manage them side by side in the host tree.

### Does live migration require shared storage?

Yes. The client will attempt a storage-assisted migration only when the VM's disks live on a repository visible to both source and target hosts. Without shared storage it offers a cold migration instead.

### Where are my saved server credentials stored?

Connection profiles and saved credentials are kept in the Windows credential store and the application's local settings folder. They are per-user and are not synced to any cloud service.

### Can I run the client against a host on a different subnet?

As long as the management interface is reachable over TCP from your Windows machine, the subnet does not matter. You may need to allow the management port through any firewall between the two networks.

## Notes

XCP-ng and XenServer are trademarks of their respective owners, and Xcp Ng Pro is an independent client not affiliated with Citrix. The XCP-ng project maintains the hypervisor; this Windows application is a separate management front end for it.
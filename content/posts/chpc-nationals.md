+++
date = '2026-12-21T16:33:55+02:00'
draft = true
title = ''
categories = ["High-Performance Computing"]
tags = ["hpc", "unix", "sysadmin"]
cover = ""
feature=true
+++
<br />

We represented the University of Pretoria as team UPTime at the 2026 national CHPC Student Cluster Competition, where we placed second among the top 10 universities in South Africa, and I received the Most Promising Student award. Here's what it took, what broke, and what I learned along the way.

## Competition Prerequisites 

Before we dive right in, we need to understand what the CHPC Student Cluster Competition (CHPC SCC) is all about. This competition tries filter for the best students who are able to practically develop and system administrate High-Performance Compute (HPC) Clusters for real world benchmarks and simulations for example, HPL & HPCG (synthetic benchmarks) as well as WRF (weather simulation).

Teams of 4 across 20 universities during the selection round are given access to virtual clusters via Openstack and fight for their place to be part of the top 10 who progress to the national round. The national round provides real physical enterprise HPE hardware comprising of 3 nodes (valued around R1 million per team) in which we were responsible for configuring and managing for a week.

### National rounds preprations

Preparation for nationals started before we touched any hardware. We had to choose our own CPUs, RAM and networking. 

The exact cluster specification for each team was ordered from HPE. A month before the finals, we received OpenStack (Sebowa) credentials, bootstrapped a virtual cluster network with Terraform and Ansible, documented how we built it, and ran red team vs. blue team attacks on the virtual cluster. The project documentation as well as the repository is viewable [with this link](https://chpc-tech-eval.github.io/purple-teama-scc26/).

### Choosing our hardware

We originally had **R650,000** to design a three-node cluster as well as a prescribed spreadsheet of allowed components, and our final design used R649,729.90 of it.

**CPUs**: Each node got one AMD EPYC 9135 (16 cores, 3.65 GHz, Zen 5 with AVX-512). That gave us 48 cores with a theoretical peak of about 5.6 TFLOPS. We chose single-socket nodes so our limited memory budget wasn't spread across twice as many sockets. Dual-socket nodes offered a higher theoretical peak, but with so few DIMMs, the extra cores would have been starved of memory bandwidth.

**Memory**: Our biggest compromise. Each compute node originally had 64GB DDR5 DIMMs across 4 of its 12 memory channels (16GB x 4), and the head node had 32 GB across 2 (16GB x 2). Originally we designed the headnode to only have one 16GB slot, but we were informed that this configuration will fail to POST. Regardless, this kept us within budget, but theoretically bottlenecks memory bandwidth that matters for workloads like HPCG and WRF. We would have loved to  fill more channels with smaller DIMMs (e.g. 8GB x  8) but 16GB was the minimum allowabled.

**Network**: Instead of buying a switch, we cabled each compute node directly to the head node over 10 GbE SFP+ copper cables. This saved money, but traffic between compute nodes has to pass through the head as well as slightly complicating network configuration. 

**Storage and boot**: The compute nodes were originally were designed to network boot via PXE from the head node's 600 GB SAS HDD.

The full list of components can be viewed in this [spreadsheet]()

### The Big Budget Turnaround 

Ironically, budget changes usually come with budget cuts, but in our case the CHPC body informed everyone competing at the nationals that we were given an increased budget that automatically doubles everyone's memory across all nodes as well as leaving more room for storage drives in every node, removing the need for PXE boot. At the end we were left with 128GB on each compute node and 64GB on our head node.

## National Rounds Setup

### Hardware Setup

As the national rounds started we got to unpack three heavy nodes out of their boxes. The nodes arrived as factory integrated servers, meaning that HPE shipped the nodes with the internal components already assembled. Our only hardware set up role as a team was to wire the nodes into a mesh topology using the SFP+ cables as well as pluggin in the power supplies (800W x2 + 500W).

We had a single monitor, keyboard and mouse as management peripherals. 

### Firmware Setup

We took chances to configure the iLO firmware of the nodes. iLO is a UEFI or BIOS equivilent for HPE hardware management. 

We enabled a global configuration for HPC within iLO to optimize the clusters for maximum compute. This allows for maximum cooling, higher peak frequencies as well as higher memory bandwidth. We also enabled RAID 0 on all the nodes because we had double drives on each nodes thanks to the budget increase. RAID 0 allowed easier management of the drives as one logical partition to the Operating System we were to install. We optimized for easier management and peak performance rather than redundancy. 

###  Software Setup

We went with Rocky Linux 9.x for a balance of stability and its latest features. We took turns configuring Rocky Linux on each node using a bootable Ventoy USB thumb drive. Reflecting back, installing Rocky Linux could have been automated through copying the same OS image across all the nodes.

Our team leader had prepared a GitHub repository that uses Ansible playbook rules that automates installing and configuring software — e.g. `lmod`, software libraries and custom AMD specific compilers. These deployments were tested beforehand by them in virtual machines before we used them on our physical clusters.

In order to successfully achieve writing a kernel module, I needed to pick an operating system kernel to target. I went with FreeBSD because it's an operating system I hold dearly in my heart. I spun up a FreeBSD 15.1 virtual machine using [quickemu](https://github.com/quickemu-project/quickemu), which automates installing and configuring the qemu hyper-visor using a single command (very underrated).

The prerequisites for kernel development are obviously the base development tools such as the FreeBSD `clang` compiler and FreeBSD `make` tool.

Notice in the [Makefile](#makefile) does not seem to appear basic gnu/unix syntax. The FreeBSD organization has their own makefile syntax that is able to bind your source code to the operating system's source as simple as possible. 

The line, `.include <bsd.kmod.mk>`, under the Makefile is a rule to bind the source code with the operating system's build rules to produce a `.ko` loadable kernel module. In order for this operation to successfully compile my kernel module, I needed the full FreeBSD source code under `/usr/src`. I resolved this by cloning the source code from `https://git.freebsd.org/src.git` inside that directory.

### What does it Do?

To keep this article short a relatively high level overview will be provided.

This kernel module simply adds event handlers to detect and display a message when it is loaded using:

```sh
~ $ sudo kldload ./module_sysctl.ko
Module loaded
```

and unloaded using:

```sh
~ $ sudo kldunload module_sysctl
Module unloaded
```

It is also able to display a message when it is queried via:
```sh
~ $ sysctl kern.module_message
Hey im 111nation! This is my kernel module!
```

This code taps into FreeBSD's `sysctl` kernel subsystem. `sysctl` manages stuff like kernel parameters. We use `SYSCTL_STRING` to register our message into this subsystem. This allows the `sysctl` CLI tool to have access this string. We then use a large struct to define events which allow our module to do something when we `MOD_LOAD` and `MOD_UNLOAD`.

Towards the end the `DECLARE_MODULE` macro is used to register `module_sysctl` as a valid kernel module.

## Conclusion

I wish I could talk more about kernel modules, but I am still learning and I do not want to provide you an AI answer! I plan to continue writing a series on kernel development!

## Source Code

### Main Module
{{< alert type="note" title="Disclaimer" >}}
The code was originally generated using Gemini and additional modifications have been done on top. My goal was to actually understand what was given to me, and I used it as a tool to introduce me to kernel development. 
{{</ alert >}}

This is the source code for `module_sysctl.c`

```c
#include <sys/param.h>
#include <sys/module.h>
#include <sys/kernel.h>
#include <sys/systm.h>
#include <sys/sysctl.h>

static char msg[128] = "Hey im 111nation! This is my kernel module!";

SYSCTL_STRING(_kern, OID_AUTO, module_message, CTLFLAG_RW,
		msg, sizeof(msg), "This is a kernel string from module_sysctl!");

static int
module_sysctl_modevent(module_t mod, int type, void *data)
{
    switch (type) {
    case MOD_LOAD:
        uprintf("Module loaded\n");
        break;
    case MOD_UNLOAD:
        uprintf("Module unloaded\n");
        break;
    default:
        return (EOPNOTSUPP);
    }
    return (0);
}

static moduledata_t module_sysctl_conf = {
    "module_sysctl",
	module_sysctl_modevent,
    NULL
};

DECLARE_MODULE(module_sysctl, module_sysctl_conf, SI_SUB_DRIVERS, SI_ORDER_MIDDLE);
```

### Makefile

This is the source code to compile and link the source code `module_sysctl.c` into a loadable kernel module `module_sysctl.ko`

```Makefile
KMOD=  module_sysctl
SRCS=  module_sysctl.c

.include <bsd.kmod.mk>
```

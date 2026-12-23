+++
date = '2026-12-21T16:33:55+02:00'
draft = true
title = ''
categories = ["High-Performance Computing"]
tags = ["hpc", "unix", "sysadmin"]
cover = "Zero to HPC – "
feature=true
+++
<br />

We represented the University of Pretoria as team UPTime at the 2026 national CHPC Student Cluster Competition, where we placed second among the top 10 universities in South Africa, and I received the Most Promising Student award. Here's what it took, what broke, and what I learned along the way.

## Competition Prerequisites 

Before we dive right in, we need to understand what the CHPC Student Cluster Competition (CHPC SCC) is all about. This competition tries filter for the best students who are able to practically develop and system administrate High-Performance Compute (HPC) Clusters for real world benchmarks and simulations for example, HPL & HPCG (synthetic benchmarks) as well as WRF (weather simulation).

Teams of 4 across 20 universities during the selection round are given access to virtual clusters via Openstack and fight for their place to be part of the top 10 who progress to the national round. The national round provides real physical enterprise HPE hardware comprising of 3 nodes (valued around ±R1 million per team) in which we were responsible for configuring and managing for a week.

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

We enabled a global configuration for HPC within iLO to optimize the clusters for maximum compute. This allows for maximum cooling, higher peak frequencies as well as higher memory bandwidth. We also enabled **RAID 0** on all the nodes because we had double drives on each nodes thanks to the budget increase. **RAID 0** allowed easier management of the drives as one logical partition to the Operating System, preventing managing partitions. We optimized for easier management and peak performance rather than redundancy. 

###  Software Setup

We went with Rocky Linux 9.x for a balance of stability and its latest features. We took turns configuring Rocky Linux on each node using a bootable Ventoy USB thumb drive. Reflecting back, installing Rocky Linux could have been automated through copying the same OS image across all the nodes.

Our team leader had prepared a GitHub repository that uses Ansible playbook rules that automates installing and configuring software — e.g. `lmod`, kubernetes, software libraries, custom AMD specific compilers and installing our benchmarks. These deployments were tested beforehand by them in virtual machines before we used them on our physical clusters.

Using a repository automated system administration as well as allows reproducibility of our software stack. Leaving all effort on benchmark optimization. 

## Network Setup

> [!NOTE] This is where we ran to our most critical issue

Relying on a single monitor, mouse and keyboard across 4 people is tedious. We decided to set up OpenSSH servers across all the nodes using password authentication with blocked root login. In production it wiser to use passwordless public-private key logins.

When setting up SSH we realized that the venue wifi that our workstations were connected to is on a different network to the private uplink network of the cluster and only my laptop had an ethernet port to connect directly to the nodes. To make matters worse VPNs were banned during the competition to prevent unfair remote access.

To solve this issue, my laptop was connected to the head node via Ethernet and there after we set up an SSH server under a temporary user on my laptop and my teammates SSHed into my laptop via my laptop hotspot. My laptop became an SSH jump host (bastion). This was the network configuration for the first two to three days of the competition until the VPN ban was lifted out of frustration. We used ZeroTier for its simple VPN management. 

## Benchmarks

There were multiple benchmarks that were assigned to be completed during the national rounds, all the benchmarks can be viewed [in this repository](https://github.com/chpc-tech-eval/scc-nationals26).

I was in charge with the ECSim benchmark as well as the MATLAB benchmark challenge. I also overlooked HPCG's benchmark results.

### ECSim

### MATLAB

The MATLAB challenge required us to simulate the position of `x` amount of satellites in the night sky over the South African Large Telescope (SALT) over the Karoo desert to determine if they will obstruct the operation of the telescope. The full challenge can be viewed [here]().

My role in the MATLAB challenge was to take the given  MATLAB source code and rewrite it and optimize it for parallel compute and simulation efficiency. Simulation scores were graded on the satellites throughput output – the amount of satellites processed per second – the higher the throughput the better the parallel computation and efficiency is.

#### Prerequisites 

The MATLAB suite needed to be installed across every node. Unfortunately, MATHWORKS does not provide open source code to compile MATLAB from source to tailor for our cluster's libraries and architecture for more efficient compute.

The CHPC team provided a MATHWORKS parallel compute trail in order to license MATLAB for multi-socket and multi-node compute. In order to license every node, an ssh command below is used to allow X11 fowarding for GUI authentication over the network:

```bash
# Default ssh X11 fowarding
ssh -X <user>@<server ip>

# Alternative ssh X11 fowarding (more responsive)
ssh -Y -C <user>@<server ip>
```

I ran into an issue authenticating the nodes, but this was resolved by updating MATLAB on the nodes from **R2026a** to **R2026b** because the license was binded to **R2026b**.

#### Benchmarking

Before running any simulations, we needed to optimize the given source code for parallel compute and remove any redundancy.

(Example of source code (annexure) & explanation of changes)

After all relevant modifications where done, the following simulations were achieved. A custom bash script was written to schedule a baseline run, parallel run and create visuals using python `matplotlib` library to create the visualization of the satellites. 

* **xxx satellites/sec (baseline):** Single-node run on one core with no source code modifications. 100,000 satelites.

* **xxxx satellites/sec:** Single-node run 16 workers with source code modification. 100,000 satellites.

* **xxxx satellites/sec:** Multi-node run with 48 workers via MATLAB MJS server with source code modifications. 100,000 satelites.

* **xxxx satellites/sec (final):** Multi-node run with 48 workers via MATLAB MJS server with source code modifications. 5,000,000 satelites.

[Captioned visualization of 100,000 satellites]

Simulation results can be viewed [here]().
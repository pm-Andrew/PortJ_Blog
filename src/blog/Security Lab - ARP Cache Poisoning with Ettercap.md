---
title: "Security Lab - ARP Cache Poisoning with Ettercap"
pubDate: 2026-12-12
description: "A lab exploring ARP cache poisoning with Ettercap across three VirtualBox VMs (Kali, Ubuntu, pfSense), using Wireshark to capture the attack."
author: "Andrew Sabourin"
image:
  src: "../assets/lab-1/ettercap.png"
  alt: "Ettercap GUI"
tags: ["Networking", "Cybersecurity", "HomeLab", "VirtualBox", "ARP Cache Poisoning", "Ettercap", "Wireshark"]
---

# Adversary-in-the-Middle: ARP Cache Poisoning

For this project I want to explore **Adversary-in-the-Middle(AITM): ARP Cache Poisoning**, since ARP (Address Resolution Protocol) doesn't require authentication and that missing authentication is what allows AITM attacks to work through ARP cache poisoning. MITRE | ATT&CK defines it as:

> "_Adversaries may poison Address Resolution Protocol (ARP) caches to position themselves between the communication of two or more networked devices. This activity may be used to enable follow-on behaviors such as [Network Sniffing](https://attack.mitre.org/techniques/T1040) or [Transmitted Data Manipulation](https://attack.mitre.org/techniques/T1565/002)._"

## Plan

I plan to implement an AITM ARP cache poisoning attack with [_Ettercap_](https://www.ettercap-project.org/#), a suite for AITM attacks and live connection sniff. Most of the action is going to be between three VirtualBox VMs and with Wireshark capturing packets in the background.

### Tools and Software

- ettercap
- nmap
- Wireshark
- VirtualBox

### VM Setup

This is how I set up my VMs, you don't need to match these exactly, but each VM must meet its OS's minimum RAM, disk space, and CPU requirements.

VirtualBox setup includes:

- Ubuntu Desktop as the Victim Machine
  - 2 vCPU, 4GB RAM, 25GB disk
  - _Network:_ Internal Network
- pfSense Router as the Victim Gateway
  - 2 vCPU, 1GB RAM, 8GB disk
  - _Network:_ 2 Adapters
    - **Adapter 1** NAT
    - **Adapter 2** Internal Network
- Kali Linux as the Attacker Machine
  - 4 vCPU, 4GB RAM, 50GB disk
  - _Network:_ Internal Network

> All VMs need to be on the same network

### Commands and Scripts

- `ip addr`
- `arp -a` Needs to install `net-tools` on Ubuntu Desktop
- `nmap -sn [sub-net]`

### Predictions : Outcomes and Observations

- **Outcome:** The Kali VM poisons the ARP caches of the Ubuntu VM and the pfSense router, so traffic between them passes through Kali (an AITM attack).

- **Observations:** I hope to capture the packets while the attack is happening, using Wireshark.

### Running the Lab

1. Start the three boxes
   1. pfSense Router - `pfRouter` (don't really need GUI)
   2. Kali VM - `kali`
   3. Ubuntu - `desktopUbuntu`

Once all three are up and running log in to the Kali and Ubuntu boxes.
**Kali:** start up the terminal, Wireshark, and Mousepad (txt file).

![Kali setup showing terminal and Wireshark](../assets/lab-1/kali_Step1.png)

> Left Mousepad, with terminal overlapping Wireshark

In the terminal, run `ip addr` grab the MAC and IP of `eth0` (`link/ether` and `inet`) and note them in Mousepad.

**Ubuntu:** start up the terminal
In the terminal, run `ip addr` note IP and MAC.
Then run `arp -a` to check the ARP cache and confirm it has an entry for pfSense.

![Ubuntu terminal](../assets/lab-1/deskUbun_Step1.png)

> Ubuntu terminal

> **Note:** `net-tools` needs to be installed for `arp -a` on Ubuntu Desktop. Pay attention to pfSense's MAC and IP.

#### **Recon** - `nmap`

You now have what you need to run `nmap` from the `ip addr` output. If the gateway isn't obvious, it usually ends in `.1.1` or `.0.1`; `ip addr` also gives you the subnet. In this case, the subnet is `192.168.1.0/24`. The steps below could also be done in the opposite order.

**Kali**

- `nmap -sn [Subnet CIDR]` — confirm victim and pfSense visible
- `arp -a` — grab/confirm MACs

![Kali desktop](../assets/lab-1/kali_Step2.png)

> Mousepad capturing output from terminal.

> **Tip:** I've been copying and pasting command outputs in a Mousepad `.txt` file, this just helps with keeping track of IPs and MAC, and the ability to edit the text how I see fit.

#### The Attack

**ettercap - GUI**

![Ettercap startup page](../assets/lab-1/ettercap.png)

> _ettercap_ startup page

> **Ettercap:** Ettercap is a comprehensive suite for AITM attacks and live connection sniffing. It features sniffing of live connections, content filtering on the fly and many other interesting tricks. It supports active and passive dissection of many protocols and includes many features for network and host analysis.

> **Important:** Start a Wireshark Capture

Start up ettercap, no need to change setup - just click the _check_ to start, it's top-right next to the three vertical dots.

1. Click the magnify search button, a small terminal will pop-up, wait until it locates _2 Hosts_.

2. Now, click the server button to the right of the magnifying glass, click an IP, and assign it as Target 1 using Add to Target 1, do the same for the other IP. These are the IPs for the router and desktop boxes.

![Captured hosts in Ettercap with packets captured in Wireshark](../assets/lab-1/etter_ATTCK.png)

> Captured hosts on _ettercap_ with packets captured on Wireshark

3. Once targets are assigned, stop the current Wireshark capture, save it, and start a new capture, since _ettercap_ is now sending out ARP packets that will show up in Wireshark.
4. Now, click the global button for a dropdown of AITM attacks, pick ARP poisoning, once at the option window just click 'OK' and watch Wireshark light up. Congrats, an ARP cache poisoning AITM attack has been executed.

![Ettercap global button dropdown menu](../assets/lab-1/etter_setupATTCK.png)

> _ettercap_ global button dropdown menu

![Ettercap ARP poisoning options](../assets/lab-1/etter_poisonOptions.png)

> Option window of how attack is to be ran.

Going back to the Ubuntu Desktop's terminal and running `arp -a` a few times, you can see ettercap has changed the MAC address while the attack is underway. The nice part is that _ettercap_ let me stop the attack easily, which helps preserve the VMs if you haven't taken a snapshot.

![Ubuntu ARP cache before and during the attack](../assets/lab-1/attack_unresolved.png)

> Ubuntu terminal showing before and during attack, note the red boxes.

![Ettercap after stopping the attack](../assets/lab-1/attack.png)

> _ettercap_ after attack stops and resolves what it poisoned.

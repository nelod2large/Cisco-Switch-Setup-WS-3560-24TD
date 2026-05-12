# Cisco Catalyst 3650 Lab Recovery & Initial Setup

## Overview

This repository documents my experience purchasing, recovering, and configuring a used Cisco Catalyst 3650-24TD-S switch for my home networking and CCNA lab.

The project helped me move from Packet Tracer simulations into real enterprise networking hardware and troubleshooting.

Goals included:

- Building a physical networking lab
- Learning enterprise switching hands-on
- Practicing Cisco IOS CLI
- Learning VLANs and routing
- Understanding DNS and gateway troubleshooting
- Recovering and repurposing used enterprise hardware

---

# Hardware Used

## Core Devices

- Cisco Catalyst 3650-24TD-S
- TalkTalk Home Router
- Windows PC
- USB Console Cable
- Ethernet cables
- PuTTY

## Future Expansion

- MikroTik hEX
- PoE Switch
- TP-Link 3-in-1 Access Point
- Kali Raspberry Pi
- VMware Lab

---

# Initial Problem

After purchasing the switch, I discovered that it still contained an old corporate configuration.

The switch booted with:

- Existing hostname
- Existing startup configuration
- Daisy Group references
- TACACS authentication
- Corporate login banner
- Unknown credentials

The switch could not immediately be used for my own lab.

---

# Console Access Setup

The first challenge was gaining console access.

## Physical Connection

```text
Windows PC
   │
USB Console Cable
   │
Cisco Catalyst 3650 Console Port
```

---

# Correct PuTTY Settings

```text
Connection Type: Serial
COM Port: COM6
Speed (Baud): 9600
Data Bits: 8
Stop Bits: 1
Parity: None
Flow Control: None
```

After applying the correct serial settings, the switch console became accessible.

---

# Boot Screen Observed

The switch initially booted into the old corporate configuration:

```text
HE-RED-ARK-SW01 con0 is now available

Press RETURN to get started.

User Access Verification
Username:
```

This confirmed that the old startup configuration was still active.

---

# Recovery Process

---

# Step 1 — Interrupt Boot

To access the bootloader:

1. Power off the switch
2. Hold the MODE button
3. Reconnect power
4. Continue holding MODE
5. Wait for the bootloader prompt

Expected result:

```text
switch:
```

---

# Step 2 — Check Flash Contents

At the bootloader prompt:

```cisco
dir flash:
```

Flash contents included:

```text
cat3k_caa-base.SPA.03.06.04.E.pkg
cat3k_caa-drivers.SPA.03.06.04.E.pkg
cat3k_caa-infra.SPA.03.06.04.E.pkg
cat3k_caa-iosd-universalk9.SPA.152-2.E4.pkg
cat3k_caa-platform.SPA.03.06.04.E.pkg
cat3k_caa-wcm.SPA.10.2.140.0.pkg
packages.conf
dc_profile_dir
nvram_config
vlan.dat
```

Important observation:

```text
config.text was NOT present
```

The configuration was stored inside:

```text
nvram_config
```

---

# Step 3 — Failed Rename Attempt

Attempted:

```cisco
rename flash:nvram_config flash:nvram_config.old
```

But received:

```text
rename: read only file system
```

The bootloader mounted flash as read-only.

---

# Step 4 — Failed Filesystem Repair Attempts

Attempted:

```cisco
mount flash:
```

and:

```cisco
fsck flash:
```

However, the limited bootloader environment did not support these operations properly.

The switch continued booting back into the old corporate login prompt.

---

# Step 5 — Check Boot Variables

At the bootloader:

```cisco
set
```

Important variables displayed:

```text
BOOT=flash:packages.conf
SWITCH_IGNORE_CONFIG=1
```

However, the switch still loaded the corporate configuration.

---

# Step 6 — Set Startup Config Ignore Variable

The breakthrough was adding:

```cisco
SWITCH_IGNORE_STARTUP_CFG=1
```

Verify using:

```cisco
set
```

The environment variables now included:

```text
SWITCH_IGNORE_CONFIG=1
SWITCH_IGNORE_STARTUP_CFG=1
```

---

# Step 7 — Boot Switch While Ignoring Startup Config

Boot command:

```cisco
boot flash:packages.conf
```

This time the switch successfully ignored the old configuration.

Instead of the corporate login prompt, the switch displayed:

```text
--- System Configuration Dialog ---

Would you like to enter the initial configuration dialog? [yes/no]:
```

This confirmed that the startup configuration was bypassed successfully.

---

# Step 8 — Skip Setup Dialog

At the prompt:

```text
Would you like to enter the initial configuration dialog? [yes/no]:
```

Enter:

```text
no
```

Then enter privileged mode:

```cisco
enable
```

---

# Step 9 — Erase Old Startup Configuration

To permanently remove the old corporate configuration:

```cisco
erase startup-config
```

Expected result:

```text
Erase of nvram: complete
```

---

# Step 10 — Delete VLAN Database

Remove old VLAN information:

```cisco
delete flash:vlan.dat
```

When prompted:

```text
Delete filename [vlan.dat]?
```

Press Enter.

Then:

```text
Delete flash:vlan.dat? [confirm]
```

Press Enter again.

---

# Step 11 — Save Clean State

```cisco
write memory
```

Expected:

```text
Building configuration...
[OK]
```

---

# Initial LAN Setup

At this stage I decided to create a simple working LAN before moving into advanced VLANs.

---

# Current Physical Topology

```text
Internet
   │
TalkTalk Router
192.168.1.1
   │
Gi1/0/1
Cisco Catalyst 3650
192.168.1.10
   │
Gi1/0/4
Windows PC
192.168.1.x
```

---

# Basic Switch Configuration

Enter configuration mode:

```cisco
enable
conf t
```

Set hostname:

```cisco
hostname LAB-SW1
```

Create admin account:

```cisco
username admin privilege 15 secret admin
enable secret admin
```

Configure management VLAN:

```cisco
interface vlan 1
ip address 192.168.1.10 255.255.255.0
no shutdown
exit
```

Configure default gateway:

```cisco
ip default-gateway 192.168.1.1
```

Configure access ports:

```cisco
interface range gi1/0/1-8
switchport mode access
spanning-tree portfast
no shutdown
exit
```

Save configuration:

```cisco
end
write memory
```

---

# Important Default Gateway Lesson

Incorrect gateway:

```text
192.168.1.10
```

Correct gateway:

```text
192.168.1.1
```

Explanation:

```text
192.168.1.10 = switch management IP
192.168.1.1  = TalkTalk router/default gateway
```

The switch management IP allows switch management.

The router remains the correct default gateway for internet traffic.

---

# DNS Troubleshooting

At one stage:

```bash
ping 8.8.8.8
```

worked successfully.

However, Chrome failed to open websites.

Error observed:

```text
ERR_NAME_NOT_RESOLVED
```

This confirmed:

- Internet connectivity existed
- DNS resolution was failing

Solution:

```text
Primary DNS: 8.8.8.8
Secondary DNS: 1.1.1.1
```

After changing DNS settings:

- Websites loaded correctly
- Internet browsing worked normally

---

# SFP Troubleshooting

I attempted to use an RJ45 SFP transceiver in the switch uplink ports.

The switch generated errors such as:

```text
gbic-invalid
SFP security check fail
err-disabled
```

Cisco rejected the unsupported transceiver module.

Attempted commands:

```cisco
service unsupported-transceiver
no errdisable detect cause gbic-invalid
```

Although partially functional, the SFP setup remained unreliable.

For simplicity and stability, I decided to continue using standard RJ45 access ports.

RJ45 copper ports remain fully suitable for:

- VLAN labs
- Routing
- SSH
- Inter-VLAN routing
- CCNA practice
- Enterprise switching fundamentals

---

# Useful Verification Commands

## Show Interfaces

```cisco
show ip interface brief
```

---

## Show Physical Port Status

```cisco
show interfaces status
```

---

## Show VLANs

```cisco
show vlan brief
```

---

## Show Running Configuration

```cisco
show running-config
```

---

## Show Startup Configuration

```cisco
show startup-config
```

---

## Save Configuration

```cisco
write memory
```

---

# Current Working Configuration

## Switch

```text
Management IP: 192.168.1.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.1.1
```

## Windows PC

```text
IP Address: 192.168.1.x
Default Gateway: 192.168.1.1
DNS: 8.8.8.8
Secondary DNS: 1.1.1.1
```

---

# Skills Learned

This project reinforced:

- Cisco IOS navigation
- PuTTY serial configuration
- Console recovery
- Enterprise switch boot process
- Startup configuration recovery
- VLAN database cleanup
- Interface administration
- Layer 1 troubleshooting
- VLAN management interfaces
- Default gateway concepts
- DNS troubleshooting
- SFP troubleshooting
- Enterprise hardware troubleshooting
- Real physical topology understanding

---

# Future VLAN Architecture

| VLAN | Purpose |
|------|----------|
| 10 | Staff/Lab |
| 20 | Guest |
| 30 | CCTV |
| 99 | Management |

---

# Planned Future Topology

```text
Internet
   │
TalkTalk Router
   │
MikroTik hEX
   │
Cisco Catalyst 3650
   ├── PoE Switch
   ├── Access Point
   ├── CCTV/NVR
   ├── Kali Raspberry Pi
   └── VMware Lab
```

---

# Planned Technologies

- VLANs
- Trunking
- Inter-VLAN routing
- DHCP
- OSPF
- ACLs
- SSH management
- WireGuard VPN
- MikroTik RouterOS
- pfSense
- Monitoring
- Grafana

---

# Key Lessons Learned

## 1. Console Access Is Essential

Used enterprise hardware may not have known credentials.

Console access is often mandatory for recovery.

---

## 2. Startup Config Controls Device Behaviour

The switch itself was healthy.

The problem was the old saved configuration.

---

## 3. Bootloader Recovery Requires Patience

The key breakthrough was:

```cisco
SWITCH_IGNORE_STARTUP_CFG=1
```

which forced the switch to ignore the old startup configuration.

---

## 4. DNS and Connectivity Are Different

Successful:

```bash
ping 8.8.8.8
```

does not guarantee DNS resolution works.

Web browsing requires proper DNS configuration.

---

## 5. RJ45 Ports Are Sufficient for CCNA Labs

Even without reliable SFP modules, standard copper ports are fully capable for:

- VLANs
- routing
- trunking
- SSH
- enterprise switching practice

---

# Conclusion

This project marked my transition from simulation-only networking into real enterprise hardware networking.

Recovering and configuring the Cisco Catalyst 3650 provided practical experience with:

- Console recovery
- Bootloader troubleshooting
- IOS-XE package booting
- Startup configuration recovery
- VLAN database cleanup
- DNS troubleshooting
- Physical networking
- Enterprise switch troubleshooting

This switch now forms the foundation of my growing home networking and CCNA lab.

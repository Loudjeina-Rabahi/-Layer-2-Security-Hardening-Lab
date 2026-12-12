# 🛡️ Enterprise Layer 2 Switch Hardening & Attack Mitigation Lab

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9?style=for-the-badge)
![CCNA](https://img.shields.io/badge/Certification-CCNA%202-1BA0D7?style=for-the-badge)
![Network Security](https://img.shields.io/badge/Focus-Network%20Security-D9381E?style=for-the-badge)



## 📋 Project Overview
This lab simulates an enterprise access-layer network hardened against common Layer 2 attacks using Cisco IOS defense-in-depth best practices. Beyond baseline configuration, this project includes **offensive validation testing** using simulated rogue devices to verify that security controls actively detect, log, and mitigate unauthorized network activity.

### 🎯 Security Objectives & Mitigations Implemented
* **VLAN Segmentation & Trunk Security:** Isolated administrative, user, and management traffic; mitigated VLAN hopping by changing the Native VLAN away from VLAN 1, pruning unused VLANs on trunks, and disabling Dynamic Trunking Protocol (DTP).
* **Unused Port Lockdown:** Assigned all inactive switch ports to a dedicated `BlackHole` VLAN (`VLAN 999`) and administratively shut them down per CIS Benchmarks.
* **Port Security:** Enforced MAC address limits, sticky MAC learning, and `restrict` violation policies on access ports to prevent MAC flooding and unauthorized device connections.
* **Spanning Tree Protection:** Deployed PortFast and BPDU Guard on edge ports to prevent rogue switches from triggering STP topology changes or hijacking the Root Bridge.
* **DHCP Snooping:** Configured trusted uplinks and rate-limited untrusted access ports to block rogue DHCP servers and DHCP starvation attacks.
* **Dynamic ARP Inspection (DAI):** Bound ARP validation to the DHCP Snooping binding database to block ARP spoofing and Man-in-the-Middle (MitM) attempts from unverified static IP hosts.

---

## 🗺️ Network Topology & Addressing Plan

*(Tip: Replace the link below with a screenshot of your final Packet Tracer workspace)*
![Network Topology](./images/topology.png)

### IP Addressing & VLAN Table

| Device | Interface | VLAN | IPv4 Address | Subnet Mask | Default Gateway | Role / Trust State |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | `G0/0/1.10` | 10 (Admin) | `192.168.10.1` | `255.255.255.0` | N/A | Default Gateway / DHCP Server |
| **R1** | `G0/0/1.20` | 20 (Users) | `192.168.20.1` | `255.255.255.0` | N/A | Default Gateway / DHCP Server |
| **R1** | `G0/0/1.99` | 99 (Mgmt) | `192.168.99.1` | `255.255.255.0` | N/A | Native VLAN Sub-interface |
| **SW1** | `SVI VLAN 99` | 99 (Mgmt) | `192.168.99.2` | `255.255.255.0` | `192.168.99.1` | Hardened Access Switch |
| **SW1** | `G0/1` | Trunk (10,20,99) | N/A | N/A | N/A | **Trusted** (DHCP Snooping & DAI) |
| **PC-Admin** | `NIC (F0/1)` | 10 (Admin) | `192.168.10.11` (DHCP) | `255.255.255.0` | `192.168.10.1` | Authorized Admin Workstation |
| **PC-User** | `NIC (F0/2)` | 20 (Users) | `192.168.20.11` (DHCP) | `255.255.255.0` | `192.168.20.1` | Authorized User Workstation |
| **Rogue-Laptop**| `NIC (F0/3)` | 20 (Users) | `192.168.20.99` (Static)| `255.255.255.0` | `192.168.20.1` | Simulated Threat Actor |

---

## 🧪 Offensive Validation & Mitigation Proof

To verify that all security controls functioned as intended, four simulated attacks were executed against `SW1`:

### 1. Rogue Switch / STP Root Hijack (BPDU Guard)
* **Attack Vector:** Connected an unauthorized Cisco 2960 switch (`Rogue-SW`) to an edge port (`F0/3`) configured with PortFast and BPDU Guard.
* **Result:** Upon receiving a BPDU on an edge port, `SW1` immediately placed `F0/3` into an `err-disabled` state and generated a `%SPANTREE-2-BLOCK_BPDUGUARD` syslog alert.
* **Verification Proof:**
  ![BPDU Guard Proof](./images/test1_bpduguard.png)

### 2. Unauthorized MAC Address Spoofing (Port Security)
* **Attack Vector:** Disconnected `PC-Admin` from `F0/1` and connected `Rogue-Laptop` to bypass physical port access controls.
* **Result:** Port Security detected an unapproved source MAC address, dropped all incoming frames (`100% packet loss`), kept the port operational (`restrict` mode), and incremented the security violation counter.
* **Verification Proof:**
  ![Port Security Proof](./images/test2_portsecurity.png)

### 3. Rogue DHCP Server Injection (DHCP Snooping)
* **Attack Vector:** Connected a malicious DHCP server (`192.168.20.250`) to untrusted port `F0/3` attempting to distribute a spoofed default gateway to `PC-User`.
* **Result:** `SW1` dropped all `DHCPOFFER` packets originating from untrusted port `F0/3`, ensuring `PC-User` exclusively accepted a valid lease from `R1` via trusted uplink `G0/1`.
* **Verification Proof:**
  ![DHCP Snooping Proof](./images/test3_dhcpsnooping.png)

### 4. ARP Spoofing / Static IP Hijack (Dynamic ARP Inspection)
* **Security Control:** Configured Dynamic ARP Inspection (`ip arp inspection vlan 10,20`) with `GigabitEthernet0/1` set as the sole trusted uplink (`ip arp inspection trust`) and untrusted edge ports bound to the DHCP Snooping database (`DHCP Logging: Deny`).
* **Verification Proof:**
  ![DAI Proof](./images/test4_dai.png)

---

## 🔧 Troubleshooting & Lessons Learned
* **ARP Cache Persistence:** During Dynamic ARP Inspection testing, an initial ping succeeded because the router (`R1`) retained the attacker's MAC address in its ARP cache from an earlier connectivity test. Clearing both the switch's DHCP snooping binding table (`clear ip dhcp snooping binding`) and the router's ARP cache (`clear arp-cache`) forced fresh ARP resolution, confirming DAI actively blocked unauthorized traffic.
* **Binding Table Re-population:** Clearing the DHCP snooping binding database removes valid entries for legitimate hosts. In production or lab testing, legitimate clients must renew their DHCP leases (`ipconfig /renew`) to re-populate the binding table before DAI permits their ARP traffic.

---

## 📂 Repository Structure
* `Layer2_Security_Hardening.pkt` — Completed Cisco Packet Tracer lab file (with `F0/3` shut down and parked in `VLAN 999`).
* `/configs/` — Full running configurations (`R1-running-config.txt`, `SW1-running-config.txt`).
* `/images/` — Topology diagram and CLI verification screenshots.

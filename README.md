# Enterprise Multi-VLAN Office Network (Cisco Packet Tracer)

A simulated small-to-medium enterprise branch office network built and verified in [Cisco Packet Tracer](https://www.netacad.com/packet-tracer-download). This lab demonstrates end-to-end Layer 2/Layer 3 network segmentation, Router-on-a-Stick inter-VLAN routing, automated DHCP provisioning, NAT/PAT overload for outbound internet access, and an extended Access Control List (ACL) isolating Guest Wi-Fi from corporate subnets.

## Network Architecture & Topology

<img src="Topology.png" alt="Network Topology" width="800">

The topology models a 3-department branch office connected to an upstream ISP and an external test server simulating public DNS (`8.8.8.8`):

* **R1 (Cisco 2911 — Office Gateway):** Terminates the WAN handoff (`Gig0/0`) and serves as the Router-on-a-Stick gateway (`Gig0/1` subinterfaces) for all four VLANs, hosting DHCP pools, PAT/NAT overload, and the `GUEST_ISOLATION` inbound ACL.
* **ISP-R2 (Cisco 2911 — Simulated ISP):** Models the external service provider boundary. It holds no static routes back to private `192.168.x.x` office subnets, validating that outbound traffic relies on NAT translation at `R1`.
* **Server0 (`8.8.8.8`):** Simulates an external internet destination behind `ISP-R2` to verify end-to-end outbound reachability.
* **SW1, SW2, SW3 (Cisco 2960-24TT):** Dedicated department access switches linked via 802.1Q trunks (Native VLAN 99) back to `SW1` and `R1`.
* **Access Point0 (`AP-PT`):** Connected to `SW3 (Fa0/1)` in VLAN 30 to provide isolated wireless access for Guest laptops (`Laptop4` and `Laptop5`).

## VLAN & IP Addressing Plan

| VLAN ID | Name | Subnet | Default Gateway | DHCP Pool Range | Assigned Devices |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `IT_ADMIN` | `192.168.10.0/24` | `192.168.10.1` | `192.168.10.10 – .254` | `SW1` (`Fa0/1–2`), `Laptop0`, `Laptop1` |
| **20** | `STAFF` | `192.168.20.0/24` | `192.168.20.1` | `192.168.20.10 – .254` | `SW2` (`Fa0/1–2`), `Laptop2`, `Laptop3` |
| **30** | `GUEST_WIFI` | `192.168.30.0/24` | `192.168.30.1` | `192.168.30.10 – .254` | `SW3` (`Fa0/1`), `Access Point0`, `Laptop4`, `Laptop5` |
| **99** | `MANAGEMENT` | `192.168.99.0/24` | `192.168.99.1` | Static (`192.168.99.2 – .4`) | Switch SVIs (`SW1`, `SW2`, `SW3`) & Native Trunk VLAN |
| **WAN** | `OFFICE_TO_ISP` | `203.0.113.0/30` | `.1` (`R1`) / `.2` (`ISP-R2`) | Static | `R1 (Gig0/0)` to `ISP-R2 (Gig0/1)` |
| **EXT** | `SIMULATED_INET` | `8.8.8.0/24` | `8.8.8.1` (`ISP-R2`) | Static | `ISP-R2 (Gig0/0)` to `Server0 (8.8.8.8)` |

## Physical Port Mapping

| Device | Interface | Connected To | Role / Mode |
| :--- | :--- | :--- | :--- |
| **R1** | `Gig0/0` | `ISP-R2 (Gig0/1)` | WAN (`203.0.113.1/30`, `ip nat outside`) |
| **R1** | `Gig0/1` | `SW1 (Fa0/3)` | 802.1Q Trunk Subinterfaces (`.10`, `.20`, `.30`, `.99`) |
| **ISP-R2** | `Gig0/1` | `R1 (Gig0/0)` | WAN Handoff (`203.0.113.2/30`) |
| **ISP-R2** | `Gig0/0` | `Server0 (Fa0)` | External Segment (`8.8.8.1/24`) |
| **SW1** | `Fa0/1 – Fa0/2` | `Laptop0`, `Laptop1` | Access — VLAN 10 (`portfast`) |
| **SW1** | `Fa0/3 – Fa0/5` | `R1`, `SW2`, `SW3` | 802.1Q Trunk (Native VLAN 99) |
| **SW2** | `Fa0/1 – Fa0/2` | `Laptop2`, `Laptop3` | Access — VLAN 20 (`portfast`) |
| **SW2** | `Fa0/3` | `SW1 (Fa0/4)` | 802.1Q Trunk (Native VLAN 99) |
| **SW3** | `Fa0/1` | `Access Point0` | Access — VLAN 30 (`portfast`) |
| **SW3** | `Fa0/2` | `SW1 (Fa0/5)` | 802.1Q Trunk (Native VLAN 99) |

## Security Policy & NAT Configuration

### Guest Wi-Fi Isolation ACL (`GUEST_ISOLATION`)

Applied inbound on `R1 (Gig0/1.30)` so wireless guest clients can reach the internet (`8.8.8.8`) while being explicitly blocked from all corporate and management subnets:

```text
ip access-list extended GUEST_ISOLATION
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.99.0 0.0.0.255
 permit ip any any

interface GigabitEthernet0/1.30
 ip access-group GUEST_ISOLATION in
```

### Outbound PAT / NAT Overload

All private `192.168.0.0/16` VLAN traffic is translated to `R1`'s WAN interface (`203.0.113.1`) and forwarded via a default route to `ISP-R2`:

```text
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface GigabitEthernet0/0 overload
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

## Verification & Proof of Connectivity

| Test Case | Source | Target | Expected Result | Observed Result |
| :--- | :--- | :--- | :--- | :--- |
| **DHCP Lease** | `Laptop0`–`Laptop5` | `R1` DHCP Pools | Subnet-aligned IPs (`.10.x`, `.20.x`, `.30.x`) | Passed |
| **Inter-VLAN Routing** | `Laptop0` (VLAN 10) | `192.168.20.10` (VLAN 20) | ICMP Echo Reply | Passed |
| **Corporate Outbound NAT** | `Laptop0` (VLAN 10) | `8.8.8.8` (`Server0`) | ICMP Echo Reply via `203.0.113.1` | Passed |
| **Guest Outbound NAT** | `Laptop4` (VLAN 30) | `8.8.8.8` (`Server0`) | ICMP Echo Reply via `203.0.113.1` | Passed |
| **Guest Isolation ACL** | `Laptop4` (VLAN 30) | `192.168.10.10` (VLAN 10) | Blocked (`Destination host unreachable`) | Passed |

<img src="Guest_firewall_test.png" alt="Guest Firewall Test" width="800">

<img src="nat_and_routing.png" alt="NAT and Routing Verification" width="800">

## Troubleshooting Log (Real Issues Resolved)

1. **Wireless Client Assigned APIPA (`169.254.211.151`) Instead of VLAN 30 DHCP:**
   * **Symptom:** `Laptop4` connected to `Access Point0` received an APIPA address (`169.254.211.151`) rather than a `192.168.30.x` lease.
   * **Root Cause:** The wireless endpoint attempted DHCP discovery on initial placement before `R1` DHCP pools and `SW3` VLAN 30 access/trunk ports were configured, caching a fallback APIPA address.
   * **Resolution:** Verified trunk/access state on `SW3` and forced a DHCP release/renew cycle (toggling Static → DHCP) on `Laptop4`, which immediately obtained a `192.168.30.x` lease from `GUEST_POOL`.

2. **100% Packet Loss Pinging `8.8.8.8` Despite Green Link Lights:**
   * **Symptom:** Internal DHCP and inter-VLAN traffic worked, but `ping 8.8.8.8` timed out with 100% loss even though all physical links between `R1`, `ISP-R2`, and `Server0` showed Layer 1/2 UP.
   * **Root Cause:** Direct Layer 3 reachability testing from `R1` (`ping 203.0.113.2`) failed, revealing that `Gig0/0` and `Gig0/1` were swapped on `ISP-R2` relative to the initial IP assignment (`203.0.113.2/30` was assigned to the server-facing link and `8.8.8.1/24` to the `R1`-facing link).
   * **Resolution:** Reassigned `203.0.113.2/30` to `ISP-R2 Gig0/1` and `8.8.8.1/24` to `ISP-R2 Gig0/0`, restoring immediate WAN reachability and end-to-end NAT pings to `8.8.8.8`.

## Repository Contents

* `Enterprise_Multi_VLAN_Office_Network.pkt` — Complete Cisco Packet Tracer lab file
* `Topology.png` — Labeled physical and logical network topology
* `Guest_firewall_test.png` — Command Prompt verification of Guest internet access and corporate VLAN blocking
* `nat_and_routing.png` — `R1` CLI output confirming active NAT statistics and ACL hit counts

## Author

**Amith Shaik** — IT Support Professional & Aspiring Network Engineer (B.Tech CSE; PG Diplomas in Information Security Management & Software and Systems Testing).

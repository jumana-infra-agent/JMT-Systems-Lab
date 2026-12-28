# JMT-Systems-Lab

Cisco Packet Tracer enterprise network lab covering multi-branch routing, VLAN segmentation, SVI management, and Layer 3 guest isolation.

## Topology Overview
- **HQ (Blue):** `HQ-RTR` connected to `SW-L3` with internal endpoints and `SRV-80`.
- **BR1 (Pink):** `BR1-RTR` connected to `BR1-SW` with branch workstations and printer.
- **BR2 (Green):** `BR2-RTR` connected to `BR2-SW` with branch workstations and printer.

## Key Configurations & Verification
- **VLAN & SVI Management:** Configured VLANs and SVIs on `SW-L3` (including `VLAN 90` guest isolation and `VLAN 100`).
- **Routing:** Multi-branch routing verified via OSPF neighbors and routing tables on `HQ-RTR`.
- **Access Control (ACL):** Verified `GUEST_ISOLATION` filtering on `VLAN 90` (`show access-lists` matches and `ping` isolation checks).
- **Spanning Tree & EtherChannel:** Single-link topology per branch; `SW-L3` operates as root where applicable without redundant link bundling.

## Repository Contents
- `JMT-Systems-Lab.pkt` — Final saved Cisco Packet Tracer lab file.
- `JMT-Systems-Lab-Topology.png` — Full network topology screenshot.
- `JMT-Ping-Test-SRV80.png` — Connectivity/isolation test evidence.
- `JMT-SW-L3-VLANs-SVIs.png` — `SW-L3` VLAN and SVI verification.
- `JMT-HQ-RTR-OSPF-Neighbors-Routes.png` — `HQ-RTR` OSPF neighbors and routing table proof.
- ![Topology](JMT-Systems-Lab-Topology.png..png)
- ### Ping & Isolation Proof
![Ping Test SRV-80](JMT-Ping-Test-SRV80.png..png)
![SW-L3 VLANs and SVIs](JMT-SW-L3-VLANs-SVIs.png..png)
### HQ-RTR OSPF Neighbors & Routes
![HQ-RTR OSPF Neighbors and Routes](JMT-HQ-RTR-OSPF-Neighbors-Routes.png)

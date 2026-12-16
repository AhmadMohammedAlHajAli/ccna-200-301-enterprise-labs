# Lab 01: LAN Connectivity and ARP Analysis

## Objective
Build a basic switched Local Area Network (LAN) in **Cisco Packet Tracer** to verify Layer 2 switching behavior, observe Address Resolution Protocol (ARP) table population, and analyze ICMP connectivity between hosts on the same subnet versus a different subnet without a Layer 3 router.

## Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **Switch0 (2960)** | Fa0/1 - Fa0/3 | N/A (Layer 2) | N/A | N/A |
| **PC1** | FastEthernet0 | `192.168.1.10` | `255.255.255.0` | N/A |
| **PC2** | FastEthernet0 | `192.168.1.11` | `255.255.255.0` | N/A |
| **PC3** | FastEthernet0 | `192.168.2.12` | `255.255.255.0` | N/A |

## Network Topology
![Network Topology](./topology.png)

## Key Observations & Verification
1. **Same-Subnet Communication (`PC1` to `PC2`):** `ping 192.168.1.11` succeeded (`0% loss`). PC1 broadcast an ARP Request to resolve PC2's MAC address, and Switch0 forwarded the frames at Layer 2.
2. **Cross-Subnet Communication (`PC1` to `PC3`):** `ping 192.168.2.12` failed (`Destination host unreachable` / `Request timed out`). Because `192.168.2.12` belongs to a different network (`192.168.2.0/24`) and no Default Gateway (Router) is configured, PC1 cannot forward packets outside its local subnet.
3. **ARP Cache Verification (`arp -a`):** Confirmed that only local-subnet peers (`192.168.1.11`) are dynamically mapped to their physical MAC addresses in PC1's ARP cache.

![Verification Output](./verification.png)

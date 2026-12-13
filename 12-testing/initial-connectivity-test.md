# LAB-001 — Initial Network Connectivity Validation

## 1. Test Information

| Field | Details |
|---|---|
| Test ID | LAB-001 |
| Date | December 13, 2026 |
| Phase | 1.1 — Environment Setup |
| Environment | GNS3 2.2.63 |
| Hypervisor | VMware Workstation |
| Status | PASSED |

## 2. Objective

Validate the GNS3 environment by deploying a basic Layer 2 network, establishing IPv4 connectivity and analyzing network traffic using Wireshark.

## 3. Network Topology

The topology consists of two VPCS endpoints connected to a built-in Ethernet switch.

![Initial network topology](../screenshots/phase-01/05-initial-topology.png)

## 4. IP Addressing

| Device | IPv4 Address | Prefix | MAC Address |
|---|---|---|---|
| PC1 | 192.168.1.10 | /24 | 00:50:79:66:68:00 |
| PC2 | 192.168.1.20 | /24 | 00:50:79:66:68:01 |

Network: 192.168.1.0/24

No default gateway is required because both endpoints belong to the same subnet.

## 5. Device Configuration

### PC1

```text
ip 192.168.1.10/24
save
```

### PC2

```text
ip 192.168.1.20/24
save
```

## 6. Connectivity Testing

The following command was used to generate ICMP traffic from PC1:

```text
ping 192.168.1.20
```

Five ICMP echo requests and five corresponding echo replies were observed.

## 7. Packet Capture

Wireshark was used to capture traffic between PC1 Ethernet0 and Switch1 Ethernet0.

Display filter:

```text
arp || icmp
```

![Wireshark packet capture](../screenshots/phase-01/08-wireshark-arp-icmp.png)

### Capture Results

| Protocol | Packet Type | Count |
|---|---|---|
| ARP | Request | 1 |
| ARP | Reply | 1 |
| ICMP | Echo Request | 5 |
| ICMP | Echo Reply | 5 |
| Total | Displayed packets | 12 |

### ARP Analysis

PC1 transmitted a broadcast ARP request to discover the MAC address associated with 192.168.1.20.

PC2 responded with its MAC address, 00:50:79:66:68:01.

Subsequent ICMP traffic was exchanged using unicast communication.

### Performance Results

| Metric | Result |
|---|---|
| ICMP requests | 5 |
| ICMP replies | 5 |
| Observed packet loss | 0% |
| Minimum round-trip time | 0.196 ms |
| Maximum round-trip time | 0.320 ms |
| Average round-trip time | 0.283 ms |

Latency was calculated from the Wireshark capture timestamps.

## 8. Acceptance Criteria

| Test | Result |
|---|---|
| GNS3 VM connectivity | PASS |
| Virtual endpoint deployment | PASS |
| Ethernet switching | PASS |
| IPv4 connectivity | PASS |
| ARP address resolution | PASS |
| ICMP communication | PASS |
| Wireshark packet capture | PASS |

## 9. Limitations

This test validates basic virtual network functionality. It does not validate Cisco IOS appliances, routing protocols, redundancy, network security or production-scale performance.

Host memory utilization remains a resource constraint.

## 10. Conclusion

The initial GNS3 connectivity validation was successful. The environment is ready for lightweight network appliance testing.

## 11. Skills Demonstrated

- Network virtualization
- GNS3 topology implementation
- IPv4 addressing
- Ethernet switching
- ARP analysis
- ICMP troubleshooting
- Wireshark packet analysis
- Network performance measurement
- Technical documentation
- Git version control
# Network Appliance Inventory

## FRRouting (FRR)

| Parameter | Details |
|---|---|
| Vendor | FRRouting Project |
| Version | 10.6.1 |
| Architecture | x86_64 |
| Operating system | Alpine Linux 3.24.3 |
| Emulator | QEMU |
| Hosting environment | GNS3 VM |
| Disk format | QCOW2 |
| Image size | 76.5 MB |
| License | Open source |
| Installation status | Completed |

## Image Filename

`alpine-virt-3.24.3-frr-10.6.1-x86_64.qcow2`

## Purpose

FRRouting will be used to implement and validate routing technologies within the University Campus Network project.

## Supported Technologies

- IPv4 and IPv6 routing
- Static routing
- OSPF
- BGP
- Route redistribution
- Equal-cost multipath routing
- Route filtering

## Design Decision

FRRouting was selected as an alternative to Cisco IOSv because authorized Cisco images were not available.

This approach reduces software acquisition costs and provides experience with Linux-based enterprise networking.

## Validation Commands

```text
show version
show interface
show ip route
```

## Security and Repository Policy

Virtual disk images will not be uploaded to GitHub. Only configurations, documentation, topology files and sanitized implementation evidence will be published.
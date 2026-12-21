# cisco-switch-configuration-lab

A collection of Cisco Packet Tracer CLI configurations demonstrating foundational Layer 2 switch administration, device hardening, and IPv4 connectivity verification.

## Key Configurations Implemented
* **Device Hardening & Access Control:** Configured unique device hostnames (`Room-145`, `Room-146`), secured Console (`line con 0`) and remote VTY (`line vty 0 15`) lines, enabled encrypted privileged EXEC access (`enable secret`), and applied `service password-encryption`.
* **Security Compliance:** Implemented Message-of-the-Day (`banner motd`) legal access warnings across all managed switches.
* **Management Interface (SVI) & IP Addressing:** Configured `interface vlan 1` with static IPv4 addresses and subnet masks (`255.255.255.0`), activated interfaces (`no shutdown`), and persisted configurations to NVRAM (`copy running-config startup-config`).
* **Verification & Troubleshooting:** Validated interface states (`show ip interface brief`), running configurations (`show running-config`), and end-to-end ICMP connectivity (`ping`) across hosts and switches.

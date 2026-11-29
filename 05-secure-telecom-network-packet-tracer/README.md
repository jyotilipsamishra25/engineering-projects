# Secure Telecommunication Company Network (Cisco Packet Tracer)

Design of a secure, scalable enterprise network for a telecom company across two floors, covering wired, wireless and voice traffic, internal servers and cloud access.

> Based on the **Cairo Telco** case study and project brief by Gurutech Networking Training (Project #10). The case study and requirements are theirs; this project is my design and documentation of it.

## Scope

Six departments (HR and Finance, Marketing, Admin, IT Support, Software Engineering, Cloud Engineering), around 233 users in total, with employee and guest Wi-Fi, IP phones, ISP internet and Azure access.

## Design

Hierarchical model: ISP, Cisco ASA firewall, core multilayer switch, then access switches serving wired, wireless, voice and server/DMZ segments.

| Purpose | Address block | VLAN |
|---------|---------------|------|
| Wired LAN | 192.168.10.0/24 | 50 |
| Wireless LAN | 10.20.0.0/16 | 60 |
| Voice | 172.16.10.0/24 | 101 |
| DMZ | 10.10.10.0/28 | n/a |

## Technologies

VLANs and SVI inter-VLAN routing, OSPF, DHCP (Windows Server 2022), SSH with standard ACLs, Cisco ASA firewall with NAT and inspection, VoIP with a voice gateway, WLC with lightweight APs, LACP EtherChannel, STP PortFast and BPDU Guard.

## Documentation

Full report (design, security, test plan): [`docs/Telecom_Network_Project_Report.pdf`](docs/Telecom_Network_Project_Report.pdf)

## Status

The report lists the validation test matrix, but it does not claim the tests were run. To strengthen the project, add your `.pkt` file under `simulation/`, plus screenshots of ping, OSPF neighbour and NAT output.

## Reference

Gurutech Networking Training, "Telecommunication Company Network System Design & Implementation, Enterprise Network Project #10", YouTube, 22 Aug 2023.

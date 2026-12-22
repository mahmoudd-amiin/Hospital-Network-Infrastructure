# Hospital Network Infrastructure – Two Floors

## Project Overview
A complete two-floor hospital network infrastructure designed and simulated using Cisco Packet Tracer.

The project focuses on network segmentation, secure communication, centralized network services, wireless connectivity, IP telephony, and external web access.

## Network Features
- VLAN segmentation for hospital departments.
- Inter-VLAN routing using a Layer 3 switch.
- Centralized DHCP and DNS services.
- Wireless network management using Cisco WLC-3504.
- Separate Staff and Guest Wi-Fi networks.
- Access Control Lists (ACLs) for network security and traffic isolation.
- NAT/PAT for external network connectivity.
- IP telephony using Cisco Call Manager Express.
- Internal hospital web server.
- External public hospital services portal.
- Two-floor network architecture.

## VLAN and IP Addressing

| VLAN | Department | Network |
|---|---|---|
| 10 | Reception | 192.168.10.0/24 |
| 20 | Emergency | 192.168.20.0/24 |
| 30 | Laboratory | 192.168.30.0/24 |
| 40 | Pharmacy | 192.168.40.0/24 |
| 50 | Patients | 192.168.50.0/24 |
| 60 | Doctors | 192.168.60.0/24 |
| 70 | Administration | 192.168.70.0/24 |
| 80 | Servers | 192.168.80.0/24 |
| 90 | Staff Wi-Fi | 192.168.90.0/24 |
| 99 | Management | 192.168.99.0/24 |
| 100 | Patient Wi-Fi | 192.168.100.0/24 |
| 110 | Voice | 192.168.110.0/24 |

## Technologies & Tools
- Cisco Packet Tracer
- VLANs and Trunking
- Inter-VLAN Routing
- DHCP and DNS
- Wireless LAN Controller (WLC)
- Access Control Lists (ACLs)
- NAT and PAT
- IP Telephony (CME)

## Network Security
- Department-based network segmentation.
- Isolation between Staff and Guest wireless networks.
- Restricted access to WLC management.
- Patient network access restrictions.
- Controlled access to internal server resources.

## Testing & Verification
The network was tested for:
- DHCP address assignment.
- DNS name resolution.
- Inter-VLAN connectivity.
- Wireless connectivity.
- Staff and Guest network isolation.
- WLC management access restrictions.
- IP phone registration and calls.
- NAT/PAT connectivity.
- Internal and external web server access.

## Project Files
The Cisco Packet Tracer simulation file and network documentation are included in this repository.

## Disclaimer
This project is an educational network simulation built with Cisco Packet Tracer. The external server represents a simulated external network and does not represent a real Internet or production hospital deployment.

## Author
**Mahmoud Amin**

- GitHub: https://github.com/mahmoudd-amiin
- Portfolio: https://mahmoud-portfolio-ebon.vercel.app/
- LinkedIn: https://linkedin.com/in/mahmoud-amin-12b48a287

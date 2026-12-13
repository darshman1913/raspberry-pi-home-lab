# Raspberry Pi Home Lab

![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%205-C51A4A?logo=raspberry-pi&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Cybersecurity%20%26%20Networking-blue)
![License](https://img.shields.io/badge/License-MIT-green)

A hands-on cybersecurity and networking home lab built on a Raspberry Pi 5. Each project is deployed on a real home network, documented end to end, and written up the way I would hand it off in a real technical environment, including the problems I hit and how I fixed them.

The goal is not just to install tools. It is to understand how they work, prove they work, and explain them clearly.

---

## Lab Topology

```mermaid
flowchart TD
    NET([Internet]) --> R[Verizon CR1000A Router]
    R --> PI[Raspberry Pi 5]

    subgraph PI_SVC [Raspberry Pi 5 services]
        DNS[Pi-hole<br/>DNS + DHCP]
        VPN[WireGuard<br/>VPN gateway]
        HP[Cowrie<br/>SSH honeypot]
    end

    PI --- DNS
    PI --- VPN
    PI --- HP

    DNS --> C1[Laptop]
    DNS --> C2[Phones]
    DNS --> C3[Smart TV / IoT]

    VPN -. encrypted tunnel .-> REMOTE[Remote laptop / phone]
    NET -. attack traffic .-> HP
```

The Raspberry Pi 5 is the core of the lab. It runs Pi-hole as the network-wide DNS and DHCP server, WireGuard for encrypted remote access, and a Cowrie SSH honeypot exposed to the internet for threat-intelligence collection. This gives a single environment to practice DNS, DHCP, Linux administration, routing, VPNs, logging, and attacker analysis.

---

## Projects

| Status      | Project                            | What it covers                                                        | Key tools                                   |
| ----------- | ---------------------------------- | -------------------------------------------------------------------- | ------------------------------------------- |
| Complete    | [01 - Pi-hole DNS Sinkhole](./01-pihole-dns-sinkhole)   | Network-wide DNS filtering and DHCP on the Raspberry Pi 5            | Pi-hole, Raspberry Pi OS, Linux, DHCP, DNS  |
| Complete    | [02 - WireGuard VPN Server](./02-wireguard-vpn-server)  | Encrypted remote access into the home lab, routed through Pi-hole     | WireGuard, Linux, iptables, port forwarding |
| Complete    | [03 - Cowrie SSH Honeypot](./03-cowrie-honeypot)        | Internet-facing SSH honeypot with a custom threat-intel dashboard    | Cowrie, Python, systemd, log analysis       |
| Planned     | 04 - Suricata IDS                  | Intrusion detection for suspicious network traffic                    | Suricata, PCAP, rules, alerts               |
| Planned     | 05 - Centralized SIEM              | Central log collection and dashboards for lab security events         | ELK Stack (Elasticsearch, Logstash, Kibana) |
| Planned     | 06 - Active Directory Lab          | Windows domain lab for enterprise identity and security               | Windows Server, AD DS, Group Policy         |
| Planned     | 07 - Zeek Network Monitoring       | Network traffic analysis and protocol logging                        | Zeek, Linux, network logs                   |

---

## Project Highlights

**01 - Pi-hole DNS Sinkhole.** Network-wide ad and tracker blocking across all home devices. When the Verizon router would not reliably advertise a custom DNS server, I moved DHCP onto Pi-hole so every device is handed the Pi as its resolver automatically. Blocking is verified from the command line (`nslookup doubleclick.net` returns `0.0.0.0`).

**02 - WireGuard VPN Server.** A self-hosted VPN gateway for secure remote access to the lab from a laptop or phone. Covers public/private key management, IP forwarding, iptables NAT rules, router port forwarding, and full-tunnel routing back through Pi-hole for DNS filtering on the go.

**03 - Cowrie SSH Honeypot.** An internet-facing SSH honeypot that captured real attack traffic over 48 hours: automated credential stuffing, reconnaissance, DNS-tunneling attempts, SMTP relay probing, and internet-wide scanning. The raw Cowrie JSON is visualized in a custom HTML/JavaScript threat-intelligence dashboard.

---

## Skills Demonstrated

- Linux command-line administration and systemd service management
- DNS and DHCP configuration and troubleshooting
- Home router and LAN troubleshooting
- Raspberry Pi server management over SSH
- VPN deployment, key management, and secure remote access
- Network security fundamentals and port forwarding
- Honeypot deployment and attacker-behavior analysis
- Log collection, parsing, and dashboarding
- Clear technical documentation

---

## Tools & Technologies

![Raspberry Pi](https://img.shields.io/badge/-Raspberry%20Pi-C51A4A?style=flat&logo=Raspberry-Pi)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Pi-hole](https://img.shields.io/badge/-Pi--hole-96060C?style=flat&logo=pi-hole&logoColor=white)
![WireGuard](https://img.shields.io/badge/-WireGuard-88171A?style=flat&logo=wireguard&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![GitHub](https://img.shields.io/badge/-GitHub-181717?style=flat&logo=github)

---

## Lab Hardware

| Item                   | Role                                                     |
| ---------------------- | ------------------------------------------------------- |
| Raspberry Pi 5         | Main home lab server (DNS, DHCP, VPN, honeypot)         |
| Verizon CR1000A Router | Home internet router                                    |
| Windows Laptop         | Management, SSH, testing, documentation                 |
| Home Devices           | Real clients for DNS, DHCP, and network testing         |

---

## Repository Structure

```text
raspberry-pi-home-lab/
├── 01-pihole-dns-sinkhole/     # DNS sinkhole + DHCP (README + screenshots)
├── 02-wireguard-vpn-server/    # WireGuard VPN gateway (README + screenshots)
├── 03-cowrie-honeypot/         # SSH honeypot + dashboard (README + logs + screenshots)
└── README.md
```

Each project folder contains its own detailed write-up: the goal, the environment, step-by-step setup, the problems I ran into, how I fixed them, and what I learned.

---

## Documentation Style

Every project is written to be followed by someone else, but honest about the real learning process. Each write-up includes the project goal, a network diagram where useful, the hardware and software used, the setup steps, the problems and fixes, and the takeaways.

---

## A Note on Security

This lab runs inside my own home network for learning. Public IP addresses, private keys, and other sensitive values are redacted from all screenshots and logs in this repository. The honeypot (Project 03) is intentionally internet-facing but isolated from the host system under a dedicated, unprivileged account.

---

## Author

Built and documented by **Maankumar Patel**, cybersecurity and networking student. This repository grows as the lab does, from core networking toward detection engineering and security operations.

## License

Released under the [MIT License](./LICENSE).

# Project 23: Vulnerability Management and Risk-Based Security Assessment Framework

**P3 – Analysis & Threats** (25 marks): a practical, documented security-assessment
workflow run on an Ubuntu virtual machine.

> Observe -> Automate -> Identify -> Analyse -> Prioritise

## What this covers

| Component | Marks | What was done | Where |
|-----------|:-----:|---------------|-------|
| Wireshark baseline | 6 | Captured normal traffic on the Ubuntu VM and analysed protocols, endpoints and conversations | `Wireshark/`, `docs/screenshots/` |
| Python scripts | 5 | Service inventory (listening ports) and protocol counter for exported Wireshark CSV | `Python/` |
| Attack surface | 4 | Interfaces, listening ports, running services, installed packages, firewall status | `Attack_Surface/` |
| STRIDE model | 6 | Threats per asset across the six STRIDE categories | `STRIDE/` |
| Risk & controls | 4 | Likelihood x impact scoring and recommended controls | `Risk_Assessment/` |

## Baseline capture summary

Measured from `baseline.pcapng` (see screenshots):

- 39,357 packets captured on the Ubuntu VM (about 49 MB)
- IPv4 about 67.9% and IPv6 about 32.1% of packets
- TCP is the largest transport (about 59.7% of packets over IPv4), followed by UDP
  (including QUIC) and DNS
- Traffic includes ICMP echo to 8.8.8.8, DNS queries and TLS/HTTP sessions

## Repository structure

```
Vulnerability_Project/
|-- README.md
|-- .gitignore
|-- Wireshark/
|   `-- README.md              # how to regenerate the capture and CSV
|-- Python/
|   |-- service_inventory.py
|   `-- traffic_analysis.py
|-- Attack_Surface/            # attack_surface.xlsx
|-- STRIDE/                    # stride_analysis.xlsx
|-- Risk_Assessment/           # risk_and_controls.xlsx
`-- docs/
    |-- P3_Analysis_and_Threats_Report.pdf
    `-- screenshots/
```

## Requirements

- Ubuntu (VM or native)
- Wireshark, TShark, Python 3

```bash
sudo apt update
sudo apt install wireshark tshark python3 python3-pip -y
```

## Usage

### Service inventory

Lists TCP/UDP sockets that are listening on the local machine.

```bash
python3 Python/service_inventory.py
```

### Traffic analysis

Counts packets per protocol from a Wireshark CSV export (needs a `Protocol` column).

```bash
cd Wireshark
python3 ../Python/traffic_analysis.py
```

### Attack surface commands

```bash
ip addr
ss -tuln
systemctl list-units --type=service --state=running
apt list --installed
sudo ufw status verbose
```

## Ethical use

Only capture traffic and inspect systems that you own or are authorised to assess.
Raw packet captures are excluded from the repository to avoid publishing personal data.

## Author

Team CaliB4life

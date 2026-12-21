# Zero Trust Enterprise Network Architecture

**GNS3 | Computer Networks & Cybersecurity**

## Overview

Designed and implemented a segmented enterprise network architecture based on Zero Trust principles using GNS3.

The project combines network infrastructure, firewall-based access control, intrusion detection and machine learning-assisted risk evaluation.

## Technologies

- **Networking:** Cisco IOS, VLANs, 802.1Q, STP/Rapid PVST+, TCP/IP
- **Firewall & VPN:** OPNsense, firewall rules, VPN, TOTP-based MFA
- **Monitoring:** Suricata IDS, Wireshark
- **Database:** PostgreSQL
- **Programming:** Python, SQL, Bash
- **Machine Learning:** Isolation Forest
- **Environment:** GNS3, Ubuntu Linux

## Implemented Features

- Enterprise network segmentation using VLANs.
- Cisco switch configuration and trunk links.
- Redundant links and Rapid PVST+ failover testing.
- OPNsense firewall configuration and access control.
- VPN remote access with multi-factor authentication.
- Suricata-based network traffic monitoring.
- ML-based anomaly detection for selected HTTP traffic.
- Python-based risk evaluation and dynamic firewall alias management through the OPNsense API.

## Architecture

The network includes separate segments for users, application servers, databases, management, monitoring and guest devices.

The VPN client communicates with the AppServer over HTTP. Suricata and the ML detector analyse this traffic and provide security signals to the Risk Evaluator. The Policy Engine uses the resulting risk score to dynamically control the VPN client's access to the protected Database Server.

## Experimental Results

- Verified VLAN segmentation and firewall access rules.
- Tested redundant network links and failover.
- Verified VPN connectivity and TOTP-based MFA.
- Evaluated Suricata detection and ML anomaly classification.
- Demonstrated dynamic restriction and recovery of database access through OPNsense firewall aliases.

## Repository Contents

- `screenshots/` — network topology, configurations and experimental results.
- `configurations/` — sanitized switch and firewall configuration examples.
- `scripts/` — Python monitoring, ML and policy enforcement components.

## Limitations

This project was implemented and evaluated in a GNS3 laboratory environment. ML detection was tested on a limited dataset and selected traffic scenarios.

**Note:** Sensitive credentials, private keys and authentication secrets are excluded from this repository.

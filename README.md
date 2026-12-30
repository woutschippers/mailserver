
# Secure Mail Server Infrastructure

## Project Overview

This project covers the design, implementation and security hardening of a self-hosted Linux mail server, built from scratch without containers or preconfigured mail server solutions.

The primary objective was to strengthen my technical expertise as an Information Security Officer by translating information security principles into practical infrastructure and operational security controls.

## Key Achievements

- Achieved a 100% score on the Internet.nl email security test.
- Implemented secure inbound and outbound email communication.
- Configured SPF, DKIM, DMARC, DNSSEC and DANE.
- Hardened the underlying Linux infrastructure.
- Automated TLS certificate renewal.
- Implemented spam filtering and brute-force protection.
- Developed automated monitoring with 44 health checks.
- Implemented encrypted off-site backups and validated file restoration.
- Successfully validated email delivery to Gmail.

## Technology Stack

| Component | Technology |
|---|---|
| Operating system | Ubuntu Server 24.04 LTS |
| Infrastructure | Hetzner Cloud |
| Mail transfer | Postfix |
| Mail access | Dovecot |
| Spam filtering | Rspamd |
| Data storage | Redis |
| DNS resolver | Unbound |
| DNS management | Cloudflare |
| TLS certificates | Let's Encrypt / Certbot |
| Firewall | UFW |
| Brute-force protection | Fail2ban |
| Backup and recovery | Restic / Backblaze B2 |
| Monitoring | Python, systemd and Healthchecks.io |

## Security Approach

The project followed a structured Secure Software Development Life Cycle (SSDLC), incorporating:

- Security requirements and risk assessment
- Technical architecture design
- Architecture decision records
- Secure configuration and implementation
- Security testing and validation
- Operational monitoring
- Backup and recovery procedures

## Documentation

Detailed technical documentation will cover:

- System architecture
- Infrastructure implementation
- Security controls and hardening
- Monitoring and alerting
- Backup and recovery
- Security testing and validation

## Security Assessment

The 100% Internet.nl score demonstrates compliance with the modern internet standards assessed by its email security test. It does not imply that the infrastructure is free from vulnerabilities or operational risks.



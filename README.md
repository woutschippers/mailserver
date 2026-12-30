
# Secure Mail Server Infrastructure

Self-hosted Linux mail infrastructure, designed, implemented and hardened from scratch without containers or preconfigured mail server solutions.

**Internet.nl email security score: 100% | 44/44 healthy monitoring checks | Internet.nl Hall of Fame**

[View official Internet.nl assessment](https://internet.nl/mail/woutschippers.nl/2153864/)

## Project Overview

As an Information Security Officer, I initiated this project to bridge the gap between security governance and hands-on technical implementation.

The objective was to design, implement and validate secure, reliable and maintainable email infrastructure, applying information security principles throughout the project lifecycle.

## Key Achievements

- Achieved a 100% score on the Internet.nl email security test.
- Implemented authenticated email submission and encrypted mailbox access.
- Configured SPF, DKIM, DMARC, DNSSEC and DANE.
- Hardened the underlying Linux infrastructure.
- Automated TLS certificate renewal and validated the renewal procedure.
- Implemented spam filtering and brute-force protection.
- Developed automated monitoring with 44 health checks.
- Implemented encrypted off-site backups and validated file restoration.
- Successfully tested email delivery to Gmail.

## Technology Stack

| Component | Technology |
|---|---|
| Operating system | Ubuntu Server 24.04 LTS |
| Infrastructure | Hetzner Cloud |
| Mail transfer | Postfix |
| Mailbox access and local delivery | Dovecot |
| Spam filtering and DKIM signing | Rspamd |
| Application data store | Redis |
| Recursive DNS resolver | Unbound |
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

## Project Documentation

| Document | Description |
|---|---|
| [System Architecture](docs/architecture.md) | Infrastructure components, architecture diagram and design principles |
| [Project Case Study](docs/case-study.md) | Implementation, technical challenges, security controls and validation results |
| [Internet.nl Assessment](https://internet.nl/mail/woutschippers.nl/2153864/) | Independent assessment of modern internet standards |

## Security Assessment

| Metric | Result |
|---|---|
| Internet.nl email security score | 100% |
| Internet.nl Hall of Fame | Listed |
| Operational health checks | 44/44 healthy |
| Backup execution | Successful |
| File restoration test | Passed |
| Validation date | 30 December 2026 |

The Internet.nl score reflects the standards assessed by its email security test. It does not constitute a comprehensive penetration test or guarantee that the infrastructure is free from vulnerabilities.

## Author

**Wout Schippers**  
Information Security Officer

[LinkedIn](https://www.linkedin.com/in/wout-schippers-665691192/)

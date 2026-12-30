
# Project Case Study

## Objective

As an Information Security Officer, I wanted to bridge the gap between security governance and hands-on technical implementation.

The objective was to design, implement and validate a secure, self-hosted email infrastructure without relying on containers or preconfigured mail server solutions.

## Implementation

The project was divided into four main phases:

| Phase | Scope |
|---|---|
| Planning | Requirements, risk assessment and architecture design |
| Infrastructure | Linux deployment, server hardening, DNS and TLS |
| Mail services | SMTP, IMAP, spam filtering and email authentication |
| Operations | Monitoring, backup, recovery and security validation |

## Security Controls

| Security domain | Implemented controls |
|---|---|
| Access control | SSH key authentication, restricted administrative access |
| Network security | Default-deny firewall and limited public exposure |
| Email authentication | SPF, DKIM and DMARC |
| Transport security | STARTTLS, DNSSEC and DANE |
| Threat protection | Rspamd and Fail2ban |
| Vulnerability management | Automated security updates |
| Availability monitoring | 44 automated health checks and external alerting |
| Data protection | Encrypted off-site backups and file restoration testing |

## Technical Challenges

### DNS resolution and spam filtering

Initial DNS blocklist queries encountered limitations when using shared DNS resolvers. A dedicated recursive Unbound resolver with DNSSEC validation was implemented to address these issues.

### Monitoring and operational visibility

A custom Python-based monitoring solution was developed, using 11 collectors and 44 health checks. External alerting was integrated through Healthchecks.io.

### Backup and recovery

Encrypted daily backups were implemented using Restic and Backblaze B2, with a retention policy of:

- 7 daily recovery points
- 4 weekly recovery points
- 6 monthly recovery points

An isolated file restoration test was successfully completed.

## Validation

The project included positive and negative security tests covering:

- SMTP relay restrictions
- Authenticated sender restrictions
- Spam rejection using GTUBE
- DNSSEC validation
- DKIM signature verification
- TLS and DANE validation
- Monitoring and alerting
- Backup integrity and file restoration
- External email delivery to Gmail

## Residual Risks

- Single-server architecture without high availability.
- Full disaster recovery on a replacement server has not been tested.
- Backups are encrypted but not immutable.
- Ongoing maintenance, patching and monitoring remain necessary.
- External email deliverability depends partly on third-party reputation systems.

## Lessons Learned

This project strengthened my understanding of how security requirements translate into technical controls, operational processes and measurable validation results.

It also demonstrated that implementing security controls is only one part of information security. Maintaining their effectiveness, validating recovery capabilities and understanding residual risks are equally important.


## Final Operational Validation

Validation performed on 30 December 2026.

| Control | Observed result | Status |
|---|---|---|
| Core services | All six checked services active | PASS |
| Postfix instance | Active | PASS |
| Dovecot configuration | Valid | PASS |
| Rspamd configuration | Valid | PASS |
| Unbound configuration | Valid | PASS |
| Monitoring | 44/44 healthy checks | PASS |
| Daily backup | Successful execution | PASS |
| Mail queue | Empty | PASS |
| Failed systemd units | 0 | PASS |
| DNSSEC validation | Authenticated Data (AD) flag | PASS |
| Outbound SMTP DANE policy | Configured | PASS |
| DMARC policy | p=reject | PASS |

### External Assessment

- Internet.nl email security score: 100%.
- Listed in the Internet.nl Email Hall of Fame.

These results represent a point-in-time operational validation
and do not constitute a comprehensive penetration test or
guarantee of continued availability or security.

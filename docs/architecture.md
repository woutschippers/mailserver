# System Architecture

## 1. Architecture Overview

The mail infrastructure is hosted on a single ARM64 virtual private server running Ubuntu Server 24.04 LTS.

All core services are installed natively on the operating system, without containers or preconfigured mail server solutions.

## 2. Logical Architecture

```mermaid
flowchart TD
    Internet[External Mail Servers]
    Client[Email Client]
    DNS[Cloudflare Authoritative DNS]

    subgraph VPS[Hetzner Cloud - Ubuntu Server]
        Firewall[UFW Firewall]
        Postfix[Postfix - SMTP]
        Dovecot[Dovecot - IMAP / LMTP / Authentication]
        Rspamd[Rspamd - Spam Filtering and DKIM]
        Redis[(Redis)]
        Unbound[Unbound - DNSSEC Resolver]
        Maildir[(Maildir Storage)]
        Certbot[Certbot]
        Fail2ban[Fail2ban]
        Monitoring[Python Monitoring - 44 Checks]
        Restic[Restic]
        Data[Configuration and Application Data]

        Firewall <-->|SMTP 25 / 587| Postfix
        Firewall <-->|IMAPS 993| Dovecot
        Postfix <-->|Milter| Rspamd
        Postfix -->|LMTP / SASL| Dovecot
        Rspamd --> Redis
        Rspamd --> Unbound
        Postfix --> Unbound
        Dovecot <--> Maildir

        Certbot -->|TLS Certificates| Postfix
        Certbot -->|TLS Certificates| Dovecot
        Fail2ban -.->|Temporary IP bans - netfilter| Firewall

        Maildir --> Restic
        Data --> Restic

        Monitoring -.-> Postfix
        Monitoring -.-> Dovecot
        Monitoring -.-> Rspamd
        Monitoring -.-> Redis
        Monitoring -.-> Unbound
    end

    Internet <-->|SMTP 25| Firewall
    Client <-->|SMTP 587 / IMAPS 993| Firewall
    Internet -.->|MX and Security Records| DNS
    Certbot -.->|ACME DNS-01| DNS
    Restic -->|Encrypted Backups| B2[(Backblaze B2)]
    Monitoring -->|Heartbeat| HC[Healthchecks.io]
```

## 3. Infrastructure Components

| Component | Responsibility |
|---|---|
| Hetzner | Virtual server hosting |
| TransIP | Domain registration |
| Cloudflare | Authoritative DNS and DNSSEC |
| Postfix | Incoming and outgoing email transport |
| Dovecot | Authentication, mailbox access and local delivery |
| Rspamd | Spam filtering and DKIM signing |
| Redis | Storage of Rspamd operational data |
| Unbound | Recursive DNS resolution and DNSSEC validation |
| Certbot | Automated TLS certificate renewal |
| UFW | Network access control |
| Fail2ban | Protection against repeated authentication failures |
| Restic | Encrypted backup and restoration |
| Healthchecks.io | External monitoring and alerting |

## 4. Network Exposure

| Port | Protocol | Purpose |
|---|---|---|
| 25 | SMTP | Server-to-server email transport |
| 587 | SMTP Submission | Authenticated outbound email |
| 993 | IMAPS | Encrypted mailbox access |

Administrative SSH access is restricted to authorised management addresses.

Internal services, including Redis and Rspamd management interfaces, are not publicly exposed.

## 5. Design Principles

The architecture is based on the following security principles:

- Defence in depth
- Least privilege
- Minimal network exposure
- Separation of service responsibilities
- Secure communication
- Automated certificate management
- Continuous monitoring
- Recoverability

## 6. Architectural Limitations

The infrastructure operates on a single VPS and therefore does not provide high availability.

Encrypted off-site backups reduce the impact of data loss, but do not eliminate service downtime in the event of infrastructure failure.

Backup restoration has been validated at file level. A complete disaster recovery exercise remains a potential future improvement.

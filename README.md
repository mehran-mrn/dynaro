# DDNS SaaS Platform — Technical Documentation

> **Version:** 1.0 — MVP Phase
> **Stack:** Laravel · Go · Redis · MySQL · Cloudflare API
> **Last Updated:** 2024

---

## Table of Contents

1. [Product Overview](#product-overview)
2. [System Architecture](#system-architecture)
3. [DNS Override Layer (MVP Core)](#dns-override-layer)
4. [Update Protocol Compatibility](#update-protocol-compatibility)
5. [Database Schema](#database-schema)
6. [API Reference](#api-reference)
7. [Queue & Worker System](#queue--worker-system)
8. [Security & Abuse Prevention](#security--abuse-prevention)
9. [Client Integration Guide](#client-integration-guide)
10. [Deployment & Infrastructure](#deployment--infrastructure)
11. [Roadmap](#roadmap)

---

## Product Overview

A low-cost Dynamic DNS (DDNS) SaaS platform targeting home lab users, MikroTik/OpenWRT router owners, IoT/CCTV deployments, and small server hosting users in the Iranian market.

**Core Value Proposition**

- Native DynDNS v2 & No-IP protocol compatibility (no new client needed on routers)
- Extremely low pricing compared to global providers
- Persian control panel with local payment gateway support
- Fast DNS propagation via Cloudflare API (MVP) → self-hosted DNS cluster (Phase 2)

---

## System Architecture

### High-Level Flow

```
Router / Device
    │
    │  DNS query: "members.dyndns.org" ?
    ▼
Go DNS Override Server  ──────────────────────────────────────────────────────────────────
    │  Override rule matched → returns OUR server IP                                      │
    │  All other queries → forwarded to 8.8.8.8                                           │
    ▼                                                                                     │
Laravel API Server                                                                        │
    │  Authenticates request                                                              │
    │  Validates IP & rate limits                                                         │
    │  Pushes job to Redis queue                                                          │
    │  Returns DynDNS-format response                                                     │
    ▼                                                                                     │
Redis Queue                                                                               │
    │                                                                                     │
    ▼                                                                                     │
DNS Worker (Laravel)                                                                      │
    │  Calls Cloudflare API to update A/AAAA record                                       │
    │  Logs result to MySQL                                                                │
    └──────────────────────────────────────────────────────────────────────────────────────
```

### Component Responsibilities

| Component | Technology | Role |
|---|---|---|
| **DNS Override Server** | Go + `miekg/dns` | Intercepts provider domain queries, redirects to our API |
| **API Server** | Laravel 11 | Authentication, protocol emulation, rate limiting, billing |
| **Queue** | Redis + Laravel Horizon | Async DNS update jobs with priority levels |
| **DNS Worker** | Laravel Queue Worker | Calls Cloudflare/self-hosted DNS API |
| **Database** | MySQL 8 | Persistent state, logs, billing records |
| **Cache** | Redis | Rate limits, session, DNS rule cache |
| **DNS Provider (MVP)** | Cloudflare API | Actual DNS record management |

---

## DNS Override Layer

### The Problem

Routers and modems have hardcoded DDNS provider lists (DynDNS, No-IP, D-Link, etc.) with no option to add custom providers. Updating all router firmwares is not feasible.

### The Solution

Users set **our DNS server IP** as their router's DNS server. Our Go DNS server:

1. Intercepts queries for known provider domains
2. Returns **our API server IP** instead of the real provider IP
3. Forwards all other DNS queries normally to upstream (8.8.8.8)

The router sends its update request to the real provider's domain — but that domain now resolves to our server. Our API speaks the same protocol, so the router never knows the difference.

### Covered Providers

| Provider | Intercepted Domains |
|---|---|
| **DynDNS** | `members.dyndns.org`, `domains.dyndns.org`, `update.dyndns.org` |
| **No-IP** | `dynupdate.no-ip.com`, `dns.no-ip.com` |
| **Dynu** | `api.dynu.com`, `update.dynu.com` |
| **DuckDNS** | `www.duckdns.org`, `duckdns.org` |
| **D-Link** | `ns.dlinkddns.com` |

### Go DNS Server — Core Logic

```go
package main

import (
    "log"
    "github.com/miekg/dns"
)

// Loaded from database at startup and refreshed every 60s
var overrideRules map[string]string

func handleDNS(w dns.ResponseWriter, r *dns.Msg) {
    m := new(dns.Msg)
    m.SetReply(r)
    m.RecursionAvailable = false // NOT an open resolver

    for _, q := range r.Question {
        if ip, ok := overrideRules[q.Name]; ok {
            rr, _ := dns.NewRR(q.Name + " 60 IN A " + ip)
            m.Answer = append(m.Answer, rr)
            logQuery(q.Name, ip, w.RemoteAddr().String(), true)
            w.WriteMsg(m)
            return
        }
    }
    // Forward non-override queries to upstream
    forwardToUpstream(r, w)
}
```

> ⚠️ **Security Note:** The DNS server must NOT be a recursive resolver for the public. It only answers override queries and forwards everything else. It must never respond to arbitrary recursive queries to prevent DNS amplification abuse.

### Rule Cache Refresh

The Go server loads `dns_override_rules` from MySQL at startup and refreshes every 60 seconds. This allows adding new provider domains without restarting the server.

---

## Update Protocol Compatibility

### DynDNS v2 (Primary)

Most routers support this protocol natively.

**Request**

```
GET /nic/update?hostname=myhost.myddns.ir&myip=1.2.3.4
Authorization: Basic base64(username:password)
User-Agent: RouterBrand/1.0
```

**Response Codes**

| Code | Meaning |
|---|---|
| `good 1.2.3.4` | Update successful |
| `nochg 1.2.3.4` | IP unchanged, no update needed |
| `badauth` | Invalid credentials |
| `nohost` | Hostname not found or not owned by user |
| `abuse` | Account flagged for abuse |
| `911` | Server error, client should retry later |

### No-IP Protocol

```
GET /nic/update?hostname=myhost.myddns.ir&myip=1.2.3.4
Authorization: Basic base64(email:password)
Host: dynupdate.no-ip.com
```

Response format is identical to DynDNS v2.

### Token API (Native / Clients)

For our own desktop/CLI clients that don't need protocol emulation:

```
GET /api/v1/update?hostname=myhost.myddns.ir&myip=1.2.3.4
Authorization: Bearer <update_token>
```

**Response (JSON)**

```json
{
  "status": "success",
  "hostname": "myhost.myddns.ir",
  "old_ip": "1.1.1.1",
  "new_ip": "1.2.3.4",
  "ttl": 60,
  "propagated_in_ms": 320
}
```

---

## Database Schema

### Overview — 17 Tables + 2 Seed Migrations

```
┌─────────────────────────────────────────────────────────────────────┐
│  CORE AUTH           │  BILLING              │  DNS CORE             │
│  ─────────────────   │  ─────────────────    │  ─────────────────    │
│  users               │  plans                │  zones                │
│  user_tokens         │  subscriptions        │  hostnames            │
│                      │  invoices             │                       │
├─────────────────────────────────────────────────────────────────────┤
│  UPDATE ENGINE       │  DNS OVERRIDE (MVP)   │  SECURITY             │
│  ─────────────────   │  ─────────────────    │  ─────────────────    │
│  update_logs         │  dns_override_rules   │  abuse_reports        │
│  update_queue        │  dns_query_logs       │  ip_blocklist         │
│  rate_limits         │                       │  audit_logs           │
│                      │                       │  notifications        │
│                      │                       │  system_settings      │
└─────────────────────────────────────────────────────────────────────┘
```

### Key Design Decisions

**`hostnames.cf_record_id`**
Stores the Cloudflare DNS Record ID after first creation. Required for PUT requests to Cloudflare API (updates need the record ID, not just the domain name).

**`update_logs.emulated_provider`**
Records which provider protocol was emulated (`dyndns`, `noip`, `dynu`, etc.). Used for analytics: which router brands are most common among users.

**`update_queue.priority`**
Copied from the user's plan at job creation time. The worker fetches jobs ordered by `priority ASC, scheduled_at ASC` — Pro users get their DNS updated before Free users during traffic spikes.

**`update_logs` — no `updated_at`**
Log records are immutable. Only `created_at` is needed. Using `bigIncrements` (not UUID) for high-volume insert performance.

**`rate_limits` — dual layer**
Redis handles real-time rate limiting (fast). MySQL `rate_limits` table stores persistent state for blocked IPs that survive Redis restarts and for audit purposes.

### Foreign Key Dependency Order

```
users
  ├── user_tokens
  ├── subscriptions ── plans
  │     └── invoices
  └── hostnames ── zones
        ├── update_logs
        │     └── update_queue
        └── abuse_reports

dns_override_rules
  └── dns_query_logs
```

---

## API Reference

### Authentication

All API endpoints (except `/nic/update` which uses Basic Auth) require:

```
Authorization: Bearer <api_key>
```

API keys are stored as `SHA-256(token)` in `user_tokens.token_hash`. The plaintext token is shown **once** at creation and never stored.

### Endpoints

#### Update IP (DynDNS compatible)

```
GET /nic/update
```

| Parameter | Required | Description |
|---|---|---|
| `hostname` | ✅ | Full FQDN, e.g. `myhost.myddns.ir` |
| `myip` | ✅ | New IPv4 address |
| `myipv6` | ❌ | New IPv6 address (optional) |

---

#### List Hostnames

```
GET /api/v1/hostnames
Authorization: Bearer <api_key>
```

---

#### Create Hostname

```
POST /api/v1/hostnames
Content-Type: application/json

{
  "label": "myserver",
  "zone_id": "uuid",
  "ttl": 60,
  "description": "Home lab server",
  "wildcard_enabled": false
}
```

---

#### Delete Hostname

```
DELETE /api/v1/hostnames/{id}
Authorization: Bearer <api_key>
```

---

#### Get Current IP (CheckIP)

```
GET /checkip
```

Returns the caller's IP address in plain text. Used by some routers to detect their public IP before sending an update.

---

## Queue & Worker System

### Job Lifecycle

```
API receives update request
    │
    ├── Validate auth & rate limit
    ├── Write to update_logs (status: processing)
    │
    ▼
Push to Redis queue (priority from user plan)
    │
    ▼
DNS Worker picks up job
    │
    ├── Call Cloudflare API (PUT /zones/{zone_id}/dns_records/{record_id})
    │
    ├── SUCCESS → update hostnames.current_ipv4
    │           → update update_logs (status: success, dns_propagated_at: now)
    │           → send webhook if configured
    │           → delete from update_queue
    │
    └── FAILURE → increment update_queue.attempts
                → if attempts < max_attempts: reschedule with backoff
                → if attempts == max_attempts: status = 'dead', alert admin
```

### Priority Levels

| Plan | Queue Priority | Typical Propagation |
|---|---|---|
| Pro | 1 (highest) | < 5 seconds |
| Basic | 5 | < 15 seconds |
| Free | 9 (lowest) | < 60 seconds |

### Backoff Strategy

```
Attempt 1: immediate
Attempt 2: +30 seconds
Attempt 3: +5 minutes
→ Dead: admin alert, user notification
```

### Laravel Horizon Configuration

```php
// config/horizon.php
'environments' => [
    'production' => [
        'dns-high'   => ['queue' => ['dns-priority-1'], 'processes' => 5],
        'dns-normal' => ['queue' => ['dns-priority-5'], 'processes' => 3],
        'dns-low'    => ['queue' => ['dns-priority-9'], 'processes' => 2],
    ]
]
```

---

## Security & Abuse Prevention

### Rate Limiting — Layers

| Layer | Limit | Storage |
|---|---|---|
| Per source IP | 30 requests / minute | Redis |
| Per hostname | 1 update / 30 seconds (Free), 1 / 10s (Pro) | Redis |
| Per user | 100 updates / hour | Redis |
| Per token | 200 requests / hour | Redis |

Persistent blocks (>1 hour) are written to `rate_limits` MySQL table for durability.

### IP Blocklist

The `ip_blocklist` table supports CIDR notation. Before processing any update request, the source IP is checked against active blocklist entries.

```php
// Example: block entire ASN range
INSERT INTO ip_blocklist (cidr, reason, source) 
VALUES ('185.220.0.0/16', 'Tor exit nodes', 'manual');
```

Integration with **AbuseIPDB** and **Spamhaus** is planned for Phase 2 via the `source` field.

### Abuse Reports

When a hostname is reported for abuse (phishing, malware, C2), the flow is:

1. Report created in `abuse_reports` with `status: open`
2. If `abuse_auto_suspend` setting is `true` → hostname immediately set to `status: abuse`
3. Admin reviews and resolves or dismisses
4. On resolve: hostname suspended permanently, user notified

### Token Security

- Tokens are hashed with SHA-256 before storage — the plaintext is never retrievable
- `token_prefix` (first 12 chars) is stored for display: `ddns_abc12...`
- Token rotation: user can create new token, then revoke old one — overlap period supported
- All token activity logged in `audit_logs`

### Open Resolver Prevention

The Go DNS server **must not** function as a public recursive resolver:

```go
// Reject queries for non-override domains from public IPs
// Only respond to override rules OR forward to upstream
// NEVER recursively resolve arbitrary domains
m.RecursionAvailable = false
```

---

## Client Integration Guide

### MikroTik RouterOS

In RouterOS, go to **IP → Cloud** or use the DDNS script:

```routeros
/tool fetch url="http://members.dyndns.org/nic/update?hostname=myhost.myddns.ir&myip=[/ip address get [find interface=ether1] address]" \
  user=your@email.com password=your_api_key
```

**DNS Server Setup (required):** Set our DNS server IP in RouterOS:

```
/ip dns set servers=<OUR_DNS_SERVER_IP>
```

### OpenWRT

Install `ddns-scripts` package, then configure `/etc/config/ddns`:

```
config service "myddns"
    option service_name "dyndns.org"
    option username "your@email.com"
    option password "your_api_key"
    option domain "myhost.myddns.ir"

# Also set DNS server
config dnsmasq
    list server <OUR_DNS_SERVER_IP>
```

### Windows Client (Planned)

A Windows background service that:
1. Monitors network interface IP changes
2. Sends token-based API update when IP changes
3. Runs on system startup
4. Shows tray icon with last update status

### Linux Daemon (Planned)

Systemd service polling every 30 seconds:

```bash
#!/bin/bash
CURRENT_IP=$(curl -s https://checkip.myddns.ir)
LAST_IP=$(cat /var/cache/ddns/last_ip)

if [ "$CURRENT_IP" != "$LAST_IP" ]; then
    curl -s -H "Authorization: Bearer $TOKEN" \
      "https://api.myddns.ir/api/v1/update?hostname=$HOSTNAME&myip=$CURRENT_IP"
    echo "$CURRENT_IP" > /var/cache/ddns/last_ip
fi
```

---

## Deployment & Infrastructure

### MVP Infrastructure (Phase 1)

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Single VPS (4 vCPU / 8GB RAM)             │
│                                                                     │
│  ┌─────────────┐   ┌─────────────┐   ┌──────────────────────────┐  │
│  │  Nginx      │   │  Laravel    │   │  Go DNS Server           │  │
│  │  (proxy)    │──▶│  (API)      │   │  port: 53/UDP            │  │
│  │  port: 80   │   │  php-fpm    │   │  Rules refreshed: 60s    │  │
│  │  port: 443  │   │             │   └──────────────────────────┘  │
│  └─────────────┘   └──────┬──────┘                                  │
│                           │                                         │
│                    ┌──────▼──────┐   ┌──────────────────────────┐  │
│                    │  Redis      │   │  MySQL 8                 │  │
│                    │  (queue +   │   │  (persistent state)      │  │
│                    │   cache +   │   └──────────────────────────┘  │
│                    │   rate lim) │                                  │
│                    └──────┬──────┘                                  │
│                           │                                         │
│                    ┌──────▼──────┐                                  │
│                    │  Horizon    │                                  │
│                    │  Workers    │                                  │
│                    └─────────────┘                                  │
└─────────────────────────────────────────────────────────────────────┘
                           │
                    ┌──────▼──────┐
                    │  Cloudflare │  ← DNS zone managed here (MVP)
                    │  API        │
                    └─────────────┘
```

### Environment Variables

```env
# App
APP_KEY=
APP_URL=https://myddns.ir

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=ddns
DB_USERNAME=ddns_user
DB_PASSWORD=

# Redis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=

# DNS Override Server
DNS_OVERRIDE_SERVER_IP=YOUR_VPS_IP  # This IP is returned for all override queries

# Cloudflare
CLOUDFLARE_API_TOKEN=
CLOUDFLARE_ACCOUNT_ID=

# Payment
ZARINPAL_MERCHANT_ID=

# Abuse
ABUSEIPDB_API_KEY=
```

### Deployment Commands

```bash
# First deploy
php artisan migrate
php artisan db:seed
php artisan horizon:install
supervisorctl start horizon

# Go DNS server
go build -o ddns-dns-server ./cmd/dns
./ddns-dns-server --db-dsn="user:pass@tcp(127.0.0.1:3306)/ddns" --listen=":53"
```

---

## Roadmap

### Phase 1 — MVP ✅ (Current)

- [x] Database schema & migrations
- [ ] DynDNS v2 & No-IP protocol emulation
- [ ] Go DNS override server
- [ ] Cloudflare API integration
- [ ] Laravel API (auth, rate limiting, update endpoint)
- [ ] User control panel (basic)
- [ ] MikroTik setup guide
- [ ] Manual payment (Zarinpay/bank transfer)

### Phase 2 — Growth

- [ ] Automated subscription billing (ZarinPal)
- [ ] Windows & Linux client apps
- [ ] IPv6 (AAAA record) support
- [ ] Wildcard subdomains
- [ ] Webhook on IP change
- [ ] Multiple DNS node deployment
- [ ] AbuseIPDB / Spamhaus integration
- [ ] Self-hosted PowerDNS cluster (replace Cloudflare dependency)

### Phase 3 — Scale

- [ ] Anycast DNS (GeoDNS)
- [ ] Enterprise plan & SLA
- [ ] Reseller API
- [ ] Mobile monitoring app
- [ ] Custom domain support (bring your own domain)

---

## Glossary

| Term | Definition |
|---|---|
| **DDNS** | Dynamic DNS — maps a fixed hostname to a changing IP address |
| **FQDN** | Fully Qualified Domain Name — complete hostname, e.g. `myserver.myddns.ir` |
| **TTL** | Time To Live — how long DNS resolvers cache a record (seconds) |
| **DynDNS v2** | The de-facto standard DDNS update protocol supported by most routers |
| **DNS Override** | Technique of intercepting DNS queries for specific domains and returning our own IP |
| **Open Resolver** | A DNS server that answers recursive queries from any IP — a DDoS risk to avoid |
| **Horizon** | Laravel's Redis queue dashboard and worker management tool |
| **Propagation** | Time from IP update request to DNS resolvers worldwide seeing the new IP |
| **Grace Period** | Days after subscription expiry before service is suspended |

---

*Document maintained in Notion. For implementation questions, refer to the migration files in `/database/migrations/`.*

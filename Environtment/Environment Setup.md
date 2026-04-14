# Lab Environment

The environment can be a server-based or network-based gaming site ( initially i am thinking of a gaming site we can change it if another idea came up to make it realastic ) where Android devices collect gaming material online through transactions.

## Ideas

for a realistic environment so that the attacker thinks it’s a real thing

1. gaming site
2. cryptocurrency site
3. banking sector

## Model— overview

```graphql
Attacker
|
Internet (Shodan, scans, botnets)
|
[ Public Server / Domain ]
|--- Fake Crypto API (login, purchase, transactions)
|
Android Honeypot Devices/Emulators (pretend to be clients doing transactions)
|
ML-based Monitor & Log Collector
```

## Components

### Host

- AWS Free Tier or
- A local server with **public port forwarding** (using something like Ngrok or Cloudflare Tunnel). or
- DigitalOcean or
- Linod or
- A Docker Container

```graphql
VPS
├── Nginx / API Server (exposed to public) -- our public domain
├── Log Collector (DB + dashboard)
└── Docker Compose (simulated Android clients)
     ├── client1 (unique UA, device ID) -- real android device samsung a10
     ├── client2 (scripted client)
     ├── ...
     └── client7/8
```

Here’s the detailed approach

```graphql
[ with sodan or botnet or another medium which the attacker use ]
        │
        ▼
  ┌─────────────┐
  │Cryto__Server│ (Public domain, exposed intentionally)
  └─────────────┘
        │
        ├── Log Collector + Dashboard -- 
        │
        ├── Scripted Clients (Docker)
        │    ├── client1
        │    ├── client2
        │    └── client6
        │
        ├── Cloud Android Devices (2-3) (based on the cloud charge)
        │    └── Monitoring Agents (collect file/network logs)
        │    └── Fake profile, gallery , fake transections  
        │
        └── Real Android Phone
             └── Installed bait apps (Banking, Chat, Gallery)
             └── Log forwarder to VPS
             
     ------- all the device are going to sent the data to dashboard to view  -----
```

### Server - Backend

- Fake **REST API** for login, coin balance, buy items, Coins top listing
- Store logs in a database (MySQL/Postgres).
- A couple of “weak” services (HTTP, SSH, FTP) to attract attackers.

### Domain

$10/year - For realism — neamul sir will provide .

### Android Clients (Honeypot Apps)

- Need to develop a fake **Android gaming app** that talks to the server.
- Inside it, we can simulate:
    - Login
    - Earning coins
    - Fake “purchase” with transaction ID
- In reality, all actions are logged in the **honeypot database**.

These app can be run on real phones, **Android Studio** / **Genymotion** and **cloud Android environments**

### Logging & Monitoring - Frontend

Need to collect

- Attacker login attempts
- Fake purchase exploit attempts
- SQL injection / RCE attempts on API
- Network scans

Store this in database and visualize with a dashboard (Grafana/ELK stack/React frontend).

### ML Layer (Future Work) - future Work

Train models to detect patterns like

- Normal user activity vs attacker activity
- Payment fraud behavior
- Anomalous API usage

## Vps Collector — like the backbone | Database |

```graphql
Real Android        Cloud Device        Scripted Client
   │                   │                    │
   └─── Log Event ─────┼──── Log Event ─────┘
            │
            ▼
  ┌──────────────────────┐
  │ VPS Collector (API)  │
  │  • Stores log in DB  │
  │  • Triggers alert    │  # depend on the severity we can add a triger machanigm
  └──────────────────────┘
            │
            ▼
      Dashboard / Alerts
      (Web, Email, Discord)   #discord can be sued for fastest notification
```


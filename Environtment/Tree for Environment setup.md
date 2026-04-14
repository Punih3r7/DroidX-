## Full Model Overview

```graphql
HoneyDroidX/
├── emulator_setup/                
│   ├── scripted + cloud + real device
│   └── common goal is to collect log files

├── fake_environment/              # Simulated user data to lure malware
│   ├── fake_files/
│   │   ├── tax_docs.pdf
│   │   ├── photos/
│   │   └── banking_data/
│   ├── fake_sms_contacts.py
│   ├── fake_apps/
│   │   ├── WhatsAppFake.apk
│   │   ├── BankingAppClone.apk
│   └── fake_activities_simulator.py  # Simulates user activity

├── deception_engine/             # Unique deception logic
│   ├── behavior_traps/
│   │   ├── camera_trigger.py       # Triggers alert if camera is accessed
│   │   ├── mic_trigger.py          # Detects mic usage
│   │   └── gps_honeytrap.py        # Detects GPS access
│   ├── app_tamper_detection.py    # Detects runtime code injection
│   └── runtime_fake_services/     # Simulated APIs (SMS, payments)

├── ai_detection/                 # ML-based behavioral analysis
│   ├── feature_extractor.py
│   ├── model.pkl                  # Pre-trained model
│   └── live_classifier.py        # Classifies ransomware in real-time

├── monitoring/                   # Core monitoring & logging
│   ├── frida_hooks.js
│   ├── log_monitor.py
│   ├── file_system_watcher.py
│   ├── api_call_monitor.py
│   └── event_log_collector.py

├── alert_system/                 # Multi-channel alerting
│   ├── discord_alert.py
│   ├── email_alert.py
│   ├── local_log_alert.py
│   └── trigger_response.py       # Auto-snapshot, system lockdown

├── honeynet_control_center/      # Web dashboard to manage & visualize
│   ├── [app.py](<http://app.py/>)                    # Flask/Django dashboard
│   ├── templates/
│   └── static/

├── test_samples/                 # Malware APKs (NEVER RUN OUTSIDE VM)
│   ├── ransomware/
│   └── trojans/

├── logs/                         # Captured behaviors
│   ├── system_logs/
│   ├── ai_classification_logs/
│   ├── attack_sessions/
│   └── pcap_network_data/

├── sandbox_replay/               # Replay attacks for training or demos
│   ├── replay_engine.py
│   └── session_scenarios/

├── scripts/                      # Automation scripts
│   ├── init_env.sh
│   ├── run_all_monitors.sh
│   └── generate_fake_data.py

├── [README.md](<http://readme.md/>)
└── LICENSE
```

## Device Overview how they use

```graphql
[ Internet / Attacker ]
        │
        ▼
┌───────────────────────┐
│     VPS Server        │ (Public domain, open ports intentionally)
│  ───────────────────  │
│  • Nginx / API        │
│  • Log Collector DB   │
│  • Real-Time Alert    │ 
│  • Dashboard          │
└───────────────────────┘
        │
        ├── Docker Scripted Clients
        │    ├── client1 (fake Android UA, sends requests)   #UA = user agent
        │    ├── client2 ...
        │    └── client7
        │    └─► Collect basic logs:
        │         - Login attempts
        │         - SQLi/XSS payloads (If is happens)
        │         - IP + headers -- for collect
        │
        ├── Cloud Android Devices (2-3)
        │    └─► Monitoring Agent (in emulator):
        │         - File system watch (photo theft, data exfil)
        │         - Process monitor (malware execution)
        │         - Network capture (packets)
        │         - Send logs → VPS collector
        │
        └── Real Android Device
             └─► Installed bait apps (banking, gallery, chat)
             └─► Monitoring App:
                  - Capture logs & screenshots
                  - Send data → VPS
                  - Trigger push notification when new attack occurs

```

Textual Diagram

```jsx
Internet (attackers)
    ↓
Domain -> Public VPS (honeypot server / Nginx)
    ├─ Collector API (Flask/FastAPI)
    ├─ DB (MySQL/Postgres on VPS disk)  ← backups/snapshots
    ├─ Dashboard/Alerting (Grafana / Discord webhook)
    └─ Internal Network (bridge)
         ├─ Docker scripted clients (client1..clientN) → push logs
         ├─ Cloud Android emulators (2–3) → monitoring agent → push logs
         └─ Real Android phone → log forwarder → push logs
    └─ Egress Control / C2 Sink (iptables / local proxy) — blocks/records outbound C2

```
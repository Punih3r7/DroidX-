```
             Internet / Clients
                    ↓
             domain.com (DNS)
                    ↓
         -------------------------
         |    Hetzner CX42 VM     |  <---- public IP (e.g. 1.2.3.4)
         |  (Ubuntu/Debian)       |
         |                        |
         |  ┌───────────────┐     |
         |  │  NGINX (80/443)│ ◀─ ─┤  domain.com -> public IP (A record)
         |  └──────┬────────┘     |
         |         │ proxy_pass   |
         |         ▼              |
         |  ┌───────────────┐     |
         |  │ Gunicorn/uWSGI│     |
         |  │  (127.0.0.1:8000)  │
         |  └──────┬────────┘     |
         |         │ WSGI         |
         |         ▼              |
         |  ┌───────────────┐     |
         |  │ Flask server  │     |
         |  │ server.py     │     |
         |  └───────────────┘     |
         |                        |
         |  (optional) DB, logs,  |
         |   monitoring, backups  |
         -------------------------
```

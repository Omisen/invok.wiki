# Odoo Auto Installer

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Installer bash con raccolta input guidata per **Odoo 16 / 17 / 18 / 19** su Ubuntu ≥ 22.04 e Debian ≥ 11.  
Gestisce dipendenze di sistema, PostgreSQL, virtualenv Python, servizio systemd e (opzionale) Nginx come reverse proxy.

---

## Requisiti

| Requisito | Dettaglio |
|-----------|-----------|
| OS | Ubuntu ≥ 22.04 **o** Debian ≥ 11 |
| Utente | utente normale con accesso `sudo` (non login diretto come root) |
| Disk | ≥ 5 GB liberi |
| Porte | 8069 (Odoo) libera; 80/443 se si usa Nginx |

---

## Installazione rapida

```bash
# 1. Clona il repository
git clone https://github.com/Omisen/auto-installer-odoo.git
cd auto-installer-odoo

# 2. Rendi eseguibile lo script
chmod +x installer.sh

# 3. Avvia l'installazione (utente normale con sudo)
sudo ./installer.sh
```
---

## Documentazione tecnica

| Modulo | Descrizione |
|--------|-------------|
| [checks.sh](./docs/check.md) | Controlli prerequisiti (sudo, OS, porte, disco) |
| [system.sh](./docs/system.md) | Dipendenze APT e wkhtmltopdf |
| [postgres.sh](./docs/postgres.md) | Setup PostgreSQL e utente DB |
| [odoo.sh](./docs/odoo.md) | Installazione Odoo e virtualenv |
| [config.sh](./docs/config.md) | Generazione configurazione da template |
| [systemd.sh](./docs/systemd.md) | Servizio systemd (unit, enable, start) |
| [nginx.sh](./docs/nginx.md) | Reverse proxy Nginx |
| [check_install.sh](./docs/check_install.md) | Suite di test post-installazione |
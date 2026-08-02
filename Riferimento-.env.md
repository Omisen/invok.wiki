> Le chiavi riconosciute dal file di configurazione passato con `--config <FILE>`. Le chiavi sconosciute
> producono un warning e vengono ignorate (non è un errore).

## Parsing dichiarativo (e perché è sicuro)

Il file è letto riga per riga come `KEY=VALUE`: commenti (`#`) e righe vuote sono ignorati, gli apici
attorno al valore vengono rimossi. **Nessuna esecuzione di codice**: un valore come `$(rm -rf /)` resta
una **stringa letterale**, non viene eseguito. È la differenza chiave rispetto alla vecchia versione
bash, che faceva `source` del file (un vettore di code-execution come root).

## Chiavi riconosciute

| Chiave | Equivalente CLI | Default |
|--------|-----------------|---------|
| `ODOO_VERSION` | `--version` | `18.0` |
| `ODOO_USER` | `--odoo-user` | `odoo` |
| `DB_USER` | `--db-user` | = `ODOO_USER` |
| `DB_PASSWORD` | `--db-password` | vuota → peer auth |
| `ODOO_PORT` | `--port` | `8069` |
| `DB_NAME` | `--db-name` | `odoo` |
| `ODOO_INSTALL_DIR` | `--install-dir` | `/opt/odoo/odoo<N>` |
| `ODOO_ADMIN_PASSWD` | `--admin-passwd` | `admin` (sconsigliata) |
| `ODOO_LOGFILE` | `--logfile` | assente → journal/stdout |
| `WITH_NGINX` | `--with-nginx` | `false` |
| `NGINX_SERVER_NAME` | `--server-name` | `_` |
| `NGINX_OPEN_HTTPS_PORT` | `--open-https-port` | `false` |
| `NGINX_ENABLE_SSL` | *(nome storico della precedente)* | `false` |

`ODOO_HOME` è **costante** `/opt/odoo`: se presente nel file, viene ignorata con un warning.

Valori booleani (`WITH_NGINX`, `NGINX_OPEN_HTTPS_PORT`): `true`/`1`/`yes`/`on` = vero.

`NGINX_ENABLE_SSL` è il nome con cui la chiave è nata e **continua a funzionare**: vive nei `.env`
già distribuiti, e romperli per una questione di nomi sarebbe un danno maggiore. Il nome nuovo dice
cosa fa davvero — apre la 443 sul firewall, **non** configura TLS.

## Esempio

```bash
# configs/production.env
ODOO_VERSION=18
ODOO_USER=odoo
DB_NAME=odoo
ODOO_PORT=8069
WITH_NGINX=true
NGINX_SERVER_NAME=odoo.example.com
# NGINX_OPEN_HTTPS_PORT=true                # apre la 443; per TLS usa poi `certbot --nginx`
# ODOO_ADMIN_PASSWD=una-password-robusta   # NON usare 'admin' in produzione
```

```bash
sudo ./target/release/odoo-installer --config configs/production.env
```

Un valore da CLI ha la precedenza su quello del `.env`. Vedi
[Riferimento CLI](Riferimento-CLI) e [Uso non-interattivo e CI](Uso-non-interattivo-e-CI).

> **Protezione dei segreti**: proteggi il file `.env` se contiene `ODOO_ADMIN_PASSWD`/`DB_PASSWORD`. La
> password entra nel file di config finale (`0640 odoo:odoo`) e non viene mai loggata.

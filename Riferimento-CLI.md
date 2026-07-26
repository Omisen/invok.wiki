> Ogni flag reale del binario `odoo-installer` (da `src/cli.rs`), con il valore di default. La priorità
> di risoluzione è **CLI → `.env` → prompt interattivo → default**.

```bash
sudo ./target/release/odoo-installer [OPZIONI]
```

| Flag | Valore | Default | Note |
|------|--------|---------|------|
| `--version` | `16` \| `17` \| `18` \| `19` (o `NN.0`) | `18.0` | normalizzata a `NN.0`; `NN` è la short (nomi file/unit/servizio) |
| `--odoo-user` | identifier | `odoo` | utente di sistema |
| `--db-user` | identifier | = `--odoo-user` | ruolo PostgreSQL; un valore esplicito lo disaccoppia |
| `--db-password` | stringa | vuota | vuota → autenticazione **peer** (no password) |
| `--port` | 1–65535 | `8069` | porta HTTP di Odoo |
| `--db-name` | identifier | `odoo` | nome del database |
| `--install-dir` | path assoluto | `/opt/odoo/odoo<N>` | **deve** stare sotto `/opt/odoo` |
| `--admin-passwd` | stringa | `admin` | master password Odoo; `admin` sconsigliata (vedi sotto) |
| `--logfile` | path | — | file di log Odoo; assente → journal/stdout |
| `--with-nginx` | flag | disattivo | configura Nginx come reverse proxy |
| `--server-name` | stringa | `_` | `server_name` del vhost Nginx (catch-all di default) |
| `--enable-ssl` | flag | disattivo | blocco SSL nel vhost + apertura porta 443 |
| `--config <FILE>` | path | — | carica un file `.env` (parsing dichiarativo) |
| `--dry-run` | flag | disattivo | mostra il piano senza mutare nulla (non serve `sudo`) |
| `--aggressive-rollback` | flag | disattivo | in rollback purga anche pacchetti/PostgreSQL che di norma resterebbero |
| `--help` | flag | — | messaggio d'aiuto |

Note:
- `ODOO_HOME` è **costante** `/opt/odoo`, non modificabile da CLI.
- **`--admin-passwd admin`**: in interattivo richiede conferma esplicita; in **non-interattivo l'installer
  si ferma** (imposta una password diversa). La password non finisce mai nei log.
- **`--aggressive-rollback`**: usa con cautela — rimuove più cose in caso di rollback (bootstrap comuni,
  PostgreSQL). Il purge di PostgreSQL è comunque declinato se il cluster ospita altri database. Vedi
  [Sicurezza](Sicurezza).

Configurazione via file: **[Riferimento `.env`](Riferimento-.env)**.

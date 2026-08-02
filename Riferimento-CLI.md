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
| `--open-https-port` | flag | disattivo | apre la 443 sul firewall in vista di TLS. **Non** configura TLS: quello è compito di `certbot --nginx`, che riscrive il vhost da sé. Alias storico: `--enable-ssl` |
| `--config <FILE>` | path | — | carica un file `.env` (parsing dichiarativo) |
| `--dry-run` | flag | disattivo | mostra il piano senza mutare nulla. Gira anche senza `sudo`, ma senza privilegi alcuni step non possono ispezionare il sistema e il piano risulta incompleto — l'installer lo dice |
| `--aggressive-rollback` | flag | disattivo | in rollback purga anche pacchetti/PostgreSQL che di norma resterebbero |
| `--force` | flag | disattivo | installa anche se esiste già un manifesto, **archiviandolo** invece di sovrascriverlo |
| `--help` | flag | — | messaggio d'aiuto |

Sottocomando `rollback` (alias `uninstall`) — vedi
**[Disinstallare](Modello-di-rollback)**:

| Flag | Valore | Default | Note |
|------|--------|---------|------|
| `--state <FILE>` | path | `/var/lib/odoo-installer/state.json` | manifesto da consumare; se assente, si prova il percorso storico `/opt/odoo/.installer-state.json` |
| `--dry-run` | flag | disattivo | elenca cosa verrebbe rimosso senza toccare nulla; non serve `sudo` |
| `--aggressive-rollback` | flag | disattivo | come sopra |
| `--yes` / `-y` | flag | disattivo | salta la conferma; **obbligatorio** senza terminale |

Note:
- `ODOO_HOME` è **costante** `/opt/odoo`, non modificabile da CLI.
- **Rilanciare l'installer** su un'istanza già installata **fallisce**, con un messaggio che indirizza
  a `rollback` o a `--force`: il manifesto di disinstallazione non viene mai sovrascritto in silenzio.
  Su un'installazione **interrotta**, invece, il rilancio la **riprende** — servono gli stessi
  parametri, altrimenti l'installer si ferma e dice quale campo non coincide.
- **Ctrl-C** annulla l'installazione e riporta il sistema com'era. Un secondo Ctrl-C esce subito
  (codice 130) e lì la pulizia resta a carico tuo, con `sudo odoo-installer rollback`.
- **`--admin-passwd admin`**: in interattivo richiede conferma esplicita; in **non-interattivo l'installer
  si ferma** (imposta una password diversa). La password non finisce mai nei log.
- **`--aggressive-rollback`**: usa con cautela — rimuove più cose in caso di rollback (bootstrap comuni,
  PostgreSQL). Il purge di PostgreSQL è comunque declinato se il cluster ospita altri database. Vedi
  [Sicurezza](Sicurezza).

Configurazione via file: **[Riferimento `.env`](Riferimento-.env)**.

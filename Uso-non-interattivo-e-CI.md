> Per sviluppatori e automazione: eseguire l'installer **senza prompt**, con parametri da CLI e/o da un
> file `.env`. Stesso motore della modalità guidata, un solo flusso.

## Come si attiva

L'installer è non-interattivo quando **non c'è un TTY** (es. in CI) oppure quando fornisci i parametri.
In assenza di TTY i prompt vengono **saltati** e si usa la cascata `CLI → .env → default`. Priorità:

```
1. argomento CLI   →   2. file .env (--config)   →   3. prompt interattivo   →   4. default
```

Un valore passato da CLI/`.env` **non** viene richiesto a prompt.

## Con un file `.env`

```bash
sudo ./target/release/odoo-installer --config configs/production.env
```

Il `.env` è **parsato in modo dichiarativo** (`KEY=VALUE`) — **mai eseguito** come codice (a differenza
del `source` della vecchia versione bash). Un valore come `$(...)` resta una stringa letterale. Chiavi,
tipi e default: **[Riferimento `.env`](Riferimento-.env)**. Esempi pronti in `configs/dev.env` e
`configs/production.env`.

```bash
# configs/production.env
ODOO_VERSION=18
ODOO_USER=odoo
ODOO_PORT=8069
DB_NAME=odoo
WITH_NGINX=true
# ODOO_ADMIN_PASSWD=...   # imposta una password vera in produzione
```

## Con flag CLI (o misto)

```bash
# Tutto da CLI
sudo ./target/release/odoo-installer --version 18 --odoo-user odoo --db-name odoo --port 8069 --with-nginx

# .env come base + override da CLI
sudo ./target/release/odoo-installer --config configs/production.env --version 17
```

Tutti i flag e i default: **[Riferimento CLI](Riferimento-CLI)**.

## In CI / script

- **Anteprima senza effetti** (non serve root): `--dry-run` esegue solo gli snapshot (read-only) e stampa
  il piano. Ideale per validare un `.env` in pipeline.
  ```bash
  ./target/release/odoo-installer --config configs/production.env --dry-run
  ```
- **Password**: non passare la master password in chiaro negli argomenti in ambienti condivisi; preferisci
  il `.env` protetto o un secret manager. La password non finisce mai nei log.
- **Nota sicurezza**: in non-interattivo con `admin_passwd=admin` l'installer **si ferma** (la password
  debole richiede una conferma che senza TTY non è possibile). Imposta una password diversa.
- **Log**: l'esecuzione è tracciata su `/opt/odoo/.installer.log` (utile per il post-mortem in CI).

## Idempotenza

Rilanciare l'installer su un sistema già configurato è sicuro: gli step rilevano ciò che esiste già e
non lo ricreano. Un DB o un utente preesistente **non** vengono toccati (vedi
**[Il modello di rollback](Modello-di-rollback)**).

---

Vedi anche: **[Sviluppo e contribuire](Sviluppo-e-contribuire)** (build, test, architettura).

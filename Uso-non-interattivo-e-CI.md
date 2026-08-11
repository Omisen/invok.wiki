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
sudo invok --config production.env
```

Il `.env` è **parsato in modo dichiarativo** (`KEY=VALUE`) — **mai eseguito** come codice (a differenza
del `source` della vecchia versione bash). Un valore come `$(...)` resta una stringa letterale. Chiavi,
tipi e default: **[Riferimento `.env`](Riferimento-.env)**.

> Il `.env` **lo scrivi tu**: il repository non ne spedisce uno pronto, perché contiene la password
> admin e quella del database, e `configs/*.env` è escluso da git per scelta. Le due eccezioni sono i
> preset della CI — `configs/ci.env` e `configs/ci-nginx.env`, usa-e-getta per runner effimeri — che
> valgono come **esempio completo da copiare**.

```bash
# production.env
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
sudo invok --version 18 --odoo-user odoo --db-name odoo --port 8069 --with-nginx

# .env come base + override da CLI
sudo invok --config production.env --version 17
```

Tutti i flag e i default: **[Riferimento CLI](Riferimento-CLI)**.

## In CI / script

- **Anteprima senza effetti**: `--dry-run` esegue solo gli snapshot (read-only) e stampa il piano.
  Ideale per validare un `.env` in pipeline.
  ```bash
  invok --config production.env --dry-run
  ```
  Gira anche **senza root**, ma con un limite dichiarato: alcuni snapshot interrogano il sistema
  passando da `sudo` (stato di PostgreSQL, pacchetti installati), e senza privilegi quelle domande non
  ottengono risposta. Gli step interessati compaiono come «snapshot non disponibile» e il piano, pur
  vero, è incompleto. L'installer lo dice prima di stamparlo. Per il piano completo: `sudo … --dry-run`.
- **Password**: non passare la master password in chiaro negli argomenti in ambienti condivisi; preferisci
  il `.env` protetto o un secret manager. La password non finisce mai nei log.
- **Nota sicurezza**: in non-interattivo con `admin_passwd=admin` l'installer **si ferma** (la password
  debole richiede una conferma che senza TTY non è possibile). Imposta una password diversa.
- **Log**: l'esecuzione è tracciata su `/var/log/invok.log` (utile per il post-mortem in CI).
  Nasce fin dalla **prima** installazione e **sopravvive al rollback**, di proposito: è il resoconto
  di cosa è successo, e serve soprattutto quando qualcosa è andato storto.
- **Interruzione**: un `SIGINT`/`SIGTERM` fa **annullare** l'installazione, non la uccide. Da script
  manda il segnale al solo installer — `sudo pkill -INT -x invok` — perché un `pkill -f`
  colpirebbe anche il `sudo` che lo avvolge, e due segnali valgono come «secondo Ctrl-C»: uscita
  immediata **senza** annullare.

## Rilanciare l'installer

Dipende da **come** si era conclusa l'esecuzione precedente, e l'installer decide da sé leggendo il
manifesto:

| Situazione | Cosa succede | Perché |
|---|---|---|
| Nessuna installazione registrata | installa | il caso normale |
| Installazione **interrotta** (fallita, Ctrl-C, spegnimento) | **riprende** da dove si era fermata | gli step già eseguiti non si rifanno, e resta registrato che quegli artefatti sono *nostri* — è ciò che li rende rimovibili anche dopo |
| Installazione **completata** | **si ferma** (exit ≠ 0), indicando `rollback` o `--force` | proseguire sovrascriverebbe il manifesto di disinstallazione con artefatti tutti marcati «preesistenti», e l'istanza non sarebbe più rimovibile |
| Parametri **diversi** da quelli registrati | si ferma e dice quale campo non coincide | un manifesto a metà fra due istanze farebbe agire il rollback sugli artefatti sbagliati |

In CI questo significa che **rilanciare non è idempotente per costruzione**: se lo script rilancia
l'installer aspettandosi successo, con un'istanza già installata otterrà un exit non-zero. Usa
`--force` (che archivia il manifesto precedente, non lo cancella) oppure `rollback` prima.

Le risorse **preesistenti** restano comunque intoccate in ogni caso — un DB o un utente che c'erano
già non vengono mai rimossi (vedi **[Il modello di rollback](Modello-di-rollback)**).

---

Vedi anche: **[Sviluppo e contribuire](Sviluppo-e-contribuire)** (build, test, architettura).

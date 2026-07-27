> Le scelte di sicurezza dell'installer e i limiti noti, dichiarati onestamente.

## Master password Odoo

- Il default `admin` è **sconsigliato**. In interattivo richiede una **conferma esplicita**; in
  **non-interattivo con `admin` l'installer si ferma** (imposta una password diversa).
- La password è trattata come **segreto**: non compare mai nei log, nel riepilogo o nell'output. Finisce
  solo nel file di config finale (`/opt/odoo/odoo<N>.conf`, permessi `0640 odoo:odoo`) — e il file di
  config è scritto tramite un temporaneo **privato** (`0600`), così la password non è mai leggibile da
  altri utenti in nessun istante.

## Checksum wkhtmltopdf — pinning TOFU (limite noto)

L'installer verifica lo **SHA-256** del `.deb` di wkhtmltopdf prima di installarlo. Ma la release
ufficiale **non pubblica checksum né firme** per i `.deb` (solo il tag git è firmato GPG). Quindi si usa
un **pinning manuale TOFU** (trust-on-first-use): pin generati una volta da fonte fidata (HTTPS
ufficiale), poi ogni download è verificato contro quel pin.

> **I pin sono precaricati** per i tre `.deb` amd64 della release `0.12.6.1-3` (`jammy`, `bullseye`,
> `bookworm`), generati scaricando i `.deb` via HTTPS dalla release ufficiale. Se il download non
> corrisponde al pin — o se un suffisso non ha pin — la verifica *fail-closed* **rifiuta**
> l'installazione: comportamento mai bypassato.

Procedura per **rigenerarli** (serve solo cambiando la versione pinnata):
```bash
for cn in jammy bullseye bookworm; do
  url="https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.${cn}_amd64.deb"
  echo -n "$cn = "; curl -fsSL "$url" | sha256sum | cut -d' ' -f1
done
```
Inserisci i valori in `default_checksums()` (`src/steps/install_wkhtmltopdf.rs`). Sono pin **TOFU**, non
checksum upstream: aggiornali quando cambi versione. Dettaglio: [1.5 InstallWkhtmltopdf](1.5-Step-%7C-InstallWkhtmltopdf).

## Privilegio minimo

- L'utente di sistema `odoo` è creato con `useradd --system --user-group --shell /bin/false`: **nessuna
  shell interattiva**, account di sistema senza password.
- Il servizio systemd gira come `odoo` (non root), con hardening (`NoNewPrivileges`, `PrivateTmp`,
  `RuntimeDirectory`, …). Vedi [1.14 SetupSystemd](1.14-Step-%7C-SetupSystemd).
- Il comando helper `odoo` è installato **solo per l'utente installatore** (`~/.local/bin`), **non** in
  `/usr/local/bin`: riduce l'esposizione su altri utenti/automazioni.

## Configurazione `.env` non eseguita

Il file `.env` è **parsato in modo dichiarativo**, mai `source`-ato: non è un vettore di code-execution
(a differenza della vecchia versione bash). Vedi [Riferimento `.env`](Riferimento-.env).

## `--aggressive-rollback` — usare con cautela

Di default il rollback lascia installate le utility comuni e **non** purga PostgreSQL (troppo distruttivo
in automatico). Con `--aggressive-rollback` vengono purgati anche questi — **ma** il purge di PostgreSQL
è comunque **declinato** se il cluster ospita altri database (per non distruggere dati di altre
applicazioni). Non usarlo su macchine dove il cluster è condiviso, se non sei certo.

## Segnalazioni

Vulnerabilità di sicurezza: vedi `SECURITY.md` nel repository.

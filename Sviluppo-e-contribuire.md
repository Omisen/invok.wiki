> Per chi lavora sul codice: build, test, architettura, e come aggiungere uno step.

## Build & test

```bash
cargo build                              # build
cargo test                               # test SENZA root: il sistema è mockato
cargo clippy --all-targets -- -D warnings
cargo fmt --all -- --check
```

I test non toccano il sistema reale: le operazioni privilegiate passano da un confine (`SystemOps`) che
nei test è **mockato**. La CI (`.github/workflows/test.yml`) esegue gli stessi controlli ad ogni push/PR.

### E una CI che installa davvero

I test su mock provano la *logica*, non l'*integrazione* con il gestore di pacchetti, PostgreSQL e
systemd veri.
`.github/workflows/integration.yml` installa Odoo su runner e container effimeri e verifica che
`odoo-installer rollback` riporti il sistema pulito. Gira su richiesta e sui rami principali.

Gli scenari sono scelti per coprire ciò che i mock non possono vedere:

| Scenario | Cosa verifica |
|---|---|
| Ubuntu 22.04 / 24.04 | ciclo di vita completo, seconda installazione rifiutata, sistema pulito dopo il rollback |
| Debian 11 / 12 (container) | portabilità dei nomi apt e del pin wkhtmltopdf. Non l'avvio del servizio: in un container systemd non è PID 1 |
| Fedora 41 (container con systemd PID 1) | la famiglia rpm per intero: nomi `dnf`, `.rpm` di wkhtmltopdf, **init del cluster** PostgreSQL |
| Fedora 41 con Nginx | `firewalld` e SELinux — l'unico posto dove girano davvero |
| Fedora 44 | l'altro ramo della scelta dell'interprete: Python di sistema 3.14, venv su `python3.13` |
| Con Nginx, `ufw` attivo | i sei step Nginx, in matrice sulle **due nature** del default site (symlink e file regolare) |
| Utente `odoo` preesistente | la home consegnata a un utente che c'è già, e il rifiuto quando `/opt/odoo` preesiste di root |
| Ctrl-C reale | un `SIGINT` mandato a metà installazione: l'installer deve annullare da sé |

> Quasi tutti i difetti veri di questo progetto sono stati trovati da una macchina reale, non da una
> rilettura del codice. Quando aggiungi una zona di comportamento, chiediti **se una qualche
> esecuzione reale la attraversa**: se la risposta è no, è lì che i difetti sopravvivono.

## Architettura in due minuti

- **`trait Step`** — ogni passo espone `snapshot` (rileva lo stato preesistente), `run` (muta), `undo`
  (annulla). Dettaglio: [0. Motore](0.-Motore-%7C-trait-Step,-PreState,-rollback).
- **`Installer` (motore)** — esegue gli step in sequenza; se uno fallisce, chiama gli `undo` dei
  precedenti in **ordine inverso**. Non conosce i dettagli dei singoli step.
- **`PreState`** — `Untracked` / `Preexisting` / `CreatedByUs`: la fonte di verità per l'undo. Si annulla
  **solo** ciò che è `CreatedByUs`.
- **`SystemOps`** — il confine sui comandi di sistema (systemctl, useradd, psql, file…), da cui si
  ottengono anche `packages()` e `distro()`, i due confini multi-distro
  (**[Supporto multi-distribuzione](Supporto-multi-distribuzione)**): reale in
  produzione, mock nei test. È ciò che rende tutto testabile senza root.
- **`Context`** — la config risolta che gli step leggono; la UI (`inquire`/`indicatif`) è **fuori** dagli
  step (vedi [2. UI + dry-run](2.-UI-+-dry-run)).

## Aggiungere uno step

1. Crea `src/steps/<nome>.rs` che implementa `Step`:
   - `snapshot` → determina il `PreState` (cosa esisteva già?);
   - `run` → muta **solo** se necessario; rispetta `ctx.dry_run`;
   - `undo` → agisce **solo** su `CreatedByUs`, best-effort e idempotente;
   - `snapshot_value` → serializza lo snapshot (persistenza).
2. Usa `SystemOps` per ogni operazione di sistema (niente `std::process::Command` diretto nello step:
   così è mockabile).
3. Aggiungi lo step alla sequenza in `src/main.rs` (l'ordine conta: il rollback è inverso).
4. Scrivi i test in `tests/<nome>.rs` con il mock, incluso il round-trip `run → undo`.
5. **Non** modificare il trait `Step` o il motore per un nuovo step: se non ci sta, è un segnale da
   discutere.

Il modello completo (snapshot/run/undo per ogni step) è in `docs/state-machine.md` nel repo; ogni step ha
la sua pagina di dettaglio (`1.1`–`1.16`).

## Convenzioni

- Nessun `.unwrap()`/`.expect()` nel codice di produzione: ogni fallimento è un `Result`.
- `cargo fmt` + `clippy -D warnings` puliti prima del commit.
- La password non va mai loggata: usa il tipo `Secret`.

## Storia del codice

Vedi [Storia](Storia): l'installer era in bash fino ai tag `v1.x`, poi rewrite completo in Rust.

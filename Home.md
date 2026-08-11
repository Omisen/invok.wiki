Installer per **Odoo 16 / 17 / 18 / 19** su Ubuntu ≥ 22.04, Debian ≥ 11 e Fedora ≥ 40, scritto in
**Rust**, con
**rollback transazionale**:

> **O l'installazione riesce completamente, o il sistema torna esattamente com'era prima.**

Configura utente di sistema, dipendenze, PostgreSQL, sorgenti Odoo, virtualenv, config, servizio systemd
e (opzionale) Nginx — e se un passo fallisce, annulla tutto ciò che ha fatto senza toccare le risorse
che c'erano già.

---

## Come si ottiene

Un **binario statico**, nessun runtime da installare prima. Quattro strade: `.tar.gz` (qualsiasi
distro), `.deb` (Ubuntu/Debian), `.rpm` (Fedora) — tutti dalla pagina
[Releases](https://github.com/Omisen/invok/releases/latest), ciascuno con il suo `sha256` — oppure
`cargo install invok` se hai già Rust. Comandi per intero:
**[README → Installazione rapida](https://github.com/Omisen/invok#-installazione-rapida)**.

Le confezioni `.deb` e `.rpm` depositano il comando `invok` in `/usr/bin` più l'alias breve `vok`, e
nient'altro: Odoo viene installato **a runtime**, quando lanci il comando.

---

## Da dove iniziare

| Sei… | Vai a |
|------|-------|
| 🌱 **Nuovo / stagista, primo uso** | **[Guida rapida (primo uso)](Guida-rapida-(primo-uso))** |
| 🛠️ **Sviluppatore / CI** | **[Uso non-interattivo e CI](Uso-non-interattivo-e-CI)** · **[Sviluppo e contribuire](Sviluppo-e-contribuire)** |
| 📦 **Installazione per un cliente** | **[Installazione per clienti](Installazione-per-clienti)** |

La cosa che distingue questo installer è **cosa garantisce quando qualcosa va storto** →
**[Il modello di rollback](Modello-di-rollback)**.

---

## Riferimenti rapidi

- **[Riferimento CLI](Riferimento-CLI)** — ogni flag, con default.
- **[Riferimento `.env`](Riferimento-.env)** — chiavi di configurazione.
- **[Cosa fa, step per step](#cosa-fa-step-per-step)** — la sequenza (link sotto).
- **[Verifica e troubleshooting](Verifica-e-troubleshooting)** — è partito? cosa fare se no.
- **[Sicurezza](Sicurezza)** — password admin, checksum wkhtmltopdf, privilegio minimo.
- **[Supporto multi-distribuzione](Supporto-multi-distribuzione)** — Ubuntu, Debian, Fedora: cosa
  cambia e come lo sappiamo.
- **[Storia](Storia)** — l'installer era in bash fino ai tag `v1.x`.

> **Dove vivono le cose.** Il manifesto di disinstallazione è
> `/var/lib/invok/state.json`, il log `/var/log/invok.log`, il lock
> `/run/invok.lock` — tutti **fuori** da `/opt/odoo`, che è il perimetro che il rollback
> deve poter rimuovere per intero.

---

## Cosa lo distingue

- **Rollback chirurgico verificato** — provato con test end-to-end **e su macchine vere**: la CI di
  integrazione installa e disinstalla davvero, e controlla che non resti nulla.
- **Binario unico, senza runtime** — un eseguibile nativo; git, il gestore di pacchetti, psql e venv
  restano comandi esterni.
- **Multi-distribuzione senza `if` sparsi** — `apt` e `dnf` stanno dietro due confini, e gli step non
  sanno su quale distribuzione girano → **[Supporto multi-distribuzione](Supporto-multi-distribuzione)**.
- **Riprendibile** — un'installazione interrotta si riprende da dove si era fermata, senza perdere
  traccia di cosa aveva già creato. Una già completata non viene sovrascritta per sbaglio.
- **Interrompibile** — Ctrl-C annulla e riporta il sistema com'era, invece di lasciarlo a metà.
- **Un flusso, due modi** — guidato (interattivo) o non-interattivo (`--config`/flag/CI).

---

<a id="cosa-fa-step-per-step"></a>
## Cosa fa, step per step (dettaglio tecnico)

Ogni step registra uno *snapshot* prima di mutare ed espone un *undo*. In ordine di esecuzione:

**Fondamenta** · [Motore (trait Step, PreState, rollback)](0.-Motore-%7C-trait-Step,-PreState,-rollback) ·
[Config (CLI, .env, cascata)](0.1-Config-%7C-CLI,-.env-dichiarativo,-cascata) ·
[Preflight checks](1.-Checks-%7C-Controlli-prerequisiti-(sudo,-OS,-porte,-disco))

**Step** · [PrepareOptRoot](1.1-Step-%7C-PrepareOptRoot) ·
[CreateOdooUser](1.2-Step-%7C-CreateOdooUser) · [SetupLogDir](1.3-Step-%7C-SetupLogDir) ·
[SetupCacheDir](1.3b-Step-%7C-SetupCacheDir) ·
[AptPackages (delta)](1.4-Step-%7C-AptPackages-(pattern-delta)) ·
[InstallWkhtmltopdf](1.5-Step-%7C-InstallWkhtmltopdf) · [SetupPostgres](1.6-Step-%7C-SetupPostgres) ·
[CreateDbRole](1.7-Step-%7C-CreateDbRole) · [CreateDatabase](1.8-Step-%7C-CreateDatabase) ·
[CloneOdooRepo](1.9-Step-%7C-CloneOdooRepo) · [CreateVirtualenv](1.10-Step-%7C-CreateVirtualenv) ·
[InstallPythonRequirements](1.11-Step-%7C-InstallPythonRequirements) ·
[GenerateConfig](1.12-Step-%7C-GenerateConfig) ·
[SetupDataDir](1.12b-Step-%7C-SetupDataDir) ·
[InitializeOdooDatabase](1.13-Step-%7C-InitializeOdooDatabase) ·
[SetupSystemd](1.14-Step-%7C-SetupSystemd) · [Nginx (6 sotto-step)](1.15-Step-%7C-Nginx-(5-sotto-step)) ·
[WriteControlScript + PatchBashrc](1.16-Step-%7C-WriteControlScript-+-PatchBashrc)

**Trasversali** · [UI + dry-run](2.-UI-+-dry-run) · [Rollback e2e + hardening](3.-Rollback-e2e-+-hardening)

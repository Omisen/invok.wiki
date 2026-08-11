> Checklist per un'installazione su una **macchina reale del cliente**. L'obiettivo: installare senza
> paura, sapendo che se qualcosa va storto il sistema torna com'era.

## Prima (prerequisiti)

- [ ] OS: Ubuntu ≥ 22.04, Debian ≥ 11 o Fedora ≥ 40. Provati in CI fino a **Ubuntu 24.04**,
      **Debian 12** e **Fedora 44**: su una release più recente l'installazione prosegue, ma con un
      avviso. Cosa cambia fra le famiglie:
      **[Supporto multi-distribuzione](Supporto-multi-distribuzione)**.
- [ ] Accesso come **utente normale con `sudo`** (non root diretto).
- [ ] ≥ 5 GB liberi; porta 8069 libera (80/443 se Nginx — a meno che a tenerle non sia già Nginx,
      nel qual caso non è un conflitto).
- [ ] **Password admin robusta** decisa (mai `admin` in produzione).
- [ ] Se la macchina ha **già** un PostgreSQL o un database importante: nessun problema, l'installer non
      lo tocca — ma leggi **[Il modello di rollback](Modello-di-rollback)** per sapere esattamente cosa
      è protetto.
- [ ] Se userai wkhtmltopdf: verifica che i **pin checksum** siano popolati (vedi [Sicurezza](Sicurezza)),
      altrimenti l'installazione si fermerà per sicurezza.

## 0. Portare `invok` sulla macchina

Sulla macchina di un cliente si installa la **confezione**, non si compila: `.deb` per Ubuntu/Debian,
`.rpm` per Fedora, entrambi con il loro `.sha256` da verificare **prima** di installare. Depositano il
solo comando `invok` in `/usr/bin` (più l'alias `vok`) — nessun servizio, nessun utente, nessuna
dipendenza: Odoo lo installa il comando, a runtime, quando lo lanci.

Comandi per intero e checksum: [README → Installazione rapida](https://github.com/Omisen/invok#-installazione-rapida).

> Se la macchina non deve restare con l'installer installato, usa il `.tar.gz` **musl**: è lo stesso
> eseguibile, lo lanci dove l'hai scompattato e alla fine lo cancelli.

## 1. Anteprima (senza toccare nulla)

```bash
invok --config /percorso/cliente.env --dry-run
```
Non muta niente: mostra **cosa verrebbe fatto** e cosa è già presente. Usalo per validare la
configurazione del cliente prima di procedere. Gira anche senza `sudo`, ma in quel caso alcuni step
non possono ispezionare il sistema e il piano risulta incompleto — l'installer lo dice. Per il piano
completo, lancialo con `sudo`.

## 2. Esecuzione

```bash
sudo invok --config /percorso/cliente.env
```
L'esecuzione è tracciata su **`/var/log/invok.log`** (fattelo mandare in caso di problemi):
esiste fin dalla prima installazione e resta anche dopo un eventuale rollback.

Puoi interrompere con **Ctrl-C**: l'installazione si annulla da sé e il sistema torna com'era.

## 3. Se fallisce

**Non serve intervenire a mano.** Se un passo fallisce, l'installer esegue il **rollback automatico**:
annulla gli step già eseguiti in ordine inverso e riporta il sistema allo stato iniziale. Le risorse che
c'erano già (un DB con lo stesso nome, PostgreSQL preinstallato, `/opt/odoo`, il `.bashrc` dell'utente)
**restano intatte**. Leggi l'errore, correggi la causa (spesso è la config o un prerequisito), e
**rilancia**: l'installer riprende da dove si era fermato, con gli **stessi parametri** (con parametri
diversi si ferma e dice quale campo non coincide).

Casi tipici e cosa significano: **[Verifica e troubleshooting](Verifica-e-troubleshooting)**.

> Se invece l'installazione era **già andata a buon fine**, un rilancio si ferma di proposito: il
> manifesto di disinstallazione non va sovrascritto. Per reinstallare: `sudo invok rollback`
> prima, oppure `--force` (che archivia il manifesto precedente invece di cancellarlo).

## 4. Verifica finale

```bash
systemctl status odoo18
journalctl -u odoo18 -n 50 --no-pager
```
Apri `http://<host>:8069` (o via Nginx se configurato) e accedi con la master password.

## Consegna al cliente

- Comando **`odoo`** disponibile per l'utente installatore: `odoo start|stop|restart|status|dev`
  (dopo `source ~/.bashrc`). È volutamente **non globale** (solo per quell'utente).
- File di config: `/opt/odoo/odoo18.conf` — contiene la master password, permessi `0640 odoo:odoo`.
- Log dell'installer: `/var/log/invok.log`.
- **Come si disinstalla**: `sudo invok rollback`. Funziona perché il manifesto
  (`/var/lib/invok/state.json`) resta sul disco a fine installazione: dice quali artefatti
  abbiamo creato e quali erano già lì. **Non rimuoverlo** — senza, la rimozione automatica non è più
  possibile.
- Se il cliente vuole **HTTPS**: `sudo certbot --nginx -d dominio` dopo l'installazione. L'installer
  non configura TLS di proposito — certbot riscrive il vhost da sé.

---

> La promessa "chirurgico" è ciò che rende sicuro puntare l'installer a una macchina in produzione: non
> lascia stati intermedi sporchi e non distrugge dati preesistenti. I dettagli:
> **[Il modello di rollback](Modello-di-rollback)** e **[Sicurezza](Sicurezza)**.

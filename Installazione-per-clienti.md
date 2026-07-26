> Checklist per un'installazione su una **macchina reale del cliente**. L'obiettivo: installare senza
> paura, sapendo che se qualcosa va storto il sistema torna com'era.

## Prima (prerequisiti)

- [ ] OS: Ubuntu ≥ 22.04 o Debian ≥ 11.
- [ ] Accesso come **utente normale con `sudo`** (non root diretto).
- [ ] ≥ 5 GB liberi; porta 8069 libera (80/443 se Nginx).
- [ ] **Password admin robusta** decisa (mai `admin` in produzione).
- [ ] Se la macchina ha **già** un PostgreSQL o un database importante: nessun problema, l'installer non
      lo tocca — ma leggi **[Il modello di rollback](Modello-di-rollback)** per sapere esattamente cosa
      è protetto.
- [ ] Se userai wkhtmltopdf: verifica che i **pin checksum** siano popolati (vedi [Sicurezza](Sicurezza)),
      altrimenti l'installazione si fermerà per sicurezza.

## 1. Anteprima (senza toccare nulla)

```bash
./target/release/odoo-installer --config /percorso/cliente.env --dry-run
```
Non serve `sudo`, non muta niente: mostra **cosa verrebbe fatto** e cosa è già presente. Usalo per
validare la configurazione del cliente prima di procedere.

## 2. Esecuzione

```bash
sudo ./target/release/odoo-installer --config /percorso/cliente.env
```
L'esecuzione è tracciata su **`/opt/odoo/.installer.log`** (fattelo mandare in caso di problemi).

## 3. Se fallisce

**Non serve intervenire a mano.** Se un passo fallisce, l'installer esegue il **rollback automatico**:
annulla gli step già eseguiti in ordine inverso e riporta il sistema allo stato iniziale. Le risorse che
c'erano già (un DB con lo stesso nome, PostgreSQL preinstallato, `/opt/odoo`, il `.bashrc` dell'utente)
**restano intatte**. Leggi l'errore, correggi la causa (spesso è la config o un prerequisito), e rilancia.

Casi tipici e cosa significano: **[Verifica e troubleshooting](Verifica-e-troubleshooting)**.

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
- Log dell'installer: `/opt/odoo/.installer.log`.

---

> La promessa "chirurgico" è ciò che rende sicuro puntare l'installer a una macchina in produzione: non
> lascia stati intermedi sporchi e non distrugge dati preesistenti. I dettagli:
> **[Il modello di rollback](Modello-di-rollback)** e **[Sicurezza](Sicurezza)**.

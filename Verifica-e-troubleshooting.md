> Come verificare che Odoo sia partito, e cosa significano gli errori più comuni.

## Verifica

```bash
# Stato del servizio (N = versione short, es. 18)
systemctl status odoo18
journalctl -u odoo18 -n 50 --no-pager

# Comando helper locale (dopo aver ricaricato la shell)
source ~/.bashrc
odoo status        # oppure: start | stop | restart | dev

# È raggiungibile?
curl -I http://127.0.0.1:8069
```

Apri `http://<host>:8069` (o via Nginx sulla 80/443 se configurato) e accedi con la master password.

## Log dell'installer

L'intera esecuzione, errori e rollback inclusi, è su:

```bash
sudo cat /opt/odoo/.installer.log
```

È l'artefatto da conservare/inviare per un post-mortem. Non contiene mai la password.

## Errori comuni

| Sintomo | Causa | Cosa fare |
|---------|-------|-----------|
| *"porta 8069 già in uso"* | un altro processo occupa la porta | libera la porta o usa `--port` diverso |
| *"sistema operativo non supportato"* | OS diverso da Ubuntu ≥ 22.04 / Debian ≥ 11 | usa un OS supportato |
| *"deve essere eseguito come root … via sudo"* | lanciato senza `sudo`, o come root diretto | esegui `sudo ./odoo-installer` da un utente normale |
| *"il database '…' esisteva già … inizializzazione rifiutata"* | c'è già un DB con quel nome (protezione anti-scrittura) | usa un `--db-name` diverso o un DB vuoto creato dall'installer — vedi [Modello di rollback](Modello-di-rollback) |
| *"checksum wkhtmltopdf non disponibile … installazione rifiutata"* | i pin checksum non sono popolati | popola i pin — vedi [Sicurezza](Sicurezza) |
| *"admin_passwd='admin' richiede una conferma … non-interattivo"* | password debole in modalità non-interattiva | imposta una password diversa da `admin` |
| *"un'altra installazione è in corso (lock …)"* | c'è già un'esecuzione attiva | attendi che finisca, o rimuovi il lock se sei certo che nessuna sia attiva |

## Se l'installazione fallisce a metà

Non serve pulire a mano: l'installer esegue il **rollback automatico** e riporta il sistema allo stato
iniziale (le risorse preesistenti restano intatte). Leggi l'errore nel log, correggi la causa, e rilancia
— è idempotente. Perché è sicuro: **[Il modello di rollback](Modello-di-rollback)**.

## Anteprima senza rischi

Prima di rieseguire, `--dry-run` mostra cosa farebbe senza toccare nulla:

```bash
./target/release/odoo-installer --config cliente.env --dry-run
```

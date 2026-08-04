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
sudo cat /var/log/odoo-installer.log
```

È l'artefatto da conservare/inviare per un post-mortem. Non contiene mai la password, e
**sopravvive al rollback**: serve soprattutto quando qualcosa è andato storto.

## Errori comuni

| Sintomo | Causa | Cosa fare |
|---------|-------|-----------|
| *"porta 8069 già in uso"* | un altro processo occupa la porta | libera la porta o usa `--port` diverso |
| *"sistema operativo non supportato"* | OS fuori da Ubuntu ≥ 22.04 / Debian ≥ 11 / Fedora ≥ 40 | usa un OS supportato |
| *"il build di gevent è fallito, e questo sistema usa Python 3.x"* | l'interprete è più recente dei pin di Odoo e la distribuzione non ne impacchetta uno coperto | non è l'ambiente di build: serve un Python coperto dai pin, o una versione di Odoo che pinni il tuo — vedi **[Supporto multi-distribuzione](Supporto-multi-distribuzione)** |
| *"il cluster PostgreSQL di questo sistema è configurato in …"* | un drop-in sposta `PGDATA` altrove: l'installer sa gestire solo il percorso di default | rimuovi il drop-in, o installa su una macchina col PGDATA standard |
| *"deve essere eseguito come root … via sudo"* | lanciato senza `sudo`, o come root diretto | esegui `sudo ./odoo-installer` da un utente normale |
| *"il database '…' esisteva già … inizializzazione rifiutata"* | c'è già un DB con quel nome (protezione anti-scrittura) | usa un `--db-name` diverso o un DB vuoto creato dall'installer — vedi [Modello di rollback](Modello-di-rollback) |
| *"checksum wkhtmltopdf non disponibile … installazione rifiutata"* | i pin checksum non sono popolati | popola i pin — vedi [Sicurezza](Sicurezza) |
| *"admin_passwd='admin' richiede una conferma … non-interattivo"* | password debole in modalità non-interattiva | imposta una password diversa da `admin` |
| *"un'altra installazione è in corso (lock …)"* | c'è già un'esecuzione attiva | attendi che finisca, o rimuovi `/run/odoo-installer.lock` se sei certo che nessuna sia attiva |
| *"risulta già un'installazione completata su questa macchina"* | c'è un manifesto di un'installazione conclusa | `sudo odoo-installer rollback` per rimuoverla, oppure `--force` per reinstallare sopra (il manifesto precedente viene archiviato, non cancellato) |
| *"i parametri richiesti nominano artefatti diversi"* | stai riprendendo un'installazione interrotta con un `--db-name`/utente/versione diverso | rilancia con gli **stessi** parametri, oppure `rollback` per ripulire prima |
| *"l'utente di sistema '…' esiste già, ma la sua home … appartiene a root"* | l'utente c'era già e `/opt/odoo` è di root, non creata da noi | `sudo chown -R odoo:odoo /opt/odoo` se quella directory è destinata a Odoo, oppure rimuovila se è un residuo |
| *"il file di stato … non è una fonte affidabile"* | il manifesto non è di root, o sta in una directory scrivibile da terzi | guida operazioni distruttive: sistemane proprietario e permessi prima di usarlo |

## Se l'installazione fallisce a metà

Non serve pulire a mano: l'installer esegue il **rollback automatico** e riporta il sistema allo stato
iniziale (le risorse preesistenti restano intatte). Leggi l'errore nel log, correggi la causa, e
**rilancia**: l'installer riprende da dove si era fermato, senza rifare ciò che era già stato fatto e
senza perdere traccia di cosa aveva creato. Perché è sicuro:
**[Il modello di rollback](Modello-di-rollback)**.

Per riprendere servono gli **stessi parametri**: con un nome di database diverso l'installer si ferma
e ti dice quale campo non coincide, invece di costruire un manifesto a metà fra due istanze.

Se preferisci ripartire da zero: `sudo odoo-installer rollback` e poi rilancia, oppure `--force`.

## Se interrompi con Ctrl-C

L'installazione **si annulla da sé** e il sistema torna com'era: non devi lanciare nulla. L'effetto
avviene fra uno step e il successivo — quello in corso viene portato a termine, perché fermare a metà
un'installazione di pacchetti a metà lascerebbe qualcosa di peggio di ciò che si voleva evitare.

Un **secondo Ctrl-C esce subito** (codice 130). Lì il sistema resta a metà per tua scelta, e si
ripulisce con `sudo odoo-installer rollback`.

## Anteprima senza rischi

Prima di rieseguire, `--dry-run` mostra cosa farebbe senza toccare nulla:

```bash
./target/release/odoo-installer --config cliente.env --dry-run
```

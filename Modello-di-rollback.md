> La caratteristica che distingue questo installer. Spiegata senza gergo: cosa succede se qualcosa va
> storto, e perché le cose che avevi già sul sistema restano al sicuro.
>
> (Per il dettaglio tecnico del motore: [0. Motore](0.-Motore-%7C-trait-Step,-PreState,-rollback) e
> [3. Rollback e2e + hardening](3.-Rollback-e2e-+-hardening).)

---

## La promessa

> **O l'installazione riesce completamente, o il sistema torna esattamente com'era prima.**

Niente stati intermedi sporchi. Se il passo 12 fallisce, i passi 1–11 vengono **annullati**, uno alla
volta, in ordine inverso.

Il rollback esiste in **tre forme**, con le stesse regole:

| Quando | Cosa succede |
|---|---|
| Un passo **fallisce** | l'installer torna indietro da sé, subito |
| Premi **Ctrl-C** (o arriva un `SIGTERM`) | idem: l'installazione si annulla e il sistema torna com'era. Non devi lanciare nulla |
| Il processo viene **ucciso** (`kill -9`, mancanza di corrente) | non fa in tempo a ripulire — ma lo stato è sul disco: `sudo odoo-installer rollback` annulla ciò che era stato fatto, anche giorni dopo |

Lo stesso comando serve anche a **disinstallare** un'istanza che funziona: il manifesto resta sul
disco a fine installazione proprio per questo.

> **Ctrl-C, in dettaglio.** L'effetto avviene fra un passo e il successivo: quello in corso viene
> portato a termine. Non è una limitazione da nascondere — fermare a metà un `apt` lascerebbe il
> gestore pacchetti inconsistente, e troncare l'inizializzazione di un database lascerebbe qualcosa di
> peggio di ciò che si voleva evitare. Un **secondo** Ctrl-C esce subito: lì il sistema resta a metà
> per tua scelta, e si ripulisce con `sudo odoo-installer rollback`.

## Come funziona (in breve)

Ogni passo, **prima di modificare qualcosa**, si annota se ciò che sta per creare **esisteva già**:

- se **non esisteva** → l'ha creato lui → in caso di rollback lo rimuove;
- se **esisteva già** → non è suo → **non lo tocca**, né durante l'installazione né durante il rollback.

Questa singola distinzione ("l'ho creato io?") è ciò che protegge le tue cose.

## Le tre garanzie sulle risorse preesistenti

### 1. Non distrugge dati che c'erano già
> **Hai già un database chiamato `odoo`?** Non viene toccato.

Se sul sistema esiste già un database con lo stesso nome, l'installer **non lo cancella mai** durante il
rollback: potrebbe contenere dati reali. Rimuove solo i database che ha creato lui.

Vale anche per gli **allegati**: il filestore (i file dei documenti caricati in Odoo) di un database
preesistente non viene rimosso. La cartella la crea l'installer, ma i dati dentro sono tuoi — e per
cancellare servono entrambe le cose, cartella nostra *e* database nostro.

### 2. Non scrive dentro dati che c'erano già
> **Il database esisteva già ma è vuoto?** L'installer **si ferma** invece di scriverci dentro.

Inizializzare lo schema Odoo dentro un database preesistente non è annullabile in modo pulito, quindi
l'installer **rifiuta** di farlo: si ferma con un messaggio chiaro e ti chiede di usare un nome diverso o
un DB vuoto creato da lui. (È l'unica "protezione che blocca" — è voluto.)

Il messaggio ricorda anche il caso più frequente: quel database può essere il **residuo di una tua
installazione precedente interrotta**, non un DB di produzione. In quel caso rimuovilo a mano
(`sudo -u postgres dropdb <nome>`) o scegli un nome diverso. L'installer non può ancora distinguere i due
casi da solo — lo farà il comando `rollback`, in arrivo.

### 3. Non altera i tuoi file senza poterli ripristinare
> **Il tuo `~/.bashrc` con i tuoi alias?** Torna **byte per byte** com'era.

L'installer aggiunge una sola riga al tuo `.bashrc` (per il comando `odoo`), dopo averne fatto un backup.
In caso di rollback, ripristina l'originale: i tuoi alias e funzioni restano intatti, senza cicatrici.

## Altri esempi di "resta com'era"

- **PostgreSQL già installato** sulla macchina → resta installato (l'installer lo ferma/disabilita solo se
  l'aveva avviato lui; con `--aggressive-rollback` lo rimuove **solo** se il cluster non ospita altri
  database).
- **`/opt/odoo` già presente** → non viene rimosso.
- **Pacchetti di sistema che avevi già** → non vengono disinstallati (solo quelli aggiunti dall'installer).

## Il manifesto: cosa c'è ancora sul sistema

Tutto questo poggia su un file, `/var/lib/odoo-installer/state.json`, che registra per ogni passo se
l'artefatto **c'era già** o **l'abbiamo creato noi**. È l'unica cosa che rende disinstallabile
un'istanza mesi dopo: senza, un rollback dovrebbe *indovinare* i nomi — e indovinare qui significa
rischiare di droppare un database che non abbiamo creato.

Due regole che ne discendono:

- **il manifesto dice cosa c'è *ancora*, non cosa è stato fatto.** Quando un passo viene annullato, il
  suo record sparisce: se restasse, un rilancio lo salterebbe credendolo già fatto e l'installazione
  proseguirebbe su artefatti che non esistono più. Se invece l'annullamento **fallisce**, il record
  resta: è l'unica traccia del residuo da ritentare;
- **non viene mai sovrascritto in silenzio.** Rilanciare l'installer su un'istanza già installata si
  ferma di proposito: proseguire riscriverebbe il manifesto con tutto marcato «preesistente», e da lì
  l'istanza non sarebbe più rimovibile in automatico. Per reinstallare: `rollback` prima, oppure
  `--force`, che il manifesto precedente lo **archivia** invece di cancellarlo.

Vive **fuori** da `/opt/odoo`, come il log e il lock: quella directory è il perimetro che il rollback
deve poter rimuovere per intero, e un file lì dentro la terrebbe occupata proprio all'ultimo passo.

## Vederlo prima: `--dry-run`

```bash
sudo ./target/release/odoo-installer --config cliente.env --dry-run
```
Mostra il piano completo — cosa creerebbe e cosa è già presente — **senza modificare nulla**. È il modo
di guardare cosa farà prima di lasciarlo fare.

Gira anche senza `sudo`, ma il piano risulta **incompleto**: alcuni passi devono interrogare il sistema
(lo stato di PostgreSQL, i pacchetti installati) e senza privilegi non ottengono risposta. L'installer
lo dice prima di stamparlo.

---

Non è solo un'intenzione: è una **proprietà verificata** con test end-to-end che iniettano un fallimento
e controllano che lo stato torni identico all'iniziale, con le risorse preesistenti intatte. Dettaglio:
[3. Rollback e2e + hardening](3.-Rollback-e2e-+-hardening).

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

> **Il limite, detto chiaro.** Il rollback avviene **durante l'esecuzione**: è l'installer stesso che,
> vedendo fallire un passo, torna indietro. Se invece il processo viene **ucciso brutalmente**
> (`kill -9`, crash, mancanza di corrente), non fa in tempo a ripulire: gli artefatti a metà restano e
> vanno rimossi a mano. Riprendere o annullare un'installazione interrotta così, in un'esecuzione
> successiva, **non è ancora possibile** — è la prossima cosa in lista.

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

## Vederlo prima: `--dry-run`

```bash
./target/release/odoo-installer --config cliente.env --dry-run
```
Mostra il piano completo — cosa creerebbe e cosa è già presente — **senza modificare nulla e senza
`sudo`**. È il modo di guardare cosa farà prima di lasciarlo fare.

---

Non è solo un'intenzione: è una **proprietà verificata** con test end-to-end che iniettano un fallimento
e controllano che lo stato torni identico all'iniziale, con le risorse preesistenti intatte. Dettaglio:
[3. Rollback e2e + hardening](3.-Rollback-e2e-+-hardening).

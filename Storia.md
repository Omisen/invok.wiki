> Nota storica. Il bash si menziona **solo** qui — come passato, non come guida d'uso.

L'installer era originariamente scritto in **Bash** (`installer.sh` + moduli `lib/*.sh`, con una suite di
verifica `check_install.sh`). Quelle versioni sono archiviate ai tag:

- [`v1.0.0`](https://github.com/Omisen/invok/releases/tag/v1.0.0)
- [`v1.2.0`](https://github.com/Omisen/invok/releases/tag/v1.2.0)

La versione bash era **idempotente** (rilancia e prosegui) ma non **reversibile** (annulla e pulisci): se
un passo falliva, poteva lasciare il sistema in uno stato intermedio.

La versione corrente è un **rewrite completo in Rust**, nato per aggiungere ciò che al bash mancava: il
**rollback transazionale** — o l'installazione riesce, o il sistema torna esattamente com'era. Il
compilatore garantisce che nessun ramo d'errore venga ignorato; ogni passo ha `snapshot`/`run`/`undo` e
il rollback è provato con test end-to-end.

I file bash **non sono più nel repo**: sono stati rimossi quando il Rust è diventato la fonte di verità.
Restano recuperabili dalla storia git e dai tag sopra.

## Dalla 2.1.0 alla 2.2.0

La 2.2.0 nasce da un audit a freddo dell'intero albero. Il tema è uno solo: **la promessa
«o riesce, o il sistema torna com'era» non era mantenuta in diversi punti** — e nessuno di essi si
manifestava come un errore.

Le tre cose che un utente nota:

- **Ctrl-C annulla** invece di uccidere il processo. Prima l'installazione restava a metà.
- **Un'installazione interrotta si riprende**, senza perdere traccia di cosa aveva già creato. E una
  già completata **non viene più sovrascritta**: il manifesto di disinstallazione era l'unica cosa che
  rendeva rimovibile un'istanza, e un secondo `sudo invok` lo distruggeva in silenzio.
- **`/opt/odoo` sparisce davvero** dopo un rollback. Prima restava, sempre: lock e log vivevano lì
  dentro e la tenevano occupata, quindi l'undo che doveva rimuoverla non poteva attivarsi mai.

Da qui i tre spostamenti di percorso (manifesto in `/var/lib`, lock in `/run`, log in `/var/log`) e la
rinomina di `--enable-ssl` in `--open-https-port` — un flag che prometteva TLS senza fornirlo. Il nome
storico e la chiave `.env` corrispondente continuano a funzionare.

> **Se aggiorni:** il log si è spostato, e rilanciare l'installer su un'istanza già installata ora
> fallisce di proposito (usa `rollback` o `--force`). Le istanze installate con la 2.1.0 restano
> disinstallabili: il percorso storico del manifesto continua a essere letto.

## Dalla 2.2.0 alla 2.3.0: la terza famiglia

Fino a qui l'installer sapeva parlare una lingua sola. Il supporto **Fedora** non è stato aggiunto con
un `if` accanto a ogni comando, ma estraendo **due confini** — «con quali comandi si installa un
pacchetto e come si chiama qui» e «dove stanno i file, quali concetti esistono, chi governa il
firewall» — così gli step hanno smesso di sapere su quale distribuzione girano.

Tre cose che si sono scoperte solo eseguendo davvero, e che valgono più della lista dei nomi tradotti:

- su Fedora **il cluster PostgreSQL non esiste** finché non lo si crea, quindi «installare il
  pacchetto» non basta: inizializzare è una mutazione con un artefatto suo, e come tale va annotata e
  annullabile;
- **SELinux nega il proxy** verso Odoo con `nginx -t` valido e reload riuscito: il sintomo è un 502 e
  nulla nella configurazione lo spiega;
- da Fedora 43 il `python3` di sistema è **più recente dei pin di Odoo**, e nessun flag di build
  aggira una wheel che non esiste. Da lì la regola per cui l'installer **sceglie** l'interprete invece
  di subirlo, installando quello coperto dai pin e rimuovendolo con il rollback.

Il racconto per intero: **[Supporto multi-distribuzione](Supporto-multi-distribuzione)**.

> **Se aggiorni dalla 2.2.0:** nessun flag cambia e nessuna installazione esistente va rifatta. Su
> Ubuntu e Debian il comportamento è identico; la differenza si vede solo se installi su Fedora, dove
> prima l'installer si fermava e ora arriva in fondo.

## Dalla 2.3.0 alla 3.0.0: il nome, e come si arriva al comando

Il progetto si chiamava `odoo-installer`. Dalla **3.0.0** si chiama **Invok**, con l'alias breve
**`vok`** — un symlink `/usr/bin/vok → /usr/bin/invok` creato dalle confezioni, non un secondo
programma.

La regola che ha deciso ogni singola occorrenza, e che vale la pena conoscere perché spiega cosa è
cambiato e cosa no: **«Odoo» esce dagli identificatori, resta negli usi descrittivi.** Fuori dal nome
del crate, del binario, dei pacchetti e dei percorsi di contabilità (`/var/lib/invok/state.json`,
`/var/log/invok.log`, `/run/invok.lock`). Dentro, invariati, tutti gli artefatti che *sono* di Odoo:
`/opt/odoo`, l'utente e il database `odoo`, `odoo.conf`, `odoo18.service`, il comando helper `odoo`.
Il marchio si difende sull'identità, non sulla menzione: togliere «Odoo» dal testo costerebbe
ricercabilità senza ridurre l'esposizione.

> **Se aggiorni da una 2.x:** le tue istanze **restano disinstallabili**. Il manifesto di
> un'installazione fatta con la 2.4.0 vive in `/var/lib/odoo-installer/state.json`, e quel percorso
> continua a essere **letto** — insieme a quello ancora più vecchio, `/opt/odoo/.installer-state.json`.
> Smettere di leggerlo non lascerebbe «un'istanza da rimuovere a mano»: lascerebbe un'istanza che
> nessuno sa più disinstallare senza indovinare i nomi degli artefatti.

### Come si ottiene l'installer

Fino alla 2.3.0 c'era una strada sola: clonare e compilare. Dalla 3.0.0 le confezioni sono quattro, e
**tre non richiedono Rust** — `.tar.gz` (musl statico, qualsiasi distro), `.deb`, `.rpm`, tutti con il
proprio `sha256`, più `cargo install invok` per chi la toolchain ce l'ha già.

Per un breve periodo è esistito anche un **repository `apt`/`dnf` firmato GPG** da aggiungere ai
sources, per avere gli aggiornamenti con `apt upgrade`. È stato **rimosso**: una chiave da custodire,
GitHub Pages e un environment protetto sono un costo di manutenzione che il progetto non giustifica.
Gli aggiornamenti si prendono dalla pagina [Releases](https://github.com/Omisen/invok/releases/latest),
dove ogni versione resta con i suoi checksum. Chi avesse configurato quel repository può rimuovere
`/etc/apt/sources.list.d/invok.list` (o `/etc/yum.repos.d/invok.repo`) e la chiave in
`/etc/apt/keyrings/invok.asc`: il pacchetto già installato continua a funzionare.

---

Se cerchi come si usa la versione attuale: **[Home](Home)**,
**[Guida rapida](Guida-rapida-(primo-uso))**, **[Il modello di rollback](Modello-di-rollback)**.

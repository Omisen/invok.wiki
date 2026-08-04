> Come lo stesso installer lavora su **Ubuntu, Debian e Fedora** senza che gli step sappiano su quale
> distribuzione stanno girando. Se cerchi «cosa devo installare», ti serve la
> [Guida rapida](Guida-rapida-(primo-uso)); questa pagina spiega il **come**, ed è il posto da leggere
> prima di aggiungere una famiglia o di toccare un nome di pacchetto.

---

## Cosa è supportato, e cosa vuol dire «supportato»

| Famiglia | Soglia minima | Provato in CI, ciclo completo |
|----------|---------------|-------------------------------|
| Ubuntu | ≥ 22.04 | 22.04, 24.04 (runner nativi) |
| Debian | ≥ 11 | 11 e 12 (container — sonda: senza systemd PID 1 si ferma a `setup-postgres`) |
| Fedora | ≥ 40 | **41** e **44** (container privilegiato con systemd PID 1) |

«Provato» qui ha un significato preciso: la CI di integrazione **installa davvero**, verifica che Odoo
risponda in HTTP, poi esegue `odoo-installer rollback` e controlla che non resti niente. Le soglie sono
**aperte verso l'alto**: una release più recente viene accettata con un avviso, mai rifiutata — un
rifiuto senza prova blocca il caso buono, e un'installazione impedita è un danno certo mentre quello
evitato è ipotetico.

---

## I due confini (e perché sono due)

La divergenza fra famiglie non è una cosa sola, sono due — e tenerle separate è ciò che impedisce
un'astrazione che astrae due cose diverse.

| Confine | Risponde a | Vive in |
|---------|-----------|---------|
| **`PackageManager`** | *con quali comandi si installa e si rimuove, e come si chiamano i pacchetti qui* | `src/packaging/` (`apt.rs`, `dnf.rs`) |
| **`Distro`** | *dove stanno i file, quali concetti esistono, quale strumento governa il firewall* | `src/distro/` (`debian.rs`, `fedora.rs`) |

Nessuno dei due è una seconda porta verso il sistema: si ottengono entrambi da `SystemOps`
(`ops.packages()`, `ops.distro()`), quindi ciò che tocca la macchina resta **un posto solo** e i test
continuano a mockarne uno solo.

Gli step non fanno mai `match` sulla distribuzione. Chiedono al confine, e il confine risponde per la
famiglia su cui si sta girando.

### La famiglia si rilegge, non si rideduce

`OsFamily` è **persistita nel manifesto** e riletta dal comando `rollback`. Non viene ri-rilevata
all'avvio del rollback, e non viene dedotta da «quale gestore di pacchetti è installato»: il manifesto
potrebbe descrivere un'installazione fatta altrove, e una macchina con entrambi i gestori darebbe la
risposta sbagliata **in silenzio**. È la stessa regola che vale per la proprietà degli artefatti — chi
ha creato cosa si rilegge dal manifesto, non si rideduce dal sistema.

---

## Cosa cambia davvero, famiglia per famiglia

| Aspetto | Debian / Ubuntu | Fedora |
|---------|-----------------|--------|
| Gestore | `apt-get` / `dpkg` | `dnf` / `rpm` |
| Marker PostgreSQL | `postgresql` | `postgresql-server` (il client non basta a dire che il server c'è) |
| Cluster PostgreSQL | lo crea il postinst del pacchetto | **non esiste finché non lo si crea**: serve `postgresql-setup --initdb` |
| wkhtmltopdf | `.deb` per codename (`jammy`, `bullseye`, `bookworm`) | `.rpm` `fedora37`, l'unico costruito per questa famiglia nella release pinnata |
| vhost Nginx | `sites-available` + symlink in `sites-enabled` | `conf.d/*.conf`, **nessun symlink** |
| Default site Nginx | file/symlink `sites-enabled/default`, rimosso e ripristinato dal rollback | **non è un file**: è un blocco dentro `nginx.conf`, e non si tocca |
| SELinux | non pertinente | `httpd_can_network_connect` va acceso, o il proxy risponde 502 con `nginx -t` valido |
| Firewall | `ufw` | `firewalld` |

Due conseguenze che vale la pena leggere per intero, perché sono scelte e non dettagli:

- **Il default site di Nginx su Fedora non viene rimosso.** Lì il server di default è un blocco
  `server { listen 80 default_server; … }` dentro `/etc/nginx/nginx.conf`: toglierlo significherebbe
  riscrivere la configurazione principale di un servizio del cliente. Effetto pratico dichiarato: su
  una Fedora con Nginx appena installato, una richiesta a un hostname che non combacia con
  `NGINX_SERVER_NAME` riceve ancora la pagina di benvenuto invece di Odoo.
- **Il cluster PostgreSQL è un asse di stato a sé** (il quarto di `setup-postgres`): se l'abbiamo
  inizializzato noi, il rollback può rimuoverlo — ma solo con `--aggressive-rollback` e solo se non
  ospita altri database. Un data directory vuoto è un residuo inerte; i dati di qualcun altro no.

---

## I nomi dei pacchetti: gruppi di alternative, non liste

Un bisogno («servono gli header di libjpeg») ha nomi diversi su distribuzioni diverse, e a volte nomi
diversi su **release** diverse della stessa distribuzione. Perciò il catalogo di ogni famiglia non è
una lista di nomi ma una lista di **gruppi di alternative**, risolti a runtime in quest'ordine:

1. un'alternativa **già installata** vince (non si aggiunge `libtiff5-dev` a chi ha `libtiff-dev`, e il
   delta resta onesto);
2. altrimenti la prima con un **candidato reale**;
3. altrimenti la prima **installabile comunque** — un nome puramente virtuale, usato solo come ripiego
   perché un nome virtuale non è rimovibile e un delta che lo contiene mentirebbe al rollback.

Se nessuna alternativa è disponibile, l'errore arriva **nello snapshot**, prima di mutare, con il gruppo
irrisolto nel messaggio. E se l'indice dei pacchetti non è interrogabile, il messaggio lo dice invece di
mandare a cercare la rinomina di un pacchetto che sta benissimo al suo posto: *cecità non è assenza*.

Un test lega i due cataloghi: ogni bisogno dichiarato dev'essere coperto da **entrambe** le famiglie.
Senza, si aggiunge una dipendenza a una sola e la mancanza si scopre quando una VM non compila più —
cioè nel posto più caro possibile.

---

## L'interprete Python: si sceglie, non si subisce

Odoo pinna `gevent` e `greenlet` **per versione di Python**. Su un interprete più recente dei suoi pin
non esiste una wheel già compilata: pip prova a costruire dai sorgenti e il C generato non regge gli
header di un CPython più nuovo. È il caso di **Fedora ≥ 43**, dove il `python3` di sistema è 3.14.

La regola dell'installer, in una riga:

> il `python3` di sistema se i pin di Odoo lo coprono, altrimenti il più recente interprete
> **impacchettato dalla distribuzione** che lo sia.

Su Fedora 44 questo significa `python3.13` (con i suoi header), installato per l'occasione e **rimosso
dal rollback** come qualunque altro pacchetto del delta — lo porta `install-system-dependencies`, il cui
undo purga, e non `bootstrap-prerequisites`, che invece lascia installato ciò che aggiunge.

Su Debian e Ubuntu non cambia nulla: nei repository base c'è un solo Python, ed è dentro i pin. Se un
domani non lo fosse, l'installer **non rifiuta**: avvisa al preflight, e se pip non riesce a costruire
dice che è la versione di Python — non l'ambiente di build, non un pacchetto mancante.

Tutto ciò che sta a valle del virtualenv non sa nulla di questa scelta: unit systemd, control-script e
inizializzazione del database passano da `<venv>/bin/python3`, che il venv crea con quel nome qualunque
sia l'interprete di base.

---

## Dove finisce la parità, e come lo sappiamo

La matrice della CI di integrazione è pensata perché ogni ramo che diverge venga eseguito da qualcuno:

| Job | Cosa esercita che gli altri non esercitano |
|-----|--------------------------------------------|
| `native` (Ubuntu 22.04 / 24.04) | ciclo di vita completo su macchina non vergine (pacchetti preinstallati che devono sopravvivere) |
| `container` (Debian 11 / 12) | nomi dei pacchetti e pin wkhtmltopdf su immagini davvero minimali |
| `fedora:41` | famiglia rpm con il Python di sistema **coperto** dai pin |
| `fedora:44` | famiglia rpm con l'interprete **alternativo** (l'altro ramo della scelta) |
| `fedora:41 / nginx` | `firewalld` e SELinux — l'unico posto dove girano davvero |
| `nginx` (Ubuntu) | le due nature del default site, ripristinate byte per byte |
| `preexisting-user` | utente `odoo` già presente, con e senza home |
| `interrupt` | SIGINT vero durante l'installazione |

Quello che **non** è coperto da un'esecuzione reale è dichiarato dove vive, non nascosto: al momento la
precondizione sul PGDATA divergente (una macchina con un drop-in che sposta il cluster) vive solo sui
test con mock.

---

## Se devi aggiungere una famiglia

1. `OsFamily` (nuova variante) e la soglia in `checks::validate_os`;
2. un backend `PackageManager` con il suo catalogo — tutti i bisogni, o il test di parità fallisce;
3. un backend `Distro` con layout Nginx, firewall, SELinux, cluster PostgreSQL;
4. i pin TOFU di wkhtmltopdf per i pacchetti di quella famiglia (fail-closed: senza pin non si installa);
5. una voce nella matrice di `integration.yml`, perché una famiglia che nessuno esegue è una promessa.

Il trait `Step` **non si tocca**: se sembra necessario, è il segnale che la divergenza è finita nel
posto sbagliato.

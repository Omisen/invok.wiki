> Il percorso più semplice: installazione **guidata**, con i prompt che ti accompagnano. Pensata per chi
> usa l'installer la prima volta. Se invece automatizzi (script/CI), vai a
> [Uso non-interattivo e CI](Uso-non-interattivo-e-CI).

## Prima di iniziare

- Ubuntu ≥ 22.04, Debian ≥ 11 o Fedora ≥ 40;
- un **utente normale con `sudo`** (non fare login diretto come root);
- ≥ 5 GB liberi; porta 8069 libera (80/443 se userai Nginx).

Nient'altro: l'installer è **un binario statico**, non serve né Python né Rust sulla macchina.

## 1. Ottieni il comando

Il modo più corto, se sei su Ubuntu o Debian — sostituisci `3.0.0` con l'ultima versione su
[Releases](https://github.com/Omisen/invok/releases/latest):

```bash
curl -fsSL -O https://github.com/Omisen/invok/releases/download/v3.0.0/invok_3.0.0-1_amd64.deb
sudo apt install ./invok_3.0.0-1_amd64.deb
```

Su Fedora è lo stesso binario nell'altra confezione (`invok-3.0.0-1.x86_64.rpm`, con
`sudo dnf install ./...`). Se preferisci non installare nulla, scarica il `.tar.gz` **musl** e lancialo
dove l'hai scompattato; se hai già Rust, `cargo install invok`.

Le quattro strade con i comandi per intero, i checksum e i compromessi di ciascuna stanno nel
[README](https://github.com/Omisen/invok#-installazione-rapida). Da qui in poi questa guida dà per
buono che `invok` sia nel `PATH`.

## 2. (consigliato) Guarda prima cosa farà

```bash
invok --dry-run
```
`--dry-run` mostra il **piano** senza toccare nulla. Gira anche senza `sudo`, ma in quel caso alcuni
passi non riescono a ispezionare il sistema e il piano è più scarno — l'installer te lo dice. È il modo sicuro per capire
cosa succederà. Vedi [Verifica e troubleshooting](Verifica-e-troubleshooting).

## 3. Avvia l'installazione guidata

```bash
sudo invok
```

L'installer ti chiede, uno alla volta (premi Invio per accettare il valore suggerito):

- **Versione Odoo** — scegli tra 16.0 / 17.0 / 18.0 / 19.0;
- **Utente di sistema**, **nome database**, **porta HTTP**, **cartella di installazione**;
- **Password admin** (mascherata — non usare `admin` se non per demo);
- **Nginx?** — sì/no per il reverse proxy;
- infine un **riepilogo** e la conferma *"Procedere?"*.

Mentre lavora vedi una **barra di avanzamento** con lo step in corso (clone e pip install sono i più
lunghi). Se qualcosa fallisce, l'installer **annulla da solo** ciò che aveva fatto e te lo dice — non
resti con un sistema a metà. Perché puoi fidarti: **[Il modello di rollback](Modello-di-rollback)**.

## 4. Verifica che Odoo sia partito

```bash
systemctl status odoo18            # 18 = versione short
source ~/.bashrc && odoo status    # comando helper
```

Apri `http://<ip-del-server>:8069`. Dettagli e problemi comuni in
[Verifica e troubleshooting](Verifica-e-troubleshooting).

---

> Suggerimento: la prima volta prova su una VM o un container usa-e-getta. Grazie al rollback non resta
> sporcizia se qualcosa va storto, ma per imparare è comodo poter ripartire da zero.

> Il percorso più semplice: installazione **guidata**, con i prompt che ti accompagnano. Pensata per chi
> usa l'installer la prima volta. Se invece automatizzi (script/CI), vai a
> [Uso non-interattivo e CI](Uso-non-interattivo-e-CI).

## Prima di iniziare

- Ubuntu ≥ 22.04, Debian ≥ 11 o Fedora ≥ 40;
- un **utente normale con `sudo`** (non fare login diretto come root);
- ≥ 5 GB liberi; porta 8069 libera (80/443 se userai Nginx);
- la toolchain Rust per compilare il binario.

## 1. Ottieni il binario

```bash
# Toolchain Rust (una volta sola)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"

# Build
cargo build --release
# → target/release/odoo-installer
```

## 2. (consigliato) Guarda prima cosa farà

```bash
./target/release/odoo-installer --dry-run
```
`--dry-run` mostra il **piano** senza toccare nulla. Gira anche senza `sudo`, ma in quel caso alcuni
passi non riescono a ispezionare il sistema e il piano è più scarno — l'installer te lo dice. È il modo sicuro per capire
cosa succederà. Vedi [Verifica e troubleshooting](Verifica-e-troubleshooting).

## 3. Avvia l'installazione guidata

```bash
sudo ./target/release/odoo-installer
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

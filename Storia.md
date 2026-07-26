> Nota storica. Il bash si menziona **solo** qui — come passato, non come guida d'uso.

L'installer era originariamente scritto in **Bash** (`installer.sh` + moduli `lib/*.sh`, con una suite di
verifica `check_install.sh`). Quelle versioni sono archiviate ai tag:

- [`v1.0.0`](https://github.com/Omisen/auto-installer-odoo/releases/tag/v1.0.0)
- [`v1.2.0`](https://github.com/Omisen/auto-installer-odoo/releases/tag/v1.2.0)

La versione bash era **idempotente** (rilancia e prosegui) ma non **reversibile** (annulla e pulisci): se
un passo falliva, poteva lasciare il sistema in uno stato intermedio.

La versione corrente è un **rewrite completo in Rust**, nato per aggiungere ciò che al bash mancava: il
**rollback transazionale** — o l'installazione riesce, o il sistema torna esattamente com'era. Il
compilatore garantisce che nessun ramo d'errore venga ignorato; ogni passo ha `snapshot`/`run`/`undo` e
il rollback è provato con test end-to-end.

I file bash **non sono più nel repo**: sono stati rimossi quando il Rust è diventato la fonte di verità.
Restano recuperabili dalla storia git e dai tag sopra.

---

Se cerchi come si usa la versione attuale: **[Home](Home)**,
**[Guida rapida](Guida-rapida-(primo-uso))**, **[Il modello di rollback](Modello-di-rollback)**.

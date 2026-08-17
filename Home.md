Installer for **Odoo 16 / 17 / 18 / 19** on Ubuntu ≥ 22.04, Debian ≥ 11 and Fedora ≥ 40, written in
**Rust**, with **transactional rollback**:

> **Either the installation succeeds completely, or the system goes back to exactly what it was.**

It sets up the system user, dependencies, PostgreSQL, the Odoo sources, a virtualenv, the config file,
a systemd service and (optionally) Nginx — and if a step fails, it undoes everything it did without
touching the resources that were already there.

> All four versions install on all three families. **Odoo 16 on Fedora gets an interpreter of its
> own** — Python 3.12, installed for the occasion and removed by the rollback — because its newest
> `gevent` pin stops covering anything above 3.12. The ceiling is therefore per Odoo version rather
> than one number for all of them. The reasoning is in
> [Multi-distribution support](Multi-distribution-support).

---

## How to get it

A **static binary**, with no runtime to install first. Four routes: `.tar.gz` (any distro), `.deb`
(Ubuntu/Debian), `.rpm` (Fedora) — all from the
[Releases](https://github.com/Omisen/invok/releases/latest) page, each with its `sha256` — or
`cargo install invok` if you already have Rust. Full commands:
**[README → Install](https://github.com/Omisen/invok#install)**.

The `.deb` and `.rpm` packages drop the `invok` command into `/usr/bin` plus the short alias `vok`, and
nothing else: Odoo itself is installed **at runtime**, when you run the command.

---

## Where to start

| You are… | Go to |
|---|---|
| 🌱 **New here, first run** | **[Quick start](Quick-start)** |
| 🛠️ **Developer / CI** | **[Non-interactive use and CI](Non-interactive-use-and-CI)** · **[Development and contributing](Development-and-contributing)** |
| 📦 **Installing for a customer** | **[Customer installations](Customer-installations)** |

What sets this installer apart is **what it guarantees when something goes wrong** →
**[The rollback model](Rollback-model)**.

Running **more than one Odoo on the same machine** — a second customer, a version to try beside the
one in production — is one command and one name → **[More than one instance](Multiple-instances)**.

---

## Quick references

- **[CLI reference](CLI-reference)** — every flag, with its default.
- **[`.env` file reference](Env-file-reference)** — configuration keys.
- **[What it does, step by step](#step-by-step)** — the sequence (links below).
- **[Verification and troubleshooting](Verification-and-troubleshooting)** — did it start? what if not.
- **[Security](Security)** — admin password, wkhtmltopdf checksums, least privilege.
- **[More than one instance](Multiple-instances)** — naming, ports, what is shared, how to remove one.
- **[Multi-distribution support](Multi-distribution-support)** — Ubuntu, Debian, Fedora: what differs,
  and how we know.
- **[History](History)** — the installer was Bash up to the `v1.x` tags.

> **Where things live.** The uninstall manifest is `/var/lib/invok/state.json`, the log
> `/var/log/invok.log`, the lock `/run/invok.lock` — all **outside** `/opt/odoo`, which is the
> perimeter the rollback must be able to remove whole.

---

## What sets it apart

- **Surgical, verified rollback** — proven by end-to-end tests **and on real machines**: the
  integration CI really installs and uninstalls, and checks that nothing is left behind.
- **One binary, no runtime** — a native executable; git, the package manager, psql and venv stay
  external commands.
- **Multi-distribution with no scattered `if`s** — `apt` and `dnf` sit behind two boundaries, and no
  step knows which distribution it runs on → **[Multi-distribution support](Multi-distribution-support)**.
- **Resumable** — an interrupted installation picks up where it stopped, without losing track of what
  it had already created. A completed one is never silently overwritten.
- **Interruptible** — Ctrl-C rolls back and restores the system instead of leaving it half-done.
- **One flow, two modes** — guided (interactive) or non-interactive (`--config`/flags/CI).

---

<a id="step-by-step"></a>
## What it does, step by step (technical detail)

Every step records a *snapshot* before mutating and exposes an *undo*. In execution order — 25 steps,
of which the six Nginx ones only run with `--with-nginx`:

**Foundations** · [Engine (Step trait, PreState, rollback)](0.-Engine-%7C-Step-trait,-PreState,-rollback) ·
[Config (CLI, .env, cascade)](0.1-Config-%7C-CLI,-declarative-.env,-cascade) ·
[Preflight checks](1.-Checks-%7C-Preflight-checks-(sudo,-OS,-ports,-disk))

**Steps** · [PrepareOptRoot](1.1-Step-%7C-PrepareOptRoot) ·
[CreateOdooUser](1.2-Step-%7C-CreateOdooUser) · [SetupLogDir](1.3-Step-%7C-SetupLogDir) ·
[SetupCacheDir](1.3b-Step-%7C-SetupCacheDir) ·
[AptPackages (delta)](1.4-Step-%7C-AptPackages-(delta-pattern)) ·
[InstallWkhtmltopdf](1.5-Step-%7C-InstallWkhtmltopdf) · [SetupPostgres](1.6-Step-%7C-SetupPostgres) ·
[CreateDbRole](1.7-Step-%7C-CreateDbRole) · [CreateDatabase](1.8-Step-%7C-CreateDatabase) ·
[CloneOdooRepo](1.9-Step-%7C-CloneOdooRepo) · [CreateVirtualenv](1.10-Step-%7C-CreateVirtualenv) ·
[InstallPythonRequirements](1.11-Step-%7C-InstallPythonRequirements) ·
[GenerateConfig](1.12-Step-%7C-GenerateConfig) ·
[SetupDataDir](1.12b-Step-%7C-SetupDataDir) ·
[InitializeOdooDatabase](1.13-Step-%7C-InitializeOdooDatabase) ·
[SetupSystemd](1.14-Step-%7C-SetupSystemd) · [Nginx (6 sub-steps)](1.15-Step-%7C-Nginx-(6-sub-steps)) ·
[WriteControlScript + PatchBashrc](1.16-Step-%7C-WriteControlScript-+-PatchBashrc)

**Cross-cutting** · [UI + dry-run](2.-UI-+-dry-run) ·
[End-to-end rollback + hardening](3.-Rollback-e2e-+-hardening)

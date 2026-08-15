### Invok

[Home](Home)

**Start here**
- [🌱 Quick start](Quick-start)
- [🛠️ Non-interactive use and CI](Non-interactive-use-and-CI)
- [📦 Customer installations](Customer-installations)

**Key concepts**
- [The rollback model](Rollback-model)
- [More than one instance](Multiple-instances)
- [Multi-distribution support](Multi-distribution-support)

**References**
- [CLI reference](CLI-reference)
- [`.env` file reference](Env-file-reference)
- [Verification and troubleshooting](Verification-and-troubleshooting)
- [Security](Security)

**For developers**
- [Development and contributing](Development-and-contributing)
- [History](History)

---

**Technical detail — how it works inside**

- [0. Engine](0.-Engine-%7C-Step-trait,-PreState,-rollback)
- [0.1 Config](0.1-Config-%7C-CLI,-declarative-.env,-cascade)
- [1. Checks](1.-Checks-%7C-Preflight-checks-(sudo,-OS,-ports,-disk))

*Steps:*
- [1.1 PrepareOptRoot](1.1-Step-%7C-PrepareOptRoot)
- [1.2 CreateOdooUser](1.2-Step-%7C-CreateOdooUser)
- [1.3 SetupLogDir](1.3-Step-%7C-SetupLogDir)
- [1.3b SetupCacheDir](1.3b-Step-%7C-SetupCacheDir)
- [1.4 AptPackages (delta)](1.4-Step-%7C-AptPackages-(delta-pattern))
- [1.5 InstallWkhtmltopdf](1.5-Step-%7C-InstallWkhtmltopdf)
- [1.6 SetupPostgres](1.6-Step-%7C-SetupPostgres)
- [1.7 CreateDbRole](1.7-Step-%7C-CreateDbRole)
- [1.8 CreateDatabase](1.8-Step-%7C-CreateDatabase)
- [1.9 CloneOdooRepo](1.9-Step-%7C-CloneOdooRepo)
- [1.10 CreateVirtualenv](1.10-Step-%7C-CreateVirtualenv)
- [1.11 InstallPythonRequirements](1.11-Step-%7C-InstallPythonRequirements)
- [1.12 GenerateConfig](1.12-Step-%7C-GenerateConfig)
- [1.12b SetupDataDir](1.12b-Step-%7C-SetupDataDir)
- [1.13 InitializeOdooDatabase](1.13-Step-%7C-InitializeOdooDatabase)
- [1.14 SetupSystemd](1.14-Step-%7C-SetupSystemd)
- [1.15 Nginx (6 sub-steps)](1.15-Step-%7C-Nginx-(6-sub-steps))
- [1.16 WriteControlScript + PatchBashrc](1.16-Step-%7C-WriteControlScript-+-PatchBashrc)

*Cross-cutting:*
- [2. UI + dry-run](2.-UI-+-dry-run)
- [3. Rollback e2e + hardening](3.-Rollback-e2e-+-hardening)

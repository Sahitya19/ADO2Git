# Cross-org migration kit (ADO to ADHPlatform + ADHPlatform-IAC)

PowerShell scripts do the scanning and migrating; GitHub Copilot only starts them and summarises their reports (low token use).
Dry run by default. Nothing in Azure DevOps is ever changed. No PATs: `gh` and `az` sign-ins only.

```
Azure DevOps (read only)                              GitHub cencora.ghe.com
Modernization_Terraform@module_publish_prd
  Modules/<X>          --history + vX.Y.Z tags-->     ADHPlatform/<X>                  (one repo per module)
  Deployments/, .global --------------------------->  ADHPlatform/terraform_deployments (root configs, backend_config.csv)
Custodian_Infrastructure_Deployment_Terraform@develop
  CoreInfra/, pipelines --(or move from ADHPlatform)-> ADHPlatform-IAC/custodian_deployment_terraform
                                                        .github/workflows  (GitHub App token, owner: ADHPlatform)
                                                        CoreInfra/<cust>/<env>/*.tfvars   (modules_manifest.csv dropped)
```

At run time a deploy workflow in ADHPlatform-IAC: gets an App token for ADHPlatform, checks out `terraform_deployments` into `_deploy/`, sets `git config url.insteadOf` so every ADHPlatform URL uses the token, finds the **newest semver tag** of each module (or the `moduleVersion` you type), clones it into `_deploy/Modules/<X>` (so `source = "../../Modules/<X>"` works unchanged), logs in to Azure with OIDC (`repo:ADHPlatform-IAC/custodian_deployment_terraform:environment:<env>`), then Plan > approval > Apply. Apply reuses the exact tags and deployment commit of the plan.

## Files

| File | What |
|---|---|
| `cross-org.config.psd1` | the only file you edit (repo names, branches, orgs, pipelines to generate) |
| `scripts\1-Scan.ps1` | read-only scan of ADO + GitHub, writes `out\scan\SCAN-REPORT.md` + CSVs + `scan.json` |
| `scripts\2-Migrate.ps1` | `-Step modules / deployments / iac / all`, dry run unless `-Apply` |
| `scripts\3-AdminChecklist.ps1` | `out\ADMIN-CHECKLIST.md` for the org owner and Azure admin, `out\repo-setup.ps1` for you |
| `templates\iac-repo\` | `terraform-prepare-crossorg` action, `backend-config` action, deploy workflow template, `0- Cross-org access test` workflow |
| `templates\module-repo\` | Module CI, Module Release, CHANGELOG for new module repos |
| `.github\copilot-instructions.md`, `.github\prompts\xorg-*.prompt.md`, `.github\skills\cross-org-migration\SKILL.md` | Copilot: `/xorg-scan`, `/xorg-admin`, `/xorg-migrate`, `/xorg-workflow` |

## Run it (VDI, `C:\repos\mix\ADO-GIT`)

```powershell
cd C:\repos\mix\ADO-GIT
Expand-Archive .\cross-org-migration.zip -DestinationPath . -Force
cd .\cross-org-migration
Set-ExecutionPolicy -Scope Process Bypass
Get-ChildItem -Recurse *.ps1 | Unblock-File

gh auth login --hostname cencora.ghe.com --web --git-protocol https
az login
az extension add --name azure-devops          # only for matching feed versions to commits (TagMode = 'feed')
pip install --user git-filter-repo             # optional: keeps history of Deployments/ too, and is faster

notepad .\cross-org.config.psd1                # check the CHECK values (deployment repo name, pipelines)

.\scripts\1-Scan.ps1                           # 1. read only. Open out\scan\SCAN-REPORT.md
.\scripts\3-AdminChecklist.ps1 -ClientId <id> -TenantId <tenant>   # 2. send out\ADMIN-CHECKLIST.md
.\scripts\2-Migrate.ps1                        # 3. dry run of everything: out\migrate\MIGRATE-REPORT.md, tag-map.csv, iac-changes.txt
.\scripts\2-Migrate.ps1 -Step modules -Modules SPN -Apply     # 4. one module first (SPN exists: only tags are added)
.\scripts\2-Migrate.ps1 -Step deployments -Apply
.\scripts\2-Migrate.ps1 -Step iac -Apply       # pushes the repo (or copies it from ADHPlatform), branch migrate/cross-org + PR
.\out\repo-setup.ps1 -AppId <id> -AppKeyFile .\key.pem -ClientId <id> -TenantId <tenant>
```

In GitHub: run **0- Cross-org access test**, then each workflow with **planOnly** for SBX NonProd. It must say **No changes**.

## Things to know

- **Tags.** `TagMode = 'feed'` downloads each published version of `adh-iac-terraform-<module>` and tags the commit whose `.tf` files are identical (CRLF and LF both tried). No match = no tag, with the reason in `tag-map.csv`; put a commit in its `Commit` column and rerun with `-UseTagMap`. `'head'` only tags the current head with the newest version (quick pilot). Repos that already have content (SPN) keep their history and only get tags, matched against their own commits.
- **Latest tag by default.** The manifest is dropped, so a custodian pinned to an older version gets the newest one on its next run. `SCAN-REPORT.md` lists them under "Pinned below newest"; run those with `moduleVersion` the first time.
- **Rights.** You have repo-level rights. Creating repos, the transfer, the GitHub App, the runner group and the Actions policy are tried only where it makes sense and otherwise land in `out\migrate\blocked.csv` and `ADMIN-CHECKLIST.md` with the exact command.
- **Moving the custodian repo.** If it is already in ADHPlatform, the default is a history copy (all branches + tags) and a request to archive the old one. `-Transfer` tries the GitHub transfer API instead, which also keeps issues, PRs and environments.
- **Workflows generated.** Only the pipelines listed in `Pipelines` in the config (SPN to start). Multi-stage ones (PreSHA, PostSHA ...) need a hand port: in each stage job use `./.github/actions/terraform-prepare-crossorg` instead of the old `terraform-prepare`. `out\scan\workflow-lines-to-change.csv` lists the lines in existing workflows that the cross-org design changes.
- **Deployment repo name** `terraform_deployments` is a placeholder: confirm it with the team before `-Step deployments -Apply`.
- **Not tested on the real systems.** The scripts were written without a PowerShell runtime or access to ADO/GitHub; expect to fix small things on the first run. Every step before `-Apply` is read only or local under `work\`, so a failed run is safe to repeat.

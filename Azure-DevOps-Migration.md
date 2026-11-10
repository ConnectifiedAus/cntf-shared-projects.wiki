This page covers the plan and timeline for moving from Azure DevOps to GitHub (`ConnectifiedAus`, GitHub Team plan). To update a local clone after its repository moves, see [[Migrating Repository from Azure DevOps to GitHub]].

## GitHub Team plan limits

These GitHub Enterprise features are not available on the Team plan, and the plan below works around them:

- **SAML single sign-on and SCIM:** developers use their own GitHub accounts with two-factor authentication required by the organisation.
- **Required reviewers and wait timers on environments in private repositories:** Azure DevOps approvals can't be recreated as environment protection rules. Use environment deployment branch rules (allowed on Team) together with protected branches or rulesets that require pull request reviews.
- **Internal repositories:** repositories are private, with access granted through teams.
- **Secret scanning and push protection for private repositories:** these need the paid GitHub Secret Protection add-on. Dependabot alerts and updates are included.

Available on Team: rulesets and branch protection, `CODEOWNERS`, environment secrets and variables in private repositories, and organisation runner groups limited to selected repositories.

## Migration tooling

Repository migration and progress reporting are automated with GitHub Actions workflows in `cntf-tf-github`. Both are started manually from the **Actions** tab and authenticate with the `ADO_PAT` and `GH_MIGRATION_TOKEN` repository secrets.

### Migrate ADO Repository

Workflow: `.github/workflows/ado-migration-repo.yml`

| Input | Description |
| ----- | ----------- |
| `organization` | Azure DevOps organisation: `scsi-dev` or `scsi-devops` |
| `project` | Azure DevOps project |
| `source_repository` | Azure DevOps repository |
| `destination_repository` | Existing GitHub repository; the name must start with `cntf-` |
| `dry_run` | Validate only (default `true`) |

The destination repository must already exist: add it to `gh_repository.catalog.tf` and apply in HCP Terraform first. A dry run checks both repositories and reports what would happen. A real run then:

1. Clones the Azure DevOps repository and force-pushes every branch and tag to GitHub.
2. Checks that every Azure DevOps branch exists in GitHub at the same commit. If any differ, it stops and leaves the Azure DevOps repository untouched.
3. Renames the Azure DevOps repository to `(archive) <name>` and disables it.

It does not migrate Git LFS objects, pull requests and their comments, pipelines, wikis or Boards work items.

### Generate ADO Report

Workflow: `.github/workflows/ado-migration-report.yml`

Builds an Excel checklist of every repository and branch in the selected Azure DevOps organisations (default `scsi-dev,scsi-devops`) and uploads it as the `ado-migration-checklist` artifact. Each repository and branch is marked:

| Status | Meaning |
| ------ | ------- |
| Migrated | The Azure DevOps repository is archived, or the branch is at the same commit in GitHub |
| In progress | The GitHub repository exists but not every branch matches yet |
| Not started | No matching `cntf-` repository in GitHub |

## Timeline

| Month | Phase | Status |
| ----- | ----- | ------ |
| October 2026 | Foundation: GitHub org and Copilot governance | Done |
| November 2026 | DevOps repositories, pipelines and developer onboarding | In progress |
| December 2026 | Application repositories and cutover (before the Christmas code freeze) | Planned |
| January–March 2027 | Hypercare and Azure DevOps decommission | Planned |

## October 2026 – Foundation

- [x] Set up GitHub organisation security and governance
- [x] Set up GitHub Copilot security and governance

## November 2026 – DevOps repositories and onboarding

### Discovery and preparation

- [ ] List every Azure DevOps asset with its owner and migration decision (migrate, archive or drop): repositories, pipelines, service connections, variable groups, secure files, environments and approvals, agent pools, Azure Artifacts feeds, Boards, wikis and service hooks
- [ ] Find hard-coded Azure DevOps references (`dev.azure.com`, `visualstudio.com`) in code, submodules, pipeline templates, scripts and docs
- [x] Automate repository migration and the progress report with GitHub Actions workflows (see [Migration tooling](#migration-tooling))
- [ ] Run a pilot on one low-risk repository, with a dry run first
- [ ] Define repository naming, teams and permissions, rulesets and branch protection, and `CODEOWNERS`

### Secrets, identity and runners

- [ ] Replace Azure service connections with OIDC federated credentials (GitHub environments) instead of client secrets
- [ ] Move variable groups and secure files to GitHub environment or organisation secrets and variables, or Key Vault
- [ ] Replace self-hosted Azure Pipelines agents with GitHub self-hosted runners (runner groups limited to the right repositories)
- [ ] Replace environment approvals with deployment branch rules and required pull request reviews (required reviewers on environments in private repositories need GitHub Enterprise)

### Migration

- [ ] Migrate DevOps repositories with the **Migrate ADO Repository** workflow, and push Git LFS objects separately where used
- [ ] Convert their pipelines to GitHub Actions workflows (after the repository is in GitHub)
- [ ] Repoint HCP Terraform workspace VCS connections from Azure DevOps to GitHub
- [ ] Enable Dependabot on the migrated repositories
- [ ] Decide whether to buy GitHub Secret Protection for secret scanning and push protection on private repositories

### People

- [ ] Onboard developers to GitHub (accounts, required two-factor authentication, team membership in `gh_team.catalog.tf`)
- [ ] Give Copilot access and share documentation and best practices (see [[Setting Up GitHub Copilot]])

## December 2026 – Application repositories and cutover

Migrate as much as possible before the Christmas code freeze. Agree a freeze window with each team and finish or merge open pull requests first, because pull requests and their comments do not migrate.

For each repository:

1. Add the GitHub repository to `gh_repository.catalog.tf` and apply in HCP Terraform.
2. Run **Migrate ADO Repository** with `dry_run` set, then again without it. The workflow validates the branches and archives and disables the Azure DevOps repository. A disabled repository can't be read or cloned, so anything still reading from Azure DevOps stops working at this point.
3. Validate in GitHub: workflows pass and deployments succeed.
4. Update remotes in local clones (see [[Migrating Repository from Azure DevOps to GitHub]]) and update any references, integrations and webhooks.
5. Disable the matching Azure DevOps pipelines and triggers so nothing deploys from both platforms.
6. Keep the archived repository in Azure DevOps until decommission as a fallback.

Run **Generate ADO Report** to track progress across both organisations.

Then:

- [ ] Decide what happens to Azure Boards work items and wikis (move to GitHub Issues, Projects or this wiki, or export and archive)
- [ ] Move Azure Artifacts feeds to GitHub Packages or another registry, and update consumers
- [ ] Update automation that calls Azure DevOps APIs. For example, the `azure_devops` Ansible role in `cntf-ansible-dw` creates Boards work items and comments
- [ ] Remove user access in Azure DevOps after validation. Keep a small admin group with read access until decommission

Rollback: until a repository is decommissioned, enable the Azure DevOps repository again, remove the `(archive) ` prefix from its name and re-enable its pipelines. Push any commits made in GitHub since the migration back to Azure DevOps.

## January–March 2027 – Hypercare and decommission

- [ ] Hypercare: support developers and fix broken workflows, runners and integrations
- [ ] Confirm no remaining traffic (pipeline runs, clones, API calls) in the Azure DevOps audit log
- [ ] Revoke personal access tokens and service connections, and remove Azure DevOps agents from VMs
- [ ] Export or archive anything that must be kept for audit or retention
- [ ] Cancel Azure DevOps licences and paid parallel jobs, then delete or lock the `scsi-devops` organisation (target date: _TBC_)

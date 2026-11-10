This page covers the plan and timeline for moving from Azure DevOps (`scsi-devops`) to GitHub (`ConnectifiedAus`). To update a local clone after its repository moves, see [[Migrating Repository from Azure DevOps to GitHub]].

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
- [ ] Choose the migration tool (GitHub Enterprise Importer or `git clone --mirror`) and run a pilot on one low-risk repository
- [ ] Define repository naming, teams and permissions, rulesets and branch protection, and `CODEOWNERS`

### Secrets, identity and runners

- [ ] Replace Azure service connections with OIDC federated credentials (GitHub environments) instead of client secrets
- [ ] Move variable groups and secure files to GitHub environment or organisation secrets and variables, or Key Vault
- [ ] Replace self-hosted Azure Pipelines agents with GitHub self-hosted runners (runner groups limited to the right repositories)
- [ ] Recreate environment approvals as GitHub environment protection rules

### Migration

- [ ] Migrate DevOps repositories, including all branches and tags, and Git LFS objects where used
- [ ] Convert their pipelines to GitHub Actions workflows (after the repository is in GitHub)
- [ ] Repoint HCP Terraform workspace VCS connections from Azure DevOps to GitHub
- [ ] Enable Dependabot, secret scanning and push protection on the migrated repositories

### People

- [ ] Onboard developers to GitHub (accounts, SSO, team membership)
- [ ] Give Copilot access and share documentation and best practices (see [[Setting Up GitHub Copilot]])

## December 2026 – Application repositories and cutover

Migrate as much as possible before the Christmas code freeze. Agree a freeze window with each team and finish or merge open pull requests first. Pull request history and comments do not migrate with `git clone --mirror`.

For each repository:

1. Migrate the repository to GitHub.
2. Validate: branch, tag and commit counts match, workflows pass, and deployments succeed from GitHub.
3. Update remotes in local clones (see [[Migrating Repository from Azure DevOps to GitHub]]) and update any references, integrations and webhooks.
4. Rename the Azure DevOps repository (for example, `zz-migrated-<name>`) and make it read-only by denying Contribute. Disable it only once nothing reads from it, because a disabled repository cannot be read or cloned.
5. Disable the matching Azure DevOps pipelines and triggers so nothing deploys from both platforms.
6. Keep the repository in `scsi-devops` until decommission as a fallback.

Then:

- [ ] Decide what happens to Azure Boards work items and wikis (move to GitHub Issues, Projects or this wiki, or export and archive)
- [ ] Move Azure Artifacts feeds to GitHub Packages or another registry, and update consumers
- [ ] Update automation that calls Azure DevOps APIs. For example, the `azure_devops` Ansible role in `cntf-ansible-dw` creates Boards work items and comments
- [ ] Remove user access in Azure DevOps after validation. Keep a small admin group with read access until decommission

Rollback: until a repository is decommissioned, revert it by making the Azure DevOps copy writable again and re-enabling its pipelines.

## January–March 2027 – Hypercare and decommission

- [ ] Hypercare: support developers and fix broken workflows, runners and integrations
- [ ] Confirm no remaining traffic (pipeline runs, clones, API calls) in the Azure DevOps audit log
- [ ] Revoke personal access tokens and service connections, and remove Azure DevOps agents from VMs
- [ ] Export or archive anything that must be kept for audit or retention
- [ ] Cancel Azure DevOps licences and paid parallel jobs, then delete or lock the `scsi-devops` organisation (target date: _TBC_)

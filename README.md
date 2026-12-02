# Repository file & setting sync

This repository contains reusable workflows & files for our infrastructure repositories.
These workflows are to be used as building blocks for our GH Actions pipelines. Other files like CODEOWNERS and pre-commit hooks are also synced to repositories.

## Plan and apply

Each cloud has its own workflow. It plans a site's infrastructure on a pull
request and applies it from the default branch, with Terraform or OpenTofu:

| Cloud        | Workflow                                    |
| ------------ | ------------------------------------------- |
| Google Cloud | `.github/workflows/plan-apply-gcp-v1.yaml`   |
| Azure        | `.github/workflows/plan-apply-azure-v1.yaml` |

Each workflow does the same work, except for signing in. The work is done by
three composite actions in `.github/actions`, and a site can also use them in
a workflow of its own:

- `setup-cli` installs `terraform` or `tofu` at a given version.
- `plan` runs `init` and `plan`. It writes the plan to the job summary and to
  a pull request comment.
- `apply` runs `init` and `apply` on the default branch.

The workflows use the actions at the `v1` tag. A change to an action reaches
every caller of a `-v1` workflow once that tag moves.

The workflow runs the cli directly, so a site needs only its root module. A
site calls it with `uses:`, pinned by commit sha, once per environment:

```yaml
on:
  pull_request:
  push:
    branches: [main]

jobs:
  infrastructure:
    uses: evolve-platform/terraform-github-workflows/.github/workflows/plan-apply-gcp-v1.yaml@<commit sha>
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    with:
      environment: tst
      mode: ${{ github.event_name == 'pull_request' && 'plan' || 'apply' }}
      cli: tofu
      cli-version: 1.13.9
      working-directory: configuration
      backend-config: envs/tst.backend.hcl
      var-file: envs/tst.tfvars
      workload-identity-provider: projects/123/locations/global/workloadIdentityPools/github/providers/github
      plan-service-account: plan@evolve-tst.iam.gserviceaccount.com
      apply-service-account: apply@evolve-tst.iam.gserviceaccount.com

  deploy:
    needs: infrastructure
    # …
```

- **mode.** `plan` runs `init` and `plan` and writes the plan to the job
  summary. Unless `comment: false`, it also writes the plan to one comment per
  environment on the pull request, updated on each push. A failing plan fails
  the check. `apply` runs only on the default branch. It runs `init` and
  `apply -auto-approve`, which plans afresh from that branch, so a plan made on
  a pull request is never applied. Any other mode fails the plan job.
- **cli.** `terraform` or `tofu`, at `cli-version`.
- **Files.** `init` reads the backend configuration from `backend-config`, and
  `plan` and `apply` read the variables from `var-file`. Both paths are
  relative to `working-directory`. The workflow assumes no file names: left
  empty, `init` gets no `-backend-config` and `plan` and `apply` get no
  `-var-file`.
- **Identities.** No long-lived secrets: the job signs in through OIDC, with
  one identity for plans and one for applies. Each cloud's identity inputs are
  required.
  - Google Cloud: the job signs in through `workload-identity-provider`, as
    `plan-service-account` or `apply-service-account`.
  - Azure: the job signs in as `plan-client-id` or `apply-client-id` in
    `tenant-id` and `subscription-id`. The providers read that identity
    through `ARM_USE_OIDC`.
  - A plan runs without a GitHub environment, so its token's subject is
    `repo:<owner>/<repo>:pull_request`.
  - An apply runs in the GitHub environment named `environment`, where `prd`
    can require an approval. Its token's subject is
    `repo:<owner>/<repo>:environment:<environment>`.
  - Trust each identity for its own subject only. Keep the plan identity
    read-only, except for the state lock and the sops key.
- **sops.** A sops provider decrypts with the signed-in identity, through Cloud
  KMS on Google Cloud and Key Vault on Azure, so that identity needs decrypt
  rights on the key. The workflow installs no sops binary.
- **Secrets in the plan.** The posted plan is the output of `show`, which
  prints a sensitive value as `(sensitive value)`. A secret appears in the plan
  only where the configuration does not mark it sensitive.
- **Concurrency.** For one repository and environment, applies run one at a
  time and are never cancelled. A newer push to a pull request replaces its
  running plan. The state lock keeps a plan and an apply from overlapping.

### Adding a cloud

A new cloud gets its own `plan-apply-<cloud>-v1.yaml`. Copy an existing one,
then replace its identity inputs and its sign-in steps. The permissions, the
concurrency, the environment and the action calls stay the same.

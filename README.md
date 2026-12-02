# Repository file & setting sync

This repository contains reusable workflows & files for our infrastructure repositories.
These workflows are to be used as building blocks for our GH Actions pipelines. Other files like CODEOWNERS and pre-commit hooks are also synced to repositories.

## Plan and apply

These workflows plan a site's infrastructure on a pull request and apply it
from the default branch, with Terraform or OpenTofu. Each cloud has a plan
workflow and an apply workflow:

| Cloud        | Plan                                      | Apply                                      |
| ------------ | ----------------------------------------- | ------------------------------------------ |
| Google Cloud | `.github/workflows/plan-gcp-v1.yaml`      | `.github/workflows/apply-gcp-v1.yaml`      |
| Azure        | `.github/workflows/plan-azure-v1.yaml`    | `.github/workflows/apply-azure-v1.yaml`    |
| AWS          | `.github/workflows/plan-aws-v1.yaml`      | `.github/workflows/apply-aws-v1.yaml`      |
| Scaleway     | `.github/workflows/plan-scaleway-v1.yaml` | `.github/workflows/apply-scaleway-v1.yaml` |

The workflows differ only in how they sign in. The work itself is done by
three composite actions in `.github/actions`, which a site can also use in a
workflow of its own:

- `setup-cli` installs `terraform` or `tofu` at a given version.
- `plan` runs `init` and `plan`. It writes the plan to the job summary and to
  a pull request comment.
- `apply` runs `init` and `apply` on the default branch.

The workflows pin these actions by full commit sha, with the version as a
comment, because a site that only allows sha pins applies that rule inside a
called workflow too. Changing an action therefore takes two commits: the action
first, then the pins that point at it.

The workflows run the cli directly, so a site needs only its root module. A
site calls them with `uses:`, pinned by commit sha, once per environment:

```yaml
on:
  pull_request:
  push:
    branches: [main]

jobs:
  plan:
    if: github.event_name == 'pull_request'
    uses: evolve-platform/terraform-github-workflows/.github/workflows/plan-gcp-v1.yaml@<commit sha>
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    with:
      environment: tst
      cli: tofu
      cli-version: 1.13.9
      working-directory: configuration
      backend-config: envs/tst.backend.hcl
      var-file: envs/tst.tfvars
      workload-identity-provider: projects/123/locations/global/workloadIdentityPools/github/providers/github
      service-account: plan@evolve-tst.iam.gserviceaccount.com

  apply:
    if: github.event_name == 'push'
    uses: evolve-platform/terraform-github-workflows/.github/workflows/apply-gcp-v1.yaml@<commit sha>
    permissions:
      contents: read
      id-token: write
    with:
      environment: tst
      cli: tofu
      cli-version: 1.13.9
      working-directory: configuration
      backend-config: envs/tst.backend.hcl
      var-file: envs/tst.tfvars
      workload-identity-provider: projects/123/locations/global/workloadIdentityPools/github/providers/github
      service-account: apply@evolve-tst.iam.gserviceaccount.com

  deploy:
    needs: apply
    # …
```

- **Plan.** It runs `init` and `plan` and writes the plan to the job summary.
  Unless `comment: false`, it also writes the plan to one comment per
  environment on the pull request, updated on each push. A failing plan fails
  the check.
- **Apply.** It runs only on the default branch. It runs `init` and
  `apply -auto-approve`, which plans afresh from that branch, so a plan made on
  a pull request is never applied. Only the plan needs `pull-requests: write`.
- **cli.** `terraform` or `tofu`, at `cli-version`.
- **Files.** `init` reads the backend configuration from `backend-config`, and
  `plan` and `apply` read the variables from `var-file`. Both paths are
  relative to `working-directory`. The workflows assume no file names: left
  empty, `init` gets no `-backend-config` and `plan` and `apply` get no
  `-var-file`.
- **Identities.** Give the plan and the apply each their own identity. The
  identity inputs are required. On Google Cloud, Azure and AWS the job signs
  in through OIDC, so no long-lived secret exists:
  - Google Cloud: the job signs in through `workload-identity-provider`, as
    `service-account`.
  - Azure: the job signs in as `client-id` in `tenant-id` and
    `subscription-id`. The providers read that identity through
    `ARM_USE_OIDC`.
  - AWS: the job assumes `role-arn` in `region`. The session lasts one hour,
    so an apply that runs longer fails partway.
  - A plan runs without a GitHub environment, so its token's subject is
    `repo:<owner>/<repo>:pull_request`.
  - An apply runs in the GitHub environment named `environment`, where `prd`
    can require an approval. Its token's subject is
    `repo:<owner>/<repo>:environment:<environment>`.
  - Trust each identity for its own subject only. Keep the plan identity
    read-only, except for the state lock and the sops key.
- **Scaleway.** Scaleway has no workload identity federation, so the job runs
  with the API key of an IAM application, passed as the `access-key` and
  `secret-key` secrets. The job hands that key to the provider and to the S3
  backend, and `project-id` to the provider.
  - Give the plan and the apply each their own application. Keep the plan's
    policy read-only, except for the state bucket.
  - Set an expiry on each key and rotate it: a leaked key stays valid until it
    expires.
  - Keep the apply key as a secret of the GitHub environment, so only the
    apply job, behind the environment's approval, can read it. The caller
    passes it by name even though only the environment holds it:

    ```yaml
    apply:
      uses: evolve-platform/terraform-github-workflows/.github/workflows/apply-scaleway-v1.yaml@<commit sha>
      secrets:
        access-key: ${{ secrets.SCW_ACCESS_KEY }}
        secret-key: ${{ secrets.SCW_SECRET_KEY }}
    ```

  - The plan key is a repository secret, so any workflow on any branch can
    read it.
  - Two optional secrets reach the cli as environment variables:
    `state-passphrase` as `TF_VAR_state_passphrase`, for a root module that
    encrypts its state, and `github-token` as `GITHUB_TOKEN`, for the github
    provider. Each is exported only when the caller passes a value.
- **sops.** A sops provider decrypts with the signed-in identity: through
  Cloud KMS on Google Cloud, Key Vault on Azure and KMS on AWS. That identity
  needs decrypt rights on the key. The workflows install no sops binary, and
  on Scaleway they provide no key for sops.
- **Secrets in the plan.** The posted plan is the output of `show`, which
  prints a sensitive value as `(sensitive value)`. A secret appears in the plan
  only where the configuration does not mark it sensitive.
- **Concurrency.** For one repository, environment and `working-directory`,
  applies run one at a time and are never cancelled. A newer push to a pull
  request replaces the running plan of the same root module only, so a
  repository with several root modules plans and applies each of them. The
  state lock keeps a plan and an apply from overlapping.

### Adding a cloud

A new cloud gets its own `plan-<cloud>-v1.yaml` and `apply-<cloud>-v1.yaml`.
Copy the files of the closest cloud, then replace their identity inputs and
their sign-in steps. The concurrency, the environment and the action calls stay as they are.
Drop `id-token: write` from a cloud without OIDC.

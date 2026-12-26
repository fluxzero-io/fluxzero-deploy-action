<a href="https://fluxzero.io"><img src="https://raw.githubusercontent.com/fluxzero-io/.github/main/assets/brand/2026-09/repository-header.svg" alt="Fluxzero — The cloud for the AI era" width="1280"></a>

# Fluxzero Deploy Action

Deploy applications from GitHub Actions to [Fluxzero Cloud](https://fluxzero.io).

[![GitHub release](https://img.shields.io/github/v/release/fluxzero-io/fluxzero-deploy-action?display_name=tag&sort=semver)](https://github.com/fluxzero-io/fluxzero-deploy-action/releases)
[![GitHub Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-Use%20this%20Action-2ea44f)](https://github.com/marketplace/actions/fluxzero-deploy)

---

## Deploy an application

```yaml
jobs:
  example:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy application to cluster
        id: deploy
        uses: fluxzero-io/fluxzero-deploy-action@v1
        with:
          token: ${{ steps.jwt.outputs.token }}
          cluster-name: "Production Cluster"
          application-name: "Order Service"
          image-name: "order-service"
          version: "1.0.0"

      - name: Deploy application with explicit image reference
        uses: fluxzero-io/fluxzero-deploy-action@v1
        with:
          token: ${{ steps.jwt.outputs.deploy-token }}
          cluster-name: "Production Cluster"
          application-name: "Order Service"
          image-name: "order-service"
          image-reference: "registry.fluxzero.io/958e1ee2f6c64facbc7765026a9a6e09/order-service:sha-123abcd"
```

### Inputs

| Name               | Required | Default | Description                                          |
|--------------------|:--------:|:-------:|------------------------------------------------------|
| `token`            |   yes    |    -    | A Fluxzero System API JWT                            |
| `cluster-name`     |   yes    |    -    | The name of the cluster to deploy the application to |
| `application-name` |   yes    |    -    | The name of the application to deploy                |
| `image-name`       |   yes    |    -    | The name of the Docker image                         |
| `image-reference`  |    no    |    -    | The full OCI image reference to deploy               |
| `version`          |    no    | `latest`| The version/tag of the Docker image                  |

## Release a Marketplace application

Marketplace application maintainers can use the side action after publishing a new image version to the Fluxzero registry:

```yaml
- name: Release Marketplace application
  uses: fluxzero-io/fluxzero-deploy-action/release-marketplace@v1
  with:
    token: ${{ steps.jwt.outputs.release-token }}
    marketplace-application-id: "order-service"
    version: "2.0.0"
```

The `stable` release channel currently rolls the version out directly to all clusters where the Marketplace application is installed.

### Inputs

| Name                         | Required | Default  | Description                                             |
|------------------------------|:--------:|:--------:|---------------------------------------------------------|
| `token`                      |   yes    |    -     | A Fluxzero System API JWT belonging to an app maintainer |
| `marketplace-application-id` |   yes    |    -     | The ID of the Marketplace application                   |
| `version`                    |   yes    |    -     | The version/tag pushed to the Fluxzero registry          |

---

## Outputs

These actions have no outputs.

---

## Security notes

- The `token` input is masked in workflow logs.
- For maximum supply-chain safety, pin this action to a specific commit SHA:  
  ```yaml
  uses: fluxzero-io/fluxzero-deploy-action@<commit-sha>
  ```

## Maintaining this action

Both entrypoints use the GitHub Actions Node 24 runtime. CI builds and tests on
Node 24 and 26, then runs both real actions against a local HTTP fixture with
synthetic credentials. It never calls a live deployment or Marketplace endpoint.
Use Node 26 for the committed distribution: run `npm ci` and `npm run ci`, then
commit both `dist/` and `release-marketplace/dist/` with the source/lockfile change.

Captain Patch updates npm packages and workflow Actions. When a regular update
changes either bundle, the runtime job tests both actions and uploads the four
distribution files. The required check stays red until the branch contains
the same output. A separate workflow on main checks the exact run attempt,
PR, commit authors and current tips of both branches before committing those
files. It never executes PR code.
Fresh CI must pass on the resulting commit before an automatic merge.

The writer uses [GitHub App workload federation](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps).
Install a private organization App only on this repository with Contents write,
Pull requests read and no ruleset bypass. Set the repository Actions variable
`DISTRIBUTION_APP_CLIENT_ID` to its client ID. No private key is needed.
Trust only `.github/workflows/commit-distribution.yml` in this repository on
`main` for the `workflow_run` event. Anyone who can change the trusted
workflow on main can use the App's permissions.

Major updates require separate assessment. Keep Node types on the actual runtime
line; TypeScript 7 remains excluded until ncc's embedded compiler integration
supports it.

Releases use explicit `vX.Y.Z` tags on a qualified main commit. Update the package
version and `RELEASE_NOTES.md` before tagging. The existing release workflow
repeats the complete checks, verifies both committed bundles, moves `vX` and
publishes the GitHub release. Merging dependencies alone does not move `v1`.


---

<p align="center"><strong>Are you a builder or coding agent?</strong><br>We welcome your ideas, issues, and pull requests!</p>

<p align="center">
  <a href="https://github.com/fluxzero-io/fluxzero-sdk-java"><picture><source media="(max-width: 520px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/sdk-mobile-dark.svg"><source media="(max-width: 520px)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/sdk-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/sdk-dark.svg"><img src="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/sdk-light.svg" alt="SDK — Connect your code to Fluxzero"></picture></a>
  <a href="https://github.com/fluxzero-io/fluxzero-agent-plugins"><picture><source media="(max-width: 520px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/agents-mobile-dark.svg"><source media="(max-width: 520px)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/agents-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/agents-dark.svg"><img src="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/agents-light.svg" alt="Agent plugins — Guide your coding agent"></picture></a>
  <a href="https://github.com/fluxzero-io/fluxzero-cli"><picture><source media="(max-width: 520px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/cli-mobile-dark.svg"><source media="(max-width: 520px)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/cli-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/cli-dark.svg"><img src="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/cli-light.svg" alt="CLI — Create, run, and deploy apps"></picture></a>
  <a href="https://github.com/fluxzero-io/fluxzero-dev-server"><picture><source media="(max-width: 520px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/dev-server-mobile-dark.svg"><source media="(max-width: 520px)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/dev-server-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/dev-server-dark.svg"><img src="https://raw.githubusercontent.com/fluxzero-io/.github/21a1ad90e2cd306a35b6f7f9f969f500e99dd70a/assets/brand/2026-09/profile/dev-server-light.svg" alt="Dev Server — Develop and test locally"></picture></a>
</p>

<p align="center">
  <a href="https://fluxzero.io/">Website</a> &nbsp;·&nbsp;
  <a href="https://fluxzero.io/how-it-works">How it works</a> &nbsp;·&nbsp;
  <a href="https://fluxzero.io/docs">Docs</a> &nbsp;·&nbsp;
  <a href="https://fluxzero.io/about">About us</a> &nbsp;·&nbsp;
  <a href="https://fluxzero.io/contact">Contact us</a>
</p>

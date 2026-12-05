# GitHub Actions CI/CD

Live path for Susteynable Scala services. Copy an existing conversion instead of inventing a pipeline. Reference workflows: [stey-crs](https://github.com/susteynable/stey-crs/tree/main/.github/workflows) (`deploy-stey-crs.yml`, `pr-stey-crs.yml`, `deploy-prod-china.yml`, `deploy-prod-nordics.yml`). Same shape on `stey-connect-*`, `stey-api-*`, and the other `susteynable/stey-*` service repos.

`references/core-pipelines.md` and Tracks G–L and N are the archived Azure Pipelines path. Do not apply them to a GitHub repo. Do not re-enable a `zARCHIVED-*` Azure repo or its pipeline to change CI.

## Branch roles

| Git ref | What CI does |
|---|---|
| `main` | Default branch and PR base. A push publishes a snapshot jar only. No image, no deploy. |
| `feature/current` | Integration line (was Azure `develop`). Not a workflow trigger by itself. Open a PR into `main` to test. |
| `test/*` (current line `test/sprint-102`) | Push or manual run: snapshot jar, image `<version>-uat.<run>` on the global registry, `az acr import` of that tag into China ACR, then China UAT from `steycr.azurecr.cn`. Deploy UAT is `needs: [publish, import-china]`. Helm is `--install --wait --timeout 15m` on every service. |
| `release/*` | Push or manual run: release jar, image `<version>-prod` on the global registry, then `az acr import` into China ACR. No deploy. |
| Pull request into `main` | `pr-<service>.yml` runs tests only. No publish, no deploy. |
| Pull request into `release/*` | No workflow runs. |

Do not trigger publish or deploy from `develop`, `test`, or `master`. Those names are the Azure mapping sources, not GitHub triggers.

## Workflows

Four workflows per service:

1. **Deploy &lt;Service&gt;** — `workflow_dispatch` and push to `main`, `test/**`, and `release/**`. No `pull_request` trigger.
2. **PR &lt;Service&gt;** — `pull_request` into `main` only. Tests only. Permissions: `contents: read`. Concurrency group `pr-<service>-${{ github.ref }}` with `cancel-in-progress: true`.
3. **Deploy PROD-CHINA** — `workflow_dispatch` only.
4. **Deploy PROD-NORDICS** — `workflow_dispatch` only.

Deploy workflow permissions: `contents: read`, `id-token: write`, `packages: write`. Runner: `ubuntu-latest`. China AKS self-hosted runners cannot clone `github.com`.

```yaml
concurrency:
  group: deploy-<service>-${{ github.ref }}
  cancel-in-progress: true
```

Prod workflows use their own group, also with `cancel-in-progress: true`.

Jobs:

| Job | When | Environment |
|---|---|---|
| Test (Deploy) | Every push and manual run of Deploy &lt;Service&gt; | none |
| Test (PR) | Every pull request into `main`, on PR &lt;Service&gt; | none |
| Publish | Push or manual run on `main`, `test/*`, or `release/*` | none. This job does not call Azure |
| Import China ACR | `needs.publish.outputs.tag` is non-empty (`test/*` and `release/*`) | `prod-china` |
| Deploy UAT | Push or manual run on `test/*` only. `needs: [publish, import-china]` | `uat` |
| Prod check image | Manual prod workflow | `prod-china` for **both** China and Nordics checks |
| Prod deploy | After the image exists | `prod-china` or `prod-nordics` |

Never bind a job to an environment named `prod`.

## Auth, registry, Maven

- Do not add a federated credential per repo. Org apps `github-actions-susteynable` already match `environment:uat`, `environment:prod-china`, and `environment:prod-nordics`.
- China `azure/login`: `environment: azurechinacloud`, vars `UAT_*` or `PROD_CHINA_*`.
- Nordics `azure/login`: `environment: azurecloud`, vars `PROD_NORDICS_*`.
- Publish and Nordics prod: `docker login` to org var `GLOBAL_ACR_LOGIN_SERVER` (`steycr.azurecr.io`) with `GLOBAL_ACR_USERNAME` and org secret `GLOBAL_ACR_PASSWORD`. Do not `az acr login --name steycr` (that is China ACR `steycr.azurecr.cn`). China UAT does not pull that global image.
- China ACR org vars are `CHINA_ACR_LOGIN_SERVER` (`steycr.azurecr.cn`) and `CHINA_ACR_USERNAME`. Org secret `CHINA_ACR_PASSWORD` is the China prod `docker login`. There is no org var named `CHINA_ACR_LOGIN_USERNAME`.
- Workflow `env` on Deploy Stey * holds the global ACR trio: `ACR`, `ACR_USERNAME`, `ACR_PASSWORD`, for publish and `import-china`. The UAT job overrides those three with `CHINA_ACR_LOGIN_SERVER`, `CHINA_ACR_USERNAME`, and `CHINA_ACR_PASSWORD`, and sets `AZURE_ENVIRONMENT` from `UAT_AZURE_ENVIRONMENT`. Deploy PROD-CHINA sets `ACR` from `CHINA_ACR_LOGIN_SERVER`, `ACR_USERNAME` from `CHINA_ACR_USERNAME`, `ACR_PASSWORD` from `CHINA_ACR_PASSWORD`, and `AZURE_ENVIRONMENT` from `PROD_CHINA_AZURE_ENVIRONMENT`. Deploy PROD-NORDICS keeps the global ACR trio and sets `AZURE_ENVIRONMENT` from `PROD_NORDICS_AZURE_ENVIRONMENT`. Do not repeat these on steps.
- `dockerRepository := Some("steycr.azurecr.io")`, `dockerUsername := Some("steycr")`, `dockerBaseImage := "eclipse-temurin:11.0.16_8-jre-focal"`. `docker:publish` pushes only to the global registry. China receives the same tag through `az acr import`, not a second docker push.
- Helm `--set image.repo=${ACR}/${ACR_USERNAME}/` uses the job's `ACR` and `ACR_USERNAME`. China UAT and China prod are `steycr.azurecr.cn/steycr/`. Nordics prod is `steycr.azurecr.io/steycr/`. Values files are overridden by that `--set`. Deployment `imagePullSecrets` stays `azurecr-global`. Apply that pull secret, with the registry this deploy uses, before `helm upgrade`.
- API jars go only to this repo at `https://maven.pkg.github.com/susteynable/<service-repo>`: `ThisBuild / publishTo := Some(GitHubPackagesPublish)` plus `overridePublishBothSettings` (`aether-deploy` 0.30.0) on the API project. Nexus no longer receives jars. A repo that still has `project/PublishToAll.scala` / `publishToAllSettings` deletes both. Do not publish to shared `maven.pkg.github.com/susteynable/stl`.
- Resolve other Stey artifacts with one resolver, `https://maven.pkg.github.com/susteynable/_`. Do not add a resolver per dependency repo. Keep Nexus ahead of that resolver.
- Those two resolvers must not share a display name. Name the publish resolver `"GitHub Packages Publish"` and leave the `susteynable/_` resolver as `"GitHub Packages"`. Do not change either URL. A repo with only one GitHub Packages resolver keeps that single name.
- Workflow env on sbt jobs: `NEXUS_USERNAME`, `NEXUS_PASSWORD` (Nexus dependency resolve only), `GH_MAVEN_USERNAME`, `GH_MAVEN_TOKEN`. Do not hardcode the GitHub Packages user. Do not put those secrets in sbt sources. `GITHUB_TOKEN` does not resolve packages across the org. Secret names must not start with `GITHUB_`; `GH_` is allowed.
- Play modules that already set `publish / skip := true` stay skipped. Akka services publish `<service>-api` and docker-publish `<service>-impl`.
- GitHub Packages HTTP 409 on an existing RELEASE jar: continue to `docker:publish` when that branch publishes an image. Any other publish failure stops the job before the image push. `main` skips ACR login and `docker:publish`.

## Versions and image tags

Pass `BUILD_SOURCE_BRANCH_NAME=${{ github.ref_name }}` and `BUILD_NUMBER=${{ github.run_number }}`. sbt heap: `-J-Xmx4G -J-Xss4m`.

GitHub Actions runs `sbt test` and does not run scalafix. Leave SemanticDB off for that compile:

```scala
// CI never runs scalafix, so skip semanticdb generation there.
ThisBuild / semanticdbEnabled := !sys.env.contains("GITHUB_ACTIONS")
```

Local and IDE compiles still generate SemanticDB. Keep `semanticdbEnabled := true` only when the workflow itself runs scalafix: `stey-sbt-scalafix-rule` runs `sbt test` with `ScalafixTestkitPlugin`. A scripted build that reads SemanticDB, such as the i18n generator fixture, stays unconditional too.

| Branch | Jar | Image tag |
|---|---|---|
| `main` | `<version>-SNAPSHOT` | none. `Docker / publish / skip` is true |
| `test/*` | `<version>-SNAPSHOT` | `<version>-uat.<run>` |
| `release/*` | `<version>-RELEASE` | `<version>-prod` |
| `feature/current` and any other branch | `<version>-SNAPSHOT` | none |

`test/sprint-102` must take the `test/` image rule. Do not match the branch name `test` or `master`, and do not publish a `-dev.<run>` tag. The Helm `--set image.version=<service>:${tag}` must equal the sbt `Published image` tag.

China UAT, China prod, and Nordics prod, on every service: `helm upgrade --install --wait --timeout 15m --cleanup-on-fail --history-max 10`. China UAT deploys the imported China ACR tag. China charts set `progressDeadlineSeconds: 900`. Nordics values leave it unset, so the deployment template default `600` applies. Do not use `--atomic`. Do not drop `--wait` or raise the UAT timeout to 30m.

Nordics prod Helm runs only after `docker manifest inspect` finds `steycr.azurecr.io/steycr/<service>:<version>-prod`. China prod Helm runs only after the same inspect finds `steycr.azurecr.cn/steycr/<service>:<version>-prod`. That China tag is the one `import-china` copied. The prod workflow checks and deploys it. It does not import. Resolve a `release/*` commit with `gh api` when the workflow is started from `main` via the `release_branch` input. Do not use `az acr repository show`.

## China ACR import

`import-china` runs after publish when the image tag is non-empty. It uses environment `prod-china` and `azure/login@v2` with `PROD_CHINA_AZURE_CLIENT_ID`, `PROD_CHINA_AZURE_TENANT_ID`, `PROD_CHINA_AZURE_SUBSCRIPTION_ID`, and `environment: azurechinacloud`.

```bash
az acr import \
  --name "$REGISTRY" \
  --source "${ACR}/${ACR_USERNAME}/<service>:${TAG}" \
  --image "${CHINA_ACR_USERNAME}/<service>:${TAG}" \
  --username "$ACR_USERNAME" \
  --password "$ACR_PASSWORD" \
  --force
```

`REGISTRY` is the hostname label of `CHINA_ACR_LOGIN_SERVER` (`steycr` from `steycr.azurecr.cn`). `--source` is the global image. `--username` and `--password` are the global ACR credentials, so the China registry can pull that source. `--image` is `steycr/<service>:<tag>` inside `steycr.azurecr.cn`. Do not pass `--resource-group`. With the importer role below, `--name steycr` resolves the registry.

On China registry `steycr`, app `github-actions-susteynable` needs **AcrPush** and **Container Registry Data Importer and Data Reader**. The importer role includes `Microsoft.ContainerRegistry/registries/importImage/action`, `Microsoft.ContainerRegistry/registries/read`, and `Microsoft.ContainerRegistry/registries/pull/read`. `registries/read` is what makes the name-only lookup succeed. AcrPush is only `pull/read` and `push/write` on the registry resource. With only AcrPush, `az acr import --name steycr` reports the registry as not found and cannot call `importImage`.

## What not to change

- Leave `azure-pipelines/` in the tree. Migrated Azure repos are already `zARCHIVED-<Name>` with `isDisabled: true` and pipeline `queueStatus: disabled`.
- Do not add a per-repo federated credential.
- Do not `docker push` application images to `steycr.azurecr.cn`. `docker:publish` targets `steycr.azurecr.io`. `import-china` is the copy into China ACR. China UAT and China prod read `steycr.azurecr.cn`. Nordics prod reads `steycr.azurecr.io`.

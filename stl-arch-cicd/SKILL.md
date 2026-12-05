---
name: stl-arch-cicd
description: >
  Use when changing Stey Scala CI/CD on GitHub Actions: test/publish/UAT
  workflows, the China ACR import after an image publish, manual China and
  Nordics prod deploys, sbt version and image tags, per-repo GitHub Packages
  publish (Nexus is resolve-only), global ACR, China ACR for China prod, Helm on AKS.
  Azure Pipelines, AKSHosted, and PR-Agent are legacy and apply only to a
  repo that is still on Azure DevOps.
---

# Stey CI/CD Architecture

## Purpose

Keep Stey service build and deploy changes on the GitHub Actions path: branch roles, sbt publish and image tags, each service repo's GitHub Packages (Nexus only resolves dependencies), global ACR for the image publish and Nordics, `az acr import` into China ACR, China ACR for China UAT and China prod, and Helm deploys to China and Nordics AKS.

## Workflow

1. Read `references/github-actions.md` before editing CI. Copy [stey-crs](https://github.com/susteynable/stey-crs/tree/main/.github/workflows) (`deploy-stey-crs.yml`, `pr-stey-crs.yml`, `deploy-prod-china.yml`, `deploy-prod-nordics.yml`) rather than designing a new workflow.
2. Read Track A, then the minimum toolchain tracks from `references/tracks/track-index.md`.
3. Use `references/core-toolchain.md` for sbt, aether, version tags, Nexus, and dependency bumps.
4. Finish with Track M, using the GitHub rows in `references/troubleshooting.md`.

Azure Pipelines (Tracks G–L and N, `references/core-pipelines.md`, `assets/*pipeline*.yml`) are legacy. Use them only when the repo is still on Azure DevOps and has no GitHub workflows. Migrated repos are `zARCHIVED-*` and disabled; change those services on GitHub.

## Guardrails

- `main` publishes a snapshot jar only. Do not build an image or deploy from `main`. `feature/current` is not a workflow trigger.
- `test/*` publishes a snapshot jar and `<version>-uat.<run>`, imports that tag into China ACR, then deploys China UAT from `steycr.azurecr.cn`. Match the `test/` prefix, not the branch name `test`. Deploy UAT is `needs: [publish, import-china]`. On every service, that Helm upgrade is `--install --wait --timeout 15m`.
- A pull request into `main` runs `pr-<service>.yml` and only runs tests. Deploy does not use `pull_request`. A pull request into `release/*` runs no workflow.
- `release/*` publishes a release jar and `<version>-prod`, imports that tag into China ACR, then stops. Do not deploy from that push. China prod and Nordics prod are separate manual workflows and deploy `<version>-prod`.
- Set `Docker / publish / skip := !publishesDockerImage` so `main` does not push an image. Do not tag `main` as `-dev.<run>`.
- Runner is `ubuntu-latest`. Do not use the China AKS self-hosted pool for GitHub Actions.
- Environments are only `uat`, `prod-china`, and `prod-nordics`. The Nordics image check still uses `prod-china`.
- Do not add a federated credential per repo. Publish and Nordics prod log in to `steycr.azurecr.io` with `GLOBAL_ACR_LOGIN_SERVER`, `GLOBAL_ACR_USERNAME`, and `GLOBAL_ACR_PASSWORD`. After that publish, `import-china` copies the tag into `steycr.azurecr.cn` with `az acr import --name steycr`. Do not pass `--resource-group`. The importer role is what lets that name resolve. China UAT and China prod log in to `steycr.azurecr.cn` with `CHINA_ACR_LOGIN_SERVER`, `CHINA_ACR_USERNAME`, and `CHINA_ACR_PASSWORD`. The org variable is `CHINA_ACR_USERNAME`, not `CHINA_ACR_LOGIN_USERNAME`. Put the global `ACR`, `ACR_USERNAME`, and `ACR_PASSWORD` on the Deploy Stey * workflow `env` for publish. The UAT job overrides those three with the China ACR values for the pull secret and Helm `image.repo`. Put `AZURE_ENVIRONMENT` on the UAT job only. The JRE base image is public `eclipse-temurin:11.0.16_8-jre-focal`.
- API jars publish only to `https://maven.pkg.github.com/susteynable/<service-repo>` through `ThisBuild / publishTo`. Do not publish to Nexus: remove `project/PublishToAll.scala` and `publishToAllSettings` where they remain. Nexus stays a dependency resolver, so keep its resolvers and `NEXUS_USERNAME` / `NEXUS_PASSWORD`. Resolve other artifacts from `https://maven.pkg.github.com/susteynable/_` with `GH_MAVEN_USERNAME` and `GH_MAVEN_TOKEN`. Do not publish to shared `susteynable/stl`. A GitHub Packages 409 still continues to `docker:publish`. Any other publish failure does not.
- Keep `publish / skip := true` on Play modules that already skip jar publish.
- Helm: China UAT, on every service, `--install --wait --timeout 15m` and deploys the China ACR image. China prod and Nordics prod use the same Helm flags. China charts set `progressDeadlineSeconds: 900`. Nordics values leave it unset, so the chart template default `600` applies. No `--atomic`. `cancel-in-progress: true`.
- Do not invent Nexus URLs, credentials, or latest versions. Do not bump Akka or Slick through the Stey dependency workflow.
- Keep project-root `.jvmopts` tracked with at least `-Xmx4G` / `-Xss4m`. See `references/core-toolchain.md`. Workflow sbt steps also pass `-J-Xmx4G -J-Xss4m`.
- CI does not run scalafix. Set `semanticdbEnabled := !sys.env.contains("GITHUB_ACTIONS")` so Actions skips SemanticDB. Keep it always on only when that repo's workflow runs scalafix (`stey-sbt-scalafix-rule`).
- When the publish resolver and the resolve resolver are both named `"GitHub Packages"`, rename only the publish resolver's display name to `"GitHub Packages Publish"`. Do not change either URL.

## Tracks

| Track | Focus |
|---|---|
| A | Git sync and scope |
| B | sbt launcher and heap |
| C | aether publish plugin |
| D | build versioning |
| E | Nexus metadata discovery |
| F | Stey dependency bumps |
| M | verification and troubleshooting |
| G–L, N | Legacy Azure Pipelines, AKSHosted, PR-Agent, branch policies |

## Reference Index

| When you need... | Read |
|---|---|
| GitHub workflows, tags, ACR, Maven, Helm | `references/github-actions.md` |
| Track order | `references/tracks/track-index.md` |
| sbt, aether, versioning, Nexus, dependency bumps | `references/core-toolchain.md` |
| Shared sbt heap | `references/core-toolchain.md`; template `assets/jvmopts` |
| GitHub failure symptoms | `references/troubleshooting.md` |
| Legacy Azure pipeline gates | `references/core-pipelines.md` |
| Nexus discovery script | `scripts/fetch_stey_nexus_latest.sh` |

## Activation Keywords

`GitHub Actions`, `workflow_dispatch`, `test/sprint-102`, `feature/current`, `release/*`, `prod-china`, `prod-nordics`, `GLOBAL_ACR_PASSWORD`, `CHINA_ACR_PASSWORD`, `CHINA_ACR_LOGIN_SERVER`, `CHINA_ACR_USERNAME`, `az acr import`, `steycr.azurecr.io`, `steycr.azurecr.cn`, `azurecr-global`, `publishToAll`, `GH_MAVEN_USERNAME`, `GH_MAVEN_TOKEN`, `susteynable/_`, `GitHub Packages Publish`, `semanticdbEnabled`, `GITHUB_ACTIONS`, `docker:publish`, `ImagePullBackOff`, `ubuntu-latest`, `sbt`, `.jvmopts`, `Xmx4G`, `aether`, `Nexus`, `fetch_stey_nexus_latest.sh`.

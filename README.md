# continuo-demo-docs

A reference **dbt producer** for [continuo](https://github.com/carolsimone/continuo), which checks each release as a candidate release and promotes it once it passes, and the repository you fork to follow [Run your projects in continuo](https://continuo-data.com/docs/run-projects-in-continuo/) against a continuo running on your own machine: the ui at `http://localhost:8090`, the bundled MinIO as its object store. It owns several projects (dbt projects and one Python project), builds their images, and drives a continuo release through continuo's public API.

## Reference implementation of the public "loading releases" interface

This repo is the **reference external integration** for continuo's public release-loading contract. It is a deliberate, independent reimplementation of that contract: it shares **no code** with continuo internals — no Go packages, no shared client library. Everything here (the `POST /api/v1/releases` body, the bootstrap detection) is rebuilt from the contract alone. That duplication is the point: it proves the contract is self-describing enough for an outside team to integrate against without reading continuo's source.

The authoritative contract is continuo's public `/api/v1` API (`POST /api/v1/releases`, `GET /api/v1/releases/{id}`, `GET /api/v1/live-release`), documented in the continuo repo's `deploy/README.md` under "Releasing from CI (GitHub Actions)". If this README and that documentation ever disagree, the continuo docs are authoritative — open an issue against continuo or this repo.

## What it does

Each project is either a **dbt project** (`dbt_project.yml`) or a **Python project**, released with kind `python` (ODCS data contracts in `contracts/<table>.odcs.yaml` instead — see `projects/project-py/`). In [continuo-demo](https://github.com/carolsimone/continuo-demo), whose layout this repo shares, `.github/workflows/release.yml` runs the steps below on every push to `projects/**` (or manual dispatch). This repo has no release workflow: only step 3, `scripts/release.sh`, exists here, and it is run manually (see [Releasing manually](#releasing-manually)). The workflow detects which kind the single changed project is and adapts:

1. **Builds + pushes** the one changed project's image to Docker Hub as `<DOCKERHUB_USERNAME>/<project>:<short-sha>` (+ `:latest`), for both `linux/amd64` and `linux/arm64`. The name/tag is the contract: continuo runs each task of a dbt project in `<DOCKERHUB_USERNAME>/<project>:<image_tag>`. The build writes the digest the registry reports for the push (`containerimage.digest` in its `--metadata-file`; for the two-platform push it is the digest of the image index), and the release sends it beside the tag, so continuo runs every Job of the release as `<image>@sha256:…`: a tag pushed again later cannot change what runs. Both architectures are built because the *pulling cluster* decides which one it needs, and a single-architecture image is unpullable everywhere else — an arm64 node rejects an amd64-only manifest with `no matching manifest for linux/arm64`, which is what an Apple Silicon laptop running a local cluster hits. Each project image is **self-contained** — there is no shared base image, so a single-project change rebuilds only that project. Validation runs in a continuo-owned image, so team images carry no validator. Every project image names its user by number, a number other than 0: the dbt images set `USER 1000:1000`, and the Python image keeps the `65532:65532` of its runtime base. continuo runs every Job under Kubernetes' Restricted settings, so an image whose user is a name or root fails every attempt as `image_user`. A dbt image also runs on a read-only root filesystem: dbt writes its target and its log into the scratch folders the pod gives it, and temporary files into `/tmp`.
2. **Python projects only**: `continuo-runtime` (from [continuo-python-runtime](https://github.com/carolsimone/continuo-python-runtime)) lints the scripts and validates the contracts against the install's postgres dialect before the image build. After the build, `continuo-runtime pack` checks the contracts again and writes `odcs-bundle.json`: the text of each contract and the packages the image holds. The bundle is uploaded to the install's object store at `<project>/<release_id>/odcs-bundle.json` (on a local install, the bundled MinIO bucket `continuo`) before the release is posted. continuo does no existence check, so the upload must land first.
3. **Drives the release** (`scripts/release.sh`): calls continuo's public API with a bearer token — reads `GET /api/v1/live-release` to detect bootstrap, `POST`s the candidate to `/api/v1/releases`, then **polls `GET /api/v1/releases/{id}` to a terminal status — failing the deploy on `rejected` or `superseded`**. For a dbt project, continuo compiles the changed project and validates the full topology before promoting; for a Python project, continuo reads the uploaded `odcs-bundle.json` instead — there is no compile leg.

Run manually, the bearer token is your own: set `CONTINUO_TOKEN` (see [Releasing manually](#releasing-manually)). A CD workflow such as continuo-demo's uses its GitHub Actions OIDC token instead: the release job sets `permissions: id-token: write`, `release.sh` requests a fresh token for each API call (they expire within minutes) with the origin of `CONTINUO_URL` as its audience, and the repository must be bound to the project in continuo's `ciAuth.bindings`.

### The release contract (what `scripts/release.sh` sends)

continuo models a release as a **single changed project**. The request body is:

```json
{"release_id": "rel-<sha>-<run>", "project": "project-3", "image_tag": "<sha>", "image_digest": "sha256:<digest>", "bootstrap": false, "repo": "<owner>/<repo>", "commit_sha": "<full-sha>"}
```

For a Python project the body gains one field, `"kind": "python"`, and `image_tag` is a full pullable registry ref rather than a bare tag (continuo runs a Python project's `image_tag` verbatim; a dbt `image_tag` is composed into a pull ref by continuo itself):

```json
{"release_id": "rel-<sha>-<run>", "project": "project-py", "image_tag": "docker.io/<user>/project-py:<sha>", "image_digest": "sha256:<digest>", "bootstrap": false, "repo": "<owner>/<repo>", "commit_sha": "<full-sha>", "kind": "python"}
```

- `project`, `image_tag` and `image_digest` are **single values**, not maps. `image_digest` is the digest the registry reported for the pushed image `image_tag` names (`IMAGE_DIGEST` for `release.sh`): `sha256:` and 64 lowercase hex digits. continuo answers a `dbt` or `python` release without it with `400`, and `release.sh` refuses such a release, or a value of any other form, before its first request. A release of kind `ontology` has no image, so `release.sh` refuses one that sets a digest. `repo` and `commit_sha` identify the source push (`github.repository` / `github.sha`). For a CI token continuo takes both from the token, so they must equal the token's values or be omitted (a different value is a `403` `claim_mismatch`); a person calling with their own token must send both. For a dbt project the image tag travels in this body, not in S3.
- continuo replies `202 Accepted` with `{"release_id": "...", "status": "..."}`.
- The script then polls `GET /api/v1/releases/<release_id>` until `terminal` is true: `promoted` (success), `rejected` (failure; `reject_reason` and `reject_detail` say why, and `continuo_contracts` names the version of the contract library that read a Python project's contracts) or `superseded` (failure). Every answer carries `ui_url`, the release's page in the dashboard. For a dbt release continuo reconstructs the full manifest set from the production pointers, with manifests produced by continuo's internal compile leg. For a Python project's release it reads the `odcs-bundle.json` already uploaded to S3 (step 2 above).

### First run = bootstrap

`release.sh` sets `bootstrap:true` automatically when `GET /api/v1/live-release` reports no live release (`live_release_id` empty). A bootstrap release **promotes without validation** — necessary because, against an empty production, normal validation rejects every cross-project upstream as new. Every subsequent run posts `bootstrap:false` and goes through validation. (Bootstrap promotes whatever topology it carries, so the first push must be a trusted one.) Bootstrapping a project is an operator action: a CI token may bootstrap only when the repository's `ciAuth.bindings` entry sets `allowBootstrap: true`, and a binding without it answers `403` `bootstrap_not_allowed`. The usual setup is to bootstrap each project once with an operator token (see [Releasing manually](#releasing-manually)) and leave `allowBootstrap: false` for CI.

## Repo layout

```
projects/        # one directory per project.
                 #   dbt project: dbt_project.yml, profiles.yml (schema: analytics),
                 #     macros/ (generate_schema_name), models/, seeds/, Dockerfile
                 #     (plain dbt + project, every dbt package pinned, USER 1000:1000:
                 #     continuo starts only an image whose user is a number other than 0)
                 #   Python project: contracts/<table>.odcs.yaml (one ODCS contract
                 #     per node), scripts/*.py, Dockerfile
                 #     (FROM ghcr.io/carolsimone/continuo-python-runtime-postgres:v0.21.0,
                 #     which runs as USER 65532:65532)
scripts/         # repo CD/utility tooling: release.sh, gen_users.py, gen_transactions.py,
                 #   gen_fx_rates_eur.py, gen_marketing_spend.py, gen_operational_costs.py
                 #   Seed generators are ordered: gen_users -> {gen_marketing_spend,
                 #   gen_transactions -> gen_fx_rates_eur}; gen_operational_costs is independent.
.github/workflows/   # ci.yml (PR checks: one project per PR, Python lint/validate/build/pack,
                     #   shellcheck for release.sh, and the tests under scripts/tests)
```

The projects fall into three groups. `core`, `finance`, and `marketing` are clean dbt example workloads — the part to read if you're modelling how your own dbt producer integrates. `project-1`, `project-2`, and `project-3` are copied from continuo's e2e fixtures: they carry deliberate cross-project dependencies (including a project-2 ↔ project-3 cycle) and probe / failure nodes whose only purpose is to exercise continuo's validation and reject paths. They are testing scaffolding, not a modelling example. `project-py` is the reference **Python project** (kind `python`), its data contracts written in ODCS as `contracts/<table>.odcs.yaml` — `analytics.py_daily_kpis` reads `core`'s `analytics.daily_transactions` table and rolls it up into a daily count/total, and `analytics.demo_orders_csv` is a contract-only `python-csv` node that loads a demo CSV export straight from object storage (no script), the worked example of integrating a Python project instead of a dbt one. All projects materialize into the **`analytics`** schema.

### Cross-project references (important)

A continuo producer's projects are **separate dbt projects**, and dbt's `{{ ref() }}` only resolves nodes *within one project*. So a model that depends on a table built by **another** project cannot `ref()` it — that fails at `dbt compile` with `depends on a node named '…' which was not found`. The convention:

- **Within a project** (depends on a seed/model in the same project): use `{{ ref('name') }}`. dbt resolves it and orders the build.
- **Across projects** (depends on a table another project produces in the shared `analytics` schema): reference it by its **raw schema-qualified name** — `FROM analytics.table_a` — never `ref()`. continuo sequences the cross-project build itself (through the release check of each candidate release and the production pointers); dbt never needs the upstream in its own graph.

This is the easiest integration mistake to make — even an automated fixer once "corrected" a cross-project `FROM analytics.table_a` into `{{ ref('table_a') }}` and broke the build.

## Releasing manually

This repo has no release workflow, so `scripts/release.sh` is run by hand against your local continuo. Every call to continuo's release API carries a bearer token; here it is your own, an ID token the bundled Dex issues for the demo operator account. It lasts an hour, so request a new one when a call answers `401`. A person's token must send `repo` and `commit_sha`, so set `REPO` and `COMMIT_SHA` too. A dbt or Python release also needs `IMAGE_DIGEST`: continuo runs every Job of a release by the digest of its image, so push the image to a registry the cluster pulls from and pass the digest the registry reported for it (`sha256:` and 64 lowercase hex digits; `docker buildx imagetools inspect <image> --format '{{json .Manifest.Digest}}'` reads it).

```bash
kubectl -n continuo port-forward svc/ui 8090:8090 &
kubectl -n continuo port-forward svc/continuo-dex 5556:5556 &
CLIENT_SECRET=$(kubectl -n continuo get secret continuo-dex -o jsonpath='{.data.client-secret}' | base64 -d)
export CONTINUO_TOKEN=$(curl -s -u "continuo-ui:${CLIENT_SECRET}" http://localhost:5556/dex/token \
  -d grant_type=password -d scope="openid email profile" \
  -d username=admin@example.com -d password=password | jq -r .id_token)
export CONTINUO_URL=http://localhost:8090
RELEASE_ID=rel-local-$(date +%s) PROJECT=project-3 IMAGE_TAG=<tag> IMAGE_DIGEST=sha256:<digest> \
  REPO=<owner>/<repo> COMMIT_SHA=$(git rev-parse HEAD) bash scripts/release.sh
```

A Python project is released the same way, with `KIND=python`, the full image reference as `IMAGE_TAG` and its digest as `IMAGE_DIGEST`. Pack and upload its bundle under the same release id first (see [Local checks](#local-checks) for `pack`):

```bash
RELEASE_ID=rel-local-$(date +%s)
aws --endpoint-url http://localhost:9000 \
  s3 cp /tmp/odcs-bundle.json "s3://continuo/project-py/${RELEASE_ID}/odcs-bundle.json"
RELEASE_ID=$RELEASE_ID PROJECT=project-py IMAGE_TAG=project-py:v1 IMAGE_DIGEST=sha256:<digest> KIND=python \
  REPO=<owner>/<repo> COMMIT_SHA=$(git rev-parse HEAD) bash scripts/release.sh
```

`KIND` takes `dbt` (or nothing), `python` or `ontology` (the project that holds a company's ontology file, which this repository has none of). Any other value stops the script with exit code 2. A release of kind `ontology` has no image and leaves `IMAGE_DIGEST` unset.

An operator token may also bootstrap a project (`FORCE_BOOTSTRAP=true`, or automatically when production has no live release).

## Local checks

```bash
shellcheck scripts/release.sh

# release.sh against a stub of continuo's release API (needs curl and jq), the seed
# generators, and every tracked file against the names continuo's glossary retired:
uvx pytest==9.1.1 scripts/tests

# Python projects: lint, validate and pack with continuo-runtime. Pinned exactly
# (the same pin as ci.yml, and the same runtime as the FROM line of
# projects/project-py/Dockerfile) — move all three together:
uv tool install continuo-python-runtime==0.21.0 || \
  uv tool install "git+https://github.com/carolsimone/continuo-python-runtime@v0.21.0"
continuo-runtime lint projects/project-py/scripts/
continuo-runtime validate projects/project-py/contracts --dialect postgres --project project-py
docker build -t project-py:v1 projects/project-py
continuo-runtime pack projects/project-py/contracts --project project-py \
  --repo-root projects/project-py --image project-py:v1 --dialect postgres \
  --out /tmp/odcs-bundle.json
```

## License

[CC0 1.0 Universal](LICENSE) — this is example code, dedicated to the public
domain. Copy it, adapt it, ship it; no attribution required.

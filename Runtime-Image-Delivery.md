# Public Native Image Delivery

## Current release checkpoint

The current candidate is `a02b7533ed75c5b13c8ddd2cd86779f8518b9b67`.
Its own complete development-host chain exited zero: source/policy, real OCI,
Nginx UA, TLS/browser, real MySQL/Redis business, full Go race, maintenance and
security headers, Gin SQLite/MySQL black-box APIs and Linux fairness race ten
times. All 451 copied SDK files matched; the last race took 17.474 seconds and
peaked at 1.278 GiB, with zero OOM/resource-limit events.
It has been pushed to dev and passed
[source CI #24](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38008961148).
Owner-triggered image-only
[bootstrap #2](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38008990397)
completed all seven jobs successfully. Independent anonymous proof verified
all three image digests. EVOXT native CD then completed in 24 seconds; current,
target and updater runtime matched the candidate. Database stable-table hashes,
all secret hashes and mount paths matched the pre-upgrade snapshot; production
storage remained unchanged. Actual staging API acceptance uploaded one UUID
32,044-byte WAV, verified Range bytes, renamed its directory, verified Admin
and public catalog identity and complete bytes, then deleted only that fixture.
HTTP/2, unique CSP nonces, security/error headers, discovery documents, relative
Admin redirect and database/Redis readiness passed. This is not a claim of
browser queue, WebRTC, TTL expiry or peer-storage end-to-end acceptance.
[PR #5](https://github.com/wongyiuming/FrontierCloud-Gin/pull/5) was merged
only after staging acceptance. Actual main is
`3a74a4e51aa25bb9e4aee53b6c81536d32a66e33`, whose tree equals the accepted
dev source. Its [source CI](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38009699929),
runtime conformance and normal
[workflow_run publication #4](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38009711383)
passed. The first final-main updater fixture stopped during source validation,
before replacement: its shared local clone referenced a host object directory
not mounted into the controller. Old HTTPS Admin CI authorization had passed.
The failed journal and evidence are retained unchanged. A second fixture had
an overlong private test hostname and also stopped without reaching release.
A new self-contained, short-hostname fixture then passed the actual complete
A-to-B-to-C chain in 42.04 seconds: verified old Admin authorization, public
image installation, controller handoff and maintenance release. Installed image
digests matched; identity, all secrets and synthetic media hashes and managed
catalog identity remained intact. All six fixture containers were stopped,
with no OOM or manual journal edits. No production controller or application
was changed. Production remains pending.
It changes only the REST publication helper, regression tests and delivery
documentation, not the Go runtime, database schema, Dockerfiles or frontend.
Local unittest discovery now ran 185 cases: 183 passed and two fixture-dependent
classes skipped. Twenty publication regressions passed, including singular GHCR
upload locations and rejection of foreign origins, traversal and duplicate digest.

The preceding `1041d537f0f7a7dbe1fe3884e7380e4e149b4db8` completed
its own development-host chain with exit zero, including real Gin
SQLite/MySQL APIs, TLS/browser tests, full Go race, Nginx maintenance/security
headers and Linux scheduler/fairness race ten times. All 451 SDK source files
matched; the last race took 16.674 seconds, peaked at 1.278 GiB and recorded
zero OOM or resource-limit events under two CPUs/3 GiB/no swap.
It has been pushed to dev and passed
[source CI #23](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38007457883).
The owner-authorized image-only
[bootstrap #1](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38007510827)
completed all three compilation jobs, but all publishers failed closed with
`Foreign upload location`. The REST helper had assumed only the plural
`/blobs/uploads/` form; GHCR also uses `/blobs/upload/`. The follow-up candidate
accepts both inside the same repository and verified origin; real publication
confirmation passed in bootstrap #2. No staging wakeup or deployment was
performed for the failed preceding revision.
Preceding local unittest discovery ran 184 cases: 182 passed, two fixture-dependent
classes skipped. Real Gin/SQLite/MySQL and Nginx fixtures run separately on the
development host; these skips are not platform exclusions or backend passes.
Lightweight policy and six frontend smoke drivers passed. The new source uses
automatic job-scoped GitHub tokens, not a personal PAT. Tests verify that an
old PAT is ignored and cannot substitute for a missing automatic token.
The candidate also adds 17 first-bootstrap regressions and nine CI-budget
checks. Development-host gates for preceding `af859df` remain separate evidence; they
are not acceptance of this newer fixed candidate.

The preceding `5d24ddeaa8d084807755a4c81fc00569a83f9740` passed full development
gates, [source CI #22](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37972206747)
and [image publication #3](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37972206801).
Independent anonymous registry proofs verified all three exact-SHA images.
Automatic GitHub Codex review then identified a P1 dev-workflow package-writer
boundary and a P2 independent-runner queue deadline. The operator subsequently
accepted a repository-workflow-writer trust model instead of maintaining a
separate personal publication token. This does not grant anonymous public
readers push access or claim to isolate every authorized workflow writer from
package writes. The newer source addresses the completed-event queue race.
The preceding revision is not
authorized for promotion. Its successful builds are not staging acceptance.

[PR #5](https://github.com/wongyiuming/FrontierCloud-Gin/pull/5) is merged.
PR titles/bodies use Chinese; code comments, Markdown and commit messages use
English. Review uses configured GitHub automation within existing quota.
The operator has authorized a one-time controlled staging bootstrap, lossless
storage-container updates and an updater-only production bridge, subject to
their exact-source acceptance and rollback gates. Production Master is still
`8a6e30975c109d6f59763dbc5f43e33935e71bd6`; EVOXT preproduction is the accepted
`a02b753` installation. The two production storage appliances were separately
updated to fixed main `3a74a4e` with operator approval; see the scoped storage
protocol update below. This is not a preproduction Master deployment or a
production Master upgrade.

## Compilation stays on GitHub

Normal delivery is:

1. Bounded development-host acceptance of a fixed source commit.
2. Push dev; lightweight source CI retains its three-minute hard limit.
3. A completed successful source CI event invokes immutable default-main
   publication code. A trusted read-only plan verifies exact source CI,
   original attempt, current HEAD and existing anonymous image digests.
4. Parallel GitHub jobs without package-write credentials compile Go and export
   OCI image data.
   Each compilation job has its separate ten-minute deadline. No fleet,
   real databases, browsers or business acceptance runs there.
5. Isolated main publication jobs use automatic `GITHUB_TOKEN` with
   `packages: write`, validate bounded OCI data and publish only that source
   SHA tag. Each publisher has a three-minute limit. They never execute candidate scripts, Dockerfiles,
   extracted executables or containers while holding package credentials.
6. A separate main-only signing job verifies the trusted plan, all three
   completed publisher jobs and anonymous manifests, then wakes staging.
7. EVOXT pulls and installs the images, then passes real live acceptance.
8. Normal dev-to-main promotion, exact main CI/images and a separate production
   AdminGUI upgrade follow. Production never auto-upgrades with staging.

The new event chain replaces a 195-second polling deadline that failed to
account for separately queued source runners. Test CI budgets are unchanged.
Runtime layers contain binaries, static files and runtime dependencies, not
Go, Python or test sources. The first historical GitHub compilation measured
63 seconds for Web and 18 seconds for updater.

## External permission prerequisites

Only the CD signing Environment **`staging-cd-main`** requires the exact Branch
`main` deployment rule. Its `STAGING_CD_SECRET` must match the separate EVOXT
trigger service, not the Web container; never log it. Remove dev-accessible
repository/organization copies of this signing key.

Publication no longer requires `GHCR_PUBLISH_TOKEN` or a publisher Environment.
GitHub automatically provides the isolated publisher's short-lived token.
Plan, compile and notify jobs do not receive package-write permission. Each
public Web/Updater/Nginx package must allow `FrontierCloud-Gin` Actions **Write**;
do not remove this grant. Public pulls remain anonymous. If the old procedure
removed package Actions access, restore this repository's Write grant first.
An already created PAT or `native-image-publish-main` Environment may remain
unreferenced; neither is consumed by the new workflow nor triggers deployment.
Do not delete an existing IDE credential as part of this change.

Repository workflow writers are trusted to request writes in another workflow.
Default read permissions and our publisher's SHA checks are not an ACL against
such authorized writers. Source tests cannot configure or certify these
external settings, nor prove an authenticated upload works before a real run.

The new workflow must exist on default main before normal workflow_run
activation. The owner has explicitly authorized one image-only CI entry for
existing **PR #5**. After development acceptance and exact successful source CI,
only an owner-applied `bootstrap:<full dev SHA>` label starts its proof. Owner
actor/sender, current PR/head/base/merge refs, latest source run/attempt and the
first matching authorization run remain bound. Only that run's newest owner
attempt can recover; relabel-triggered duplicate runs and future PRs cannot.
Read-only parallel compilation exports OCI data; only an isolated REST publisher
gets automatic package write. Its PR workflow snapshot is explicitly authorized
candidate code, not immutable-main code. The entry has no signing secret,
Environment, PAT or deployment job, and cannot upgrade production.

Actual source-head metadata and the workflow's PR merge snapshot are separate
SHAs. Source tests do not prove the first real GitHub context or public images;
record the completed run and three anonymous digests first. A separately
authorized operator wakeup must preserve staging HMAC/replay/image/current-CI
gates, and live staging acceptance must still precede merging PR #5. No fake
GitHub environment, premature merge, direct main write or re-enabled historical
source-only notifier is acceptable. Closing/merging PR #5 retires this exception.
See [activation details](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/staging-cd.md).
The normal event chain is active after default-main promotion. External
configuration must remain correct; actual first bootstrap publication, staging
acceptance and the subsequent main workflow_run publication have passed. Future
successful dev source CI events use this event chain, not a five-minute timer.

The repository access audit found zero collaborators and no deploy keys; only
the human owner can contribute. The owner explicitly retains **ChatGPT Codex
Connector** as an authorized application exception. Its access was not changed,
and no new rule blocking it was installed. Public read access is not public
push access. Main-only signing Environment setup is reported complete by the
operator, not certified by source tests.

## Public images and safe fallback

The public packages are `frontiercloud-gin-web`, `frontiercloud-gin-updater`
and `frontiercloud-gin-nginx` under wongyiuming GHCR. Tags use full source SHAs;
actual deployments pin verified manifest digests. Trusted writers serialize by
source SHA/component and reuse accepted bytes. This is workflow write-once
discipline, not registry atomic CAS; external package administrators can still
mutate tags. Observed disappearance, drift or invalid provenance fails closed.

Anonymous proof validates manifest/configuration bytes, source revision,
component, runtime, schema and platform. Network/authentication/5xx/proof errors
are not absence. Only confirmed missing versions/platforms permit bounded
immutable-source local compilation. Compose prepares images then uses
`up --no-build`; updater keeps current/previous, not global prune or data deletion.

Historical `5d24dde` publicly verified runtime digests, never installed:

| Component | Digest |
| --- | --- |
| Web | `sha256:d1f5cf7cfbd0f00626123f9cdf9c96e390e1f75e2c49cdfb0d9517d9ab71ee1e` |
| updater | `sha256:9416eb10686444e3b448487b4372e53f6015b9d41e70ec5e4e1af42fc95c402f` |
| Nginx | `sha256:1f34c9e3f1342bfd5f358063c6c96168680aad8a4e266263e58afd330a1d7f60` |

## Historical staging acceptance, not current-candidate proof

`5719d243876ce235747a61571c794d2cd956e724` completed real EVOXT CD from
01:13:22 to 01:13:46 Beijing time on 2026-10-10 (24 seconds). Installed image
IDs matched anonymous public manifests. Public HTTP/2, unique nonce CSP,
security/error headers, robots/sitemap, relative Admin redirects, database/Redis
readiness and maintenance release passed. The CD service returned inactive/
success, the polling timer stayed disabled, and production storage stayed 8a.
Its subsequent automatic-review findings prevented production promotion.

| Historical 5719d24 component | Installed runtime digest |
| --- | --- |
| Web | `sha256:73519641ffc4125cd2c6bddb53ed99c4996c23f8baa47e74685f305964db7308` |
| updater | `sha256:c416d770f87d3ff7b62704eeec80c2e7c65a48d098372cdc3f8aeaf943eb9b41` |
| Nginx | `sha256:8112e5e96b0c577d53c7b4a40f77b6821d56f90e8ea63d95edce62b20757965c` |

Its [source CI #21](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37964533429),
[contract #27](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37964533455)
and [publication #2](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37964533448)
passed. Development SQLite/MySQL/release-handoff-rollback rounds measured
840.63/844.49/837.03 seconds, never moved to hosted test CI.

The initial 0561762 publication/source evidence remains in
[source CI #20](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37945544583)
and [publication #1](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37945544666).
Its updater-only bridge digest is
`sha256:6f0edad01b75449b73a387a3d9bb21ee5d042b460db91da9d5a7b08f8916f624`;
that tool does not authorize deploying its historical Web application.
The initial staging updater bootstrap performed a bounded one-CPU/one-GiB
local build; it was not reported as an image-pull-only deployment.

## Production and acceptance boundary

Old production 8a forces source builds, so preloading images does not solve its
one-core/RAM risk. A real development inspect-clone updater-only A-to-B bridge
passed without changing Web/Nginx/Redis, identities, keys or fixture media.
The final real-main A-to-B-to-C fixture passed. A new 20,983,808-byte consistent
SQLite production snapshot passed integrity and identity checks without media
copying; its offsite copy and full readback SHA256 matched
`5ea4d2a3fb8c88f6ed26ab2df30f10422594a10e0d8b5ffda1a9ea1762a34452`,
and both were fsynced. Production source is canonical, tracked-clean and has no
external Git alternates. The production controller remains unchanged; production
invariant checks and actual AdminGUI upgrade still must pass. The operator opened
the authenticated AdminGUI successfully. Its genuine GitHub verification showed
zero of sixty anonymous API requests remaining, with a reported reset at
09:27:57 Beijing time on 2026-10-10. The controller bridge stopped in public
preflight before any container change. No safety barrier, rate-limit backoff or
release provenance check was bypassed. Never fake an idle journal.

## Scoped storage protocol update, not version synchronization

Storage does not follow every Master release. UI, CI, image-publication and
ordinary Master business changes alone are not reasons to update appliances.
The difference from deployed `8a6e309` to `3a74a4e` includes a real storage
protocol change required for interrupted-upload recovery: authenticated
`POST /internal/v1/storage-control/upload-absence`, exclusive-lock absence
proof, durable per-upload-generation fences and capability admission checks
immediately before storage reservation. Existing files are never deleted by
absence proof. Dead storage stages are reconciled during normal service, not
only during startup. Older storage remains usable for normal uploads/reads,
but cannot safely authorize the new Master's empty expired-upload release;
recovery defers instead of falling back to destructive deletion.

The operator explicitly authorized appliance updates. EVOXT Direct and RN Relay
now run the independently verified public main Web image at
`sha256:7f6900b13b1da106b1726cf62246a0d27746d29fdc8e616fd02b70d5b3700c5c`.
Each update pulled the exact digest and cloned only its existing storage Web
container configuration. Original images/configurations and database-only
consistent snapshots were retained. Data mounts, TLS, high ports, resource/
security settings, identity, relationship and secret hashes were preserved.
Stable media catalogs remained seventeen objects on EVOXT and ten on RN.
Public verified HTTPS readiness passed. All other running container IDs and
start times remained unchanged, including EVOXT preproduction and Cloudreve.
No media was copied or deleted; no Compose init or global prune was run.

For future explicitly needed appliance updates, select an accepted exact main
SHA; do not blindly follow every main merge. Fetch that source and check out
the fixed SHA. Change only `FRONTIERCLOUD_REVISION` in the existing `.env` to
the same SHA, preserving endpoint, data paths, credentials and Compose project.
Then, from `/opt/frontiercloud-storage/repo`:

```bash
bash scripts/build-native-images.sh <accepted-full-SHA> web-only
docker compose --env-file ../.env -p frontiercloud-storage \
  -f docker-compose.storage.yaml up -d --no-build --wait --wait-timeout 120
```

The preparation script verifies and pulls public images first. Only confirmed
image absence permits immutable-source local compilation; network/auth/proof
failure is not a build fallback. Bare `git pull` and `compose up` do not update
the fixed image SHA. Never use `down -v`, recreate secrets or re-pair an existing
appliance just to change its binary. Verify stable identity, catalog, pairing,
mounts, HTTPS readiness and actual image revision after an update.

After actual production upgrade, run business and browser acceptance plus a
fresh DNSPup nine-node public baseline scan. That scan is not a penetration-test
certification. Fix actual defects; explain nongreen external/optional findings
using actual new results rather than a historical score. Browser encryption
foundations are not integrated or included in this release candidate.

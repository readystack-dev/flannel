# flannel v0.28.11 — ReadyStack release `v0.28.11-CE-ubuntu24.04-r3`

Generated 2026-12-09 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/flannel:v0.28.11-CE-ubuntu24.04-r3` (linux/amd64). Index digest `sha256:649a3845758a825f6632eedef6d1aa5d256546f076e2872c1b371074ce13fa68` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:fe077b4c5df0ff4b3e9e08785ef8769e33003c515ccb108b2c0f989b070816f2` [`TARGET_DIGEST.txt`].
- **Upstream:** flannel v0.28.11 built from source at `v0.28.11` of https://github.com/flannel-io/flannel — upstream notes: https://github.com/flannel-io/flannel/releases/tag/v0.28.11 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `flannel`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v0.28.11-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version unchanged (v0.28.11); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/net` at least `v0.60.0`: not raised, upstream already pins `v0.61.0` (shipped: `v0.62.0`)
  - `golang.org/x/crypto` at least `v0.56.0`: not raised, upstream already pins `v0.58.0` (shipped: `v0.58.0`)
- flannel v0.28.11 is unchanged from the release this supersedes (v0.28.11-CE-ubuntu24.04-r2); this release rebuilds it. Changes: libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (CVE-2026-136270); libc-bin moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (UBUNTU-CVE-2026-100290, UBUNTU-CVE-2026-115819, UBUNTU-CVE-2026-121758, UBUNTU-CVE-2026-124024, ...). Settings are those of v0.28.11-CE-ubuntu24.04-r2. The image keeps no data and uses no volumes: run this image in place of the old one with the same arguments.

## Security status at release (measured 2026-12-09)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `flannel` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/flannel:v0.28.11-CE-ubuntu24.04-r3` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:fe077b4c5df0ff4b3e9e08785ef8769e33003c515ccb108b2c0f989b070816f2`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 5 of 5 runbook checks passed (5 authored) on the stack's 3-node integration cluster, recorded 2026-10-29T02:34:55Z [`docs/validation/test-results.json`, from the run's record `docs/stack/RUNBOOK_EVIDENCE.json`]. They are the checks of the stack's operator runbook that name this component; no container of this image was started on its own for them. The record does not show this release's image (`sha256:fe077b4c5df0ff4b3e9e08785ef8769e33003c515ccb108b2c0f989b070816f2`) in that run: it lists the component's images as they were then, an earlier build or a tag, so the checks describe the component, not this digest.
- Failed cases are listed in `docs/validation/FAILED_TESTS.md`.

## Known issues

- **low** (ReadyStack package): Security report: SECURITY_REPORT.md lists the enforced `golang.org/x/net` floor as `v0.60.0` (from strategies/flannel.json dep_bumps) rather than `v0.62.0`, the floor actually enforced in Dockerfile.vendor:24 and… [`RSD-flannel-93e438feeb`]
- Open review finding about these release notes (they are rendered from the defects ledger, and the next review checks them again): RELEASE_NOTES.md prints the older dep_bumps floor (`v0.60.0`) and says `golang.org/x/net` was 'not raised' from upstream's `v0.61.0`, contradicting its own '(shipped: `v0.62.0`)' and… [`RSD-flannel-dd1ce05185`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/flannel:v0.28.11-CE-ubuntu24.04-r3
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.


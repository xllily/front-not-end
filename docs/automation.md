# Continuous Integration and Releases

The repository has two intentionally separate automation paths. Pull requests
and changes to `master` prove the current product and package shape without
write access. A trusted version tag reruns those checks before publishing a
GitHub Release.

## Continuous integration

`.github/workflows/ci.yml` runs for every pull request, every push to `master`,
and manual dispatches. It:

- installs from `package-lock.json` with `npm ci`;
- runs the product harness on supported Node.js 22 and 24 lines;
- tests the release gate's handling of missing, stale, failed, and paginated
  GitHub evidence without changing repository settings;
- builds the standalone `front-not-end` Skill archive from committed files;
- checks the archive's exact package boundary and required Skill metadata; and
- retains the archive and SHA-256 checksum for seven days.

The workflow has read-only repository permission, does not persist checkout
credentials, receives no secrets, and cancels superseded runs for the same
branch or pull request. Third-party workflow dependencies are pinned to commit
SHAs. Dependabot proposes their updates monthly. It groups version updates
for `github/codeql-action/*` in one PR so initialization and analysis keep
the same revision.

Dependabot creates update proposals; CI validates them but does not approve or
merge them. Repository maintainers review and merge dependency PRs, synchronize
stale branches, and wait for the required checks on the updated revision.

## Code scanning

`.github/workflows/codeql.yml` uses CodeQL advanced setup to scan GitHub Actions
and JavaScript/TypeScript on pull requests to `master`, pushes to `master`,
weekly schedules, and manual dispatches. It uses the `pull_request` event for
Dependabot PRs: GitHub's default setup skips Dependabot-triggered scans and can
report a neutral check with missing configurations instead of analysis results.

The scanner checks out source without persisted credentials and does not
install or execute project dependencies. Its only write permission is
`security-events: write` for uploading analysis. GitHub permits uploads from
`pull_request` runs even when a Dependabot or fork token is read-only; no PAT or
repository secret is required. The language categories remain compatible with
the release gate's exact-commit JavaScript analysis lookup.

Require both `CodeQL (actions)` and `CodeQL (javascript-typescript)` alongside
the three CI checks. A missing scan must block merging; the aggregate `CodeQL`
check alone can be neutral and is not proof that both languages were analyzed.
Disable CodeQL default setup when activating this workflow, because GitHub
rejects advanced-setup uploads while default setup is enabled. Verify successful
analyses on the migration PR and `master` before relying on the new gates. If
the migration fails, restore default setup until the workflow is corrected.

See GitHub's [default-setup limitation](https://github.com/github/codeql-action/issues/2858)
and [Dependabot upload permissions](https://docs.github.com/en/code-security/reference/code-scanning/troubleshoot-analysis-errors/resource-not-accessible).

## Versioned releases

`.github/workflows/release.yml` runs only when a tag matching `v*.*.*` is
pushed. Before publishing, it requires all of the following:

- the tag is an annotated SemVer tag such as `v1.2.0` or `v1.2.0-rc.1`;
- the tagged commit is the current `master` head;
- the three required GitHub Actions CI checks succeeded on that exact commit;
- the latest JavaScript CodeQL analysis for that commit succeeded with a
  nonempty rule set, and there are no open High/Critical CodeQL alerts on
  `master`; missing or unreadable evidence blocks publication;
- the locked install, release gate tests, and product harness pass on Node.js 24;
- the standalone Skill archive passes the same package smoke check as CI; and
- the archive receives signed build provenance from the pinned `actions/attest`
  action before being retained as a release candidate.

The candidate job receives read access to contents, checks, and security events,
plus `id-token: write` and `attestations: write` for provenance. These permissions
are limited to the trusted tag workflow; PR CI remains read-only. The action
does not create artifact storage records or require `artifact-metadata: write`.

Only the final publish job receives `contents: write`, together with attestation
read access. It uses the repository's short-lived `GITHUB_TOKEN`; no repository
secret is required. After downloading the candidate, it verifies its checksum
and attestation against this repository's release workflow, the exact tag and
source commit, and GitHub-hosted runners. A successful release contains
`front-not-end-vX.Y.Z.tar.gz` and its `.sha256` checksum. Signed provenance is
retrievable through GitHub's attestation API; it does not expand the Skill archive.
Prerelease tags are published as GitHub prereleases. Rerunning a completed job
is idempotent when that release already contains both verified assets; it does
not replace published assets.

After repository-setting and release authorization, create a release from the
accepted current `master` commit with:

```sh
git tag -a v1.2.0 -m "Release v1.2.0"
git push origin v1.2.0
```

Do not move or reuse a published version tag. If a release is defective,
publish a corrected patch version. A transient failure can rerun against the
same untouched tag while it remains the current `master` commit. If source or
workflow code must change, merge the fix to
`master`, create a new version tag, and retain the failed run as evidence rather
than weakening the release gates.

## Verify a downloaded release

For `v0.2.0`, download both assets into an empty directory and verify them:

```sh
gh release download v0.2.0 --repo xllily/front-not-end \
  --pattern 'front-not-end-v0.2.0.tar.gz*'
sha256sum --check front-not-end-v0.2.0.tar.gz.sha256
gh attestation verify front-not-end-v0.2.0.tar.gz \
  --repo xllily/front-not-end \
  --signer-workflow xllily/front-not-end/.github/workflows/release.yml \
  --source-ref refs/tags/v0.2.0 \
  --deny-self-hosted-runners
```

On macOS, `shasum -a 256 --check` can replace `sha256sum --check`. To also pin an
independently verified source commit, add `--source-digest <commit-sha>` to the
attestation command. Verification establishes artifact identity and build
origin, not correctness beyond the three [documented fixture results](tracer-result.md).
These commands describe verification after publication; they do not assert that
a version has already been published.

The checksum identifies the published archive. Packaging does not promise
byte-identical archives across separate builds because tar metadata includes
packaging time. Fresh-install checks compare the installed Skill files with
the tagged source, alongside verification of the downloaded asset itself.

See GitHub's [attestation action](https://github.com/actions/attest) and
[verification CLI](https://cli.github.com/manual/gh_attestation_verify) for the
signature and source constraints.

## GitHub repository settings

Configure the following rules in GitHub before treating the automation as a
merge or release gate:

1. Protect `master` and require pull requests plus the `Test (Node 22)`,
   `Test (Node 24)`, `Package skill`, `CodeQL (actions)`, and
   `CodeQL (javascript-typescript)` checks.
2. Require branches to be current before merging and dismiss stale approvals.
3. Add a tag ruleset for `v*.*.*` that restricts tag creation and deletion to
   release maintainers.
4. Enable immutable releases so published tags and assets cannot be changed.
5. Use the committed CodeQL advanced-setup workflow with default setup disabled,
   and resolve any open High/Critical findings before release. The release gate
   reads the successful scan and alerts; it never enables scanning or dismisses
   findings.
6. Enable secret scanning and secret push protection.
7. Keep the default `GITHUB_TOKEN` permission read-only. The release workflow
   scopes its required write permissions at job level.

These repository settings are external trust boundaries; the workflow files
cannot enforce them on their own.

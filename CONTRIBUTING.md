# Contributing

## Branches and pull requests

- `develop` is the integration branch. Branch from it and open your pull
  request into it. Maintainers use `feature/<TICKET>` or `bug/<TICKET>`,
  e.g. `bug/RED5DEV-1234`.
- `master` is the release branch; it is updated by a `develop` to `master`
  pull request.
- Both branches are protected: changes land only through a pull request
  with one approval and passing checks. Merge with a merge commit. Do not
  force-push.
- Label emergency fixes `hotfix`. They still need a review and passing checks.

## Commit messages

- Subject: `<TICKET>: <Summary>` for maintainers, e.g.
  `RED5DEV-1234: Recover parked ports in PortManager`. External
  contributors write the summary only.
- Imperative mood, capitalized, no trailing period, about 72 characters.
- Add a body after a blank line when the change is not obvious: what changed
  and why, not how.
- The pull request title follows the same format.

## Checks

Every pull request to `develop` or `master` runs these GitHub Actions jobs.
All must pass.

| Job | What it runs |
| --- | --- |
| `ci-build` | `mvn verify` with the unit tests on the Java release from `pom.xml` (Temurin), then fails if the formatter changed any source |
| `ci-yaml` | `yamllint` with `.yamllint.yml` |
| `ci-actionlint` | `actionlint` on the workflows |
| `sast-trivy` | `trivy fs` dependency, misconfiguration and secret scan, severity HIGH and CRITICAL, baseline in `.trivyignore.yaml` |
| `sast-gitleaks` | `gitleaks` on the commits of the pull request |

Run them locally before you push:

```bash
mvn -B -s .github/ci/maven-settings.xml verify -DskipTests=false '-Dtest=!MediaTrackTest,!NetworkManagerTest' && git diff --exit-code
docker run --rm -v "$PWD:/repo" -w /repo aquasec/trivy:0.77.0 fs --scanners vuln,misconfig,secret --severity HIGH,CRITICAL --ignorefile .trivyignore.yaml --skip-dirs target .
docker run --rm -v "$PWD:/repo" -w /repo zricethezav/gitleaks:v8.30.1 git --log-opts="origin/develop..HEAD" /repo
```

## Content rules

- Never commit secrets: repository credentials, keystores or `.env` files.
- No internal links, customer names or environment details in code, docs,
  commit messages or pull request text.
- New source files under `src/main/java/com/red5pro` carry the license
  header (`git config core.hooksPath git-hooks` adds it on commit).

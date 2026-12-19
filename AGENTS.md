# Repository Guidelines

## Project Structure
`red5pro-common` is a Maven-built Java library with the shared interfaces and adapters used by Red5 Pro server plugins. Code lives under `src/main/java/com/red5pro` (`cluster`, `group`, `interstitial`, `io`, `media` with `sdp` and `rtp`, `override`, `server` with `stream` and `util`, `servlet`, `validation`, ...), plus a few `javax.media` compatibility classes under `src/main/java/javax`. Unit tests are JUnit 4 under `src/test/java`, resources under `src/test/resources`.

## Build, Test and Format
The Java release is set by `maven.compiler.release` in `pom.xml`. Dependencies such as `red5pro-ice` come from the public Red5 Pro Maven repository (see `README.md`, or use `.github/ci/maven-settings.xml`).

```bash
mvn clean install                                            # build; tests are skipped by default
mvn verify -DskipTests=false                                 # build and run the unit tests
mvn net.revelc.code.formatter:formatter-maven-plugin:format  # format with Red5Pro-formatter.xml
```

The formatter also runs during every build; commit what it changes. `git config core.hooksPath git-hooks` installs the pre-commit hook that adds the license header (`scripts/license_inject.sh`).

## Branches
- `develop` is the integration branch: branch from it (`feature/<TICKET>` or `bug/<TICKET>`) and open pull requests into it.
- `master` is the release branch and the GitHub default. It is updated only by a `develop` to `master` pull request.
- Both are protected: changes land through a pull request with one approval and passing checks, merged with a merge commit. Do not force-push or delete them.
- Label an emergency fix `hotfix`. It still needs a review and passing checks.

## Commit & Pull Request Guidelines
- Commit subjects and PR titles start with the ticket key, then a short imperative summary: `RED5DEV-123: Fix port release in PortManager`. Do not put the key at the end or in brackets, and do not use `fix:`/`feat:` prefixes.
- Keep commits focused on one logical change; run the formatter before committing.
- Do not stage generated output: `target/`, `bin/`, IDE files, `graphify-work/`.
- PR descriptions use the sections of `.github/pull_request_template.md` (Summary, Testing, Checks).
- The repository is public: no internal links, customer names or environment details in code, docs, commits or PR text.

## CI Checks
Every pull request to `develop` or `master` runs `ci-build` (`mvn verify` with the unit tests on the Java release from `pom.xml`, then a check that the formatter left no diff), `ci-yaml`, `ci-actionlint`, `sast-trivy` and `sast-gitleaks`. `MediaTrackTest` and `NetworkManagerTest` are excluded in `ci-build` until they pass; remove the exclusion in `.github/workflows/ci.yml` then. See `CONTRIBUTING.md` for the local commands.

## Security
- Never commit secrets: Maven `settings.xml` with repository credentials, keystores (`*.jks`, `*.p12`, `*.pem`), `.env` files, real server or cloud credentials in `network.properties` or test resources.
- `sast-gitleaks` scans every PR; a finding blocks the merge. If a secret was committed, tell the team so it is rotated: removing it in a later commit does not remove it from history. Reviewed false positives go into `.gitleaksignore` with a comment.
- `sast-trivy` baselines live in `.trivyignore.yaml`; every entry needs a `statement` explaining why it is accepted.

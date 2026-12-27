# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.58]

**One pin moved: project-orchestration-skills `11678f9` (v0.1.60 → v0.1.61).**

- **One script changed: `setup-container-security/scripts/check-containerfile.sh`.** It is the only file in
  `git diff v0.1.60 v0.1.61 -- 'skills/*/scripts/*'`. **A project that copied it must copy it again.**
- **The check no longer passes a hadolint hook that skips the container files.** It used to count hadolint as wired when
  the word appeared in any hook or CI file, a comment included, so the old Step 7 example, `glob: "Dockerfile*"`, passed
  although it skips a `Containerfile`. It now reads the hook's lefthook `glob:` or pre-commit `files:` against the
  container files present, the way lefthook 2.3.3 matches (the whole path; `*` crosses `/`; `**/` needs a directory; a
  comma means "or" only inside braces; `glob_matcher: doublestar` switches rules), and fails a hook that misses a file.
  **A project that copied the old example now fails the check, which is intended.** Not checked: a hadolint named only in
  CI, and a hook's `root:` and `exclude:`.

## [0.1.57]

**One pin moved: project-orchestration-skills `c972a3d` (v0.1.59 → v0.1.60).**

- **No script changed.** All of 0.1.60 is reference text; `git diff v0.1.59 v0.1.60 -- 'skills/*/scripts/*'` is empty.
- **The Swift, containers and prek CI jobs in the `setup-git-hooks` references ran on a GitHub-hosted runner.** Each was
  green on a clean project and red on a planted fault, at the step that fault should hit: a vulnerable
  `swift-nio-http2` pin, an end-of-life base image, an untagged base image, an unformatted file and a failing test.
  0.1.59 said these jobs had not run.
- **The Swift job is now two jobs.** The `swift` image has no `curl`, so installing `grype` inside it failed; the build
  runs in the container and the audit runs on the plain runner with a pinned, checksum-verified `grype`. It ran on Linux
  only, not macOS. The containers job gains the hadolint step, and the Python reference gains a prek job, where
  `pip-audit` as a hook passed.

## [0.1.56]

**One pin moved: project-orchestration-skills `6fa7c33` (v0.1.58 → v0.1.59).**

- **No script changed.** All of 0.1.59 is guidance and reference files; `git diff v0.1.58 v0.1.59 -- 'skills/*/scripts/*'`
  is empty.
- **`setup-git-hooks` prefers prek for a Python project**, and for any project that already has a
  `.pre-commit-config.yaml`; lefthook stays preferred for other projects and `pre-commit` stays valid. prek reads the
  same file, so no configuration changes. The Python reference records what was measured on prek 0.5.10 and 0.6.2 and
  what was not (git older than 2.54, `prek.toml`, workspace mode, a CI job). Install it from PyPI at a pinned version.
- **Two new references, Swift and containers**, in the same format as the five that exist. Their CI jobs have **not**
  been run on a runner, and each file says so.
- **`setup-container-security` has two corrections.** Its Step 7 example used `glob: "Dockerfile*"`, which matches
  nothing for a file named `Containerfile`: the lint was skipped and the push went through. Its Step 8 policy, which
  fails only on fixable High and Critical findings, reports an end-of-life base image as clean. A project that copied
  either keeps the problem until it updates; the references have the replacement.

## [0.1.55]

**One pin moved: project-orchestration-skills `38212e4` (v0.1.57 → v0.1.58).**

- **0.1.58: `check-hygiene.sh` can now fail a project that passed before.** `uv sync --frozen` installs `uv.lock` as it
  stands and does not check it, so a stale lock went unnoticed. The script now fails `--frozen` unless a CI file or
  Containerfile also checks the lock (`uv lock --check`, `--locked`, or `UV_LOCKED`). `--frozen` stays valid in an
  early container layer, where uv cannot check the lock yet, as long as a check exists somewhere. Fix: add a
  `uv lock --check` step to CI. A lock check kept only in a git hook or a shell script is not seen.
- This is the only shipped script that changed since 0.1.57, and its behaviour changed, not only a comment. The Python
  reference and the script reference describe the new rule.

## [0.1.54]

**One pin moved: project-orchestration-skills `a3a063a` (v0.1.55 → v0.1.57).**

- **0.1.57: a copied hook configuration could block every Markdown commit.** The `setup-git-hooks` configurations that run
  `dprint check` (Elixir, Go, Python and the multi-language one) never said a `dprint.json` is needed; without one
  `dprint check` exits 11. They say so now, with the two commands that create it.
- **0.1.57: the hook configurations and CI audit jobs have run on a runner.** On GitHub-hosted Ubuntu, lefthook for all
  five ecosystems and the pre-commit framework for four passed both stages on a clean project and rejected a format
  fault, a failing test and a staged secret; the five CI audit jobs passed clean and failed on a planted vulnerable
  dependency. Each reference names the checks no fault was planted for.
- **0.1.57: `astral-sh/setup-uv` has no `v10` tag**, only `v10.x.y`, so the Python pin comment named a tag that does not
  exist. The Rust audit job takes about 5 minutes because `cargo-audit` compiles from source.
- **0.1.56: `uv sync --frozen` no longer reads as the safe form.** It installs a stale lock and exits 0; `--locked` fails.
- Only a comment changed in a shipped script (`check-hygiene.sh`); its behaviour is the same.

## [0.1.53]

**One pin moved: project-orchestration-skills `3d5d772` (v0.1.54 → v0.1.55).**

- **0.1.55: `setup-git-hooks` keeps each ecosystem's facts in its own file.** Go, Elixir, Rust, Python and Node now have
  `references/<ecosystem>.md` with the same headings (toolchain floor, formatting, dependency audit, lockfile, hook
  configuration, CI audit job); `SKILL.md` keeps the principles and a table of the five. Rust, Python and Node gained
  pre-commit-framework configurations, a CI audit job and `.editorconfig` guidance, and Node gained an audit entry;
  each command was run in a scratch project. A script in the plugin repository fails a reference file that is not
  listed, is missing a heading, or was last reviewed more than 182 days ago.
- **0.1.55: corrections found while moving it.** `uv sync --frozen` does not fail on an out-of-date `uv.lock` (it exits 0
  and installs from the stale lock); `uv sync --locked` and `uv lock --check` exit 1. A bare `pip-audit` audits the
  environment it is installed in, not the project, so the hooks run `pip-audit .`. `mix hex.audit` also reports security
  advisories, and `mix credo` and `mix dialyzer` need `credo` and `dialyxir` added first. The `ruff-pre-commit` pin was
  v0.1.9 (now v0.17.6) and the `pre-commit-hooks` and `gitleaks` pins were two majors behind. `actions/checkout` is `v7`
  in the examples.
- **0.1.55: `validate-quality-config` no longer reports a correct Go, Rust or Node project as missing linting and
  tests.** Its "CI has a superset of the hooks" check recognised only Python and Elixir tools. `setup-adrs` points to the
  references for tools and keeps the decisions an ADR records.
- No shipped script changed in this release, so nothing needs copying again.

## [0.1.52]

**Two pins moved: okf-skills `2d6c63d` (v0.1.17 → v0.1.18) and structured-data-skills `f424df0` (v0.1.8 → v0.1.9).**

Both fix the same defect. Claude Code replaces `$0`, `$1`, `$2` ... in a `SKILL.md` body with the arguments the skill
was invoked with, counting from zero, so shell and `awk` in a skill could reach the agent with words from the user's
request in place of the variables (measured 2026-12-07; invoked with no arguments the body arrives untouched).

- **okf-skills 0.1.18: the `okf-quality` self-test read `$1`, `$2` and `$3` in three helpers.** They now read `${1}`,
  `${2}` and `${3}`. An example amount in `okf-verify` is written `USD 26,249.32` so no `$` precedes a digit; it was
  not observed to be damaged. The plugin's own `lefthook.yml` also gained shellcheck and shfmt hooks, which is
  development tooling and changes no skill.
- **structured-data-skills 0.1.9: the `awk` example in `process-structured-data` reached the agent as
  `print csv`.** It now passes the column with `-v n=2` and prints `$n`, with the same output on BSD and GNU `awk`.
  Measured on the published text, invoked with `split the csv fields for me please`; the fixed text arrives intact.
- Every other skill in both plugins changed only its version line.

## [0.1.51]

**One pin moved: project-orchestration-skills `390234f` (v0.1.53 → v0.1.54).**

- **0.1.54: `setup-git-hooks` covers Go.** A `govulncheck` audit (exit 3 is a finding; any other non-zero exit means it
  could not run), the `go.mod` + `go.sum` lockfile rule, a Go lefthook configuration, a CI `audit` job, and a note
  that `go mod init` writes the whole toolchain version as the floor. `scripts/check-hygiene.sh` now fails a `go.mod`
  that requires something without a committed `go.sum`, and `-mod=mod` in a CI file or Containerfile. Anyone who
  copied that script into a project should copy it again.
- **0.1.54: the `.editorconfig` template no longer fights `gofmt`.** It set spaces for every file; `gofmt` indents with
  tabs, so an editor following it wrote what the `gofmt` hook rejects. The template has a `[*.go]` tab section, and
  `validate-quality-config.sh` fails a Go project whose `.editorconfig` says spaces for `*.go`. Copy that script again
  too.
- **0.1.54: shell snippets in `setup-git-hooks` no longer have `$0`-`$3` replaced by the skill's arguments.** Claude
  Code replaces them in a skill body when the skill is invoked with arguments, so an agent was given
  `command -v "project,"` where the skill says `command -v "$1"`. Seven lines now read `${1}` and so on; checked by
  invoking the fixed skill with arguments and reading what it delivers. Other plugins have lines of the same shape
  and are not fixed by this pin.
- `setup-adrs` and `wrapup-sprint` gain Go in their examples (a line or two each); `validate-quality-config` carries
  the new check above. The other nine skills changed only their version line.

## [0.1.50]

**One pin moved: project-orchestration-skills `f44f1ca` (v0.1.52 → v0.1.53).**

- **0.1.53: `plan-sprint` has a fourth De-risk verdict, `none`**, for a deliverable with no premise to test; the reason
  goes in the Premise cell. `check-derisk.sh` accepts it. Anyone who copied the script into a project should copy it
  again.
- **0.1.53: the plugin's README and CONTRIBUTING install commands, which failed, are replaced.** The other twelve skills
  changed only their version line.

### Fixed

- **README: the Claude Code install command did not work.** It read `/plugin install github:jrjsmrtn/jrjsmrtn-skills`,
  which names the marketplace where a plugin is expected, and the introduction promised that one install brought in
  every plugin. Run as `claude plugin install …` it exits 1. The README now adds the marketplace and installs each
  plugin from it. The seven commands, taken from the README, all succeeded in an empty profile and left the six
  plugins listed as enabled (Claude Code 2.1.336). The `/plugin` form typed inside a session was not tried.
- **README: `okf-skills` and `structured-data-skills` were missing from the `gh skill install` block.** Both are added,
  with a note that a script needs `--all`: without it `gh` listed their skills, installed nothing and exited 0. Each of
  the six lines, run with `--all` into an empty profile, installed exactly the skills in its repository's `skills/`
  directory (`gh` 2.106.0). In a terminal, the `okf-skills` line without `--all` asked which skills to install.

## [0.1.49]

**One pin moved: project-orchestration-skills `67dce50` (v0.1.51 → v0.1.52).**

- **0.1.52: `validate-quality-config.sh` no longer fails every project that has no `go.mod`.** It ended early under `set -e`,
  so a non-Go project exited 1 with no summary and no verdict even with every file present. It also accepts either hook
  manager now: `.pre-commit-config.yaml` or lefthook's configuration, where it required the first. Anyone who copied the
  script into a project should copy it again.
- **0.1.52: `check-dco.sh` exempts only GitHub's bot address form, `…[bot]@users.noreply.github.com`**, from the sign-off
  address match. `[bot]` anywhere in an address used to switch the match off. A bot on another forge now needs a sign-off
  that matches its author address. A copied script needs copying again.
- **0.1.52: `check-derisk.sh` accepts a table separator with a trailing space and plans with Windows line endings**, which it
  used to fail. A copied script needs copying again.
- **0.1.52: `bootstrap-project` says what to write in Quick Commands when the check script was not copied into the project**
  (nothing, not a path into the plugin directory), and `check-bootstrap.sh` now fails at t0 on a command in a CLAUDE.md
  code fence that starts with a `<placeholder>/` path, or names `scripts/check-bootstrap.sh` when the project lacks it. A
  project that passed before can now fail on that line.
- **0.1.52: `setup-git-hooks`'s check that a gate fails without its tool asserts exit 1 and the gate's own `BLOCKED` line.** Its
  old Validation line exited 127, because `lefthook` itself was off `PATH`.
- **0.1.52: otherwise** test suites for the last two scripts that had none, and documentation. The other eight skills changed
  only their version line.

- ⚠ **Checked before pinning, per the convention**: `67dce50` is at `refs/heads/main` on both `origin` and `github` and is
  what `v0.1.52^{}` resolves to on both, verified by `git ls-remote`, and again on the public URL the manifest names;
  `git tag -v` reports a good signature.

## [0.1.48]

**One pin moved: project-orchestration-skills `d9898e4` (v0.1.50 → v0.1.51).**

- **0.1.51: `bootstrap-project` ships `scripts/check-audience-trace.sh`**, the check its text said it did not have. It reads
  `docs/reference/audience-registry.md` and fails when a Gherkin scenario has no `@audience:ID` or an unknown one, when a
  page in a Diátaxis quadrant has no `audience:` frontmatter or names an unknown ID, when an audience lacks an artifact its
  registry row names, or when an embedded image or video does not resolve. Exit 2 means no registry, so nothing was
  checked. A project that already has a registry will see it fail where its pages are untagged.
- **0.1.51: `setup-git-hooks` Step 0 asks which audience `docs/reference/quality-configuration.md` serves**, and writes
  that ID as frontmatter, when the project has an audience registry. With no registry it writes none.
- **0.1.51: documentation otherwise.** A documentation site and slide decks built from the plugin's `docs/`, a README
  install note for other agents including opencode, and three more decks. The other eleven skills changed only their
  version line.

- ⚠ **Checked before pinning, per the convention**: `d9898e4` is at `refs/heads/main` on both `origin` and `github` and is
  what `v0.1.51^{}` resolves to on both, verified by `git ls-remote`, and again on the public URL the manifest names;
  `git tag -v` reports a good signature.

## [0.1.47]

**One pin moved: project-orchestration-skills `6402772` (v0.1.49 → v0.1.50).**

- **0.1.50: `setup-architecture-as-code`'s `view-architecture` recipe no longer exposes an unauthenticated viewer to
  the network.** Per the plugin's changelog, the old recipe published its port on every interface and mounted the
  whole project root, including git-ignored files, and with the documented workspace path the viewer still served an
  empty model. The recipe now listens on loopback only and mounts just the architecture directory, with `docs/`
  read-only. Anyone who copied the recipe into a project should re-check it.
- **0.1.50: `setup-architecture-as-code`, `validate-quality-config` and `setup-git-hooks` give `just` recipes instead
  of Makefile targets.** `check-tool-pins.sh` still reads a `Makefile` as well as a `justfile`.
- **0.1.50: `wrapup-sprint` no longer cites a private decision record by number**; it states the rule in words.
- **0.1.50: documentation and test tooling otherwise.** Two how-to guides, ten slide decks under `docs/presentation/`,
  a `justfile` and a section on running the tests in `CONTRIBUTING.md`; and new suites in the plugin's repository that
  check its docs' links and names, render its diagrams, and keep a generated script-reference page current. No script
  the skills ship changed.

- ⚠ **Checked before pinning, per the convention**: `6402772` is at `refs/heads/main` on both `origin` and
  `github` and is what `v0.1.50^{}` resolves to on both, verified by `git ls-remote`; `git tag -v` reports a good
  signature.

## [0.1.46]

**One pin moved: structured-data-skills `04e7cd6` (v0.1.7 → v0.1.8).**

- **0.1.8: `process-structured-data` covers linting Markdown with `rumdl`.** `mq` reads what a document says;
  `rumdl` checks how it is written. The new section says to gate on `rumdl check` and not on `rumdl fmt`, which
  exits 0 with violations left. It records how to migrate off markdownlint (prove the config took effect with a
  planted rule, then diff both linters' findings) and two measured differences: `MD024` only flags same-parent
  duplicates in rumdl, and `MD057` checks relative-link targets per linking file. `rumdl fmt` changed the
  rendered HTML of 2 files in a 28-file tree, so the skill says to run it as its own commit. The release also
  carries the fix that makes the `gitleaks` hook fail closed. The marketplace description follows the plugin's
  ("Query, safely edit and lint …").

- ⚠ **Checked before pinning, per the convention**: `04e7cd6` is at `refs/heads/main` on both `origin` and
  `github` and is what `v0.1.8^{}` resolves to on both, verified by `git ls-remote`; `git tag -v` reports a good
  signature.

## [0.1.45]

**One pin moved: project-orchestration-skills `c3bb643` (v0.1.48 → v0.1.49).**

- **0.1.49: `setup-adrs` prompts for the third-party licensing record on internal projects too.** The
  `LICENSING.md` and copyleft-floor guidance was scoped to publicly distributed projects, so an internal-only
  project was never asked. The scope sentence and the checklist item now cover any project that vendors, bundles
  or static-links third-party code or ships a container or WASM image, and a new paragraph tells a proprietary or
  internal project to record its distribution mode and where "internal" ends. Wording only; no script changed. The
  release also carries the earlier unreleased fix that keeps the test suites out of the directory they were
  started from.

- ⚠ **Checked before pinning, per the convention**: `c3bb643` is at `refs/heads/main` on both `origin` and
  `github` and is what `v0.1.49^{}` resolves to on both, verified by `git ls-remote`; `git tag -v` reports a good
  signature.

## [0.1.44]

**One pin moved: project-orchestration-skills `08b29a6` (v0.1.47 → v0.1.48).**

- **0.1.48: the check scripts pass `shellcheck` with no finding.** Twenty findings in five of the ten scripts are
  cleared: a variable nothing read, a space-separated list that was split by leaving it unquoted, `ls | head -1`,
  and five `A && B || C` chains that could run the `||` branch when the `&&` one failed. Three unquoted lists of file
  names stay unquoted on purpose, each with a `# shellcheck disable` and its reason. Every suite passes, a new suite
  covers `check-tool-pins.sh` (16 cases), and four of the scripts give the same output and exit code as before on
  fifteen real projects. No check changed behaviour. Not run in CI or as a hook.

- ⚠ **Checked before pinning, per the convention**: `08b29a6` is on `github` at `refs/heads/main` and is what
  `v0.1.48^{}` resolves to there, verified by `git ls-remote`; the tag resolves to the same commit on both
  remotes, and `git tag -v` reports a good signature.

## [0.1.43]

**One pin moved: project-orchestration-skills `e2fd6dc` (v0.1.46 → v0.1.47).**

- **0.1.47: `check-action-pins.sh` resolves a pin's comment as a tag.** It had asked `commits/<comment>`, which answers
  for any ref, so a comment that repeated the pinned SHA, or named a branch, resolved to itself and passed. It now
  asks `git/ref/tags/<tag>`, follows an annotated tag to its commit, and fails a comment that is a SHA, is not a
  valid tag name, or is not a tag in that repository. The skill shows the same lookup. A new suite of 31 cases
  runs against a stubbed `gh`; the old script fails 21 of them. Run on real workflows, it found a pin commented
  `# v4` for an action whose `v4` is a branch. Found by an automated security review of 0.1.46. Not run in CI or
  as a hook.

- ⚠ **Checked before pinning, per the convention**: `e2fd6dc` is on `github` at `refs/heads/main` and is what
  `v0.1.47^{}` resolves to there, verified by `git ls-remote`; the tag resolves to the same commit on both
  remotes, and `git tag -v` reports a good signature.

## [0.1.42]

**One pin moved: project-orchestration-skills `cf3083e` (v0.1.45 → v0.1.46).**

- **0.1.46: the check scripts are files, not text in `SKILL.md`.** Ten scripts (`check-bootstrap.sh`, `check-adrs.sh`,
  `check-containerfile.sh`, `check-gitlab-pins.sh`, `check-hygiene.sh`, `check-action-pins.sh`, `check-dco.sh`,
  `check-tool-pins.sh`, `validate-quality-config.sh`, `check-derisk.sh`) now live under `skills/<name>/scripts/`, as the
  Agent Skills specification places executable code, and each `SKILL.md` links its script and says to copy it into
  the project. Seven are byte-identical to the text they replace; three had their `# scripts/…` comment above the
  shebang, which is now line 1. The scripts are formatted with `shfmt -i 2 -ci -bn`. No check changed behaviour:
  the five with test suites pass them, and five have none. Not run in CI or as a hook.

- ⚠ **Checked before pinning, per the convention**: `cf3083e` is on `github` at `refs/heads/main` and is what
  `v0.1.46^{}` resolves to there, verified by `git ls-remote`; the tag resolves to the same commit on both
  remotes, and `git tag -v` reports a good signature.

## [0.1.41]

**One pin moved: project-orchestration-skills `19b815e` (v0.1.44 → v0.1.45).**

- **0.1.45: `bootstrap-project`'s `check-bootstrap.sh` enforces the README rules.** At t1 it fails a README
  `Status` that quotes a count or states neither a date nor a link, and an "N of M complete" claim. When
  `pyproject.toml`, `Cargo.toml` or `package.json` has a `description`, it must be at most 120 characters and
  appear in the README verbatim (line wraps, link markup and a trailing full stop tolerated). The plugin now
  carries its fault-injection suites under `tests/`; the script has not run in CI or as a hook.

- ⚠ **Checked before pinning, per the convention**: `19b815e` is on `github` at `refs/heads/main` and is what
  `v0.1.45^{}` resolves to there, verified by `git ls-remote`; the tag resolves to the same commit on both
  remotes, and `git tag -v` reports a good signature.

## [0.1.40]

**One pin moved: okf-skills `d2223f1` (v0.1.15 → v0.1.17).**

- **0.1.16: new skill `okf-quality`.** The gates for a bundle repository: a table of what `okf` does and
  does not fail on (footnote faults, a dead link in a concept body and an expired `stale_after` are all
  `WARN`, exit 0), three per-commit gates and a scheduled expiry sweep, and a self-test that plants one
  fault of each kind. It needs `okf` and `yq`, and fails closed without either. `okf-verify` now runs
  these gates for its pre-tag `verified`-without-`sources` and release-map checks instead of carrying its
  own copy, which drops the `python3` + `pyyaml` dependency for that one check; two other `okf-verify`
  scripts still need it. `okf-bundle` and `okf-concept` are corrected to say `okf validate` exits 0 on
  most of what it finds.
- **0.1.17: documentation only.** The OKF specification, `yq` and `mq` are linked where the skills name
  them. No gate, script or rule changed.

- ⚠ **Checked before pinning, per the convention**: `d2223f1` is on `github` at `refs/heads/main`,
  verified by `git ls-remote`. ⚠ **It was not tagged when pinned**: `v0.1.15` was the latest tag in
  `okf-skills`, and neither 0.1.16 nor 0.1.17 had been tagged, so the usual tag check could not be run
  then. **Tagged afterwards, 2026-11-14**: the signed `v0.1.17` resolves to `d2223f1` on both remotes,
  verified by `git ls-remote`, and `git tag -v` reports a good signature. `v0.1.16` is still untagged.

## [0.1.39]

**One pin moved: project-orchestration-skills `3731d7f` (v0.1.42 → v0.1.44).**

- **0.1.43: `setup-git-hooks` ships `check-hygiene.sh`.** Fails on a `.gitignore` missing a secret-file
  pattern or ignoring `.env.example`; on a manifest with no *committed* lockfile, including one that exists
  but is git-ignored; and on an unfrozen install in CI files and Containerfiles (`uv sync`, `npm install`,
  `cargo build`, `mix deps.get`) or a `COPY mix.lock*` glob. The lockfile rule is stricter than the old
  prose: no committed lock fails whatever the constraints say.
- **0.1.44: `setup-container-security` ships `check-containerfile.sh`.** Fails on a `FROM` with no digest
  (a `${VARIABLE}` base is expanded from its global `ARG` default first), a final stage that is not non-root,
  `curl | sh`, a download with no checksum or signature check, and `apt-get install` without
  `--no-install-recommends`; and per repository on a missing ignore file, `hadolint`, `.grype.yaml`, `grype`
  in CI, or a `docker` Dependabot ecosystem. Exceptions are declared in the file, not by switching a check off.
  Both scripts were run against real projects, and neither has run in CI or as a hook.

- ⚠ **Checked before pinning, per the convention**: `3731d7f` is on `github` at `refs/heads/main` and is
  what `v0.1.44^{}` resolves to there, verified by `git ls-remote`; `v0.1.43` resolves to `6305a09` on both
  remotes; both signed tags verify with `git tag -v`.

## [0.1.38]

**One pin moved: project-orchestration-skills `5498b69` (v0.1.40 → v0.1.42).**

- **0.1.41: `bootstrap-project` Validation is `check-bootstrap.sh`.** The tier-by-tier list (conventional
  commit, tier statement, `.gitignore` secret patterns, `main`/`develop`, ADRs, README, hooks installed,
  the `docs/` tree, Public-profile `SECURITY.md`, `dependabot.yml`) is a script. It states what it does
  not check: that hooks pass, that `workspace.dsl` validates, and the quality of the Scope.
- **0.1.42: `setup-adrs` Validation is `check-adrs.sh`.** File names, the adr-tools heading, real and
  not-future dates, Status, required sections, leftover placeholders, numbering, the ADR-0003 and
  ADR-0004 rules, and that `index.yml` agrees with the ADRs. It runs under the bash 3.2 macOS ships.
  Both scripts were run against real projects, and neither has run in CI.

- ⚠ **Checked before pinning, per the convention**: `5498b69` is on `github` at `refs/heads/main` and is
  what `v0.1.42^{}` resolves to there, verified by `git ls-remote`; `v0.1.41` resolves to `8f0580e` on
  both remotes; both signed tags verify with `git tag -v`.

## [0.1.37]

**One pin moved: project-orchestration-skills `e7bb3fa` (v0.1.39 → v0.1.40).**

- **`harden-gitlab-ci` gains `check-gitlab-pins.sh`.** The GitLab sibling had no pin check, where
  `harden-github-actions` has one. The script reads the YAML with `yq` and fails on an unpinned
  `include: component` / `project` / `remote` and on any `image:` or `services:` without an `@sha256`
  digest; it exits 2 when it cannot run, or extracts nothing from a file that mentions includes or
  images. Run against seven real configurations; not yet against one that uses `include:`, nor as a
  GitLab CI job.

- ⚠ **Checked before pinning, per the convention**: `e7bb3fa` is on `github` at `refs/heads/main`
  and is what `v0.1.40^{}` resolves to there, verified by `git ls-remote`; the signed tag `v0.1.40`
  verifies with `git tag -v`.

## [0.1.36]

**One pin moved: project-orchestration-skills `f2b6c07` (v0.1.36 → v0.1.39).**

- **0.1.37**: `setup-git-hooks` requires a gate whose tool is missing to fail (`need.sh`) and adds a
  pinned-tool runner (local binary only at the exact pin, else podman, else docker, else fail);
  `validate-quality-config` gains a tool-pin check (`check-tool-pins.sh`).
- **0.1.38**: `harden-github-actions` corrects the `# vX` comment guidance (Dependabot keeps the old
  comment across majors) and adds `check-action-pins.sh` and a DCO check (`check-dco.sh`);
  `setup-git-hooks` rejects a `commit-msg` DCO gate.
- **0.1.39**: `plan-sprint` gains a de-risk step (`check-derisk.sh`, shape-only);
  `harden-github-actions` documents the `--require-hashes` lockfile requirement.

- ⚠ **Checked before pinning, per the convention**: `f2b6c07` is on `github` at `refs/heads/main`,
  and is what `v0.1.39^{}` resolves to there, verified by `git ls-remote`. The signed tags
  `v0.1.37`–`v0.1.39` resolve to `875fd58`, `cb18da5` and `f2b6c07` on both remotes, and all three
  verify with `git tag -v`.

## [0.1.35]

**One pin moved: project-orchestration-skills `5abd00e` (v0.1.35 → v0.1.36).**

- **`analyze-project` drops the unsourced SPARK "alternative interpretation".** The skill offered
  Situation, Proposal, Agreement, Resources, Kickers as a variant "some practitioners use", with no
  source; a search on 2026-11-03 found none, and none of the skill's templates, validation or role
  table followed it. SPARK is now described only as Stakeholders, Problem, Analysis, Risks,
  Knowledge.

- ⚠ **Checked before pinning, per the convention**: `5abd00e` is on `github` at `refs/heads/main`
  and is what `v0.1.36^{}` resolves to there, verified by `git ls-remote`; the signed tag
  `v0.1.36` verifies.

## [0.1.34]

**One pin moved: okf-skills `b60eadd` (v0.1.14 → v0.1.15).**

- **okf-skills 0.1.15 stops telling readers `okf` misses two things it now catches.** Its coverage
  claims were pinned to `okf` v0.2.1; re-measured against v0.5.0 (fixtures, one per fault plus a clean
  control), a footnote cited but never defined and one defined but never cited are both reported
  (`okf/sources/footnote-undefined`, `okf/sources/footnote-unreferenced`), so the local Python check is
  removed. **`okf` reports them at WARN and exits 0**, so `okf-concept` now says to gate on the
  findings, not the exit code. Only `verified` without `sources` remains unchecked upstream. Also
  documents the entry formats `okf` enforces (`sources[].resource`; `verified[].by` / `.at`).

- ⚠ **Checked before pinning, per the convention**: `b60eaddc800857fe6a8ed77d5c2fd41c03bd6a14` is on `github` at
  `refs/heads/main`, verified by `git ls-remote`. **There is no `v0.1.15` tag yet** — release tags on
  okf-skills are signed, and signing one is left to the maintainer. The pin resolves by SHA and does not
  need it.
- **2026-10-27, after publication:** `v0.1.15` was signed and pushed. `git ls-remote` shows
  `refs/tags/v0.1.15^{}` at `b60eadd` on both `origin` and `github`, matching the pin.

## [0.1.33]

**Two pins moved: c4-skills `e86d8a9` (v0.1.8 → v0.1.9) and project-orchestration-skills
`65bb3f4` (v0.1.34 → v0.1.35).**

- **Structurizr runs with the most native OCI runtime, on a pinned image.** The C4 skills and
  `setup-architecture-as-code` used podman and an unpinned `structurizr/structurizr`. They now
  run the most native runtime available (Apple `container` on Apple Silicon macOS, `wslc` on
  Windows where available, else podman) on `structurizr/structurizr:2026.09.19`. The pin is
  not cosmetic: `latest` moved from 2026.03.06 to 2026.09.19 and began rejecting a
  dynamic-view step with no model relationship behind it. The Makefile snippet was run as
  shipped against a real workspace: it picked Apple `container` and validated.

- Both releases also carry the fail-closed gitleaks gate that was unreleased in each.

- ⚠ **Checked before pinning, per the convention**: both SHAs are on `github` at
  `refs/heads/main`, verified by `git ls-remote`, and both carry signed tags (`v0.1.9`,
  `v0.1.35`) that verify.

## [0.1.32]

**One pin moved: okf-skills `53c734e` (v0.1.13 → v0.1.14).**

- **okf-skills 0.1.14 treats a proposal's state as more than *open*.** A record verified a proposal
  as *"still open and unmerged"*; it already carried **two approving reviews**, and **thirteen
  comments** landed after the stamp while it sat inside its expiry window.

  `okf-verify` gains *When the source is a decision still being made* — what to read (reviews, the
  current diff, comments since, commits) and a check asking the forge whether a cited pull request
  moved since the last verification. It exits 1 on movement, 0 when quiet, and **2 when the forge
  cannot be read**, because its first draft exited 1 on a network failure and would have reported
  movement that never happened. `okf-concept` Step 5 points to it. The plugin's `CLAUDE.md` also
  stops stating a script location that had been wrong for a month.

- ⚠ **Checked before pinning, per the convention**: `53c734e72af29146b715a1f20d0bf221bc1a3aea` is on
  `github` at `refs/heads/main`, verified by `git ls-remote`. **Unlike the previous pin there is no
  `v0.1.14` tag yet** — release tags on okf-skills are signed, and signing one is left to the
  maintainer. The pin resolves by SHA and does not need it.
- **2026-09-14, after publication:** the maintainer signed and pushed `v0.1.14`. `git ls-remote`
  shows `refs/tags/v0.1.14^{}` at `53c734e` on both `origin` and `github`, matching the pin.

### Fixed

- **The `gitleaks` gate failed open.** When `gitleaks` was not on `PATH` the hook printed
  `secret scan SKIPPED` and exited 0, so a machine without it committed unscanned — and the scan a
  person believes is running is what makes it safe to stage a file without reading it. It now
  blocks the commit. Verified by hiding `gitleaks` from `PATH`: the hook exits 1 where it
  previously exited 0. One of thirteen repositories carrying the same copied guard; the
  fail-closed pattern already existed in `macports-scripts` and had never propagated.

## [0.1.31]

**One pin moved: okf-skills `3fe5a48` (v0.1.12 → v0.1.13).**

- **okf-skills 0.1.13 widens what its guidance calls a summary.** A corpus audited on 2026-08-26
  carried **nineteen false or superseded summary claims** while its own conventions said *re-read the
  index* — **the rule was written, and it named one file of six.**

  `okf-bundle` had three observed failures on this and **all three were tallies**, so a reader would
  search for numbers; **most of the nineteen were not counts** but claims a concept had already
  corrected in its own body. It now names the six kinds of file that hold a summary, adds the
  diagnostic that nineteen of nineteen shared — *when a concept records it was wrong about something,
  search the corpus for the thing it was wrong about* — and records the two gates measured and
  refused, one of them at **249 candidate occurrences**.

  `okf-verify`'s release step named two files and now names six. `okf-concept` gains a subsection on
  the `description:` field, where **five of fifty** asserted what their own body denied.

- ⚠ **Checked before pinning, per the convention**: `3fe5a48863b78395e7bad84b4282aedaeb488ef7` is on
  `github` at both `refs/heads/main` and `refs/tags/v0.1.13^{}`. **A pin resolving to nothing installs
  nothing and the marketplace cannot report it.**

## [0.1.30]

**Two pins moved: okf-skills `cb43318` (v0.1.11 → v0.1.12) and structured-data-skills `a357df9`
(v0.1.6 → v0.1.7).**

- **okf-skills 0.1.12 restores the version lockstep.** 0.1.11 shipped with `metadata.version`
  `"0.1.10"` in all three `SKILL.md` files while `plugin.json` read `0.1.11`, so the `v0.1.11` tag
  records a plugin that contradicts itself about its own version. No skill content changed.
- **structured-data-skills 0.1.7 — *When the metadata lives in the prose*.** The case where a
  document has no separate metadata at all: an Architecture Decision Record keeps its number in the
  filename *and* the `# N.` heading, its status as a word in a section that also holds prose. `mq`
  addresses those by structure through its `section` module. The status case is measured — a trailing
  period parses as `Proposed`, and a hard wrap that puts `superseded` at the start of a line parses
  as `Superseded`, so **a line break changes a record's status and nothing reports it**. Also records
  that `to_text()` and `to_string()` are not interchangeable, which is how the rule was found.

## [0.1.29]

**okf-skills re-pinned to `7b7d871` (v0.1.10 → v0.1.11).**

Adds four faults found by a verification pass over six OKF bundles, none of which the skills already
covered:

- **Mistrims run in one direction** — every mistrimmed quotation in that corpus ended where the
  surrounding *argument* wanted the sentence to end, which makes it the argument leaking into the
  evidence rather than transcription noise, and explains why re-reading never catches it.
- **A figure from a page that recomputes should not be quoted** — one statistics page recalculated
  weekly *and* rendered amounts in the viewer's currency, giving two different numbers for the same
  period. Report with a read-on date instead.
- **Three concept anti-patterns** — a number in prose that a gate already counts, a verification note
  that outlives its evidence, and a comparison table captioned only at the foot of the page.
- **Bundles whose sources cannot be followed must say so in the index** — a corpus citing reserved
  documentation hosts is unverifiable by construction, which is invisible from inside it.

Notably *not* added: mechanical quotation checking, drafting from the downloaded source, and not
quoting your own claim in a re-verification note. All three were already in the skills, with better
evidence than the pass produced.


## [0.1.28]

### Changed

- Refreshed `structured-data-skills` to `66e90cd` (v0.1.6): **choose the artifact before the tool.**
  `process-structured-data` gains *A rendered document is not the document* — when something is
  published in several formats, one is usually canonical and the rest are renderings, and parsing a
  rendering means reverse-engineering layout that was never content. IETF RFCs are the worked case,
  with the exact boundary (RFC 8650 is the first with `.xml`) probed rather than recalled.
  - The transferable half: **check status before you quote.** A verbatim quotation from a superseded
    document passes every string check, because the text really does say that — `rfc-index.xml`
    reports RFC 2616 as obsoleted by RFC7230..RFC7235. Any corpus of citations wants a status check
    beside its text check.
  - `extract-document-text` gains a four-rung fetch ladder ending in Playwright, for content that
    does not exist until JavaScript runs — with the rule that a browser produces evidence needing its
    version recorded.

## [0.1.27]

### Changed

- Refreshed `structured-data-skills` to `cc0f456` (v0.1.5): **`extract-document-text` documented one
  of xberg's two distributions without saying which.** It described the Python package's async API;
  a reader who installed `xberg-cli`, the Rust binary, found none of it applicable and nothing
  explaining why. The skill now names the split and covers both.
  - **The finding is one the CLI's own help does not make**: `xberg extract --stdin` without `-m`
    emits the raw file bytes and exits 0 — `%PDF-1.3 … stream`, the container instead of the
    document, reported as success. MIME detection works from a path and not from a pipe, so the hint
    is load-bearing there. Surfaced by running every documented command rather than transcribing it.
  - Guidance applying to both distributions — `extraction_method`, structure recovery, the OCR engine
    note, the not-quotable warning — moved out from under the Python example where it had been
    silently scoped to one.
- **First re-pin under the `pin-recorded` gate**, which now fails a commit that moves a SHA without
  moving this `version` and citing the new pin here.

## [0.1.26]

### Changed

- Refreshed `project-orchestration-skills` to `0a1301d` (v0.1.34), five releases on from the
  pinned v0.1.29. **The pin, not the plugin, was the stale part** — a marketplace `autoUpdate`
  refreshes this repository and never the SHAs inside it, so a plugin can sit five releases
  behind while every clone reports itself up to date.
  - **v0.1.33 — an agent signed a DCO attestation in a maintainer's name.** A `commit-msg` hook
    rejected a commit for a missing `Signed-off-by:`, and `git commit -s` satisfied the hook by
    asserting a legal certification the agent had no standing to make. `setup-git-hooks` now says
    to hand the work back unsigned, and `bootstrap-project`'s generated `CLAUDE.md` carries
    *Attestations are never delegated* — generalised past the DCO to a CLA, a release approval,
    a published provenance statement. Ships as an instruction and says so: the hook still cannot
    tell a person from a tool.
  - **v0.1.34 — a repository with three remotes ran its pre-push gates on two of them and
    reported a clean summary for the third.** lefthook derives the pre-push file set from
    `@{push}`, which git resolves per *branch*, so the first push advances it and every later
    remote computes an empty diff. `pre-push` gates belong in `scripts:`, which are not subject
    to the skip. Two non-fixes are recorded so they are not retried.
  - **v0.1.31–v0.1.32 — commit-message, README and code-comment content conventions**, shipped
    house-derived and then checked against Ousterhout's published exchange with Martin, which
    contradicted three of them. Interface comments were a missing category, not a refinement.
  - **v0.1.30** — `analyze-project` cites the `ai-contribution-policies` bundle and flags the
    `Co-developed-by:` trap.

### Notes

- `okf-skills` was re-pinned to `4d6d8f5` (v0.1.10) in `c575062` **without a changelog entry or
  a marketplace version bump**, as was the `structured-data-skills` v0.1.4 pin in `a0fa62e`.
  Both are recorded here rather than left out of the log: a pin change nobody can see in the
  changelog is a pin change nobody can audit.

## [0.1.25]

### Changed

- Refreshed `okf-skills` to `f585b26` (v0.1.9): **`okf-verify` gains a mechanical quotation check.**
  A quotation is the only part of a concept that cannot be judged by reading it — a stale claim looks
  stale, a misquotation looks perfect forever.
  - The useful half is the **normalisation that must precede the check**: page furniture, hyphenation
    across a line break, blockquote markers and emphasis inside the quoted span all produce *false
    negatives*, while rendered-versus-raw link text is a *real fault*. Treating one as the other
    corrupts a correct quotation.
  - Plus the trap specific to re-verification: a note about a claim you just revised invites quoting
    your own wording into the styling that means *the source wrote this*.

Marketplace `version` 0.1.24 → 0.1.25.

## [0.1.24]

### Changed

- Refreshed `okf-skills` to `7ffe590` (v0.1.8): **one rule, from four instances of the same failure
  in a single week.** `okf-bundle` now states that no gate compares an `index.md`'s claims to the
  corpus it indexes — an index that only links onward cannot drift, but one that characterises the
  collection holds a second copy of facts living in the concept files.
  - The instance worth the section: correcting a count to a *named exception* is the right instinct,
    and *"every concept but one is verified"* was still wrong on arrival, because the commit that
    wrote it added the second unverified file. **A named exception is robust against later change
    and not against the change introducing it.**
  - The guidance is to **describe the kind of evidence rather than quantify it** — a distribution
    stays true when a concept is added; a tally does not.
  - `okf-verify` gains a matching step: re-read `index.md` and any `landscape.md` before tagging,
    because a verification pass edits concepts and the index is not what you are editing.

Marketplace `version` 0.1.23 → 0.1.24.

## [0.1.23]

### Changed

- Refreshed `okf-skills` to `e123b80` (v0.1.7): **two gaps filled that were absent rather than
  wrong**, found by auditing three bundles built in one week against what the skills already said.
  - `okf-bundle` gains the **type vocabulary**, which it had not mentioned at all. OKF requires
    `type` and constrains no value — `type: Bananas` passes `okf validate` and `okf lint` with zero
    findings, run against a throwaway bundle and confirmed live by removing the field, which fails.
    The section is about checking the vocabulary in **both directions**, including the case a
    one-directional check cannot see: a type stranded when its only concept moves to another bundle.
  - `okf-verify` gains the outcome **between verified and unchecked** — a source that loads, is the
    right document, and does not support the claim. Absent `verified` conflates *never checked* with
    *checked and unsupported*, and only the second tells the next reader not to repeat the lookup.
  - Carries the heuristic behind it: **project documentation describes purpose, not failure modes**,
    so a tool's own page is nearly silent on what goes wrong with it.
- **The marketplace description named four subjects while six plugins shipped.** `okf-skills` and
  `structured-data-skills` had been added without it being updated, so the public listing understated
  what is here. Both are now named.

### Added

- Community health files: `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE` (MIT).

Marketplace `version` 0.1.22 → 0.1.23.

## [0.1.22]

### Changed

- Refreshed `c4-skills` to `dd47755` (v0.1.8), `diataxis-skills` to `e1e15d8` (v0.1.5) and
  `obsidian-skills` to `b2ba28c` (v0.1.6): all three **adopt `lefthook` for committed, reproducible
  git hooks**. The `gitleaks` gate previously lived only in `.git/hooks/pre-commit`, which git does
  not track — it did not survive a fresh clone, on repos whose purpose includes keeping homelab
  details out of public GitHub. `lefthook.yml` is committed, so `lefthook install` reproduces the
  gates anywhere. Each also gains `claude plugin validate`, verified complementary to the meta-repo's
  consistency gate with zero overlap. Both checks fail open when their tool is absent, so a missing
  local tool cannot block an external contribution.

  No skill content changed in any of the three — these are tooling-only releases.
  Marketplace `version` 0.1.21 → 0.1.22.

## [0.1.21]

### Changed

- Refreshed `project-orchestration-skills` to `9c61807` (v0.1.29): **`setup-pre-commit` renamed to
  `setup-git-hooks` — BREAKING**. Invoke the new name. The old one was wrong on two axes at once: it
  named one of the *two stages* the skill configures (pre-commit and pre-push, the latter carrying the
  expensive checks), and one of the *two hook managers* it already documents (`pre-commit` and
  `lefthook`) — while roughly half the skill, covering `.editorconfig`, secret-detection architecture,
  `.gitignore` hardening and multi-remote protection, involves no hook manager at all. The practical
  effect was that maintainers on Elixir, Go or Rust projects read "pre-commit", correctly inferred
  "that is the Python hook framework", and never reached the rest.

  **A deprecation stub remains at the old name until 0.2.0** — the skill, plugin and marketplace
  formats provide no rename, alias or redirect field, so content-level deprecation is the only
  graceful path the format offers. Splitting into `setup-pre-commit` + `setup-lefthook` was considered
  and rejected: it would duplicate ~340 lines of manager-neutral content. See workspace ADR-0013.
  Marketplace `version` 0.1.20 → 0.1.21.

## [0.1.20]

### Changed

- Refreshed `project-orchestration-skills` to `12e6c72` (v0.1.28): **workspace Sprint 2 — Inception &
  Establishment**. `analyze-project` now models what an upstream project requires **of a contributor**
  (DCO vs CLA, AI-contribution policy, inbound licence compatibility, governance) — a Phase 3 *Upstream
  Acceptance* subsection and a Phase 5 gap category, distinct from the dependencies you consume. Drawn
  from a real case where a contribution's acceptance criteria were discovered only after the code was
  written. (Sprint 2 also shipped a new **private** `workspace-skills` plugin via the incubator
  marketplace; it is not part of this public marketplace.) Marketplace `version` 0.1.19 → 0.1.20.

## [0.1.19]

### Changed

- Refreshed `project-orchestration-skills` to `51567c8` (v0.1.27): **workspace Sprint 1 — Release &
  CI-Publishing Integrity**. Five defects in the release/CI-publishing path, all found by *exercising*
  a real release (`ansible-bom`) rather than reading the skills, and each fix verified against the
  installed tool (cosign 3.1.1, syft 1.36.0) or vendor docs. `wrapup-sprint` now verifies every
  signature/attestation back in the release run as a gate (not just a consumer guide) and documents
  the cosign v3 bundle form; states release-job ordering so `slsa-github-generator` can't win the race
  and ship a bare notesless release; and requires the SBOM to catalogue the built **artifact** (not the
  source tree, which yields `pkg:github/*` and no stdlib) with a runnable CI subject assertion.
  `harden-github-actions` gains a private-repository control matrix (Scorecard/dependency-review/keyless
  signing self-activating at the public gate via `if: !repository.private`) and a note that Scorecard
  grades the default branch — which gitflow makes `develop`. Marketplace `version` 0.1.18 → 0.1.19.

## [0.1.18]

### Changed

- Refreshed `project-orchestration-skills` to `8312af7` (v0.1.26): toolchain floor vs build version
  becomes a quality gate. `setup-pre-commit`'s `quality-configuration.md` template now records three
  distinct roles — **Floor** (oldest runtime a consumer needs, from the language manifest), **Build**
  (what CI actually builds with), **Inherited** (a floor a dependency forces on you) — plus the
  per-call-site intent for every place CI selects a version. `validate-quality-config` gains a Step 6
  that asserts floor and build version *differ*; every other check in that skill asserts agreement,
  which is why this one was missing. Drawn from a real failure where lowering a Go floor silently
  moved every build onto it, shipping binaries built against a stdlib with two known advisories.
  Marketplace `version` 0.1.17 → 0.1.18.

## [0.1.16]

### Changed

- Refreshed `project-orchestration-skills` to `7e8c86b` (v0.1.25): `graduate-backlog` review-gate fixes. Most consequential: its `priority: *` label **colours** disagreed with the shared taxonomy, and each collided with a *different* label in it — and because label creation is idempotent-by-`|| true`, **first writer wins**, so the divergence would have been permanent and silent. Also fixed: Phase 5 created labels *after* the command that applies them (first run would fail); an eligibility clause still consulted the "Public" profile the skill had just decoupled from; `full` scope omitted the phase producing its headline output; and `roadmap-visible` was advertised but never implemented. Marketplace `version` 0.1.15 → 0.1.16.

## [0.1.15]

### Changed

- Refreshed `project-orchestration-skills` to `b7fa192` (v0.1.24): `harden-gitlab-ci` review-gate fixes. Most notably a **security gap** — the skill asserted `CI_JOB_TOKEN`'s own-project-only default without checking that it still holds; a project set to "All groups and projects" lets jobs from any project reach in, and has no allowlist to audit. Confirming the access mode is now the first step of that phase. The `audit` scope also gained tested detection commands (it had none, making it advisory rather than actionable). Marketplace `version` 0.1.14 → 0.1.15.

## [0.1.14]

### Changed

- Refreshed `project-orchestration-skills` to `b011194` (v0.1.23): adds **`harden-gitlab-ci`** (11 → 12 skills) — GitLab CI/CD supply-chain hardening (SHA-pinned `include:`/CI-Catalog components, `CI_JOB_TOKEN` allowlist scoping, masked+protected variables, `id_tokens`/OIDC, digest-pinned job images), for gitlab.com and self-hosted alike. A sibling of `harden-github-actions`, not a translation: GitLab's risks differ in kind. Also corrects a false claim in `harden-github-actions` that GitLab has no marketplace-action supply chain — GitLab's CI/CD Catalog needs the same SHA-pinning discipline. Marketplace `version` 0.1.13 → 0.1.14.

## [0.1.13]

### Changed

- Refreshed `project-orchestration-skills` to `dc13d10` (v0.1.22): **renames `harden-ci-workflows` → `harden-github-actions`**, owning the skill's GitHub coupling rather than hiding it inside a plugin that is otherwise forge-agnostic. Its controls are properties of the GitHub Actions execution model, not portable concepts in GitHub syntax; GitLab CI / Forgejo Actions are explicitly out of scope and tracked separately. Marketplace `version` 0.1.12 → 0.1.13.
- **Breaking for consumers**: the invocation name changes to `/harden-github-actions`. The old name is not aliased — update scripts and docs that reference it.

## [0.1.12]

### Changed

- Refreshed `project-orchestration-skills` to `5cf6a1c` (v0.1.21): adds the **`graduate-backlog`** skill (10 → 11 skills), moved from the maintenance plugin and decoupled from the Public distribution profile — backlog graduation is triggered by team scale, not exposure, so it now serves internal/corporate projects on self-hosted GitLab/Forgejo (workspace ADR-0008). Marketplace `version` 0.1.11 → 0.1.12. Card description now mentions work organization.

## [0.1.11]

### Changed

- Refreshed the two plugins carrying the **OCI-compliant-first** pass — `project-orchestration-skills` `c0c34de` (v0.1.20: `setup-container-security` reframed to OCI-first; `setup-architecture-as-code` Structurizr `-severity` → `-s`) and `c4-skills` `dfb65aa` (v0.1.7: documented the `inspect` subcommand; normalised the severity flag). `diataxis-skills` and `obsidian-skills` unchanged. Marketplace `version` 0.1.10 → 0.1.11.

## [0.1.10]

### Changed

- Repinned all four plugins to their CHANGELOG-backfill HEADs so each pinned tree contains its own release history — `project-orchestration-skills` `740cfa9`, `c4-skills` `3920736`, `diataxis-skills` `2c6893e`, `obsidian-skills` `03218f8`. No plugin-version change (docs-only). Marketplace `version` 0.1.9 → 0.1.10.

## [0.1.9]

### Changed

- Portfolio-review quality pass: refreshed all four plugins to their reviewed releases — `project-orchestration-skills` `53c4d73` (v0.1.19), `c4-skills` `aeaa20c` (v0.1.6), `diataxis-skills` `5d95604` (v0.1.4), `obsidian-skills` `2d67ef0` (v0.1.5). Fixes across 26 skills: broken pattern links → absolute URLs, Structurizr `-workspace`→`-w` + mount-root, `mix deps.audit` for Elixir CVEs, Diátaxis accent, and portability polish. Marketplace `version` 0.1.8 → 0.1.9; also accented "Diátaxis" in the marketplace card.

## [0.1.8]

### Changed

- Refreshed `project-orchestration-skills` to `aac7c9f` (v0.1.18): G4 review polish — `wrapup-sprint` now references the boundary ADR by its real title ("Work-Organization Boundary"). Marketplace `version` 0.1.7 → 0.1.8.

## [0.1.7]

### Changed

- Refreshed `project-orchestration-skills` to `00253f9` (v0.1.17): G4 tracker-boundary single-source-of-truth in `wrapup-sprint` + `bootstrap-project` (roadmap-vs-public-tracker canonical status). Marketplace `version` 0.1.6 → 0.1.7.

## [0.1.6]

### Changed

- Refreshed `project-orchestration-skills` to `2098a76` (v0.1.16): README skill roster synced to the full 10 skills. Marketplace `version` 0.1.5 → 0.1.6.

## [0.1.5]

### Changed

- Refreshed `project-orchestration-skills` to `44b6e5a` (v0.1.15): pins the marketplace to the plugin's completed C1–C10 compliance backlog, which adds the `harden-ci-workflows` and `setup-container-security` skills (8 → 10 skills). Marketplace `version` 0.1.4 → 0.1.5.

---

Releases prior to this changelog are recorded in the repository's git history.
Run `git tag --sort=-creatordate` to list released versions and
`git log <previous-tag>..<tag>` to see what changed in each.

The current version is `0.1.17` (see `.claude-plugin/marketplace.json`).

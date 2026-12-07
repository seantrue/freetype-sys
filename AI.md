# AI Contributions — freetype-sys (seantrue fork)

*About AI slop.* Fair enough: the patch this fork carries was written by a machine. Call it
instant ramen: fast, cheap, genuinely edible, and nobody should pretend it simmered on a stove
all afternoon. The honest answer is the record below: what the maintainer asked for, what the
model wrote, and what went wrong, including defects in AI-written code that building the
dependent projects on real Windows and Linux machines caught rather than luck. Bon appétit, but
mind the sodium content.

Tracks what AI helpers contributed to this fork versus the human maintainer.

## Human maintainer

freetype-sys itself is the PistonDevelopers project (223 commits since 2014-12-11; Sven Nilsen,
Bruce Mitchener, tomaka and others), none of it AI work. This fork exists only to carry a
Windows build fix for the maintainer's projects (yapocis-rs, impressionist-rs, impcraft), which
consume it through `[patch.crates-io]`. The maintainer chose the fork-and-patch approach and
decided against proposing the change upstream.

## Contributions

### 2026-12-07 — CI runs on Linux only (Claude Opus 5.5)

**What the maintainer asked for.** "adjust CI for freetype-sys", with "windows and mac no for
freetype-sys": the maintainer's standing rule is no macOS CI in any repo, because macOS runners
cost money, and CI is Linux only.

**What the AI did.** `.github/workflows/ci.yml` (~2 LOC added, ~4 removed): the `test-stable`
job ran over a matrix of `windows-latest`, `macos-latest` and `ubuntu-latest`; it now runs on
`ubuntu-latest` alone, without a matrix. No step was specific to Windows or macOS, so every step
stays, including the submodule checkout that `--features bundled` needs. `rustfmt` already ran
on Linux. No other GitHub Actions workflow exists on `master` (libpng's own `lint.yml` sits in
the submodule and GitHub does not run it).

**Verified.** `actionlint` reports no problems in the changed `ci.yml`. Nothing was built:
the change is YAML only. Whether Actions is enabled on this fork could not be read from the API
here; the fork listed no workflows and no runs.

**Not changed.** The `windows-zlib-include` branch carries `master`'s old `ci.yml` with the
Windows and macOS matrix, so a push to that branch would still start those jobs if Actions is
enabled. Its own AI.md also holds the two earlier entries of this ledger; merging it after this
branch needs the two AI.md files unioned.

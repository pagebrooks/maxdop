# maxdop

A T-SQL formatter: `src/Maxdop.Core` (the formatter) and `src/Maxdop.Cli` (the `maxdop` binary, NativeAOT),
plus the VS Code extension in `editors/vscode`. Read these before changing anything nearby:

- `docs/development.md` — build, repo layout, how the tests are checked (coverage, mutation), demo images
- `docs/ci.md`, `docs/safety.md` — what the pipelines assert and the safety gates

## Working here

- **Toolchain comes from mise.** Everything is pinned in `mise.toml` and CI reads the same file. Run commands
  as `mise exec -- dotnet build` / `mise exec -- dotnet test`; shell state does not persist between tool
  calls. A missing tool is added with `mise use <tool>@<exact version>` from the repo root, never installed
  system-wide or with a vendor install script.
- **The maintainer does all committing.** Never `git add`, commit, push or tag. Leave finished work in the
  working tree (a worktree for anything non-trivial), verify it, then report the changed files and say
  plainly that nothing is committed.
- **Verify with the tests and the corpus tool**, not the tests alone:
  `mise exec -- dotnet run --project tools/Maxdop.Corpus -c Release -- <corpus dir>`. Refused, crashed,
  unstable and moved counts must not move unless the change means them to.
- `TreatWarningsAsErrors` is on (`Directory.Build.props`), so a new analyzer warning breaks the build.
- Task tracking is in Freedcamp, reached with the `fc` command. The board's IDs are in `CLAUDE.local.md`,
  which is untracked.

## Releases

A release is a `vX.Y.Z` tag on `main`; `.github/workflows/release.yml` derives the version from the tag and
publishes to every channel. The whole procedure is the `/prepare-release` skill
(`.claude/skills/prepare-release/SKILL.md`), which the maintainer invokes. What is easy to get wrong:

- **Patch or minor.** Check the commits since the last tag for a `feat:` before accepting a requested patch
  number; a feature means a minor release.
- **The prep commit touches exactly:** `pyproject.toml` (two pins), `README.md` (the `V=` line and the
  pre-commit `rev:`), `docs/ci.md` (every version pin), `packaging/pypi/README.md`,
  `editors/vscode/CHANGELOG.md` (new top entry) and a new `docs/release-notes-X.Y.Z.md` with no H1 (the
  workflow sets the title). The wheels job fails the tag if `pyproject.toml` does not pin
  `maxdop==<tag version>`. Without the notes file the release falls back to PR-generated notes.
- **Do not bump at prep time:** `packaging/winget`, `packaging/homebrew`, `packaging/scoop`,
  `packaging/mason` or `editors/vscode/package.json`. The Homebrew tap and Scoop bucket are separate repos,
  the VSIX version is stamped in CI, and the `winget` job generates and submits its own manifests with Komac
  (which writes CRLF files).
- **A ScriptDom bump can make previously unparseable files format.** "No formatting changes" in the notes
  covers files the previous release formatted; name newly parseable syntax separately.
- **Re-running a tag's job uses the tag's workflow file**, so a fix on `main` cannot rescue a failed tag. For
  a failed `winget` job, the job's `winget-manifests` artifact can be submitted by hand with `komac submit`,
  once the maintainer agrees.

## Recipe: the nightly `scriptdom` job is red

It fails on `GrammarCoverageTests.TheGrammarSurfaceMatchesTheCommittedList` when a new ScriptDom is out. The
ratchet is a list of names on purpose, and the job never opens a PR: a person reads the new node types and
decides whether each needs a handler.

1. Bump `<ScriptDomVersion>` in `Directory.Build.props`, the only place the version lives.
2. Regenerate `tests/Maxdop.Core.Tests/GrammarSurface.txt`. There is no tool in the repo. A .NET 10
   file-based script with `#:package Microsoft.SqlServer.TransactSql.ScriptDom@<version>` that lists the
   concrete `TSqlFragment` subclasses, ordinal-sorted, one per line with a trailing newline, reproduces the
   file exactly. `dotnet run gen.cs > GrammarSurface.txt` also writes the IL2026 trim warning to stdout:
   delete that first line.
3. For each new node type, check that it is reachable before deciding on a handler. A new type does not
   always mean new syntax: probe each parser class with `Activator.CreateInstance(pt, new object[]{true})`.
   Some nodes have no grammar rule in any parser, some parse only under `TSql180`, and the AI function nodes
   exist only in the Fabric DW grammar (under `TSql180` those functions are plain `FunctionCall`s).
4. Run the full suite, then run `tools/Maxdop.Corpus` on `main` and on the bump against the same local
   `./corpus` and diff the two reports. That is a cleaner comparison than the last green nightly's
   `corpus-report` artifact.
5. Put the new node-type names in the suggested commit message.

## Recipe: a release build fails with NU1903 on `Microsoft.DotNet.ILCompiler`

NativeAOT compiles the runtime into the binary, so NuGet audit flags the compiler pack when the runtime has
an advisory. The ILCompiler version comes from the SDK's bundled runtime
(`BundledNETCoreAppPackageVersion`), not from a package reference, so the fix is a newer SDK:

1. Find an SDK whose bundled runtime is patched in
   https://builds.dotnet.microsoft.com/dotnet/release-metadata/10.0/releases.json. Feature bands stop getting
   SDKs, so the fix may be in the next band (10.0.3xx ended at 10.0.303; the next fix needed 10.0.403).
2. Bump `dotnet` in `mise.toml` and the version in `docs/development.md`. CI generates `global.json` from
   the mise pin, so every OS follows.
3. AOT-publish `linux-x64` locally and check that `obj/project.assets.json` shows the patched ILCompiler.
   Run the full suite too: a feature-band jump can add analyzer warnings.

The musl leg builds in the floating `sdk:10.0-alpine` image, so it can pass while the others fail; that is
this problem, not a flaky run. The nightly `deps` job runs `tools/dotnet-security-check.py` and opens a
`nightly-red` issue when the pin is missing a runtime security release.

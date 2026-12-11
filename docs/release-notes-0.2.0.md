**No formatting changes to existing files.** A file formatted by 0.1.4 comes out of 0.2.0 byte for
byte the same. The one new thing is a comment that tells maxdop to leave a statement alone, which only
changes anything in a file that uses it. That is new behaviour rather than a fix, which is why this is
0.2.0 and not 0.1.5.

## `-- maxdop-ignore`

Until now the only ways to keep maxdop's hands off something were coarse ones. `exclude` costs the
whole file its formatting, and a baseline stops forgiving a file the first time it is edited. Neither
helps with the case that actually comes up: one hand-aligned `INSERT … VALUES` grid or `CASE` ladder
in an otherwise ordinary file.

Put `-- maxdop-ignore` on its own line above the statement:

```sql
-- maxdop-ignore: rate card layout
INSERT INTO dbo.Rates (Code, Rate, Description)
VALUES ('A',  0.10, 'standard'),
       ('BB', 1.25, 'premium');
```

The next statement is left exactly as written, keywords included, and the rest of the file formats as
usual.

- **The next statement only.** Above a `CREATE PROCEDURE` it covers the whole procedure, and above an
  `INSERT` inside one it covers that `INSERT`. There is no start/end block form.
- **Own line only.** `SELECT 1; -- maxdop-ignore` is a comment on that line and does not reach the
  statement after it.
- **Inside a block, the statement moves as a unit.** If the surrounding block is re-indented, the
  ignored statement shifts with it and nothing inside it moves relative to its own first line. An
  aligned grid keeps its columns.
- **Spelling.** `--` or `/* */`, any case, and anything after the name as long as a space or a colon
  separates it, so a reason can go along with it. `maxdop-ignored`, `maxdop-ignore-next` and a comment
  that only mentions the directive are ordinary comments. A directive that fired on a comment merely
  mentioning it would be worse than none, because nothing on screen says the statement below was
  skipped.

The full rules are in [docs/cli.md](https://github.com/pagebrooks/maxdop/blob/main/docs/cli.md).

## ScriptDom 180.154.0

The parser pin moves from 180.140.0 to 180.154.0. The grammar surface grows from 938 to 940 concrete
node types, both of them `ALTER DATABASE … SET AUTOMATIC_TUNING` options:
`AutomaticTuningAdvancedIndexRecommendationsOption` and `AutomaticTuningDropUnusedIndexOption`.

Only the first is reachable from text so far. `ADVANCED_INDEX_RECOMMENDATIONS = ON` parses under the
default grammar (180), so a file using it, which 0.1.4 reported as unparseable and left alone, now
formats, and it comes out the same way the existing `CREATE_INDEX` and `DROP_INDEX` options do. `DROP_UNUSED_INDEX` has a node type but no grammar rule in this ScriptDom yet,
under any `--parser-version`, so a file using it is reported as unparseable and left untouched, as
before.

As with every parser bump, the corpus sweep was run against both pins and came back the same: nothing
refused, nothing crashed, nothing unstable, and no change to where comments land.

## Security

The release binaries are Native AOT, so the .NET runtime is compiled into them. The SDK pin moves from
10.0.403 to 10.0.405, which takes the compiled-in runtime from 10.0.14 to 10.0.16. Two .NET security
releases sit in that gap, 10.0.15 with 16 CVEs and 10.0.16 with 23, and they are listed in
[Microsoft's .NET 10 release notes](https://github.com/dotnet/core/tree/main/release-notes/10.0). We
have not assessed each one for whether maxdop could reach it; a binary that carries its own runtime
should carry a patched one either way.

The VS Code extension's packaging tool `vsce` uses `minimatch` to apply `.vscodeignore`. The override
that forces a fixed `minimatch` moves to 11.0.8 or later, for GHSA-cf2h-pxjq-68xw, GHSA-c859-jr93-m5j4
and GHSA-hqmv-qgp3-jx75. This is build tooling only: `minimatch` does not ship in the VSIX, and the
extension has no runtime npm dependencies.

## Toolchain

- **macOS arm64 builds on macos-15.** GitHub's macos-14 runners stopped accepting jobs in November.
  The binary's minimum macOS is set by the AOT compiler (12.0 in .NET 10), not by the build machine,
  so nothing changes for anyone running it.
- **Test tools.** Stryker.NET 5.2, Microsoft.NET.Test.Sdk 18.12, coverlet 10.1.1 and
  xunit.runner.visualstudio 4.0.2, plus routine bumps to the extension's packaging tools.

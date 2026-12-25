# Changelog

## 0.2.1

No change to formatting for files 0.2.0 already formatted. A file formatted by 0.2.0 comes out
exactly the same, apart from one rare `MERGE` shape described in the release notes.

- Bundles maxdop 0.2.1, which fixes four comment and MERGE bugs:
  - A `CASE` with a comment after a `WHEN` condition and another after its `THEN` value now formats.
    Format used to refuse the file and leave it unchanged.
  - A comment after a `WHEN` condition, or before a derived table's closing parenthesis, stays where
    you wrote it. Formatting the result again no longer moves it a second time.
  - `MERGE … WHEN MATCHED AND EXISTS (…)` now formats. Format used to refuse the file and leave it
    unchanged.
- Build tooling only: `parse5` and `semver`, which the packaging tools depend on, move past two
  security advisories. The extension's own code is unchanged.

## 0.2.0

No change to formatting for existing files. A file formatted by 0.1.4 comes out exactly the same.

- New: put `-- maxdop-ignore` on its own line above a statement and Format leaves that statement
  exactly as you wrote it, while the rest of the file formats as usual. Useful for a hand-aligned
  `INSERT … VALUES` grid or `CASE` ladder. A reason can follow the name:
  `-- maxdop-ignore: rate card layout`.
- Bundles maxdop 0.2.0, which parses with ScriptDom 180.154.0. `ALTER DATABASE … SET
  AUTOMATIC_TUNING (ADVANCED_INDEX_RECOMMENDATIONS = ON)` now parses and formats instead of being
  reported as a parse error.
- The bundled maxdop binary is built with .NET SDK 10.0.405, so the runtime compiled into it is
  10.0.16, which includes the fixes from the 10.0.15 and 10.0.16 security releases.
- Build tooling only: `minimatch`, which packaging uses to apply `.vscodeignore`, is overridden past
  three more security advisories. The extension's own code is unchanged.

## 0.1.4

No change to formatting. A file formatted by 0.1.3 comes out exactly the same.

- Bundles maxdop 0.1.4, which parses with ScriptDom 180.140.0. Under the Fabric DW grammar the
  scalar AI functions can now carry an `ON ERROR` clause, and it comes through formatting untouched.
- The bundled maxdop binary is built with .NET SDK 10.0.403, so the runtime compiled into it is
  10.0.14, which includes the fix for CVE-2026-111497. That SDK is now enforced on every platform:
  the macOS and Windows binaries had been built with whatever newer SDK the build machine already
  had installed, so each platform could carry a different runtime.
- Build tooling only: the duplicate, older `@vscode/vsce` that `ovsx` pulled in is gone, and
  `minimatch` is overridden past a denial-of-service advisory. Both were security advisories against
  packaging dependencies; the extension's own code is unchanged.

## 0.1.3

No change to formatting. A file formatted by 0.1.2 comes out exactly the same.

- A file that cannot be formatted because it does not parse now says so. The status bar shows
  **maxdop: parse error** while that file is open, with the parser's message in the tooltip; clicking
  it opens the **maxdop** output channel. It clears once the file formats, and it never pops up a
  dialog while you are mid-edit.
- New command: **maxdop: Show Output**.
- Now also published to Open VSX, for VSCodium, Cursor and other editors that use it.
- Bundles maxdop 0.1.3.

## 0.1.2

Formatting changes, so expect a one-time diff the first time you save a file that was last formatted
with 0.1.1.

- Built-in function names now take the configured keyword case: `getdate()` becomes `GETDATE()`,
  `len(a)` becomes `LEN(a)`. Only unqualified, undelimited calls are touched — `dbo.MyFunc(...)`,
  `dbo.Len(...)` and `[len](...)` keep the casing you wrote.
- Global variables too: `@@rowcount` becomes `@@ROWCOUNT`. Your own `DECLARE @@MyVar` is left alone —
  that is legal T-SQL and indistinguishable from a system variable to the parser, so the documented
  globals are recognised by name rather than by the `@@` prefix.
- Both follow `keywordCase`, and both can be switched off with `"recaseBuiltInFunctions": false` in
  `.maxdop.json`.
- `WITHIN GROUP` no longer comes out half-cased as `within GROUP`, and now breaks at its own
  parenthesis on a long line, like `OVER`.
- Comment placement improved in six cases: a comment written before the closing parenthesis of a
  windowed call stayed put instead of moving past it.
- Bundles maxdop 0.1.2.

## 0.1.1

No change to formatting. This version exists so the extension keeps step with the maxdop release it
bundles; the binary inside behaves exactly as 0.1.0 did.

- Bundles maxdop 0.1.1.
- Marketplace listing rewritten — clearer on what the extension does, and on the fact that style is
  configured in `.maxdop.json` rather than in editor settings.

## 0.1.0

First public release.

- Formats T-SQL through [maxdop](https://github.com/pagebrooks/maxdop), built on Microsoft's
  `Microsoft.SqlServer.TransactSql.ScriptDom` parser — stored procedures, `GO` batches, custom
  delimiters and SQL Server 2000-era syntax included.
- Every format is verified against the original before it is returned: the output is re-parsed and
  its tokens, tree and comments compared with the input. On any mismatch the file is left exactly as
  it was and the reason goes to the **maxdop** output channel.
- Format on save, format selection, and format on type are all supported.
- Style is read from a `.maxdop.json` at the root of your repository, so a project formats the same
  way for everyone who opens it. There are no editor-level formatting settings.
- The platform binary is bundled in the extension. Nothing is downloaded on first activation.

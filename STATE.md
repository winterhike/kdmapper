# Investigation state

- Task: fork `TheCruZ/kdmapper`, initialize upstream PR #235, and document
  potential Windows 11 26H2 failures without executing the mapper.
- Fork: <https://github.com/winterhike/kdmapper>.
- Local branch: `review/pr-235-26h2`.
- Reviewed PR head: `593a38ba064d8f28423bad4dc7c00a3ac2643086`.
- Base / merge base: `48ac931d87372702a23c6f34ee7b8440787d9fc7`.
- Report: [docs/windows-26h2-pr235-review.md](docs/windows-26h2-pr235-review.md).
- Proven source findings: new fallback descriptor lengths 15/16 and 12/13;
  inherited protection descriptor 20/17; first-match scanner; preflight can
  return its own access denial before loading; build modes exercise different
  resolution paths.
- Windows evidence: Microsoft release information, 26H2 overview, updated
  cross-signed-driver trust announcement, blocklist and HVCI documentation.
- No measured 26H2 offsets, signatures, layouts, or kernel disassembly.
- No mapper, helper, sample, build event, or driver executed. No kernel writes
  or changes to services or security configuration. Not built here.
- Verification: source descriptor census reproduced. Git whitespace, PR
  ancestry, unchanged mapper/source files, exact two-file documentation scope,
  and all 15 report references checked successfully.
- Not verified in-game.

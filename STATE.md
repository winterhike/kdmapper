# Investigation state

- Task: fork `TheCruZ/kdmapper`, initialize upstream PR #235, and document
  potential Windows 11 26H2 failures without executing the mapper.
- Fork: <https://github.com/winterhike/kdmapper>.
- Local branch: `review/pr-235-26h2`.
- Reviewed PR head: `593a38ba064d8f28423bad4dc7c00a3ac2643086`.
- Base / merge base: `48ac931d87372702a23c6f34ee7b8440787d9fc7`.
- Report: [docs/windows-26h2-pr235-review.md](docs/windows-26h2-pr235-review.md).
- Follow-up: [docs/windows-26h2-local-rea.md](docs/windows-26h2-local-rea.md).
- Proven source findings: new fallback descriptor lengths 15/16 and 12/13;
  inherited protection descriptor 20/17; first-match scanner; preflight can
  return its own access denial before loading; build modes exercise different
  resolution paths.
- Windows evidence: Microsoft release information, 26H2 overview, updated
  cross-signed-driver trust announcement, blocklist and HVCI documentation.
- Host registry confirms `DisplayVersion=26H2`, `CurrentBuild=26300`,
  `UBR=9711`; installed component versions differ from the marketing build.
- REA 6.10.1 completed export inventories for kernel/CI/WdFilter (3397/13/0),
  kernel load configuration, and kernel section headers. Public export RVAs
  are measured in the follow-up report; no private security layouts measured.
- Public `ExFreePool` wrapper at kernel RVA `0xB82850` inspected with bounded
  GNU objdump: forwards the pointer with zero tag to `ExFreePoolWithTag`.
  Its masked wrapper pattern has 28 whole-file / 15 `.text` / 1 `POOLCODE`
  matches on the recorded kernel hash. No other build uniqueness claimed.
- Ghidra function request cancelled before completed evidence. REA session
  closed without pending cleanup; 13 evidence records exported to local
  `C:\Users\user\Downloads\yo\windows-26h2-rea-evidence.json`, then reset.
- No mapper, helper, sample, build event, or driver executed. No kernel writes
  or changes to services or security configuration. Not built here.
- Initial review verification: source descriptor census reproduced. Git whitespace, PR
  ancestry, unchanged mapper/source files, exact two-file documentation scope,
  and all 15 report references checked successfully.
- Follow-up verification: local links, all five cited REA evidence IDs,
  13-record evidence bundle, staged whitespace, three-file documentation scope,
  and unchanged mapper source checked successfully.
- Not verified in-game.

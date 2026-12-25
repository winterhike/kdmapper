# Windows 11 26H2: static review of upstream PR #235

Reviewed on 2026-12-25. This review does not establish that the mapper works on
26H2. Two newly added pattern descriptors are internally inconsistent, and
Windows driver-trust enforcement can reject the prerequisite driver before
pattern resolution begins.

Follow-up: [local REA inspection](windows-26h2-local-rea.md) confirms that this
host reports 26H2 build 26300.9711 and records its installed component identities
and a public API wrapper. Statements about missing binary evidence below
describe this initial source-review pass.

## Revisions and scope

| Item | Identity |
| --- | --- |
| Upstream | <https://github.com/TheCruZ/kdmapper> |
| Pull request | <https://github.com/TheCruZ/kdmapper/pull/235> |
| Base / merge base | `48ac931d87372702a23c6f34ee7b8440787d9fc7` |
| Reviewed PR head | `593a38ba064d8f28423bad4dc7c00a3ac2643086` |
| Fork | <https://github.com/winterhike/kdmapper> |
| Review branch | `review/pr-235-26h2` |
| PR's claimed test target | Windows 11 26H2, OS build `26300.9711` |

The PR contains three commits and changes `README.MD` and
`kdmapper/intel_driver.cpp`: 102 insertions and 22 deletions against the base.
It adds five pattern fallbacks, a service-status preflight, and documentation.
The mapper's source and inherited PR changes were left unchanged by this review.

No mapper, symbol helper, sample executable, build event, or driver was run.
No services, code-integrity settings, or kernel memory were modified. The
investigation used source inspection, Git metadata, Microsoft documentation,
and read-only file-version/hash inspection. This initial pass did not establish
the host's OS identity or obtain a PDB pair, kernel dump, disassembly, or runtime
trace. No artifacts from the PR author's test systems were supplied.

## What actually changed in Windows

Microsoft's [release information][release] identifies `26300.9711` as the
2026-10-13 26H2 release, KB5127648. The same page lists `26300.10253`, released
2026-12-11, as the latest 26H2 build at review time. The PR's test claim therefore
does not cover the current servicing level.

Microsoft's [26H2 overview][whats-new] says 24H2, 25H2, and 26H2 share a common
servicing branch, with 26H2 delivered through an enablement package on eligible
devices. A marketing version boundary is consequently a poor proxy for a
particular machine-code layout. Monthly servicing, component versions, and
policy state matter independently.

The overview also documents removal of default trust for cross-signed drivers,
leaving WHCP-signed drivers and an allow list of trusted legacy drivers. The
linked [driver-security announcement][trust] describes staged evaluation and
enforcement, initially delivered through servicing to earlier Windows versions
as well. Its June 2026 editor's note changes the uptime evaluation threshold
from 100 to 250 hours; the 26H2 overview still says 100 hours. This discrepancy
is another reason to record the actual policy state rather than infer it from
an OS label or VM test.

This trust-policy change is relevant to the prerequisite driver's admission.
The signature/trust classification of the embedded driver was not measured in
this session, so this report does not assert that this specific image is
rejected by that policy on every 26H2 installation.

Two additional mechanisms remain relevant:

- Microsoft's [vulnerable-driver blocklist documentation][blocklist] says the
  list is enabled by default on Windows 11 since the 2022 update and is also
  enforced with memory integrity, Smart App Control, or S mode. It is serviced
  over time. This is an existing protection, not a discovery of a new 26H2
  kernel layout.
- Microsoft's [memory-integrity documentation][hvci] says kernel pages become
  executable only after code-integrity validation and executable pages are
  never writable. Finding a private routine does not establish permission to
  modify protected code or execute an unvalidated image.

No public documentation inspected here establishes the PR's claimed specific
instruction changes inside `ntoskrnl.exe` or `ci.dll`. Those remain the PR
author's hypotheses/test claims until matched to exact binary artifacts.

## Source findings

All source references below are pinned to the reviewed PR head. Severity refers
to reliability impact, not a claim that a particular machine has crashed.

### 1. New allocation fallback has inconsistent descriptor lengths

**Proven source fact; high impact when this fallback is reached.**
[The allocation fallback][allocation] contains 15 explicit pattern bytes and a
16-character mask. The source-only descriptor census reproduced these counts.

[The comparator][scanner] advances by the mask length. A C++ string literal also
contains its terminating zero, so this particular discrepancy does not by itself
prove an out-of-bounds read of the pattern. It does make that terminator an
extra required match byte, and the mask's fixed/wildcard positions do not align
with the intended displacement in the literal.

**Likely consequence:** rejection of the intended instruction sequence or an
accidental match with additional unintended constraints. This is conditional:
the fallback executes only if the earlier pattern fails, and this allocator is
used by the independent-pages allocation mode. Default pool-mode success does
not exercise it.

### 2. New page-protection fallback also has inconsistent descriptor lengths

**Proven source fact; high impact when this fallback is reached.**
[The new protection fallback][protection] has 12 explicit bytes and a
13-character mask. Its extra fixed comparison again includes the literal's
terminating zero. The length mismatch is reproducible without a Windows kernel
or any mapper execution; it does not prove that every possible input misses.

The preceding protection descriptor has 20 bytes and a 17-character mask in
both the base and PR. That inconsistency is inherited, not introduced by #235.
The PR does not establish that either branch identifies the intended routine
on the claimed build.

There is a separate inherited failure-propagation issue: the
[mapping caller][mapping] logs a failed protection change and continues toward
the entry-point call. An allocation/mapping success message therefore cannot
establish that the intended section protections were applied.

### 3. A match does not establish target identity or forward compatibility

**Proven source fact; crash/corruption risk is an inference.**
[The scanner][scanner] returns its first match. It does not count matches or
validate instruction boundaries, operand semantics, target identity, or a
callee's ABI. The new free-pages and hash-list fallbacks relax operand bytes;
relaxing those bytes does not prove that every admitted encoding preserves the
same operation or operand roles.

[Relative resolution][relative] reads a signed displacement and adds the
instruction address and length. That arithmetic cannot validate a wrong
instruction anchor. A nonzero computed address is insufficient evidence of a
correct callable routine or data structure.

The PR's statement that the patterns are forward-compatible with future
cumulative updates is not supported by a uniqueness census or matching binary
evidence. Section placement and compiler output are implementation details.

### 4. The service preflight can manufacture the reported denial

**Proven source fact; independent of 26H2 internals.**
[The new preflight][preflight] returns `STATUS_ACCESS_DENIED` when a listed
service reports any state other than `SERVICE_STOPPED`, before calling the
driver-loading path. Pending or paused states also satisfy that condition.

This is the program's own refusal; it is not an observed `NtLoadDriver` denial
or proof that the named service caused a kernel policy decision. Failure to
open the service manager, open a service, or query its status instead permits
execution to continue. The finite service-name list also cannot establish the
absence of other restrictions.

**Likely consequence:** misleading attribution of an access-denied error, or a
preflight refusal before any 26H2 pattern is exercised. This report does not
recommend changing security-service state.

### 5. The load path depends on unchanged private component state

**Proven source dependency; actual 26H2 layout changes are unknown.**
[Load][load] requires several private-state cleanup operations to succeed before
returning success. #235 does not update all of them. Their ordering also occurs
before the payload entry point; the README's description of cleanup as merely
post-map is not a faithful description of this path.

The kernel, Code Integrity, and Defender components need separate identities.
An OS build number alone does not establish the version or layout of every
component. A failed operation can abort loading after earlier operations have
already changed state; returning a failure does not establish a transactional
rollback of those earlier mutations.

This dependency remains a compatibility risk even if all newly added patterns
match. No new layout, RVA, or cleanup signature is asserted in this review.

### 6. PDB configurations do not validate the new pattern branches

**Proven source fact.**
The relevant functions place their pattern logic under `#else` of
`PDB_OFFSETS`; [the project][project] enables that definition for its PDB-offset
configuration. Success in that configuration does not exercise the new pattern
fallbacks.

[The offsets loader][offsets] accepts numeric values from an INI file without
checking an image hash or PDB GUID/age against the running modules. An old file
can therefore parse successfully while describing a different component build.
This is inherited behavior. It is not evidence that the author used stale
offsets during the reported tests.

## Evidence limits and falsifiable checks

The PR body reports successful VM and physical-machine tests, but provides no
attached build-specific kernel images, matching PDB identities, raw resolution
logs, or configuration matrix. Its own PiDDB statement says the third pattern
matched, so that statement does not demonstrate execution of the newly added
fourth fallback. The head's GitHub check-runs endpoint returned zero checks and
the PR reviews endpoint returned an empty array at review time. These facts do
not prove that no testing occurred elsewhere.

Only these host files were inspected for identity during the initial pass;
their association with the host's 26H2 identity was established in the follow-up:

| File | File version | SHA-256 |
| --- | --- | --- |
| `C:\Windows\System32\ntoskrnl.exe` | `10.0.26100.9711` | `4A6AF9A3DBBEB440C4A9FBE8A4D6832EAE751AC3A85860D860B8313A737A2E3A` |
| `C:\Windows\System32\ci.dll` | `10.0.26100.8328` | `1A4A8F7D2ED67F9A055025752854DC82E824877C5FBB52A9DE1F8286766051E5` |

The `26100` file-version prefix is not used to infer the installed marketing
release: shared servicing can retain component version prefixes. The follow-up
verified the local OS reports `26300.9711`; the PR author's binary identities
remain unavailable for comparison.

The following checks would distinguish the hypotheses without running the mapper:

1. Recount each descriptor from the pinned source. A finding of equal explicit
   byte/mask lengths at lines 586 or 703 would refute the respective count
   finding; the observed counts are 15/16 and 12/13. The base has only the
   inherited 20/17 discrepancy at its line 649.
2. With matching kernel/component images and PDBs, perform an
   offline disassembly comparison. Record image hashes, symbol identities,
   sections, match counts, instruction boundaries, and resolved target types.
   Zero or multiple matches, or a target of the wrong kind, refutes a claim of
   unique correct resolution. Finding the expected target once supports only
   that exact image and configuration, not future releases.
3. For an already-recorded load failure, inspect its existing Code Integrity
   event and exact driver identity. An explicit admission-policy rejection
   supports failure before pattern scanning. A recorded successful admission
   of that same image under the same enforced policy refutes admission failure
   as the explanation for that particular attempt. Absence of an event alone
   does not refute it. No such logs were collected here.

No runtime confirmation was performed, in accordance with the request. This
initial source pass measured no `module+RVA` values or signature uniqueness.
The follow-up records public-export RVAs and a bounded public-wrapper check;
it does not validate the PR's private pattern targets. Existing PR descriptors
are linked above rather than presented as verified Windows disassembly.

## Assessment

Treat #235 as an unverified compatibility proposal. The strongest directly
reproduced problems are its two new descriptor inconsistencies. Driver trust,
blocklist enforcement, and memory integrity are independent gates that pattern
changes do not resolve. Broader claims about changed 26H2 private layouts or a
specific crash require matching component artifacts and failure evidence.

Build: not built here. Mapper/runtime tests: not run. Not verified in-game.

[release]: https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information
[whats-new]: https://learn.microsoft.com/en-us/windows/whats-new/whats-new-windows-11-version-26h2
[trust]: https://techcommunity.microsoft.com/blog/windows-itpro-blog/advancing-windows-driver-security-removing-trust-for-the-cross-signed-driver-pro/4504818
[blocklist]: https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules
[hvci]: https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/device-guard-and-credential-guard
[allocation]: https://github.com/TheCruZ/kdmapper/blob/593a38ba064d8f28423bad4dc7c00a3ac2643086/kdmapper/intel_driver.cpp#L557-L606
[protection]: https://github.com/TheCruZ/kdmapper/blob/593a38ba064d8f28423bad4dc7c00a3ac2643086/kdmapper/intel_driver.cpp#L669-L735
[scanner]: https://github.com/TheCruZ/kdmapper/blob/593a38ba064d8f28423bad4dc7c00a3ac2643086/kdmapper/utils.cpp#L86-L99
[relative]: https://github.com/TheCruZ/kdmapper/blob/593a38ba064d8f28423bad4dc7c00a3ac2643086/kdmapper/intel_driver.cpp#L916-L923
[preflight]: https://github.com/TheCruZ/kdmapper/blob/593a38ba064d8f28423bad4dc7c00a3ac2643086/kdmapper/intel_driver.cpp#L136-L164
[load]: https://github.com/TheCruZ/kdmapper/blob/593a38ba064d8f28423bad4dc7c00a3ac2643086/kdmapper/intel_driver.cpp#L188-L243
[mapping]: https://github.com/TheCruZ/kdmapper/blob/593a38ba064d8f28423bad4dc7c00a3ac2643086/kdmapper/kdmapper.cpp#L196-L236
[project]: https://github.com/TheCruZ/kdmapper/blob/593a38ba064d8f28423bad4dc7c00a3ac2643086/kdmapper/kdmapper.vcxproj#L187-L209
[offsets]: https://github.com/TheCruZ/kdmapper/blob/593a38ba064d8f28423bad4dc7c00a3ac2643086/kdmapper/KDSymbolsHandler.cpp#L11-L75

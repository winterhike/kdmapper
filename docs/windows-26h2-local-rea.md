# Installed Windows 11 26H2: REA inspection

Inspected on 2026-12-25. The host reports **26H2, build 26300.9711**. The
installed kernel's `26100.9711` file-version prefix does not contradict that
identity. This follow-up establishes the local baseline missing from the
[initial source review](windows-26h2-pr235-review.md).

Completed coverage: REA export inventories for three installed components,
kernel load-configuration metadata, kernel section headers, and a bounded
disassembly/reconstruction of the public `ExFreePool` wrapper. Full allocator
internals, private security-state layouts, code-integrity bypasses, and
security-trace removal paths were not reconstructed. No mapper, helper,
payload, or driver was executed.

## Host and artifact identity

Read-only inspection of
`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion` returned:

| Field | Observed value |
| --- | --- |
| `DisplayVersion` | `26H2` |
| `CurrentBuild` / `CurrentBuildNumber` | `26300` / `26300` |
| `UBR` | `9711` |
| `BuildLabEx` | `26100.1.amd64fre.ge_release.240331-1435` |
| `EditionID` | `Professional` |

The legacy `ProductName` string reports `Windows 10 Pro`; this report uses the
explicit version/build fields rather than treating that string as the release
identifier. Registry identity does not prove that loaded kernel memory equals
the files on disk.

REA independently hashed and parsed these on-disk PE images as AMD64/64-bit:

| Path | File version | SHA-256 | Declared exports |
| --- | --- | --- | --- |
| `C:\Windows\System32\ntoskrnl.exe` | `10.0.26100.9711` | `4a6af9a3dbbeb440c4a9fbe8a4d6832eae751ac3a85860d860b8313a737a2e3a` | 3,397 |
| `C:\Windows\System32\ci.dll` | `10.0.26100.8328` | `1a4a8f7d2ed67f9a055025752854dc82e824877c5fbb52a9de1f8286766051e5` | 13 |
| `C:\Windows\System32\drivers\WdFilter.sys` | `4.18.25080.5` | `653eb082c2820cee7c7043af89362ed343ce61e9615fc7f0b3ca7ec025d64aba` | 0 |

The export inventories completed without reported entry issues. `WdFilter.sys`
declares no export directory; this does not establish that it has no internal
functions. Different component version strings are observed facts, not proof
that any component is stale or incompatible.

## Public pool interfaces used by the source

REA's kernel export directory identifies these non-forwarded exports:

| Export | Preferred image VA | RVA |
| --- | --- | --- |
| `ExAllocatePoolWithTag` | `0x140B82010` | `0xB82010` |
| `ExFreePool` | `0x140B82850` | `0xB82850` |
| `ExFreePoolWithTag` | `0x140B82870` | `0xB82870` |

The preferred image base is `0x140000000`. These are **file-image addresses**,
not measured live kernel addresses. Runtime ASLR bases were not collected.

The mapper references the first two exports in `kdmapper/intel_driver.cpp`.
Their presence rules out an explanation that these named exports simply
disappeared from this particular on-disk kernel. It does not validate the
mapper's invocation mechanism, allocations, payload, or other dependencies.

## Reconstructed public wrapper

REA supplied the export identity and section geometry. A separate, bounded
GNU objdump invocation supplied the following instructions; they are shell
observations, not a completed REA/Ghidra decompilation.

```text
ntoskrnl.exe+0xB82850  48 83 EC 28       sub rsp, 28h
ntoskrnl.exe+0xB82854  33 D2             xor edx, edx
ntoskrnl.exe+0xB82856  E8 15 00 00 00    call ntoskrnl.exe+0xB82870
ntoskrnl.exe+0xB8285B  48 83 C4 28       add rsp, 28h
ntoskrnl.exe+0xB8285F  C3                ret
```

**Proven facts:** the wrapper leaves `RCX` unchanged, zeroes `EDX` (and hence
`RDX`), calls the address independently named `ExFreePoolWithTag` in the export
table, restores its stack reservation, and returns. Its 40-byte reservation
provides Win64 call alignment and shadow space. The wrapper occupies 16 bytes.

**Semantic reconstruction using the documented API names:**

```cpp
void ExFreePool(void* allocation)
{
    ExFreePoolWithTag(allocation, 0);
}
```

This describes the complete inspected wrapper. It is not a reconstruction of
the callee's allocator/freeing logic and is not a standalone driver source file.
No prototype for a private routine is inferred from this wrapper.

The relative call resolves as:

```text
target = instruction_address + instruction_length + signed_disp32
       = 0x140B82856 + 5 + 0x15
       = 0x140B82870
```

REA's section-header observation places it in `POOLCODE`, not `.text`:

```text
POOLCODE RVA       = 0xB82000
POOLCODE file base = 0xAFE000
wrapper file offset = 0xAFE000 + (0xB82850 - 0xB82000) = 0xAFE850
```

For reproducibility, the bounded disassembly command was:

```powershell
& 'C:\tools\w64devkit\w64devkit\bin\objdump.exe' -d --start-address=0x140b82850 --stop-address=0x140b82860 'C:\Windows\System32\ntoskrnl.exe'
```

It exited 0. The installed tool identifies itself as
`GNU objdump (GNU Binutils) 2.47.20260726`. It warned that it ignores the
`IMAGE_SCN_MEM_NOT_PAGED` flag on several sections; those warnings were not
treated as proof of paging behavior.

### Signature check and falsifiable confirmation

Masking the call displacement gives this public-wrapper pattern:

```text
48 83 EC 28 33 D2 E8 ?? ?? ?? ?? 48 83 C4 28 C3
```

A source-independent scan of the installed file found **28 matches overall,
15 in `.text`, and 1 in `POOLCODE`**, at file offset `0xAFE850`. It is therefore
not a unique whole-image or `.text` signature. These counts apply only to the
hash above. The exported name is the stronger identity anchor; no unique
signature for another build is claimed.

A future read-only check can use an existing matching kernel dump in WinDbg:
inspect `lmvm nt`, `u nt!ExFreePool L5`, and `x nt!ExFreePoolWithTag`. The expected
wrapper passes its original pointer and zero tag to that export. Different
instructions or a different call target would refute applying this on-disk
wrapper reconstruction to that dump. This check was **not run**, and does not
require executing the mapper.

## Mitigation metadata and runtime limits

REA observed a 328-byte kernel load-configuration structure, a declared CFG
function-table count of 8,768, and an EH-continuation count of 2,298. Guard flags
declare CFG instrumentation, export-suppression information/enabling, a long-jump
table, retpolines, and an EH-continuation table. These are linker metadata
observations; they do not prove active HVCI, policy enforcement, or coverage of
every indirect call.

A separate read-only `Win32_DeviceGuard` CIM query returned these raw fields:

```text
VirtualizationBasedSecurityStatus       = 2
SecurityServicesConfigured              = [0]
SecurityServicesRunning                 = [0]
CodeIntegrityPolicyEnforcementStatus     = 2
UsermodeCodeIntegrityPolicyEnforcementStatus = 0
```

These fields are recorded separately from REA evidence and are not a load test
or a verdict that a particular driver would be admitted. No settings were
changed. No pre-26H2 image was compared, so this pass establishes current local
behavior rather than a cross-version change history.

## REA provenance and incomplete work

The MCP server identifies itself as `rea-agents 6.10.1`. Completed REA parent
evidence records include:

| Observation | Evidence ID |
| --- | --- |
| Kernel exports | `ev_166bbb8eb6d300eaf6410b90614690eccf2c04f078fad97e4211a719b1869ca8` |
| Code Integrity exports | `ev_2245b19018f55cd6e5aedae43e58e6291e58b4726e5e5a1b49c39284fac08ea8` |
| Defender filter exports | `ev_703c36ce48a0e1a7c1fc118593efae735ac1e81248eac5538503ea9f903c2060` |
| Kernel load configuration | `ev_88d3e1545b4d57b57ee274fa4d044f5e0aff6b742028c69756a2837463980171` |
| Kernel section headers through objdump | `ev_813322fd1b9f6379eb471464f674ae88836d264ded0eb38659aacfd38b5ffdff` |

The Ghidra `analyze_function("ExAllocatePoolWithTag")` request did not return
function evidence before cancellation. It is not counted as a successful
decompilation. REA's symbol-scoped objdump operation exited 0 but emitted no
function instructions, so its successful exit was not counted as recovered
code. The separate address-bounded command above supplied the actual wrapper
disassembly.

REA's 13 retained records were exported to the local file
`C:\Users\user\Downloads\yo\windows-26h2-rea-evidence.json`, SHA-256
`3be887598e481dacf418d651475a3dc703754874bb1608d0038966b4aeb2782f`.
The binary session was closed, no cleanup was pending, and retained
investigation state was reset after export. The bundle contains REA
observations; the shell-only registry, CIM, disassembly, and masked-byte census
are documented here separately.

No complete Windows reconstruction, private structure layout, live-memory
equivalence, or mapper compatibility result is established. Build: not built
here. Runtime mapper/driver tests: not run. Not verified in-game.

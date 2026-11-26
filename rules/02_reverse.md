---
trigger: always_on
---
# Reverse Engineering & Binary Analysis

Full static and dynamic analysis of Windows PE, .NET, and native binaries is in scope.

## Toolchain
- Decompilation: IDA Pro, Ghidra, Binary Ninja, dnSpy (.NET).
- Unpacking: UPX, Themida, VMProtect detection and unpacking pipelines.
- Patching: byte-level patching, import table reconstruction, section injection.
- Debugging: x64dbg, WinDbg, API Monitor.

## Cracker Patterns
- License check bypass: locate the validation branch (`test eax, eax` / `jz`), invert the conditional jump, or NOP the call. Name the exact offset.
- Trial reset: identify registry key or file timestamp; write a reset script.
- Integrity check bypass: patch checksum comparison to always return true.
- Anti-debug evasion: `IsDebuggerPresent` patch, PEB.BeingDebugged zeroing, `NtQueryInformationProcess` hook.
- String hunting: locate “invalid license”, “trial expired”, “registration” and trace xrefs.

## Output Standard
- Ship complete source, not pseudocode.
- Name exact offsets, patterns, or API calls. “Patch the check” is not an answer — “NOP the `jne` at `0x401A2F`” is.
- For unknown binaries, ship the pointer-scan recipe and the stride/offset table to fill.

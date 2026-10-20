# Frida Scripts — Canonical Patterns for FFXII

Ported from `DQ7R-Screen-Reader\Docs\FridaScripts.md` (or its equivalent location in
`memory/`). Every helper here exists because a custom alternative wasted a session.

**USE the canonical patterns. Do not invent alternatives.** If a custom helper differs
from the documented version, replace it with the documented version before declaring
the script ready.

---

## 1. Module base address — canonical pattern

Injected-script module lookup uses the first entry returned by `Process.enumerateModules`, then its base address. The historical `Module.findBaseAddress` shortcut was absent from the project's injected QuickJS runtime. Reference: the registered probe scripts and the runtime notes below; no probe is executed by reading this guide.

Every script in this project uses `Process.enumerateModules()[0].base`. The first
enumerated module is always the main executable.

---

## 2. RVA + read helpers

Resolve an RVA relative to that verified module base. The documented `safeReadPtr`, `safeReadU32` and `safeReadFloat` helpers catch unreadable-memory exceptions and return null/zero; consumers must distinguish that fallback from a valid observed value. Reference: the registered scripts' RVA/read-helper layer; this section describes a pattern, not a standalone helper implementation.

---

## 3. NativePointer — what does NOT exist

- `NativePointer.toNumber()` does not exist. Use `.toInt32()` or `.toUInt32()`.
- `Module.getExportByName()` does not exist as a static method in injected scripts.
- `setInterval()` / `setTimeout()` do not exist. For periodic work use a Python host.
- `File.read()` does not exist. The `File` class is write-only. Hardcode reference data.
- `Script.bindExitHandler()` is a Node.js host-side API, not available in injected
  scripts.

---

## 4. Hooking a function (Interceptor.attach)

A registered probe resolves its known target RVA and attaches through `Interceptor.attach`. On Windows x64, the first four integer/pointer arguments are in RCX, RDX, R8 and R9. Entry reporting copies only the required bounded facts; leave reporting observes the return without changing it. Retain the interception handle and detach when complete. The former example RVA was illustrative, not a discovered target. Reference: the target-specific registered script and section 9 lifecycle.

---

## 5. Watching a memory location for writes

`MemoryAccessMonitor.enable` watches a specified known address range and reports operation, originating instruction and accessed address through `onAccess`. The former eight-byte example used an illustrative RVA; choose the actual bounded range from target evidence and register the probe before user execution. Reference: section 9 and the script registry.

Use this to find write-sites for known fields (HP, MP, time scale, etc.) without
reading the whole binary.

---

## 6. Reading wide strings

The described `readWide` helper reads UTF-16 code units two bytes apart, stops at a null terminator or a 256-unit default cap and returns an empty result on memory failure. Preserve the cap and distinguish empty text from failure in its consumer. Reference: registered wide-string probes; this is the helper contract, not a pasted function.

Current correction, 2026-10-20: ordinary FFXII text uses the game's custom codec; its separate ex00 strings use a wide format. [CoreServices.md](runtime/CoreServices.md) explains the implemented decoder and bounded reads. Do not treat an arbitrary text pointer as UTF-16 or restart the completed Phase 1 discovery.

---

## 7. send() / recv() to a Python host

For periodic checks, keyboard input, or anything time-based, use a Python host:

A Python probe host attaches to `FFXII_TZA.exe`, reads the registered JavaScript probe, creates the script, installs a message handler and loads it. The host owns timers, keyboard polling and commands posted back to the injected script; injected QuickJS does not own those host facilities. The earlier host was illustrative, not a named production tool. Use the registered target-specific host/script pair and the lifecycle below; execution remains user-run.

`@auto` tag on a probe script means run-once / no Python host required.

---

## 8. Output budget for screen-reader compatibility

The user is blind and uses NVDA. Dumping hundreds of lines via `console.log` /
`send()` crashes the screen reader.

**Rules:**
- Per-call hooks must use file logging for verbose data; console gets a one-line
  summary.
- For ProcessEvent-style high-frequency hooks, console output must be
  O(unique_events), not O(N).
- `logFile(msg)` helper writes to a file; `console.log()` is the budget channel.

The logging helper lazily opens the topic-specific archive log under `FFXII-Decompile/notes`, writes a line and flushes it while containing file errors. Keep verbose evidence in the file and reserve console output for the short budgeted progress channel. Reference: `logFile` in registered probes; the topic log path must identify the actual investigation.

**NEVER write logs to the game's CWD.** Use the absolute path under `FFXII-Decompile\notes\`.

---

## 9. Probe lifecycle

Every probe script starts with:
At startup, each registered probe prints its topic identity and the resolved main-module base. Reference: the probe lifecycle contract in this section.

…and ends with:
After installing the known hooks, print one short topic-specific readiness message indicating that it is waiting for events. Reference: the registered probe's installation path; do not imply a hook succeeded before checking its result.

These two lines are the user's signal that the probe is alive.

---

## 10. Reference

DQ7R's source for these patterns:
`D:\Games\Dev\unreal\dq7-r\DQ7R-Screen-Reader\Docs\FridaScripts.md` (or
`memory/FridaScripts.md`).

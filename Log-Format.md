# Log Format

## Entry format

```
[HH:mm:ss] TAG    | PID: ###### | Exit: CODE                   | ProcessName  [spawned by: ParentName (ParentPID)]  [crash: description | module: faulting.dll | exception: 0xXXXXXXXX]
```

### Fields

| Field | Description |
|-------|-------------|
| `HH:mm:ss` | Time the process exited |
| `TAG` | `CLOSE` for clean exits, `ERROR` for crashes |
| `PID` | Process ID (right-aligned in 6 characters) |
| `Exit` | Exit code in decimal and hex (padded to 24 chars) |
| `ProcessName` | The executable name as reported by WMI |
| `spawned by` | Name and PID of the parent process that launched this one |
| `crash:` | Human-readable crash context — exit code description, faulting module, and Windows exception code pulled from the Event Log |

> **Note:** The `crash:` tag only appears on `ERROR` lines. The `spawned by` tag appears on all lines. If the parent had already exited, it reads `[spawned by: ??? (PID XXXXX - already gone)]`.

---

## Examples

**Clean close:**
```
[14:32:07] CLOSE  | PID:   9812 | Exit: 0 (clean)              | chrome.exe  [spawned by: explorer.exe (9200)]
```

**Access violation crash:**
```
[14:33:41] ERROR  | PID:  11024 | Exit: 3221225477 (0xC0000005) | someapp.exe  [spawned by: explorer.exe (9200)]  [crash: access violation | module: ntdll.dll | exception: 0xC0000005]
```

**Game crash with custom exit code:**
```
[21:04:11] ERROR  | PID: 139076 | Exit: 3489660927 (0xCFFFFFFF) | PathOfExile.exe  [spawned by: steam.exe (8812)]  [crash: game/custom crash code | module: PathOfExile.exe | exception: 0xCFFFFFFF]
```

**Background task crash (identifiable via parent):**
```
[16:10:35] ERROR  | PID:  88828 | Exit: 1 (0x00000001)          | backgroundTask  [spawned by: svchost.exe (1234)]  [crash: generic error]
```

**Session start banner:**
```
============================================================
  ProcessMonitor started  2026-03-25 09:00:00
  PID: 4821  |  Log folder: C:\Users\walli\ProcessMonitorLogs
============================================================
```

**Clean shutdown:**
```
[17:45:00] INFO  | ProcessMonitor stopped.
```

---

## Common exit codes

| Exit code | Hex | Description |
|-----------|-----|-------------|
| `0` | `0x00000000` | Clean exit |
| `1` | `0x00000001` | Generic error |
| `2` | `0x00000002` | File not found |
| `5` | `0x00000005` | Access denied |
| `3221225477` | `0xC0000005` | Access violation — bad memory read/write |
| `3221225496` | `0xC0000017` | No memory |
| `3221225501` | `0xC000001D` | Illegal instruction |
| `3221225614` | `0xC000008E` | Floating-point divide by zero |
| `3221225620` | `0xC0000094` | Integer divide by zero |
| `3221225725` | `0xC00000FD` | Stack overflow |
| `3221225781` | `0xC0000135` | DLL not found |
| `3221225794` | `0xC0000142` | DLL failed to initialize |
| `3221226356` | `0xC0000374` | Heap corruption |
| `3221226505` | `0xC0000409` | Stack buffer overrun |
| `3758096384` | `0xE0434352` | .NET / CLR unhandled exception |
| `3489660927` | `0xCFFFFFFF` | Game/app-defined crash code (e.g. Path of Exile) |

Exit codes in the `0xC000xxxx` range are Windows NTSTATUS codes and almost always mean an unhandled exception or crash. Codes in the `0xE0xxxxxx` range are user/framework-defined (e.g. .NET, game engines).

---

## How crash context is gathered

When a crash is detected, the monitor:

1. Looks up the exit code in a known-codes table to get a plain-English description
2. Waits ~1 second for Windows Error Reporting (WER) to write its event
3. Queries the **Windows Application Event Log** for Event ID 1000 (Application Error) matching the crashed process
4. If found, extracts the **faulting module** (the DLL or EXE that caused the fault) and the **Windows exception code**

This means you can often tell the difference between, for example, a crash in `ntdll.dll` (memory corruption / Windows internals issue) vs a crash in `PhysX.dll` (physics engine) vs the game's own executable.

> **WER data may not always appear.** If the app catches its own crash and exits cleanly with a non-zero code, Windows won't write an Event ID 1000 entry, so only the exit code description will be shown.

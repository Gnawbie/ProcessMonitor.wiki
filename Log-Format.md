# Log Format

## Entry format

```
[HH:mm:ss] TAG    | PID: ###### | Exit: CODE                   | ProcessName  [spawned by: ParentName (ParentPID)]
```

### Fields

| Field | Description |
|-------|-------------|
| `HH:mm:ss` | Time the process exited |
| `TAG` | `CLOSE` for clean exits, `ERROR` for crashes |
| `PID` | Process ID (right-aligned in 6 characters) |
| `Exit` | Exit code in decimal and hex (padded to 24 chars) |
| `ProcessName` | The executable name as reported by WMI |
| `spawned by` | Name and PID of the parent process that launched this process |

> **Note:** If the parent process had already exited before the child, the entry will read `[spawned by: ??? (PID XXXXX - already gone)]`.

---

## Examples

**Clean close:**
```
[14:32:07] CLOSE  | PID:   9812 | Exit: 0 (clean)              | chrome.exe  [spawned by: explorer.exe (9200)]
```

**Crash:**
```
[14:33:41] ERROR  | PID:  11024 | Exit: 3221225477 (0xC0000005) | someapp.exe  [spawned by: explorer.exe (9200)]
```

**Background task crash (now identifiable):**
```
[16:10:35] ERROR  | PID:  88828 | Exit: 1 (0x00000001)           | backgroundTask  [spawned by: svchost.exe (1234)]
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

| Exit code | Hex | Meaning |
|-----------|-----|---------|
| `0` | `0x00000000` | Clean exit |
| `1` | `0x00000001` | Generic error |
| `-1073741819` / `3221225477` | `0xC0000005` | Access violation (crash) |
| `-1073741676` / `3221225620` | `0xC0000094` | Integer divide by zero |
| `-1073741571` / `3221225725` | `0xC00000FD` | Stack overflow |
| `1` | `0x00000001` | Application-defined error |

Exit codes in the `0xC000xxxx` range are Windows kernel/NTSTATUS codes and almost always indicate an unhandled exception or crash.

---

## Identifying backgroundTask and other generic process names

Windows often spawns short-lived workers with generic names like `backgroundTask`, `RuntimeBroker.exe`, or `WerFault.exe`. The `spawned by` field tells you which app or service created them:

| Parent process | What it means |
|----------------|---------------|
| `svchost.exe` | A Windows Service background worker |
| `SearchIndexer.exe` | Windows Search indexing task |
| `RuntimeBroker.exe` | UWP/Store app background task |
| `explorer.exe` | Launched directly by the user or shell |
| `??? (already gone)` | Parent itself crashed before the child exited |

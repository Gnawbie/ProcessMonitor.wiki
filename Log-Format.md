# Log Format

## Entry format

```
[HH:mm:ss] TAG    | PID: ###### | Exit: CODE                   | ProcessName
```

### Fields

| Field | Description |
|-------|-------------|
| `HH:mm:ss` | Time the process exited |
| `TAG` | `CLOSE` for clean exits, `ERROR` for crashes |
| `PID` | Process ID (right-aligned in 6 characters) |
| `Exit` | Exit code in decimal and hex (padded to 24 chars) |
| `ProcessName` | The executable name as reported by WMI |

---

## Examples

**Clean close:**
```
[14:32:07] CLOSE  | PID:   9812 | Exit: 0 (clean)              | chrome.exe
```

**Crash:**
```
[14:33:41] ERROR  | PID:  11024 | Exit: 3221225477 (0xC0000005) | someapp.exe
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
| `3221225477` | `0xC0000005` | Access violation (crash) |
| `3221225620` | `0xC0000094` | Integer divide by zero |
| `3221225725` | `0xC00000FD` | Stack overflow |

Exit codes in the `0xC000xxxx` range are Windows NTSTATUS codes and almost always indicate an unhandled exception or crash.

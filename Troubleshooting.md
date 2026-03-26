# Troubleshooting

## Monitor won't start / no tray icon appears

**1. Script is blocked by Windows**

Right-click `ProcessMonitor.ps1` -> Properties -> tick **Unblock** at the bottom.

Or run in PowerShell:
```powershell
Unblock-File -Path ".\ProcessMonitor.ps1"
```

**2. See the actual error**

Double-click **`Test-RunVisible.bat`** -- runs the script in a visible console so you can read the error.

Or use **`Diagnose-Monitor.bat`** -- unblocks the file and runs it visibly.

---

## Stop-Monitor.bat says "not running" but the tray icon is still there

The stop script searches for the process by command line. Open Task Manager -> Details tab -> find `powershell.exe` -> End task.

---

## Start-Monitor.bat says "already running" but there's no tray icon

A stale PID file is left over. Delete it:

```
%USERPROFILE%\ProcessMonitorLogs\.monitor.pid
```

Then start the monitor again.

---

## Tray icon is there but no logs are being written

Check the log folder exists and is writable:
```
%USERPROFILE%\ProcessMonitorLogs\
```

Also verify WMI is running:
```powershell
Get-Service winmgmt
```
It should show `Running`.

---

## Balloon notifications not appearing

- Check mute is off: right-click tray icon -> **Mute Notifications** should be unchecked
- Windows Focus Assist / Do Not Disturb may be suppressing them

---

## Errors log has too many false positives

Edit the `$SkipNames` array near the top of `ProcessMonitor.ps1` to add processes you want to ignore:

```powershell
$SkipNames = @("System", "Idle", "Registry", "smss.exe", "csrss.exe", "yourapp.exe")
```

# onedrive_uninstall.ps1

Completely removes Microsoft OneDrive from Windows and prevents reinstallation.

## Overview

This script completely removes Microsoft OneDrive from Windows. It stops processes, runs the official uninstaller from multiple paths, removes scheduled tasks, and applies registry policies to prevent reinstallation.

## Purpose

Completely removes Microsoft OneDrive from Windows. Stops processes, runs official uninstaller from multiple paths, removes scheduled tasks, and applies registry policies to prevent reinstallation.

## Prerequisites

- Windows OS
- Administrator privileges

## Configuration

### Required Inputs

None - all paths are auto-detected

## Behavior

1. Stops all OneDrive processes
2. Runs OneDriveSetup.exe /uninstall from multiple locations
3. Removes OneDrive scheduled tasks
4. Applies HKLM GPO to disable OneDrive
5. Removes HKCU Run key entry
6. Applies Explorer policy to hide OneDrive

## Security Notes

- No secrets in logs
- Modifies registry to prevent reinstallation

## Exit Codes

- 0 = Success
- 1 = Failure

## Example Output

```
[ STOP PROCESSES ]
--------------------------------------------------------------
Stopping OneDrive processes...
Processes stopped

[ UNINSTALL ]
--------------------------------------------------------------
Running uninstaller from SysWOW64...
Running uninstaller from System32...
Uninstall commands executed

[ CLEANUP TASKS ]
--------------------------------------------------------------
Removing OneDrive scheduled tasks...
Tasks removed

[ REGISTRY CLEANUP ]
--------------------------------------------------------------
Applying GPO to disable OneDrive...
Removing Run key entry...
Hiding Explorer shortcut...
Registry cleanup completed

[ FINAL STATUS ]
--------------------------------------------------------------
Result : SUCCESS
OneDrive removed - reboot recommended

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

## Version History

- 2024-12-01 v1.0.0 - Initial release - migrated from SuperOps

## Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/onedrive_uninstall.ps1)
- [[Scripts]] - Back to script index

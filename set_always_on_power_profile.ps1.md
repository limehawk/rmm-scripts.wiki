# set_always_on_power_profile.ps1

Creates a custom "Always On - Limehawk" power plan optimized for workstations that should never sleep while on AC power.

## Overview

This script creates and configures a custom power plan named "Always On - Limehawk.io" designed for workstations that require continuous operation. The plan is based on High Performance settings and includes configurable timeouts for display, hard disk, sleep, and hibernation. The script intelligently handles both desktop and laptop systems, automatically detecting battery presence and adjusting hibernation settings accordingly.

## Purpose

Creates a custom "Always On - Limehawk" power plan optimized for workstations that should never sleep while on AC power. If the plan already exists, it will be reused and reconfigured. The plan is based on High Performance settings and includes configurable timeouts for display, hard disk, sleep, and hibernation.

## Prerequisites

- PowerShell 5.1 or later
- Must be run with local Administrator rights
- Network access is not required
- Windows OS with powercfg.exe utility
- High Performance power plan must exist on the system

## Configuration

### Required Inputs

All inputs are hardcoded in the script body:

- `$customPlanName`: Name of the custom power plan (default: "Always On - Limehawk.io")
- `$displayTimeoutAC`: Display timeout on AC power in minutes (0-999, default: 30)
- `$displayTimeoutDC`: Display timeout on battery in minutes (0-999, default: 10)
- `$diskTimeoutAC`: Hard disk timeout on AC power in minutes (0-999, default: 60)
- `$diskTimeoutDC`: Hard disk timeout on battery in minutes (0-999, default: 30)
- `$standbyTimeoutAC`: Sleep timeout on AC power in minutes (0-999, 0=never, default: 0)
- `$standbyTimeoutDC`: Sleep timeout on battery in minutes (0-999, default: 20)
- `$hibernateTimeoutAC`: Hibernate timeout on AC power in minutes (0-999, 0=never, default: 0)
- `$hibernateTimeoutDC`: Hibernate timeout on battery in minutes (0-999, default: 45)

### Settings

**Custom Plan Configuration:**
- Plan Name: Always On - Limehawk.io
- Display Timeout (AC): 30 minutes
- Display Timeout (DC): 10 minutes
- Disk Timeout (AC): 60 minutes
- Disk Timeout (DC): 30 minutes
- Standby Timeout (AC): 0 (Never)
- Standby Timeout (DC): 20 minutes
- Hibernate Timeout (AC): 0 (Never, if battery present)
- Hibernate Timeout (DC): 45 minutes (if battery present)

**Plan Management:**
- If plan exists: Reuses existing plan GUID and reconfigures settings
- If plan does not exist: Creates new plan by duplicating High Performance
- The custom plan is automatically set as the active power plan
- Original power plans are not modified

**Hibernation Behavior:**
- Desktop systems (no battery): Hibernation is fully disabled via `powercfg -h off`
- Laptop systems (battery detected): Hibernation timeouts are configured
- Changes take effect immediately without requiring a reboot

## Behavior

The script performs the following actions in order:

1. Validates all hardcoded timeout values and plan name
2. Verifies script is running with Administrator privileges
3. Reports current host name and previously active power plan
4. Checks if custom power plan already exists by name
5. If plan exists, retrieves its GUID and reports reuse
6. If plan does not exist, duplicates High Performance plan to create it
7. Sets the custom plan as the active power plan
8. Sets AC and DC timeouts for display, hard disk, and sleep
9. Checks for the presence of a system battery via WMI
10. If no battery found (desktop): disables hibernation completely
11. If battery found (laptop): sets hibernation timeouts for AC and DC
12. Reports final success status with new active plan name

### Data Sources & Priority

- **Local System WMI/CIM**: Used to detect the presence of a battery (Win32_Battery class) to determine if hibernation should be disabled or configured with timeouts
- **Windows Power Plans**: Creates or modifies custom plan via powercfg.exe
- **High Performance Plan**: Used as the base template for the custom plan (GUID: 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c)

## Security Notes

- This script must be run from an elevated PowerShell session
- No secrets are handled or logged
- All operations are local to the machine running the script
- No network connections are made
- Creates a new power plan but does not delete existing plans

### Endpoints

Not applicable - this script does not connect to any network endpoints

## Exit Codes

- **0** = Success - custom power plan created/configured and activated
- **1** = Failure - input validation failed or insufficient privileges

## Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
 All required inputs are valid

[ INITIALIZING SCRIPT ]
--------------------------------------------------------------
 Privilege Check          : Administrator
 Host Name                : WKSTN-LIMEHAWK
 Previous Active Plan     : Lenovo Default

[ POWER PLAN SETUP ]
--------------------------------------------------------------
 Custom Plan Name         : Always On - Limehawk.io
 Plan Status              : Already exists (reusing)
 Plan GUID                : a1b2c3d4-e5f6-7890-1234-567890abcdef
 Active Plan              : Always On - Limehawk.io

[ APPLYING POWER SETTINGS ]
--------------------------------------------------------------
 Display Timeout (AC)     : 30 minutes
 Display Timeout (DC)     : 10 minutes
 Disk Timeout (AC)        : 60 minutes
 Disk Timeout (DC)        : 30 minutes
 Standby Timeout (AC)     : 0 (Never)
 Standby Timeout (DC)     : 20 minutes

[ CONFIGURING HIBERNATION ]
--------------------------------------------------------------
 Battery Status           : NOT DETECTED
 Hibernation              : DISABLED

[ FINAL STATUS ]
--------------------------------------------------------------
 Power plan configured successfully
 Active plan is now: Always On - Limehawk.io
 Settings are effective immediately

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

## Version History

- **v2.0.0** (2025-11-19) - Changed to create custom "Always On - Limehawk" plan instead of modifying existing active plan
- **v1.0.0** (2025-09-12) - Initial Style A compliant version for workstation power profile management

## Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/set_always_on_power_profile.ps1)
- [[Scripts]] - Back to script index

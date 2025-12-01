# invoke_reboot_on_uptime.ps1

Forces a system reboot if the current uptime exceeds a specified threshold.

## Overview

This script forces a system reboot if the current uptime exceeds a specified threshold in days. It is designed as a routine maintenance task to ensure system stability and that pending updates are applied.

## Purpose

This script forces a system reboot if the current uptime exceeds a specified threshold in days. It is designed as a routine maintenance task to ensure system stability and that pending updates are applied.

## Prerequisites

- PowerShell 5.1+
- Must be run with local Administrator rights to query CIM and reboot

## Configuration

### Required Inputs

**Max Uptime Days:**
- RMM Name: `$maxuptimedays` (literal text placeholder)
- Env Name: `MAXUPTIMEDAYS`
- Constraints: Integer (1 or greater)
- Default: 7

**Note:** This script is optimized for RMM environments using literal text replacement.

### Data Sources & Priority

1. RMM literal text replacement (`$maxuptimedays`)
2. Environment variable (`MAXUPTIMEDAYS`)
3. Default (7 days)

### Settings

The default maximum uptime is 7 days, overrideable via RMM variable or environment variable.

## Behavior

- Retrieves the system's last boot time to calculate current uptime in days
- Compares the current uptime against the resolved `$MaxUptimeDays` threshold
- If uptime exceeds the threshold, a forceful reboot is initiated
- If not, a successful, non-action taken status is logged

## Security Notes

- The script does not handle secrets or API keys
- The reboot command is forceful (`Restart-Computer -Force`) and will not prompt users to save their work. This is by design for automated execution.

## Exit Codes

- 0 = Success (reboot not required or reboot initiated)
- 1 = Failure (input validation failed or a command failed to execute)

## Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
Max Uptime Days          : 7

[ UPTIME CHECK ]
--------------------------------------------------------------
Last Boot Time           : 2025-09-18T05:00:00
Current Uptime (Days)    : 8
Threshold (Days)         : 7
Reboot Required          : Yes

[ REBOOT ACTION ]
--------------------------------------------------------------
Status                   : Uptime exceeds threshold
Result                   : INITIATING REBOOT

[ FINAL STATUS ]
--------------------------------------------------------------
OPERATION COMPLETED SUCCESSFULLY

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

## Version History

- 2025-09-25 v6.0.0 - FINAL FIX: Reverted conditional logic to robust IF/ELSEIF/ELSE structure to ensure compatibility with PowerShell 5.1 and earlier
- 2025-09-25 v5.0.1 - Revised input resolution to assume RMM performs LITERAL TEXT REPLACEMENT
- 2025-09-25 v5.0.0 - Code simplification using smarter ternary-like assignment and [WMI] accelerator
- 2025-09-25 v4.0.0 - FINAL FIX: Eliminated the 'param()' keyword entirely to satisfy RMM environment
- 2025-09-25 v3.0.0 - Massive simplification: Removed complex helper functions
- 2025-09-25 v2.0.3 - Encapsulated main logic in a function to isolate param() from large header block
- 2025-09-25 v2.0.2 - Corrected $env:$EnvName syntax
- 2025-09-25 v2.0.1 - Fixed 'param' positioning for PowerShell parser compatibility
- 2025-09-25 v2.0.0 - Adopted Limehawk Style A, implemented RMM-aware input resolution
- 2025-09-05 v1.0.1 - Added ASCII block to highlight config options
- 2025-09-05 v1.0.0 - Initial script creation

## Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/invoke_reboot_on_uptime.ps1)
- [[Scripts]] - Back to script index

# sentinelone_start_services.ps1

Checks the status of all SentinelOne services on Windows systems and ensures they are running.

## Overview

Checks the status of all SentinelOne services on Windows systems and ensures they are running. Enables disabled services and starts stopped services. Useful for troubleshooting SentinelOne agent issues where services may have been stopped or disabled.

## Purpose

This script validates the operational status of all SentinelOne Windows services and takes corrective action when services are stopped or disabled. It automatically enables and starts any services that are not running, making it ideal for troubleshooting agent connectivity issues.

## Prerequisites

- Windows PowerShell 5.1 or PowerShell 7+
- Administrator privileges (required for service management)
- SentinelOne agent must be installed
- No modules required

## Configuration

### Required Inputs

No inputs required. The script automatically checks these SentinelOne services:
- LogProcessorService
- SentinelAgent
- SentinelHelperService
- SentinelStaticEngine

### Settings

- Service startup type: Set to Automatic if currently Disabled
- Service action: Start service if currently Stopped
- No action taken if service is already Running

## Behavior

1. Validates Administrator privileges
2. Checks status of each SentinelOne service
3. Displays current status and start type for each service
4. Enables service (sets to Automatic) if disabled
5. Starts service if stopped
6. Reports final status for all services

## Security Notes

- No secrets logged or displayed
- Requires elevation (will fail if not admin)
- Service changes are permanent until manually reversed

## Exit Codes

- 0: Success - Services checked and started as needed
- 1: Failure - Error occurred or insufficient privileges

## Example Output

```
[ SETUP ]
--------------------------------------------------------------
Script started : 2025-11-02 10:45:30
Administrator  : Yes

[ SERVICE STATUS CHECK ]
--------------------------------------------------------------

Service : LogProcessorService
Display : SentinelOne Log Processor Service
Status  : Stopped
Startup : Automatic
Action  : Starting service...
Result  : Service started successfully

Service : SentinelAgent
Display : SentinelOne Endpoint Protection Agent
Status  : Running
Startup : Automatic
Action  : No action required

Service : SentinelHelperService
Display : SentinelOne Helper Service
Status  : Stopped
Startup : Disabled
Action  : Enabling service and starting...
Result  : Service enabled and started

Service : SentinelStaticEngine
Display : SentinelOne Static Engine
Status  : Running
Startup : Automatic
Action  : No action required

[ FINAL STATUS ]
--------------------------------------------------------------
Total services checked : 4
Services started       : 2
Services already running : 2
All services running   : Yes

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
Script completed successfully
Exit code : 0
```

## Version History

- 2025-11-02 v1.0.0 - Initial migration from SuperOps

## Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/sentinelone_start_services.ps1)
- [[Scripts]] - Back to script index

# Script Documentation

This page consolidates all RMM script documentation in one location. Each script is designed for unattended execution in RMM environments and follows standardized configuration and output patterns.

## Table of Contents

### Docker & Container Management
- [dokploy_deploy_running_apps.sh](#dokploy_deploy_running_appssh)
- [dokploy_orphaned_volumes_cleanup.sh](#dokploy_orphaned_volumes_cleanupsh)
- [ubuntu_debian_update_verbose.sh](#ubuntu_debian_update_verbosesh)

### System Administration
- [analyze-directory-size.ps1](#analyze-directory-sizeps1)
- [bitlocker-enable-superops.ps1](#bitlocker_enable_superopsps1)
- [cleanup_directory.ps1](#cleanup_directoryps1)
- [invoke-reboot-on-uptime.ps1](#invoke_reboot_on_uptimeps1)
- [limehawk-admin-profile-branding.ps1](#limehawk_admin_profile_brandingps1)
- [print_queue_reset.ps1](#print_queue_resetps1)
- [windows-dism-sfc-chkdsk-maintenance.ps1](#windows_dism_sfc_chkdsk_maintenanceps1)
- [windows11_compatibility_checker.ps1](#windows11_compatibility_checkerps1)

### Installation & Updates
- [install-msi-from-url-minimal.ps1](#install_msi_from_url_minimalps1)
- [winget-installer.ps1](#winget_installerps1)

### Device Management
- [rename-client-useruuid-autoname.ps1](#rename_client_useruuidautonameps1)
- [rename-client-useruuid-manualname.ps1](#rename_client_useruuidmanualnameps1)
- [hardware-report.ps1](#hardware_reportps1)
- [workstation-info-display.ps1](#workstation_info_displayps1)

### Monitoring & Reporting
- [speedtest-to-superops.ps1](#speedtest_to_superopsps1)
- [windows-product-key-to-superops.ps1](#windows_product_key_to_superopsps1)

### RMM Agent Management
- [superops-agent-install.ps1](#superops_agent_installps1) - Install SuperOps agent on Windows
- [superops-agent-install-macos.sh](#superops_agent_install_macossh) - Install SuperOps agent on macOS
- [superops-agent-reinstall-macos.sh](#superops_agent_reinstall_macossh) - Reinstall SuperOps agent on macOS
- [superops-agent-uninstall-linux.sh](#superops_agent_uninstall_linuxsh) - Uninstall SuperOps agent on Linux
- [superops-agent-uninstall-macos.sh](#superops_agent_uninstall_macossh) - Uninstall SuperOps agent on macOS
- [superops-agent-uninstall-windows-legacy.ps1](#superops_agent_uninstall_windows_legacyps1) - Uninstall SuperOps agent on Windows (legacy WMI-based)
- [superops-agent-uninstall-windows.ps1](#superops_agent_uninstall_windowsps1) - Uninstall SuperOps agent on Windows (modern)
- [superops-agent-uninstaller.ps1](#superops_agent_uninstallerps1) - Uninstall SuperOps agent on Windows (legacy GUID-based)
- [superops-service-restart.ps1](#superops_service_restartps1) - Restart SuperOps services on Windows
- [superops-tray-icon-always-show.ps1](#superops_tray_icon_always_showps1) - Show SuperOps tray icon on Windows
- [superops_agent_uninstall_macos_alt_path.sh](#superops_agent_uninstall_macos_alt_pathsh) - Uninstall SuperOps agent on macOS from an alternate path

### Security & Antivirus
- [antivirus_status.ps1](#antivirus_statusps1)
- [antivirus_uninstall.ps1](#antivirus_uninstallps1)
- [emsisoft_install_via_url.ps1](#emsisoft_install_via_urlps1)
- [eset_cleanup.ps1](#eset_cleanupps1)
- [sentinelone_install_silent.ps1](#sentinelone_install_silentps1)
- [sentinelone_start_services.ps1](#sentinelone_start_servicesps1)
- [sentinelone_uninstall_linux.sh](#sentinelone_uninstall_linuxsh)
- [huntress_install_macos.sh](#huntress_install_macossh)

---

## Docker & Container Management

### dokploy_deploy_running_apps.sh

#### Overview

Automatically fetches all Dokploy applications and triggers deployments for running applications while skipping idle ones. Uses the Dokploy API to retrieve application status and initiate deployments with proper error handling.

#### Purpose

Automates the deployment process for all running Dokploy applications. Fetches application metadata via the Dokploy API, checks each app's status, and triggers deployments only for apps that are currently running. Idle applications are skipped to prevent unnecessary resource usage and deployment conflicts.

#### Prerequisites

- curl installed
- Network connectivity to Dokploy domain
- Valid Dokploy API token with deployment permissions
- Dokploy domain properly configured

#### Configuration

##### Required Inputs

- **DOKPLOY_DOMAIN**: Your Dokploy domain (e.g., "app.dokploy.com")
- **API_TOKEN**: API token from Dokploy profile settings

#### Behavior

1. Fetches all application IDs from Dokploy via API
2. Iterates through each application ID
3. Retrieves application info including status, name, and project
4. Skips applications with "idle" status
5. Triggers deployment for applications with "running" status
6. Displays progress and results for each application
7. Adds 2-second delay between deployments to avoid API rate limits

#### Security Notes

- API token must be kept secure and not committed to version control
- Replace API_TOKEN placeholder before running
- API calls use HTTPS for encrypted communication
- No sensitive data logged to console

#### Exit Codes

- 0: Success (all deployments processed)
- 1: Failure (error occurred during execution)

#### Example Output

```
➡️  Fetching all application IDs...
✅ Found all applications. Starting status check...
------------------------------------------------
Fetching info for app: abc123def456
🟡 Skipping 'idle' app: Project: MyProject, App: MyApp (ID: abc123def456)
------------------------------------------------
Fetching info for app: xyz789ghi012
🚀 Triggering deployment for 'running' app (running): Project: WebApp, App: Frontend (ID: xyz789ghi012)
✔️  Deployment triggered for WebApp - Frontend.
------------------------------------------------
🎉 All deployments have been processed!
```

#### Version History

- **v1.0.0** (2024-11-18): Initial release with Limehawk Style A formatting

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/dokploy_deploy_running_apps.sh)

---

### dokploy_orphaned_volumes_cleanup.sh

#### Overview

Identifies and removes orphaned Docker volumes by scanning all containers and Docker Swarm services for volume usage. Provides detailed volume information and optional automatic cleanup with configurable safe mode operation.

#### Purpose

Scans Docker containers and Swarm services to identify volumes that are not currently mounted or in use. Provides detailed information about orphaned volumes including size, creation date, and mount point. Can optionally remove orphaned volumes automatically to free up disk space.

#### Prerequisites

- Docker installed and running
- Root/sudo access for volume inspection and removal
- Docker Swarm (optional, script works without it)

#### Configuration

##### Required Inputs

- **AUTO_REMOVE**: Set to true to automatically remove orphaned volumes, false for safe mode (list only)

#### Behavior

1. Scans all Docker containers (running and stopped) for volume mounts
2. Scans all Docker Swarm services for volume usage
3. Compares all system volumes against used volumes
4. Displays detailed information for each orphaned volume
5. Optionally removes orphaned volumes if AUTO_REMOVE is true

#### Security Notes

- No secrets exposed in output
- Requires privileged access to Docker daemon
- Volume data is permanently deleted when removed

#### Exit Codes

- 0: Success
- 1: Failure (error occurred)

#### Example Output

```
===================================
Dokploy Orphaned Volumes Finder
===================================

Step 1: Scanning containers for volume usage...
  ✓ Scanned 15 containers

Step 2: Scanning Docker Swarm services for volume usage...
  ✓ Scanned 3 Swarm services

Step 3: Getting all volumes on system...
  ✓ Found 20 total volumes
  ✓ Found 18 volumes in use

Step 4: Identifying orphaned volumes...

Found 2 orphaned volume(s):

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Volume: old_app_data
  Created: 2024-10-15 14:23:45
  Driver: local
  Size: 2.3G
  Path: /var/lib/docker/volumes/old_app_data/_data
  Status: ⚠️  NOT USED by any container or service
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

===================================

Removing 2 orphaned volumes...
Done!
```

#### Version History

- **v1.0.0** (2024-11-18): Initial release with Limehawk Style A formatting

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/dokploy_orphaned_volumes_cleanup.sh)

---

### ubuntu_debian_update_verbose.sh

#### Overview

Automated system update script for Ubuntu/Debian systems with verbose output, color-coded status messages, and configurable update options. Handles package updates, cleanup, and reboot detection with clear success/failure reporting.

#### Purpose

Automates system package updates for Ubuntu/Debian systems with verbose output and error handling. Updates package lists, upgrades installed packages, removes unused dependencies, and cleans package cache. Provides color-coded status messages and reboot detection.

#### Prerequisites

- Root/sudo access required
- Ubuntu or Debian-based Linux distribution
- Network connectivity to package repositories
- apt package manager

#### Configuration

##### Required Inputs

- **ENSURE_APT_UTILS**: Install apt-utils if missing (recommended: true)
- **ENABLE_FULL_UPGRADE**: Use dist-upgrade instead of upgrade (default: false)
- **ENABLE_AUTOREMOVE**: Remove unused packages after upgrade (default: true)
- **ENABLE_CACHE_CLEAN**: Clean apt cache to free disk space (default: true)
- **ENABLE_COLOR_OUTPUT**: Use colored terminal output (default: true)

#### Behavior

1. Updates package lists from repositories
2. Ensures apt-utils is installed for proper configuration
3. Upgrades all system packages (or performs dist-upgrade if enabled)
4. Removes unused packages and dependencies if enabled
5. Cleans apt cache if enabled
6. Checks if system reboot is required and notifies user

#### Security Notes

- No secrets exposed in output
- Uses DEBIAN_FRONTEND=noninteractive to prevent interactive prompts
- Runs with elevated privileges (sudo required)

#### Exit Codes

- 0: Success (all updates completed)
- Non-zero: Failure (error occurred during execution)

#### Example Output

```
=== Starting System Update ===

--- Starting: Updating package lists ---
Hit:1 http://archive.ubuntu.com/ubuntu jammy InRelease
+++ Success: Updating package lists +++

--- apt-utils already installed ---

--- Starting: Upgrading all system packages ---
Reading package lists...
Building dependency tree...
+++ Success: Upgrading all system packages +++

--- Starting: Removing unused packages ---
+++ Success: Removing unused packages +++

--- Starting: Cleaning up apt cache ---
+++ Success: Cleaning up apt cache +++

=== All System Update Tasks Complete ===

*** System reboot required ***
```

#### Version History

- **v1.0.0** (2024-11-18): Updated with Limehawk Style A formatting

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/ubuntu_debian_update_verbose.sh)

---

### antivirus_status.ps1

#### Overview

Checks for the presence and active status of third-party antivirus software on
the system, excluding Windows/Microsoft Defender. Reports the active product
name and boolean state to SuperOps custom fields for monitoring.

#### Purpose

Checks for the presence and active status of third-party antivirus software on
the system, excluding Windows/Microsoft Defender. Reports the active product
name and boolean state to SuperOps custom fields for monitoring.

#### Prerequisites

- PowerShell 5.1 or later.
- Access to root\SecurityCenter2 namespace (requires local admin or equivalent).
- SuperOps module available via $SuperOpsModule variable (provided by RMM).

#### Configuration

##### Required Inputs

- $SuperOpsModule: Path to SuperOps module (injected by RMM; validated as non-empty string).

##### Settings

- None configurable; all logic is fixed for third-party AV detection.

#### Behavior

- Queries installed AV products and checks enabled state via productState bitmask.
- Falls back to registry detection if WMI/CIM fails.
- Ignores Windows Defender entries.
- Outputs third-party AV name (or detection message) and state (TRUE/FALSE).
- Separately confirms Windows Defender status in console output.
- Pushes results to SuperOps custom fields: "Active Antivirus" (string) and
  "Active Antivirus State" (TRUE/FALSE for radio buttons).
- On error, defaults state to FALSE and reports detection error.

#### Security Notes

- No secrets (API keys, passwords) are used or logged.
- Queries only local system data; no network calls.

#### Endpoints

- N/A

#### Exit Codes

- 0 success
- 1 failure

#### Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
SuperOpsModule : C:\Program Files\SuperOps\Modules\SuperOps.psm1

[ OPERATION ]
--------------------------------------------------------------
Querying AntiVirusProduct...
Checking Windows Defender...

[ RESULT ]
--------------------------------------------------------------------------------
Active Antivirus : No Active Third-Party Antivirus Detected
Active Antivirus State : FALSE
Windows Defender Enabled : True

[ FINAL STATUS ]
--------------------------------------------------------------------------------
Third-party AV check completed successfully.

[ SCRIPT COMPLETED ]
--------------------------------------------------------------------------------
```

#### Version History

- **v1.2.0** (2025-10-28) Added registry fallback, WMI service checks, and better error handling
                  for SecurityCenter2 provider failures.
- **v1.1.0** (2025-10-28) Improved AV detection with better productState logic, OS type
                  checking, enhanced Defender filtering, and comprehensive logging.
- **v1.0.0** (2025-10-27) Initial version with third-party AV focus and SuperOps integration.

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/antivirus_status.ps1)

---

### antivirus_uninstall.ps1

#### Overview

Detects and uninstalls common third-party antivirus software from Windows systems including McAfee, Sophos, and Microsoft Security Essentials. This script is designed for scenarios where existing AV must be removed before deploying a new endpoint protection solution.

#### Purpose

Removes third-party antivirus software to prepare systems for new security solution deployment. Handles multiple AV vendors with comprehensive cleanup including services, processes, and files.

#### Prerequisites

- PowerShell 5.1 or later
- Administrator privileges (required for software uninstallation)
- No modules required

#### Configuration

**Hardcoded Inputs:**
- McAfee products to target (array of product names)
- Sophos products to target (array of product names)
- Sophos services to stop (array of service names)
- Microsoft Security Essentials installation path

#### Behavior

- Detects McAfee software using Get-Package
- Uninstalls all detected McAfee components
- Stops Sophos services before uninstallation
- Uninstalls all detected Sophos components
- Removes Microsoft Security Essentials if found
- Reports final status for all operations

#### Security Notes

- No secrets logged or displayed
- Requires elevation (will fail if not admin)
- Some antivirus may require tamper protection to be disabled first
- A reboot may be required after uninstallation

#### Exit Codes

- 0: Success - All detected antivirus software uninstalled
- 1: Failure - Error during uninstallation process

#### Version History

- **v1.0.0** (2025-11-02): Initial migration from SuperOps

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/antivirus_uninstall.ps1)

---

### emsisoft_install_via_url.ps1

#### Overview

Downloads and installs Emsisoft Anti-Malware from a specified URL. This script is designed for deployments where the Emsisoft installer is hosted on a web server or cloud storage.

#### Purpose

Automates Emsisoft deployment from custom download locations. Useful for organizations hosting their own installer packages.

#### Prerequisites

- PowerShell 5.1 or later
- Internet connectivity to download URL
- Administrator privileges recommended (for installation)
- Sufficient disk space for installer download

#### Configuration

**Required Inputs (Hardcoded):**
- **$installerUrl**: Full URL to Emsisoft installer executable (must be HTTPS and .exe)
- **$downloadPath**: Local directory to download installer to (default: $env:TEMP)

#### Behavior

- Validates URL format and download path
- Downloads installer from specified URL
- Verifies download completed successfully
- Executes the installer
- Reports final status

#### Security Notes

- No secrets logged or displayed
- Ensure download URL is from trusted source only
- Downloaded file is executed immediately - validate URL before use
- Consider using HTTPS URLs for secure downloads

#### Exit Codes

- 0: Success - Installer downloaded and executed
- 1: Failure - Error during download or execution

#### Version History

- **v1.0.0** (2025-11-02): Initial migration from SuperOps

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/emsisoft_install_via_url.ps1)

---

### eset_cleanup.ps1

#### Overview

Performs a complete cleanup of ESET antivirus software from Windows systems. This script removes services, processes, files, registry entries, and scheduled tasks left behind after ESET uninstallation.

#### Purpose

Provides thorough ESET removal when standard uninstall fails or leaves remnants. Essential for clean AV migrations.

#### Prerequisites

- PowerShell 5.1 or later
- Administrator privileges (required)
- No modules required

#### Configuration

**Hardcoded Inputs:**
- ESET installation folders to remove (array of paths)
- ESET registry paths to remove (array of registry keys)
- Services pattern: *ESET*
- Processes pattern: *egui*, *ekrn*

#### Behavior

- Stops and removes all ESET services
- Terminates active ESET processes
- Removes ESET installation folders
- Removes ESET registry keys
- Removes ESET scheduled tasks
- Reports comprehensive cleanup status

#### Security Notes

- No secrets logged or displayed
- Requires elevation
- Forcefully terminates processes (may lose unsaved ESET settings)
- Registry modifications are permanent

#### Exit Codes

- 0: Success - ESET cleanup completed
- 1: Failure - Error during cleanup or insufficient privileges

#### Version History

- **v1.0.0** (2025-11-02): Initial migration from SuperOps

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/eset_cleanup.ps1)

---

### sentinelone_install_silent.ps1

#### Overview

Installs SentinelOne agent silently on Windows systems using the MSI installer package. Requires a valid SentinelOne site token for agent registration with the management console.

#### Purpose

Automates SentinelOne agent deployment for mass rollout via RMM platforms. Handles silent installation with site registration.

#### Prerequisites

- PowerShell 5.1 or later
- Administrator privileges (required for agent installation)
- SentinelOne MSI installer downloaded locally
- Valid site token from SentinelOne console
- No modules required

#### Configuration

**Required Inputs (Hardcoded):**
- **$installerPath**: Full path to SentinelOne MSI installer
- **$siteToken**: SentinelOne site token for agent registration (from console > Sentinels > Site Token)

#### Behavior

- Validates inputs (installer path exists, token provided)
- Validates installer is MSI format
- Executes silent installation with site token
- Monitors installation exit code
- Reports installation status

#### Security Notes

- Site token is logged but not displayed
- Installer must be from trusted source only
- Agent establishes outbound connection to SentinelOne cloud
- No secrets displayed in console output

#### Exit Codes

- 0: Success - SentinelOne installed successfully
- 1: Failure - Installation failed or validation error

#### Version History

- **v1.0.0** (2025-11-02): Initial migration from SuperOps

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/sentinelone_install_silent.ps1)

---

### sentinelone_start_services.ps1

#### Overview

Checks the status of all SentinelOne services on Windows systems and ensures they are running. Enables disabled services and starts stopped services.

#### Purpose

Troubleshoots SentinelOne agent issues by ensuring all services are properly configured and running. Useful for resolving agent connectivity problems.

#### Prerequisites

- PowerShell 5.1 or later
- Administrator privileges (required for service management)
- SentinelOne agent must be installed
- No modules required

#### Configuration

**Hardcoded Inputs:**
- SentinelOne services to check (array): LogProcessorService, SentinelAgent, SentinelHelperService, SentinelStaticEngine

#### Behavior

- Checks status of each SentinelOne service
- Displays current status and start type for each service
- Enables service (sets to Automatic) if disabled
- Starts service if stopped
- Reports final status for all services

#### Security Notes

- No secrets logged or displayed
- Requires elevation
- Service changes are permanent until manually reversed

#### Exit Codes

- 0: Success - Services checked and started as needed
- 1: Failure - Error occurred or insufficient privileges

#### Version History

- **v1.0.0** (2025-11-02): Initial migration from SuperOps

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/sentinelone_start_services.ps1)

---

### sentinelone_uninstall_linux.sh

#### Overview

Uninstalls SentinelOne agent from Linux/macOS systems using the sentinelctl command.

#### Purpose

Provides clean SentinelOne agent removal on Linux and macOS systems. Uses the official vendor command-line tool.

#### Prerequisites

- Bash shell
- Linux or macOS operating system
- Root/sudo privileges
- SentinelOne agent installed with sentinelctl

#### Configuration

**No hardcoded inputs** - Script uses sentinelctl command which must be in system PATH.

#### Behavior

- Validates running as root
- Checks if sentinelctl command exists
- Executes agent uninstall via sentinelctl
- Reports completion status

#### Security Notes

- No secrets logged
- Requires root/sudo privileges
- Uses official vendor uninstall method

#### Exit Codes

- 0: Success - Agent uninstalled
- 1: Failure - Missing privileges, command not found, or uninstall failed

#### Version History

- **v1.0.0** (2025-11-02): Initial migration from SuperOps

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/sentinelone_uninstall_linux.sh)

---

### huntress_install_macos.sh

#### Overview

Official Huntress Labs installer for macOS systems. Downloads and installs the Huntress agent with account and organization key authentication.

#### Purpose

Automates Huntress agent deployment on macOS endpoints. Supports RMM integration with account and organization key parameters.

#### Prerequisites

- Zsh shell (macOS default)
- macOS operating system
- Root/sudo privileges
- Internet access to huntress.io
- Valid Huntress account key and organization key

#### Configuration

**Hardcoded Inputs:**
- **defaultAccountKey**: Huntress account secret key (from portal)
- **defaultOrgKey**: Organization key for agent grouping
- **rmm**: RMM platform name (default: "Superops.ai")
- **install_system_extension**: Enable system extension install (default: false)

**Runtime Parameters (Optional):**
- `--account_key=<key>`: Override default account key
- `--organization_key=<key>`: Override default org key

#### Behavior

- Validates account and organization keys
- Downloads Huntress installer from official source
- Executes installer with provided credentials
- Optional system extension installation (requires MDM pre-configuration)
- Logs all operations to /tmp/HuntressInstaller.log

#### Security Notes

- Licensed under BSD 3-Clause License (Huntress Labs, Inc.)
- Account key is partially masked in logs
- Uses official Huntress download endpoint
- Requires root privileges

#### Exit Codes

- 0: Success - Agent installed
- 1: Failure - Invalid keys, download failed, or installation error
- 2: Invalid command-line options

#### Version History

- **v1.0** (2024): Official Huntress installer script

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/huntress_install_macos.sh)
- [Huntress macOS Installation Guide](https://support.huntress.io/hc/en-us/articles/10742964620435)

---

## System Administration

### analyze-directory-size.ps1

#### Overview

Runs a command-line disk usage analysis on a specified directory using gdu (Go Disk Usage analyzer). This script is designed for unattended RMM execution and downloads the gdu utility from GitHub releases if not already present, executes it against the target path in non-interactive mode, and returns text or JSON output.

#### Purpose

This script enables automated disk usage analysis in RMM environments without requiring pre-installed tools. It provides a reliable way to analyze directory sizes with timeout protection and multiple output format options.

#### Prerequisites

- PowerShell 5.1 or later
- Internet access to reach github.com for initial download
- Write permissions to the cache directory

#### Configuration

##### Required Inputs

All inputs are hardcoded within the script body:

- **ScanPath**: The target directory to scan (e.g., `C:\Users`)
- **ScanDepth**: Number of levels deep to report sizes (controls top N items shown)
- **ScanTimeout**: Maximum seconds to allow for the scan operation (0 = no timeout)
- **OutputFormat**: Output format - 'text' or 'json'
- **GduVersion**: The GitHub release version to download
- **GduDownloadUrl**: Direct download URL for the gdu Windows executable zip
- **GduCacheDir**: Local directory to cache the gdu executable (uses `$env:TEMP` for automatic cleanup)
- **CleanupAfterRun**: Whether to delete the gdu cache directory after execution (`$true` or `$false`)

##### Settings

- Downloads and extracts gdu to a cache directory if not present
- No package manager dependencies (winget, chocolatey, etc.)
- Includes timeout protection for long-running scans
- Supports multiple output formats (text or JSON)
- Optional cleanup of downloaded files after completion

#### Behavior

- This script is all-or-nothing. If any step fails (e.g., download, extract, or scan), the script will stop and report an error
- The gdu executable is cached locally to avoid repeated downloads
- If CleanupAfterRun is true, all cached files are deleted after execution
- Uses `$env:TEMP` for cache location, allowing automatic OS cleanup of leftover files

#### Security Notes

- No secrets are printed to the console
- Downloads from official GitHub releases
- Consider verifying SHA256 checksums in production environments

#### Endpoints

- github.com (for gdu releases)

#### Exit Codes

- 0: Success
- 1: Failure

#### Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
ScanPath        : C:\Users
ScanDepth       : 1
ScanTimeout     : 600 seconds
OutputFormat    : text
GduVersion      : v5.31.0
GduCacheDir     : C:\Users\...\AppData\Local\Temp\gdu_rmm_cache
CleanupAfterRun : True

[ OPERATION ]
--------------------------------------------------------------
Checking cache directory: C:\Users\...\AppData\Local\Temp\gdu_rmm_cache
Cache directory does not exist. Creating...
Cache directory created.
Checking for gdu executable...
gdu executable not found. Downloading from GitHub...
Downloading: https://github.com/dundee/gdu/releases/download/v5.31.0/gdu_windows_amd64.exe.zip
Download complete.
Extracting archive...
Extraction complete.
gdu installation complete.
Preparing to execute gdu scan...
Executing: gdu.exe -n -p -c -a -t 50 C:\Users
Timeout protection enabled: 600 seconds
Scan finished successfully.

[ RESULT ]
--------------------------------------------------------------
Status : Success

[ FINAL STATUS ]
--------------------------------------------------------------
Directory scan complete. Output:
[Scan results displayed here]

[ CLEANUP ]
--------------------------------------------------------------
Cleaning up gdu cache directory...
Cleanup complete. Cache directory removed.

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v2.0.0** (2025-10-30): Complete rewrite using direct gdu download with no package manager dependencies

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/analyze-directory-size.ps1)

---

### bitlocker_enable_superops.ps1

#### Overview

This script enables BitLocker on the OS drive (C:) using a TPM protector and a Recovery Password protector. It ensures protectors are not duplicated and prints the recovery key to standard output for RMM log capture.

#### Purpose

Automates BitLocker enablement in RMM environments with automatic recovery key rotation and logging. Designed to ensure consistent BitLocker deployment across managed devices.

#### Prerequisites

- Windows 10/11 Pro or Enterprise
- BitLocker features must be enabled/available
- Run as Administrator

#### Configuration

##### Required Inputs

All inputs are hardcoded within the script body:

- **Drive**: Target drive for BitLocker enablement (default: 'C:')
- **Force**: Forces removal of all existing RecoveryPassword protectors before creating a new one, ensuring a unique key is generated and printed (`$true` or `$false`)

##### Settings

- **Encryption Method**: XTS-AES 256
- **Used Space Only**: `$true`
- **Skip Hardware Test**: `$true`

#### Behavior

- Requires Administrator privileges
- Ensures BDESVC (BitLocker Drive Encryption Service) is running and set to Automatic
- Checks for and adds a TPM protector if available and missing
- Rotates the Recovery Password protector (when `$Force=$true`) to ensure a new key is generated and printed to the console
- Initiates BitLocker encryption using the configured protectors
- Uses a basic `manage-bde -on` fallback if cmdlets fail or protectors already exist
- Prints the generated/rotated Recovery Key to the console

#### Security Notes

The Recovery Password is printed to the console output, which is generally captured by the RMM tool's script log. This is the intended behavior for RMM integration but means the log contains a secret. No files or transcripts are used.

#### Endpoints

- Local TPM (Trusted Platform Module)
- Local BitLocker Service (BDESVC)

#### Exit Codes

- 0: Success
- 1: Failure due to prerequisites, validation, or cmdlet errors

#### Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
Drive : C:
Force : True

[ PRECHECK ]
--------------------------------------------------------------
BDESVC Status : Running
TPM Present : True
TPM Ready : True

[ OPERATION ]
--------------------------------------------------------------
INFO : Removing 1 existing RecoveryPassword protector(s).
OK : Removed old recovery protector {GUID}
OK : Added new RecoveryPassword protector: {NEW-GUID}
INFO : TPM protector already present.
OK : manage-bde -on issued.

[ RESULT ]
--------------------------------------------------------------
Protection Status : On
Volume Status : EncryptionInProgress
Encryption % : 0
Recovery Key ID : {NEW-GUID}
Recovery Password:
 ------------------------------------------------------------
 123456-789012-345678-901234-567890-123456-789012-345678
 ------------------------------------------------------------

[ FINAL STATUS ]
--------------------------------------------------------------
OK : BitLocker enablement process successfully initiated.

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v1.0.0** (2025-09-29): Initial Style A implementation with hardcoded inputs

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/bitlocker_enable_superops.ps1)

---

### cleanup_directory.ps1

#### Overview

Cleans up files and directories older than a specified number of days. Logs deleted items to a file for audit trail and recovery purposes.

#### Purpose

Provides automated cleanup of old files and empty directories to free disk space and maintain organized file systems. Designed for scheduled execution via RMM platforms to manage temporary files, logs, and other aging data.

#### Prerequisites

- PowerShell 5.1 or later
- Write permissions to target directory
- Write permissions to create log file in target directory

#### Configuration

##### Required Inputs

- **$folderPath**: The path to the folder to clean up
- **$days**: The number of days old a file must be to be deleted

#### Behavior

1. Creates or appends to deleted_files.log in the target directory
2. Scans for all files older than specified days (based on LastWriteTime)
3. Logs and deletes matching files
4. Scans for empty directories
5. Removes empty directories and logs the action
6. Writes completion message to log file

#### Security Notes

- All deletions are logged to deleted_files.log in the target directory
- Files are permanently deleted (not moved to Recycle Bin)
- Uses -Force parameter to bypass confirmation prompts

#### Exit Codes

- 0: Success
- 1: Failure

#### Example Output

Log file content (deleted_files.log):
```
Cleanup Log - 11/18/2024 10:30:00 AM
-----------------------------------
Deleted: C:\Temp\old_file1.txt - Last Modified: 11/01/2024 2:15:00 PM
Deleted: C:\Temp\old_file2.log - Last Modified: 10/25/2024 9:45:00 AM
Deleted Directory: C:\Temp\EmptyFolder
Cleanup completed. Files and directories older than 30 days have been removed from C:\Temp.
```

#### Version History

- **v1.0.0**: Initial release

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/cleanup_directory.ps1)

---

### invoke_reboot_on_uptime.ps1

#### Overview

Forces a system reboot if the current uptime exceeds a specified threshold in days. Designed as a routine maintenance task to ensure system stability and that pending updates are applied.

#### Purpose

Provides automated uptime-based reboot enforcement for managed workstations and servers. Helps ensure systems are regularly restarted to apply updates and maintain stability.

#### Prerequisites

- PowerShell 5.1 or later
- Must be run with local Administrator rights to query CIM and reboot
- SuperOps module import expected on line 1 (though not actively used)

#### Configuration

##### Required Inputs

The script uses a priority-based input resolution system:

1. **RMM literal text replacement**: `$maxuptimedays` (highest priority)
2. **Environment variable**: `MAXUPTIMEDAYS`
3. **Default**: 7 days

**Constraints**: Integer value of 1 or greater

##### Settings

- Default maximum uptime: 7 days
- Reboot command: `Restart-Computer -Force` (no user prompt)
- Optimized for RMM environments using literal text replacement

#### Behavior

- Retrieves the system's last boot time to calculate current uptime in days
- Compares the current uptime against the resolved MaxUptimeDays threshold
- If uptime exceeds the threshold, a forceful reboot is initiated
- If not, a successful, non-action taken status is logged

#### Security Notes

- The script does not handle secrets or API keys
- The reboot command is forceful (`Restart-Computer -Force`) and will not prompt users to save their work
- This is by design for automated execution

#### Exit Codes

- 0: Success (reboot not required or reboot initiated)
- 1: Failure (input validation failed or a command failed to execute)

#### Example Output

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
OPERATION COMPLETED SUCCESSFULLY (REBOOT INITIATED)

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v6.0.0** (2025-09-25): Final fix reverting to robust IF/ELSEIF/ELSE structure for PS 5.1 compatibility
- **v5.0.1** (2025-09-25): Revised input resolution to assume RMM performs literal text replacement
- **v5.0.0** (2025-09-25): Code simplification using smarter assignment and WMI accelerator

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/invoke_reboot_on_uptime.ps1)

---

### limehawk_admin_profile_branding.ps1

#### Overview

Standardized Limehawk MSP automation script that manages local administrator accounts, removes provisioning accounts, configures branding (profile pictures and wallpapers), generates strong passwords, and synchronizes credentials to SuperOps custom fields.

#### Purpose

Automates the complete setup and standardization of local administrator accounts on managed endpoints, including:
1. Remove the provisioning account "limehawk" (user + profile) safely
2. Ensure the built-in Administrator account (SID *-500) is enabled and named
3. Set Administrator Full Name (display) per policy
4. Generate and set strong random passwords, push to SuperOps custom fields
5. Apply Administrator account picture (multi-size) and wallpaper

#### Prerequisites

##### Windows / Runtime Requirements
- PowerShell 5.1 or later
- Run as local Administrator (elevated)
- Local user management available (Server/Client SKUs)
- Access to `C:\Users\Administrator\NTUSER.DAT` (profile must exist or will be prepared)

##### SuperOps Requirements
- `$SuperOpsModule` available (Import-Module on line 1)
- Runtime cmdlet `Send-CustomField` available to update custom fields
- Internet egress to SuperOps endpoint via the SuperOps agent/runtime

#### Configuration

##### Required Inputs

All inputs are hardcoded within the script body:

###### Feature Toggles
- **RemoveLimehawkAccount**: Remove local "limehawk" user + profile(s)
- **StandardizeAdminName**: Ensure account name is literally "Administrator"

###### Branding
- **AdminFullName**: Administrator Full Name (display) - set to "Limehawk"

###### Account Names
- **BuiltInAdminNewName**: Target name for built-in admin (e.g., "hawkadmin")
- **MspAdminName**: MSP admin account name (e.g., "limehawk")

###### SuperOps Custom Fields
- **BuiltInAdminPasswordField**: Field name for built-in admin password
- **MspAdminPasswordField**: Field name for MSP admin password

###### Branding Assets
- **PhotoSource**: Path to profile picture PNG (e.g., `$env:PUBLIC\Pictures\limehawk_profile.png`)
- **WallpaperPath**: Path to wallpaper PNG (e.g., `$env:PUBLIC\Pictures\limehawk_wallpaper.png`)

###### Policy Settings
- **GeneratedPasswordLength**: Length for random passwords (default: 16)
- **DisableAdminOnExit**: Disable the Administrator account on exit
- **ReturnToOriginalState**: Return the Administrator account to its original state on exit

#### Behavior

- Deleting the "limehawk" user/profile is gated by `$RemoveLimehawkAccount`
- Administrator profile handling is SID-based (never by name alone)
- If Administrator profile path is not `C:\Users\Administrator`, the script moves into a "prepare" flow: removes the old profile and instructs a one-time login
- Account picture & wallpaper operations are no-throw best-effort
- Strong passwords are generated using a mix of lowercase, uppercase, numbers, and symbols
- Passwords are synchronized to SuperOps custom fields for secure storage

#### Security Notes

- Passwords are sent to SuperOps (no local file storage)
- Registry modifications use safe hive loading/unloading
- All operations are logged but passwords are not printed to console
- Profile pictures are stored in `$env:PUBLIC\AccountPictures\{SID}`

#### Exit Codes

- 0: Success
- 1: Failure (see "ERROR OCCURRED" diagnostics)

#### Example Output

```
[ PRECHECKS ]
--------------------------------------------------------------
Elevated                : Yes

[ SUPEROPS MODULE ]
--------------------------------------------------------------
Importing Module        : SuperOps
SuperOps Cmdlets        : OK

[ TARGET ACCOUNTS / PATHS ]
--------------------------------------------------------------
Built-in Admin      : Administrator (S-1-5-21-...-500)
Initial Admin State : False
Admin Profile Path     : C:\Users\Administrator
Admin NTUSER.DAT       : C:\Users\Administrator\NTUSER.DAT
MSP Admin Profile Path     : C:\Users\limehawk
MSP Admin NTUSER.DAT       : C:\Users\limehawk\NTUSER.DAT

[ BUILT-IN ADMINISTRATOR MANAGEMENT ]
--------------------------------------------------------------
Built-in Admin Renamed : Administrator -> hawkadmin
Built-in Admin Password : Set
SuperOps Sync (Built-in) : Password for 'hawkadmin' updated in 'Built-in Admin Password'
Built-in Admin Status : Disabled

[ MSP ADMINISTRATOR ACCOUNT MANAGEMENT ]
--------------------------------------------------------------
MSP Admin Account : Created 'limehawk'
MSP Admin Group : Added to Administrators
SuperOps Sync (MSP) : Password for 'limehawk' updated in 'MSP Admin Password'
MSP Admin Status : Enabled

[ OLD MSP ACCOUNT CLEANUP ]
--------------------------------------------------------------
Removed Old Account : m5sadmin
Old Account Check : 'tiltlocal' not found
Old Account Check : 'clientadmin' not found

[ ADMIN PICTURE & WALLPAPER ]
--------------------------------------------------------------
Photo Source            : C:\Users\Public\Pictures\limehawk_profile.png
Wallpaper Path          : C:\Users\Public\Pictures\limehawk_wallpaper.png
   Applying branding for built-in Administrator (renamed to hawkadmin)
   Profile pictures applied under C:\Users\Public\AccountPictures\S-1-5-21-...-500
   Wallpaper registry set: C:\Users\Public\Pictures\limehawk_wallpaper.png
   Applying branding for MSP Administrator (limehawk)
   Profile pictures applied under C:\Users\Public\AccountPictures\S-1-5-21-...
   Wallpaper registry set: C:\Users\Public\Pictures\limehawk_wallpaper.png

[ FINAL STATUS ]
--------------------------------------------------------------
 Administrator account is enabled, named, branded, and password synced to SuperOps.

[ CLEANUP ]
--------------------------------------------------------------
Administrator Account : Returning to original state: Disabled

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v3.1.2** (2025-10-31): Improved wallpaper application with clearer warnings for missing profiles
- **v3.1.1** (2025-09-05): Reordered sections to set/sync password before profile check
- **v3.1.0** (2025-08-20): Standardized sections with PS5.1-safe helpers
- **v3.0.0** (2025-08-19): Initial combined automation

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/limehawk_admin_profile_branding.ps1)

---

### print_queue_reset.ps1

#### Overview

Resets and clears the Windows print queue by stopping the Print Spooler service, removing all queued print jobs from the spooler directory, and restarting the service. This resolves common printing issues caused by stuck or corrupted print jobs that prevent new documents from printing.

#### Purpose

Provides automated resolution of print queue issues in RMM environments. Handles locked files gracefully with retry logic and ensures the Print Spooler service is properly restarted.

#### Prerequisites

- Windows operating system
- Administrator privileges (required to manage services and delete files)
- Print Spooler service must exist on the system

#### Configuration

##### Required Inputs

- **$serviceName**: Name of the Print Spooler service (default: "Spooler")
- **$stopTimeout**: Maximum seconds to wait for service to stop (default: 30)
- **$startTimeout**: Maximum seconds to wait for service to start (default: 30)

#### Behavior

1. Validates hardcoded input values
2. Checks current status of Print Spooler service
3. Stops the Print Spooler service if running and waits for handles to release
4. Attempts to remove print job files with retry logic (3 attempts per file)
5. Reports successfully removed and locked files separately
6. Restarts the Print Spooler service (locked files removed on restart)
7. Verifies service is running and reports final status

#### Security Notes

- No secrets in logs
- Requires elevated privileges to modify system services
- Only deletes files from the Windows spooler directory

#### Exit Codes

- 0: Success - Print queue cleared and service restarted
- 1: Failure - Input validation failed, service operations failed, or errors

#### Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
Service name validated
Stop timeout validated
Start timeout validated

[ SERVICE STATUS CHECK ]
--------------------------------------------------------------
Service : Spooler
Status  : Running

[ STOPPING PRINT SPOOLER ]
--------------------------------------------------------------
Stopping service Spooler
Service stopped successfully

[ CLEARING PRINT QUEUE ]
--------------------------------------------------------------
Spooler Directory : C:\Windows\System32\spool\PRINTERS
Total Files Found : 5
Removing files...
Files Removed     : 5
Queue cleared successfully

[ STARTING PRINT SPOOLER ]
--------------------------------------------------------------
Starting service Spooler
Service started successfully

[ FINAL STATUS ]
--------------------------------------------------------------
Service : Spooler
Status  : Running
Result  : Print queue cleared and service restarted successfully

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v1.1.0** (2025-01-17): Add retry logic and handle locked files gracefully
- **v1.0.1** (2025-01-17): Fix Count property error for single file case
- **v1.0.0** (2025-01-17): Initial release - Print queue reset script

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/print_queue_reset.ps1)

---

### windows_dism_sfc_chkdsk_maintenance.ps1

#### Overview

Runs standard Windows health checks and repair commands including DISM image health scans, disk checks, system file verification, and component cleanup. Designed for unattended execution in RMM environments to perform routine system maintenance and repair operations.

#### Purpose

Provides automated Windows system maintenance and repair operations for managed endpoints. Helps maintain system health and resolve common corruption issues before they cause problems.

#### Prerequisites

- PowerShell 5.1 or later
- Administrator privileges required
- Windows 8.1/Server 2012 R2 or later for DISM commands
- Sufficient disk space for repair operations

#### Configuration

##### Required Inputs

All inputs are hardcoded within the script body:

###### Operation Run Flags (Boolean)
- **RunDismScan**: Whether to run DISM ScanHealth to check for image corruption
- **RunDismRestore**: Whether to run DISM RestoreHealth to repair image corruption
- **RunChkdsk**: Whether to run chkdsk on local drives (requires reboot to complete)
- **RunSfc**: Whether to run System File Checker to verify and repair system files
- **RunDismCleanup**: Whether to run DISM component cleanup to remove superseded components

###### Operation Parameters
- **ChkdskParameters**: Parameters for chkdsk (default: '/scan' for quick scan, or '/f /r' for full check)

###### Post-Operation Actions
- **RebootAfterMaintenance**: Set to `$true` to reboot the system after maintenance with a 5-minute warning

##### Settings

- All maintenance operations are optional via hardcoded input flags
- DISM operations use online mode against the running Windows installation
- chkdsk runs against all fixed local drives (DriveType = 3)
- Commands run synchronously with full output captured for logging

#### Behavior

- Script runs each enabled maintenance operation in sequence
- Each operation's success or failure is tracked individually
- DISM log file is checked for access denied errors
- chkdsk requires admin rights and may schedule operations on next reboot
- Failed operations are reported but script continues to next operation
- For DISM component cleanup, Windows Update service is temporarily stopped to release locks
- Full command output is displayed for all operations for transparency and troubleshooting

##### DISM Component Cleanup Special Handling

The component cleanup operation includes:
- Automatic Windows Update service stop to release component store locks
- Retry logic (up to 2 retries) for access denied errors
- Automatic Windows Update service restart after operation
- Detection of active TrustedInstaller processes

#### Security Notes

- No secrets are printed to the console
- Requires elevated permissions to modify system components
- Operations may cause system modifications and require reboots

#### Exit Codes

- 0: Success (all enabled operations completed)
- 1: Failure (one or more operations failed)

#### Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
RunDismScan      : True
RunDismRestore   : True
RunChkdsk        : False
RunSfc           : True
RunDismCleanup   : True
ChkdskParameters : /scan
RebootAfterMaintenance : False

[ DISM SCAN HEALTH ]
--------------------------------------------------------------
Starting DISM image scan...

Deployment Image Servicing and Management tool
Version: 10.0.19041.844

Image Version: 10.0.19041.1234

[==========================100.0%==========================]
No component store corruption detected.
The operation completed successfully.

Result : Success

[ DISM RESTORE HEALTH ]
--------------------------------------------------------------
Starting DISM image repair...

Deployment Image Servicing and Management tool
Version: 10.0.19041.844

Image Version: 10.0.19041.1234

[==========================100.0%==========================]
The restore operation completed successfully.

Result : Success

[ SYSTEM FILE CHECK ]
--------------------------------------------------------------
Starting system file verification...

Beginning system scan.  This process will take some time.

Beginning verification phase of system scan.
Verification 100% complete.

Windows Resource Protection found corrupt files and successfully repaired them.
Details are included in the CBS.Log.

Result : Success

[ COMPONENT CLEANUP ]
--------------------------------------------------------------
Checking Windows Update service status...
Stopping Windows Update service...
Windows Update service stopped
Starting component cleanup...

Deployment Image Servicing and Management tool
Version: 10.0.19041.844

Image Version: 10.0.19041.1234

[==========================100.0%==========================]
The operation completed successfully.

Result : Success
Restarting Windows Update service...
Windows Update service restarted

[ FINAL STATUS ]
--------------------------------------------------------------
Operations Run    : 4
Operations Passed : 4
Operations Failed : 0
Overall Result    : Success

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

##### Example with Reboot Enabled

```
[ FINAL STATUS ]
--------------------------------------------------------------
Operations Run    : 4
Operations Passed : 4
Operations Failed : 0
Overall Result    : Success

[ SCRIPT COMPLETED ]
--------------------------------------------------------------

[ REBOOT SCHEDULE ]
--------------------------------------------------------------
Scheduling system reboot in 5 minutes...
Please save any open work.
Reboot command issued.
```

#### Version History

- **v1.0.3** (2025-10-31): Added full command output display for all operations
- **v1.0.2** (2025-10-31): Fixed DISM component cleanup access denied errors
- **v1.0.1** (2025-10-31): Added optional reboot functionality with 5-minute warning
- **v1.0.0** (2025-10-31): Initial Style A compliant release

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/windows_dism_sfc_chkdsk_maintenance.ps1)

---

### windows11_compatibility_checker.ps1

#### Overview

Evaluates system compatibility for Windows 11 upgrade by checking hardware requirements including TPM 2.0, Secure Boot, CPU compatibility, RAM, storage, and UEFI firmware. Identifies blockers preventing upgrade and attempts to enable required features where possible.

#### Purpose

Designed for RMM deployment to assess Windows 11 upgrade readiness across fleet of devices. Provides comprehensive compatibility assessment and identifies specific blockers that prevent upgrade.

#### Prerequisites

- PowerShell 5.1 or later
- Administrator privileges required
- Windows 10 or Windows 11 operating system
- TPM and Secure Boot cmdlets available (built into Windows)

#### Configuration

##### Required Inputs

- **MinimumRamGB**: Minimum RAM required in GB for Windows 11 (default: 4)
- **MinimumStorageGB**: Minimum storage space required in GB (default: 64)
- **AttemptAutoFix**: Whether to attempt automatic fixes like enabling TPM or Secure Boot (default: false)
- **CheckOnly**: If true, only report compatibility status without making changes (default: true)

#### Behavior

1. Performs comprehensive hardware compatibility assessment
2. Each requirement is checked independently (TPM, Secure Boot, CPU, RAM, storage, UEFI)
3. Results are tracked for each check
4. If CheckOnly is false and AttemptAutoFix is true, attempts to enable TPM and Secure Boot if hardware supports it
5. Final report shows overall compatibility status and required actions
6. Exit code indicates if system is ready for Windows 11 upgrade

#### Security Notes

- No secrets are printed to the console
- Changing BIOS settings (TPM, Secure Boot) requires system reboot
- Auto-fix operations are potentially disruptive to system

#### Exit Codes

- 0: System is Windows 11 compatible
- 1: System has blockers preventing Windows 11 upgrade
- 2: Script execution error

#### Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
MinimumRamGB     : 4
MinimumStorageGB : 64
AttemptAutoFix   : False
CheckOnly        : True

[ TPM CHECK ]
--------------------------------------------------------------
TPM Version      : 2.0
TPM Present      : True
TPM Enabled      : True
TPM Activated    : True
Result           : Pass

[ SECURE BOOT CHECK ]
--------------------------------------------------------------
Secure Boot Capable : True
Secure Boot Enabled : True
Result              : Pass

[ CPU COMPATIBILITY CHECK ]
--------------------------------------------------------------
CPU Name         : Intel Core i7-10700
CPU Family       : Intel
Result           : Pass

[ RAM CHECK ]
--------------------------------------------------------------
Total RAM        : 16.00 GB
Required RAM     : 4 GB
Result           : Pass

[ STORAGE CHECK ]
--------------------------------------------------------------
System Drive     : C:
Available Space  : 250.00 GB
Required Space   : 64 GB
Result           : Pass

[ FIRMWARE CHECK ]
--------------------------------------------------------------
Firmware Type    : UEFI
Result           : Pass

[ COMPATIBILITY SUMMARY ]
--------------------------------------------------------------
Total Checks     : 6
Checks Passed    : 6
Checks Failed    : 0
Overall Status   : Compatible

[ FINAL STATUS ]
--------------------------------------------------------------
This system is ready for Windows 11 upgrade.

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v1.0.0** (2025-11-02): Initial Style A compliant release with Windows 11 compatibility checking and optional auto-fix capability

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/windows11_compatibility_checker.ps1)

---

## Installation & Updates

### install_msi_from_url_minimal.ps1

#### Overview

Downloads and silently installs an MSI package from a specified URL. The file is saved to the temporary directory and cleaned up after installation completes. Uses curl for fastest, most reliable downloads with automatic redirect handling.

#### Purpose

Provides a minimal, reliable way to deploy MSI packages via URL in RMM environments. Optimized for speed and error handling with automatic cleanup.

#### Prerequisites

- PowerShell 5.1 or later
- Administrator rights
- Network connectivity

#### Configuration

##### Required Inputs

Edit the following variable in the script body:

- **$MsiScriptUrl**: The full URL to the MSI file (placeholder: `$MSIURL`)

##### Settings

- Uses curl.exe for downloads (fast, reliable, with redirect support)
- Connection timeout: 30 seconds
- Max download time: 600 seconds (10 minutes)
- Silent installation mode (`/qn`)
- No automatic reboot (`/norestart`)
- Automatic filename detection with fallback

#### Behavior

1. Downloads the MSI using curl
2. Verifies file was downloaded successfully
3. Executes silent installation using msiexec
4. Cleans up temporary files
5. Reports exit code (0, 3010, or error)

##### Exit Code Handling

- **0**: Installation completed successfully
- **3010**: Installation completed successfully (reboot required)
- **Other**: Installation failed

#### Security Notes

- No secrets are printed to console
- Downloads use HTTPS where provided
- Temporary files are cleaned up after installation

#### Exit Codes

- 0: Success (installation completed, may require reboot if exit code was 3010)
- 1: Failure (download or installation failed)

#### Example Output

```
[ DOWNLOAD AND INSTALL ]
--------------------------------------------------------------
 MSI Source URL          : https://example.com/package.msi
 Filename Used           : package.msi
 Temporary Path          : C:\Users\...\AppData\Local\Temp\package.msi
 STARTING DOWNLOAD (CURL)...
 Download Status         : SUCCESS
 File Size               : 15.3 MB

 Installation Status     : STARTING SILENT INSTALL
 Command Executed        : msiexec /i "C:\Users\...\Temp\package.msi" /qn /norestart
 Process Exit Code       : 0

[ FINAL STATUS ]
--------------------------------------------------------------
 Cleanup Result          : SUCCESSFUL
 INSTALLATION COMPLETED SUCCESSFULLY

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v1.5.0** (2025-10-30): Switched to curl for fastest, most reliable downloads
- **v1.4.0** (2025-10-30): Added fallback filename logic for URLs without valid filenames
- **v1.3.0** (2025-09-22): Minimal version removing all non-essential diagnostic placeholders

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/install_msi_from_url_minimal.ps1)

---

### winget_installer.ps1

#### Overview

Installs winget (Windows Package Manager) on Windows systems using the most reliable installation method. Optimized for RMM environments running under SYSTEM context. Uses manual AppX installation method which is more reliable than the Repair-WinGetPackageManager approach. Handles all OS versions including Windows 10, 11, and Server 2019+.

#### Purpose

Provides automated winget installation for RMM environments where running as SYSTEM account. Ensures winget is available for package management operations in managed endpoints.

#### Prerequisites

- Administrator or SYSTEM privileges
- Windows 10 1809+ or Windows Server 2019+
- Internet connectivity to GitHub
- PowerShell 5.1 or higher

#### Configuration

##### Required Inputs

All inputs are hardcoded within the script body:

- **$forceReinstall**: Reinstall even if winget already exists (boolean, default: `$false`)
- **$downloadTimeout**: Timeout for file downloads in seconds (integer, default: 120)
- **$skipServerCore**: Skip installation on Server Core (boolean, default: `$false`)

##### Settings

- Uses alternate/manual AppX installation method (most reliable)
- Automatically detects SYSTEM context and adjusts behavior
- Installs for all users when possible
- Configures PATH environment variable automatically
- 120 second download timeout per file

#### Behavior

1. Validates configuration inputs
2. Checks OS compatibility and admin privileges
3. Detects if running as SYSTEM account
4. Checks if winget is already installed (skips if present unless forced)
5. Downloads winget dependencies from GitHub (VCLibs, UI.Xaml)
6. Downloads winget AppX package from GitHub
7. Installs dependencies
8. Installs winget AppX package
9. Configures PATH environment variable
10. Registers winget application
11. For SYSTEM context: Registers winget for all user accounts via scheduled tasks
12. Verifies installation success
13. Cleans up temporary files

##### SYSTEM Context Special Handling

When running as SYSTEM:
- Registers winget for all existing user profiles
- Uses `Add-AppxProvisionedPackage` instead of `Add-AppxPackage`
- Creates temporary scheduled tasks to register for each user
- Adds winget paths to system PATH variable

#### Security Notes

- No secrets or credentials required
- Downloads only from official Microsoft GitHub repository
- All temporary files are cleaned up after installation
- No sensitive information logged to console

#### Endpoints

- https://api.github.com/repos/microsoft/winget-cli/releases/latest
- https://github.com/microsoft/winget-cli (release assets)

#### Exit Codes

- 0: Success - winget installed and verified
- 1: Failure - installation failed or system incompatible

#### Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
Configuration validated successfully
Force Reinstall : No
Download Timeout: 120 seconds

[ SYSTEM CHECK ]
--------------------------------------------------------------
OS Name         : Microsoft Windows 10 Pro
OS Build        : 19045
Architecture    : x64
Installation    : Client
Admin Rights    : Yes
Running Context : SYSTEM

Checking for existing winget installation...
Winget Status   : Not installed

[ DOWNLOAD DEPENDENCIES ]
--------------------------------------------------------------
Fetching latest release information from GitHub...
Latest Version  : v1.7.10861
Published       : 2024-01-15T18:30:00Z

Temp directory  : C:\Users\...\AppData\Local\Temp\winget_install_12345

Downloading dependencies package...
Downloaded      : 15.2 MB

Extracting dependencies for x64 architecture...
Extracted       : Microsoft.VCLibs.140.00.UWPDesktop_14.0.30704.0_x64__8wekyb3d8bbwe.appx
Extracted       : Microsoft.UI.Xaml.2.8_8.2310.30001.0_x64__8wekyb3d8bbwe.appx

[ DOWNLOAD WINGET ]
--------------------------------------------------------------
Downloading winget package...
Downloaded      : 45.8 MB
Package verified

Downloading license file...
License downloaded

[ INSTALL DEPENDENCIES ]
--------------------------------------------------------------
Installing Microsoft.VCLibs.140.00.UWPDesktop_14.0.30704.0_x64__8wekyb3d8bbwe.appx...
Installed successfully
Installing Microsoft.UI.Xaml.2.8_8.2310.30001.0_x64__8wekyb3d8bbwe.appx...
Installed successfully

[ INSTALL WINGET ]
--------------------------------------------------------------
Installing winget AppX package...
Installation successful

[ CONFIGURATION ]
--------------------------------------------------------------
Configuring PATH environment variable...
Added to PATH   : C:\Program Files\WindowsApps\Microsoft.DesktopAppInstaller_1.21.3482.0_x64__8wekyb3d8bbwe
PATH configured

Registering winget...
Registration complete

Registering for all user accounts...
Registered for   : 3 user account(s)

[ VERIFICATION ]
--------------------------------------------------------------
Waiting for winget to initialize...
Testing winget command...
Winget Version  : v1.7.10861
Installation    : Verified

[ CLEANUP ]
--------------------------------------------------------------
Removing temporary files...
Cleanup complete

[ FINAL STATUS ]
--------------------------------------------------------------
Status          : Success
Winget          : Installed and working
Note            : Running as SYSTEM - restart may be needed for user access

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v1.0.0** (2025-01-31): Initial release - reliable winget installation for RMM

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/winget_installer.ps1)

---

## Device Management

### rename_client_useruuid.autoname.ps1

#### Overview

Renames a Windows device and syncs the same name to SuperOps using an automatic naming pattern: **CLIENT3-USERUUID** where CLIENT3 is a 3-character abbreviation, USER is the sanitized username (maximized), and UUID is the SMBIOS UUID tail.

#### Purpose

Provides consistent, automated device naming for managed endpoints with SuperOps synchronization. The naming pattern ensures unique, identifiable device names that follow Windows naming constraints (max 15 characters, no invalid characters).

#### Prerequisites

- PowerShell 5.1 or later
- SuperOps RMM agent installed and module available
- `$SuperOpsModule` variable must be defined by SuperOps agent
- Administrator privileges for device rename

#### Configuration

##### Required Inputs

Inputs are provided via RMM variable replacement or environment variables:

###### SuperOps Variables (Required)
- **$YourApiKeyHere**: SuperOps API key (runtime)
- **$YourAssetIdHere**: SuperOps asset ID (placeholder)
- **$YourClientNameHere**: Client name for 3-char abbreviation (placeholder)
- **$YourAssetNameHere**: Current asset name (placeholder, informational)

###### Hardcoded Settings
- **$SUPEROPS_SUBDOMAIN**: SuperOps tenant subdomain (default: "limehawk")
- **$MaxUserSegmentLen**: Maximum length for user segment (default: 8)
- **$MinUuidSuffixLen**: Minimum UUID characters (default: 3)
- **$MaxHostLen**: Maximum hostname length (default: 15)
- **$GraphQlEndpoint**: SuperOps API endpoint

#### Naming Pattern

##### Format: CLIENT3-USERUUID (15 characters total)

- **CLIENT3**: 3-character abbreviation of client name (always forced via `Get-Abbr3`)
- **USER**: Sanitized username (maximized, truncated if needed)
- **UUID**: SMBIOS UUID tail (at least 3 chars, trimmed to fill exactly 15)

##### Rules
- Only A-Z, 0-9, and hyphen used
- Name never starts or ends with '-'
- Always exactly 15 characters
- SuperOps asset name updated to match

#### Behavior

1. Validates all required inputs are present
2. Retrieves system UUID from SMBIOS
3. Gets current logged-in user
4. Generates 3-character client abbreviation
5. Builds the device name following CLIENT3-USERUUID pattern
6. Checks if current hostname already matches (skip rename if same)
7. Issues rename command if needed (takes effect after reboot)
8. Syncs new name to SuperOps via GraphQL mutation

#### Security Notes

- API keys are not printed to console
- Uses HTTPS for SuperOps API communication
- Rename requires administrator privileges

#### Endpoints

- SuperOps API: https://api.superops.ai/msp

#### Exit Codes

- 0: Success (rename scheduled if needed, SuperOps synced)
- 1: Failure (validation, UUID retrieval, or API error)

#### Example Output

```
[ SUPEROPS VARIABLES ]
--------------------------------------------------------------
 AssetId (placeholder)      : 12345
 AssetName (placeholder)    : OLD-NAME
 ClientName (placeholder)   : Example Client
 Subdomain (hardcoded)      : limehawk
 MaxUserSegmentLen          : 8

[ RAW SYSTEM VALUES ]
--------------------------------------------------------------
 ENV USERNAME               : jdoe
 CIM UserName               : DOMAIN\jdoe
 Current HostName (CIM)     : OLD-HOSTNAME
 SMBIOS UUID                : 12345678-90AB-CDEF-1234-567890ABCDEF

[ DERIVED SEGMENTS ]
--------------------------------------------------------------
 CLIENT SEGMENT             : EXA
 USER SEGMENT               : JDOE
 DESIRED/OS NAME            : EXA-JDOE90ABCDE
 Name Length                : 15

[ RENAME ACTION ]
--------------------------------------------------------------
 CURRENT NAME(S)            : OLD-HOSTNAME
 STATUS                     : RENAMING TO EXA-JDOE90ABCDE
 NOTE                       : CHANGE TAKES EFFECT AFTER REBOOT
 RESULT                     : RENAME COMMAND ISSUED

[ SUPEROPS SYNC ]
--------------------------------------------------------------
 RESULT                     : SUPEROPS ASSET NAME UPDATED

[ FINAL STATUS ]
--------------------------------------------------------------
 RENAME SCHEDULED IF NEEDED. REBOOT TO APPLY NEW HOSTNAME
 SUPEROPS ASSET NAME SYNCED

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v8.2.0** (2025-08-20): Clarified README - auto script enforces 3-char client code
- **v8.1.0** (2025-08-19): Pattern CLIENT-USERUUID with exact 15-char length
- **v7.4.1** (2025-08-19): Fixed PS5.1 syntax issues

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/rename_client_useruuid.autoname.ps1)

---

### rename_client_useruuid.manualname.ps1

#### Overview

Renames a Windows device and syncs the same name to SuperOps using a manual naming pattern: **CLIENT-USERUUID** where CLIENT is a custom override (variable length), USER is the sanitized username (maximized), and UUID is the SMBIOS UUID tail.

#### Purpose

Provides flexible device naming for managed endpoints with SuperOps synchronization. Unlike the autoname version, this allows custom client segment length for special cases while maintaining Windows naming constraints (max 15 characters).

#### Prerequisites

- PowerShell 5.1 or later
- SuperOps RMM agent installed and module available
- `$SuperOpsModule` variable must be defined by SuperOps agent
- Administrator privileges for device rename

#### Configuration

##### Required Inputs

Inputs are provided via RMM variable replacement or environment variables:

###### SuperOps Variables (Required)
- **$YourApiKeyHere**: SuperOps API key (runtime)
- **$YourAssetIdHere**: SuperOps asset ID (placeholder)
- **$YourClientNameHere**: Client name fallback (placeholder)
- **$YourCustomClientHere**: Custom client override (runtime, variable length)
- **$YourAssetNameHere**: Current asset name (placeholder, informational)

###### Hardcoded Settings
- **$SUPEROPS_SUBDOMAIN**: SuperOps tenant subdomain (default: "limehawk")
- **$MaxUserSegmentLen**: Maximum length for user segment (default: 8)
- **$MinUuidSuffixLen**: Minimum UUID characters (default: 3)
- **$MaxHostLen**: Maximum hostname length (default: 15)
- **$GraphQlEndpoint**: SuperOps API endpoint

#### Naming Pattern

##### Format: CLIENT-USERUUID (15 characters total)

- **CLIENT**: Custom override from `$YourCustomClientHere`, else from `$YourClientNameHere` (variable length, sanitized A-Z0-9, trimmed if needed to ensure fit)
- **USER**: Sanitized username (maximized, truncated if needed to ensure fit)
- **UUID**: SMBIOS UUID tail (at least 3 chars, trimmed to fill exactly 15)

##### Rules
- Only A-Z, 0-9, and hyphen used
- Name never starts or ends with '-'
- Always exactly 15 characters
- SuperOps asset name updated to match

#### Behavior

1. Validates all required inputs are present
2. Retrieves system UUID from SMBIOS
3. Gets current logged-in user
4. Uses custom client segment if provided, else fallback to client name abbreviation
5. Builds the device name following CLIENT-USERUUID pattern
6. Checks if current hostname already matches (skip rename if same)
7. Issues rename command if needed (takes effect after reboot)
8. Syncs new name to SuperOps via GraphQL mutation

#### Security Notes

- API keys are not printed to console
- Uses HTTPS for SuperOps API communication
- Rename requires administrator privileges

#### Endpoints

- SuperOps API: https://api.superops.ai/msp

#### Exit Codes

- 0: Success (rename scheduled if needed, SuperOps synced)
- 1: Failure (validation, UUID retrieval, or API error)

#### Example Output

```
[ SUPEROPS VARIABLES ]
--------------------------------------------------------------
 AssetId (placeholder)      : 12345
 AssetName (placeholder)    : OLD-NAME
 ClientName (placeholder)   : Example Client
 CustomClient (runtime)     : ACME
 Subdomain (hardcoded)      : limehawk
 MaxUserSegmentLen          : 8

[ RAW SYSTEM VALUES ]
--------------------------------------------------------------
 ENV USERNAME               : jdoe
 CIM UserName               : DOMAIN\jdoe
 Current HostName (CIM)     : OLD-HOSTNAME
 SMBIOS UUID                : 12345678-90AB-CDEF-1234-567890ABCDEF

[ DERIVED SEGMENTS ]
--------------------------------------------------------------
 CLIENT SEGMENT             : ACME
 USER SEGMENT               : JDOE
 DESIRED/OS NAME            : ACME-JDOE0ABCDE
 Name Length                : 15

[ RENAME ACTION ]
--------------------------------------------------------------
 CURRENT NAME(S)            : OLD-HOSTNAME
 STATUS                     : RENAMING TO ACME-JDOE0ABCDE
 NOTE                       : CHANGE TAKES EFFECT AFTER REBOOT
 RESULT                     : RENAME COMMAND ISSUED

[ SUPEROPS SYNC ]
--------------------------------------------------------------
 RESULT                     : SUPEROPS ASSET NAME UPDATED

[ FINAL STATUS ]
--------------------------------------------------------------
 RENAME SCHEDULED IF NEEDED. REBOOT TO APPLY NEW HOSTNAME
 SUPEROPS ASSET NAME SYNCED

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v8.2.0** (2025-08-20): Clarified README - client segment is variable length
- **v8.1.0** (2025-08-19): Pattern CLIENT-USERUUID with exact 15-char length
- **v7.4.1** (2025-08-19): Fixed PS5.1 syntax issues
- **v7.0** (2025-08-19): Introduced manual client override

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/rename_client_useruuid.manualname.ps1)

---

### hardware_report.ps1

#### Overview

Generates a comprehensive hardware inventory report for the local machine. Collects system information, CPU, memory, storage, GPU, network adapters, and BIOS details. Designed for unattended execution in RMM environments to gather standardized hardware data for asset management and documentation.

#### Purpose

Provides a complete hardware inventory snapshot for asset management, documentation, and support purposes. All output is formatted as Key : Value pairs for easy RMM parsing.

#### Prerequisites

- PowerShell 5.1 or later
- Windows operating system with CIM/WMI support
- No special permissions required (runs in user context)

#### Configuration

##### Required Inputs

All inputs are hardcoded within the script body:

- **IncludeStorage**: Whether to include storage device information in the report
- **IncludeGpu**: Whether to include GPU information in the report
- **IncludeNetwork**: Whether to include network adapter information in the report
- **IncludeBios**: Whether to include BIOS information in the report
- **IncludeMemoryModules**: Whether to include individual RAM module details

All values are boolean (`$true` or `$false`).

##### Settings

- Uses CIM/WMI for hardware data collection (Windows native)
- All output formatted as Key : Value pairs for RMM parsing
- No external dependencies or modules required
- Sizes reported in GB with 2 decimal precision

#### Behavior

- Script collects hardware information from local system via CIM queries
- All sections are optional and can be disabled via hardcoded inputs
- Missing or unavailable hardware components are reported as "N/A"
- Output is structured for easy capture by RMM agent stdout collection

#### Security Notes

- No secrets are printed to the console
- No sensitive system information exposed beyond standard hardware inventory
- All data collected is read-only from system WMI providers

#### Exit Codes

- 0: Success
- 1: Failure

#### Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
 IncludeStorage       : True
IncludeGpu           : True
IncludeNetwork       : True
IncludeBios          : True
IncludeMemoryModules : True

[ SYSTEM INFORMATION ]
--------------------------------------------------------------
Computer Name        : DESKTOP-ABC123
Manufacturer         : Dell Inc.
Model                : OptiPlex 7090
Serial Number        : 1A2B3C4D
Total Memory         : 32.00 GB
Number of Processors : 1

[ CPU INFORMATION ]
--------------------------------------------------------------
Name                 : Intel(R) Core(TM) i7-10700 CPU @ 2.90GHz
Cores                : 8
Logical Processors   : 16
Max Clock Speed      : 2904 MHz

[ MEMORY MODULES ]
--------------------------------------------------------------
Module 1          : Samsung - 16.00 GB @ 3200 MHz
Module 2          : Samsung - 16.00 GB @ 3200 MHz
Total Installed      : 32.00 GB

[ STORAGE DEVICES ]
--------------------------------------------------------------
Drive C (Windows)    : 476.46 GB Total | 123.45 GB Free | 353.01 GB Used
Drive D (Data)       : 931.51 GB Total | 456.78 GB Free | 474.73 GB Used

[ GPU INFORMATION ]
--------------------------------------------------------------
GPU 1 Name          : NVIDIA GeForce RTX 3060
GPU 1 RAM           : 12.00 GB
GPU 1 Driver        : 30.0.14.9649

[ NETWORK ADAPTERS ]
--------------------------------------------------------------
Adapter 1         : Intel(R) Ethernet Connection
IP Addresses         : 192.168.1.100, fe80::...

[ BIOS INFORMATION ]
--------------------------------------------------------------
Manufacturer         : Dell Inc.
Version              : 2.4.0
Release Date         : 2021-05-15

[ FINAL STATUS ]
--------------------------------------------------------------
Hardware report generated successfully.

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v1.0.0** (2025-10-31): Initial Style A compliant release with comprehensive hardware inventory collection

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/hardware_report.ps1)

---

### workstation_info_display.ps1

#### Overview

Collects and displays comprehensive workstation information including operating system details, computer name, current user, CPU specifications, memory capacity, network adapter configuration, and hardware serial number. Designed for quick troubleshooting access via tray icon menu or RMM execution with dual output modes supporting both interactive popup display and console text output.

#### Purpose

Provides quick access to essential workstation information for troubleshooting and support. Supports both interactive popup displays for end-users and console output for RMM agent capture.

#### Prerequisites

- PowerShell 5.1 or later
- Windows operating system with CIM/WMI support
- For popup mode: .NET Framework (included in Windows)
- No special permissions required (runs in user context)

#### Configuration

##### Required Inputs

All inputs are hardcoded within the script body:

- **DisplayMode**: Output display mode - 'popup' shows Windows Forms message box, 'console' outputs to console for RMM capture
- **IncludeNetwork**: Whether to include detailed network adapter information (boolean)
- **PopupTitle**: Title text for the popup message box when DisplayMode is 'popup' (default: 'Workstation Information')

##### Settings

- Uses CIM/WMI for hardware and OS data collection
- Popup mode uses Windows Forms MessageBox for GUI display
- Console mode outputs formatted text suitable for RMM agent capture
- Network adapter information limited to enabled adapters only
- Memory sizes reported in GB with 2 decimal precision

#### Behavior

- Script collects system information via CIM queries
- In popup mode, displays information in a Windows Forms message box
- In console mode, outputs formatted text to stdout
- All data collection occurs before display to ensure complete information
- Missing or unavailable information is reported as "N/A"

##### Display Modes

###### Popup Mode
Shows a graphical message box with:
- OK button
- Information icon
- Formatted text with sections

###### Console Mode
Outputs formatted text to stdout for RMM capture:
- Section headers
- Key : Value format
- Suitable for logging and monitoring

#### Security Notes

- No secrets are printed to the console or popup
- All data collected is read-only from system WMI providers
- No sensitive information exposed beyond standard hardware inventory

#### Exit Codes

- 0: Success
- 1: Failure

#### Example Output

##### Popup Mode
```
[ INPUT VALIDATION ]
--------------------------------------------------------------
DisplayMode    : popup
IncludeNetwork : True
PopupTitle     : Workstation Information

[ COLLECTING SYSTEM INFORMATION ]
--------------------------------------------------------------
Gathering operating system details...
Gathering computer information...
Gathering CPU information...
Gathering memory information...
Gathering network adapter information...
Gathering BIOS information...

[ DISPLAY ]
--------------------------------------------------------------
Display Mode : Popup
Showing Windows Forms message box...
Popup displayed successfully

[ FINAL STATUS ]
--------------------------------------------------------------
Workstation information displayed successfully.

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

##### Console Mode Output
```
WORKSTATION INFORMATION
--------------------------------------------------------------

OPERATING SYSTEM
Name                 : Microsoft Windows 10 Pro
Version              : 10.0.19045

COMPUTER
Name                 : DESKTOP-ABC123
User                 : jdoe
Serial Number        : 1A2B3C4D5E

CPU
Name                 : Intel(R) Core(TM) i7-10700 CPU @ 2.90GHz
Cores                : 8

MEMORY
Total                : 32.00 GB

NETWORK
Adapter 1            : Intel(R) Ethernet Connection
IP Address           : 192.168.1.100
MAC Address          : 00-11-22-33-44-55
```

#### Version History

- **v1.1.0** (2025-10-31): Improved popup formatting with Style A KV format for better readability
- **v1.0.0** (2025-10-31): Initial Style A compliant release with dual-mode output

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/workstation_info_display.ps1)

---

## Monitoring & Reporting

### speedtest_to_superops.ps1

#### Overview

Downloads and runs Ookla Speedtest CLI, captures network performance metrics, and synchronizes the results to SuperOps custom fields for monitoring and reporting. Designed for RMM automation to track internet connectivity quality.

#### Purpose

Provides automated internet speed testing with SuperOps integration for monitoring network performance across managed endpoints. Results are stored in custom fields for trending and alerting.

#### Prerequisites

- SuperOps PowerShell module must be available and authenticated
- Internet connectivity for downloading CLI and running speedtest
- Write permissions to `$env:TEMP` directory
- Windows OS with PowerShell 5.1+ or PowerShell 7+
- No admin privileges required

#### Configuration

##### Required Inputs

All inputs are hardcoded within the script body:

- **$superOpsModule**: SuperOps PowerShell module variable (non-empty string)
- **$downloadUrl**: Speedtest CLI download URL (valid HTTPS URL)
- **$zipPath**: Temporary ZIP file location (valid path string)
- **$extractPath**: CLI extraction directory (valid path string)
- **$exePath**: Path to speedtest.exe after extraction (valid path string)

##### SuperOps Custom Fields (Must Exist)

- **Download Speed**: Decimal field for Mbps download rate
- **Upload Speed**: Decimal field for Mbps upload rate
- **ISP**: Short Text field for ISP name
- **Speedtest URL**: Short Text field for result URL

##### Settings

- Download URL: https://install.speedtest.net/app/cli/ookla-speedtest-1.2.0-win64.zip
- Extraction Path: `$env:TEMP\SpeedtestCLI`
- Speed Units: Mbps (megabits per second)
- Precision: Full decimal precision (no rounding)

#### Behavior

1. Validates all hardcoded input values are present
2. Creates extraction directory if it doesn't exist
3. Downloads Speedtest CLI ZIP if speedtest.exe is not present
4. Extracts ZIP archive and removes temporary ZIP file
5. Executes speedtest with JSON output format (auto-accepts license/GDPR)
6. Parses JSON results and calculates Mbps from bandwidth bytes
7. Sends four custom fields to SuperOps: Download Speed, Upload Speed, ISP, URL
8. Reports detailed metrics to console (ping, jitter, packet loss, server info)

#### Security Notes

- No secrets are printed to console output or logs
- External IP address is displayed but not sent to SuperOps (informational only)
- Speedtest CLI auto-accepts license and GDPR terms
- All network operations use HTTPS where applicable

#### Endpoints

- Speedtest CLI Download: https://install.speedtest.net/app/cli/ookla-speedtest-1.2.0-win64.zip
- Speedtest Servers: Ookla server network (auto-selected based on location)
- SuperOps API: Via Send-CustomField cmdlet

#### Exit Codes

- 0: Success - speedtest completed and data sent to SuperOps
- 1: Failure - input validation, module import, download, extraction, speedtest, or sync failed

#### Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
All required inputs are present

[ DOWNLOAD ]
--------------------------------------------------------------
Created extraction directory
Extraction Path : C:\Users\admin\AppData\Local\Temp\SpeedtestCLI
Downloading Speedtest CLI archive
Source URL : https://install.speedtest.net/app/cli/ookla-speedtest-1.2.0-win64.zip
Downloaded Speedtest CLI archive
Archive Size : 7.3 MB

[ EXTRACTION ]
--------------------------------------------------------------
Extracting Speedtest CLI archive
Extracted Speedtest CLI successfully
Executable Path : C:\Users\admin\AppData\Local\Temp\SpeedtestCLI\speedtest.exe
Removed temporary ZIP file

[ SPEED TEST ]
--------------------------------------------------------------
Executing speedtest (this may take 30-60 seconds)
Speedtest completed successfully

[ RESULTS ]
--------------------------------------------------------------
Download Speed  : 357.32 Mbps
Upload Speed    : 41.93 Mbps
Ping Latency    : 12.5 ms
Ping Jitter     : 0.8 ms
Packet Loss     : 0%
ISP             : Comcast Cable
External IP     : 73.XXX.XXX.XXX
Server Name     : Speedtest.net Server
Server Location : Seattle, WA
Server Host     : speedtest.example.net
Server IP       : 198.XXX.XXX.XXX
Result URL      : https://www.speedtest.net/result/c/a1b2c3d4-e5f6

[ SUPEROPS SYNC ]
--------------------------------------------------------------
Sent Download Speed to SuperOps
Sent Upload Speed to SuperOps
Sent ISP to SuperOps
Sent Speedtest URL to SuperOps
All custom fields synchronized successfully

[ FINAL STATUS ]
--------------------------------------------------------------
Status : Success
Metrics captured and synchronized to SuperOps

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v1.0.0** (2025-10-31): Initial Style A compliant version with SuperOps integration

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/speedtest_to_superops.ps1)

---

### windows_product_key_to_superops.ps1

#### Overview

Retrieves the Windows product key from the local machine's registry by decoding the DigitalProductId value and sends it to a SuperOps custom field for asset management and license tracking. Designed for unattended execution in RMM environments to automatically populate license information.

#### Purpose

Automates Windows product key collection and synchronization to SuperOps for license tracking and asset management. Eliminates manual key retrieval and ensures consistent documentation.

#### Prerequisites

- PowerShell 5.1 or later
- SuperOps RMM agent installed and module available
- `$SuperOpsModule` variable must be defined by SuperOps agent
- Registry access to read Windows product information

#### Configuration

##### Required Inputs

All inputs are hardcoded within the script body:

- **CustomFieldName**: The name of the SuperOps custom field to populate (default: 'Windows Product Key')
- **RegistryKeyPath**: Registry path where DigitalProductId is stored (default: 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion')

##### Settings

- Decodes DigitalProductId using standard Windows key algorithm
- Sends decoded product key to SuperOps custom field
- Uses SuperOps module's `Send-CustomField` function
- Product key format: XXXXX-XXXXX-XXXXX-XXXXX-XXXXX

#### Behavior

1. Validates configuration inputs
2. Reads DigitalProductId from registry
3. Converts binary product ID to readable product key format
4. Sends product key to specified SuperOps custom field
5. If product key cannot be retrieved, reports error and exits

##### Product Key Decoding

The script uses the standard Microsoft product key decoding algorithm:
- Reads 164-byte DigitalProductId from registry
- Extracts product key data starting at byte offset 52
- Decodes using character set: BCDFGHJKMPQRTVWXY2346789
- Formats with dashes every 5 characters

#### Security Notes

- Product key is sent to SuperOps (no secrets in local logs)
- Registry read is non-destructive
- Product key is considered sensitive licensing data

#### Endpoints

- SuperOps API (via Send-CustomField function)

#### Exit Codes

- 0: Success
- 1: Failure

#### Example Output

```
[ INPUT VALIDATION ]
--------------------------------------------------------------
CustomFieldName : Windows Product Key
RegistryKeyPath : HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion

[ RETRIEVE PRODUCT KEY ]
--------------------------------------------------------------
Reading DigitalProductId from registry...
Decoding product key...
Product Key     : XXXXX-XXXXX-XXXXX-XXXXX-XXXXX

[ SEND TO SUPEROPS ]
--------------------------------------------------------------
Sending to custom field: Windows Product Key
SuperOps update successful

[ FINAL STATUS ]
--------------------------------------------------------------
Product key retrieved and sent to SuperOps successfully.

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v1.0.0** (2025-10-31): Initial Style A compliant release with Windows product key retrieval and SuperOps integration

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/windows_product_key_to_superops.ps1)

---

## RMM Agent Management

### superops_agent_install.ps1

#### Overview

Downloads and installs the SuperOps RMM agent on Windows systems using automated MSI deployment.

#### Purpose

Automates the deployment of the SuperOps RMM agent across Windows endpoints. Handles the complete installation workflow: downloading the MSI installer from a provided URL, executing a silent installation, and cleaning up temporary files.

#### Prerequisites

- PowerShell 5.1 or later
- Administrator privileges
- Internet access
- AGENT_URL environment variable (provided by RMM platform)

#### Configuration

**Environment Variable:**
- **AGENT_URL**: Download URL for SuperOps agent MSI (injected by RMM platform)

#### Behavior

- Validates AGENT_URL is set
- Downloads installer from URL
- Performs silent MSI installation
- Cleans up installer file after completion

#### Security Notes

- No secrets hardcoded
- Agent URL from environment variable
- Uses standard Windows Installer security

#### Exit Codes

- 0: Success
- 1: Failure

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/superops_agent_install.ps1)

---

### superops_service_restart.ps1

#### Overview

Restarts SuperOps RMM agent services on Windows systems for troubleshooting connectivity issues or applying configuration changes.

#### Purpose

Provides a quick way to restart the SuperOps agent service when needed for troubleshooting or after configuration changes.

#### Prerequisites

- PowerShell 5.1 or later
- Administrator privileges
- SuperOps agent installed

#### Configuration

**Hardcoded Input:**
- **ServicePattern**: "SuperOps*" (wildcard for service discovery)

#### Behavior

- Searches for services matching pattern
- Restarts each found service with -Force
- Reports status of each service
- Waits for services to fully restart

#### Security Notes

- Requires admin privileges
- Only affects SuperOps services
- No configuration changes made

#### Exit Codes

- 0: Success
- 1: Failure

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/superops_service_restart.ps1)

---

### superops_tray_icon_always_show.ps1

#### Overview

Configures Windows system tray settings to always show the SuperOps RMM agent tray icon.

#### Purpose

Ensures the SuperOps tray icon remains visible in the system tray notification area rather than being hidden in the overflow area.

#### Prerequisites

- PowerShell 5.1 or later
- Runs in user context (HKCU registry)
- SuperOps agent installed

#### Configuration

**Hardcoded Inputs:**
- **NotifyIconPath**: "HKCU:\Control Panel\NotifyIconSettings"
- **SearchPattern**: "*superops*"

#### Behavior

- Scans all notification icon registry entries
- Searches for SuperOps-related entries
- Sets IsPromoted=1 for matches (makes icon always visible)
- No restart required

#### Security Notes

- Modifies current user registry only
- Does not affect system-wide settings
- Read-only detection, write only to IsPromoted value

#### Exit Codes

- 0: Success
- 1: Failure

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/superops-tray-icon-always-show.ps1)

---

### superops_agent_uninstall_macos_alt_path.sh

#### Overview

Uninstalls the SuperOps agent from macOS systems by executing the agent's
built-in uninstall script from an alternate path.

#### Purpose

Automates the uninstallation of the SuperOps RMM agent from macOS endpoints from a non-standard path.

#### Prerequisites

- The uninstall script must exist at the specified path.
- The user running the script must have sudo privileges.

#### Configuration

##### Required Inputs

- None.

##### Settings

- None.

#### Behavior

- Executes the uninstall script with sudo privileges.

#### Security Notes

- This script runs with sudo privileges and will remove software from the system.

#### Endpoints

- None.

#### Exit Codes

- 0: Success
- 1: Failure

#### Example Output

```
[ OPERATION ]
Attempting to uninstall SuperOps agent from alternate path...
[ FINAL STATUS ]
SuperOps agent uninstallation from alternate path completed.
```

#### Version History

- **v1.0.0** (2025-11-02) - Initial version, extracted from SuperOps.

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/superops_agent_uninstall_macos_alt_path.sh)



### superops_agent_install_macos.sh

#### Overview

Downloads and installs the SuperOps RMM agent on macOS systems using PKG installer format.

#### Purpose

Automates macOS agent deployment with PKG installation, downloading from URL and executing silent install.

#### Prerequisites

- Bash shell
- macOS operating system
- Sudo privileges
- Internet access
- PKGURL environment variable (provided by RMM platform)

#### Configuration

**Environment Variable:**
- **PKGURL**: Download URL for SuperOps agent PKG (injected by RMM platform)

#### Behavior

- Validates PKGURL is set
- Downloads PKG to /Users/Shared
- Executes installer with sudo to root (/)
- Reports file size and installation status

#### Security Notes

- No secrets hardcoded
- PKG URL from environment variable
- Requires sudo elevation
- Standard macOS installer security

#### Exit Codes

- 0: Success
- 1: Failure

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/superops_agent_install_macos.sh)

---

### superops_agent_uninstall_linux.sh

#### Overview

Uninstalls SuperOps RMM agent from Linux systems by executing the agent's built-in uninstall script.

#### Purpose

Provides clean agent removal on Linux by running the vendor-provided uninstall script.

#### Prerequisites

- Bash shell
- Linux operating system
- Root/sudo privileges
- SuperOps agent installed

#### Configuration

**Hardcoded Input:**
- **UninstallScriptPath**: "/opt/superopsrmm/uninstall.sh"

#### Behavior

- Validates uninstall script exists
- Sets executable permissions
- Executes vendor uninstall script
- Reports completion status

#### Security Notes

- Executes only official SuperOps uninstall script
- Requires root privileges
- No data transmission

#### Exit Codes

- 0: Success
- 1: Failure

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/superops_agent_uninstall_linux.sh)

---

### superops_agent_uninstall_macos.sh

#### Overview

Uninstalls SuperOps RMM agent from macOS systems by executing the agent's built-in uninstall script.

#### Purpose

Provides clean agent removal on macOS by running the vendor-provided uninstall script with sudo.

#### Prerequisites

- Bash shell
- macOS operating system
- Sudo privileges
- SuperOps agent installed

#### Configuration

**Hardcoded Input:**
- **UninstallScriptPath**: "/Library/superops/uninstall.sh"

#### Behavior

- Validates uninstall script exists
- Executes vendor uninstall script with sudo
- Removes services and launch agents
- Reports completion status

#### Security Notes

- Executes only official SuperOps uninstall script
- Requires sudo elevation
- No data transmission

#### Exit Codes

- 0: Success
- 1: Failure

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/superops_agent_uninstall_macos.sh)

---

### superops_agent_uninstall_windows_legacy.ps1

#### Overview

Uninstalls the legacy SuperOps agent on Windows systems using the product's
IdentifyingNumber. This script is intended for environments where the agent
cannot be uninstalled via standard methods or newer uninstallers.

#### Purpose

Automates the deployment of the SuperOps RMM agent across Windows endpoints. Handles the complete installation workflow: downloading the MSI installer from a provided URL, executing a silent installation, and cleaning up temporary files.

#### Prerequisites

- PowerShell 2.0 or later.
- Administrative privileges are required to uninstall software.
- WMI service must be running.

#### Configuration

##### Required Inputs

- None. The IdentifyingNumber is hardcoded within the script.

##### Settings

- None.

#### Behavior

- Queries WMI for products matching the hardcoded IdentifyingNumber.
- Invokes the Uninstall method on any found product.
- Designed for silent, unattended execution.

#### Security Notes

- This script does not handle sensitive data or credentials.
- The IdentifyingNumber is publicly known for the SuperOps agent.

#### Endpoints

- Local WMI service.

#### Exit Codes

- 0: Success (product uninstalled or not found).
- 1: Failure (e.g., insufficient permissions, WMI error).

#### Example Output

```
[ OPERATION ]
Attempting to uninstall SuperOps agent with IdentifyingNumber '{3BB93941-0FBF-4E6E-CFC2-01C0FA4F9301}'...
[ FINAL STATUS ]
SuperOps agent uninstallation completed.
```

#### Version History

- **v1.0.0** (2025-11-02) - Initial version, extracted from SuperOps.

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/superops_agent_uninstall_windows_legacy.ps1)

---

### superops_agent_reinstall_macos.sh

#### Overview

Performs complete reinstallation of SuperOps RMM agent on macOS by uninstalling current version and installing new version from URL.

#### Purpose

Useful for agent upgrades or fixing corrupted installations. Uses background process to ensure clean uninstall before installing new version.

#### Prerequisites

- Bash shell
- macOS operating system
- Sudo privileges
- Internet access
- SuperOps agent currently installed
- PKGURL environment variable (provided by RMM platform)

#### Configuration

**Environment Variable:**
- **PKGURL**: Download URL for new SuperOps agent PKG

**Hardcoded Inputs:**
- **UninstallScriptPath**: "/Library/superops/uninstall.sh"
- **AgentDirectory**: "/Library/superops"
- **DownloadDirectory**: "/tmp"

#### Behavior

- Validates PKGURL and uninstall script exist
- Starts background reinstall process
- Background waits for uninstall completion (5s polling)
- Executes current agent uninstall script
- Background downloads and installs new agent
- Cleans up download file

#### Security Notes

- No secrets hardcoded
- New agent URL from environment variable
- Uses official SuperOps uninstall script
- Requires sudo elevation
- Standard macOS installer security

#### Exit Codes

- 0: Success
- 1: Failure

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/superops_agent_reinstall_macos.sh)

---

### superops_agent_uninstall_windows.ps1

#### Overview

Uninstalls the SuperOps RMM agent from Windows systems using a two-tier approach: first attempting to use the vendor's official uninstall program, then falling back to registry-based MSI uninstallation if the vendor uninstaller is not found.

#### Purpose

Provides reliable agent removal on Windows with automatic fallback methods. Unlike the legacy GUID-based approach, this script searches for the vendor's official uninstaller first and can handle different agent versions without hardcoded product codes.

#### Prerequisites

- PowerShell 5.1 or later
- Administrator privileges
- SuperOps RMM agent currently installed

#### Configuration

**Hardcoded Inputs:**
- **SuperOpsInstallPaths**: Array of common installation directories to check
  - `${env:ProgramFiles}\SuperOps`
  - `${env:ProgramFiles(x86)}\SuperOps`
  - `${env:ProgramData}\SuperOps`
- **UninstallRegistryPaths**: Registry paths to search for uninstall information
  - `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall`
  - `HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall`
- **ProductNamePattern**: `*SuperOps*` (wildcard for registry search)
- **SilentUninstallArgs**: `/qn /norestart` (MSI silent uninstall arguments)

#### Behavior

**Method 1: Vendor Uninstaller (Preferred)**
- Searches common installation paths for uninstall.exe
- Executes vendor's official uninstaller if found
- Reports exit code and status

**Method 2: Registry-based MSI Uninstall (Fallback)**
- Searches registry for SuperOps installation entries
- Extracts UninstallString and product code
- Executes MSI uninstall with silent parameters
- Handles both GUID-based and direct command uninstall strings

#### Security Notes

- No secrets hardcoded
- Requires administrator elevation
- No network calls required
- Uses vendor's official uninstall method when available
- Falls back to standard MSI uninstall procedures

#### Exit Codes

- 0: Success
- 1: Failure (agent not found or uninstall failed)

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/superops_agent_uninstall_windows.ps1)

---

### superops_agent_uninstaller.ps1

#### Overview

Performs a quiet uninstallation of the SuperOps RMM Agent using the MSI ProductCode GUID. Reports which uninstall method (WMI or CIM) was used, provides diagnostic information such as version, publisher, and registry path detected, and checks for leftover services to suggest manual cleanup commands.

#### Purpose

Provides a reliable way to remove SuperOps RMM agent from endpoints with automatic fallback methods and post-uninstall cleanup detection.

#### Prerequisites

- PowerShell 5.1 or later
- Run as Administrator
- `$SuperOpsModule` must be imported on line 1 for SuperOps execution

#### Configuration

##### Required Inputs

None at runtime. The IdentifyingNumber GUID for the SuperOps Agent MSI is hardcoded in the script:

- **ProductGUID**: `{3BB93941-0FBF-4E6E-CFC2-01C0FA4F9301}`

#### Behavior

- Queries WMI for product info and attempts uninstall
- If WMI fails, queries CIM for the same GUID and attempts uninstall
- Prints product details (name, version, publisher, method used)
- Reports clear success or error messages in Style A format
- If no product entry is found, reports as "Already removed" but does not fail
- Performs a post-uninstall service check to detect leftover services and display cleanup commands

##### Post-Uninstall Service Check

After uninstall attempt, the script searches for services matching "SuperOps" or "RMM" patterns. If found, it displays:
- Service name and display name
- Manual cleanup command: `sc.exe delete "ServiceName"`

#### Security Notes

- No secrets handled
- Do not paste API keys
- Logs never print secrets

#### Exit Codes

- 0: Success (uninstall executed, or product already absent)
- 1: Script error occurred

#### Example Output

```
[ TARGET PARAMETERS ]
--------------------------------------------------------------
 Product GUID             : {3BB93941-0FBF-4E6E-CFC2-01C0FA4F9301}

[ UNINSTALL ACTION ]
--------------------------------------------------------------
 STATUS                   : Attempting uninstall via WMI...
 PRODUCT NAME             : SuperOps RMM Agent
 PRODUCT VERSION          : 2.4.0
 PUBLISHER                : SuperOps Inc.
 METHOD USED              : WMI (Win32_Product)
 RESULT                   : UNINSTALL SUCCESSFUL VIA WMI

[ POST-UNINSTALL SERVICE CHECK ]
--------------------------------------------------------------
 STATUS                   : Checking for leftover services (SuperOps/RMM)...
 WARNING                  : LEFTOVER SERVICES FOUND. MANUAL DELETION MAY BE NEEDED.

  - Found Service         : SuperOps Service (SuperOpsSvc)
    Cleanup Command       : sc.exe delete "SuperOpsSvc"

[ FINAL STATUS ]
--------------------------------------------------------------
UNINSTALL PROCESS FINISHED.

[ SCRIPT COMPLETED ]
--------------------------------------------------------------
```

#### Version History

- **v1.2.2** (2025-08-20): Treats missing product as success (already removed)
- **v1.2.1** (2025-08-20): Fixed cleanup command string formatting
- **v1.2.0** (2025-08-20): Added post-uninstall service check
- **v1.1.0** (2025-08-20): Added product details reporting
- **v1.0.0** (2025-08-20): Initial script creation

#### Links

- [View Script Source](https://github.com/limehawk/rmm-scripts/blob/main/scripts/superops_agent_uninstaller.ps1)

---

[Back to Home](Home.md)

---
icon: broom-wide
---

# PowerShell MSSQL cleanup script

### **PowerShell cleanup script**

Save the following as `Remove-SQLServer-All.ps1`.

It uses Windows Installer to uninstall registered products rather than simply hiding their Control Panel entries. It also records uninstall results and skips directory cleanup if database files are found or an uninstall fails.

```powershell

#requires -RunAsAdministrator
[CmdletBinding()]
param()

$ErrorActionPreference = "Continue"

$LogRoot = "C:\SQL-Removal-Backup"
New-Item -ItemType Directory -Path $LogRoot -Force | Out-Null
$LogFile = Join-Path $LogRoot ("Removal-{0}.log" -f (Get-Date -Format "yyyyMMdd-HHmmss"))

Start-Transcript -Path $LogFile -Force

$UninstallRoots = @(
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*",
    "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*"
)

$ProductPattern = '(?i)SQL Server 2019|SQL Server 2022|SQL Server Management Studio.*20|SQL Server Management Studio.*22|SQL Server Management Studio Language Pack'

$Failed = $false

Write-Host "`n===== STEP 1: DISCOVER SQL PRODUCTS =====" -ForegroundColor Cyan

$Products = @(
    Get-ItemProperty $UninstallRoots -ErrorAction SilentlyContinue |
    Where-Object { $_.DisplayName -match $ProductPattern } |
    Sort-Object PSChildName -Unique
)

$Products | Select-Object DisplayName, DisplayVersion, PSChildName |
    Format-Table -AutoSize

Write-Host "`n===== STEP 2: STOP SQL SERVICES =====" -ForegroundColor Cyan

$ServicePattern = '(?i)^(MSSQL|SQLSERVERAGENT|MSSQLServerOLAPService|MSOLAP|SSAS|SSIS|MsDtsServer|ReportServer|SQLBrowser|SQLWriter|SSASTELEMETRY|SQLTELEMETRY)'

$SQLServices = Get-CimInstance Win32_Service |
    Where-Object {
        $_.Name -match $ServicePattern -or
        $_.DisplayName -match '(?i)SQL Server|Analysis Services|Integration Services|Reporting Services'
    }

foreach ($Service in $SQLServices) {
    if ($Service.State -eq "Running") {
        Write-Host "Stopping $($Service.Name)"
        Stop-Service -Name $Service.Name -Force -ErrorAction SilentlyContinue
    }
}

Write-Host "`n===== STEP 3: UNINSTALL SQL PRODUCTS =====" -ForegroundColor Cyan

foreach ($Product in $Products) {

    $Name = $Product.DisplayName
    $Code = $Product.PSChildName

    Write-Host "`nProcessing: $Name" -ForegroundColor Yellow

    # MSI product
    if ($Code -match '^\{[0-9A-Fa-f-]{36}\}$') {

        $MsiLog = Join-Path $LogRoot (
            "MSI-{0}.log" -f ($Code -replace '[{}]', '')
        )

        $Arguments = "/x $Code /qn /norestart /L*v `"$MsiLog`""

        $Process = Start-Process -FilePath "msiexec.exe" `
            -ArgumentList $Arguments -Wait -PassThru

        Write-Host "MSI exit code: $($Process.ExitCode)"

        if ($Process.ExitCode -notin @(0, 1605, 1614, 3010)) {
            Write-Warning "Uninstall failed for $Name. See $MsiLog"
            $Failed = $true
        }
    }

    # SSMS 22 - Visual Studio Installer
    elseif ($Name -match '(?i)SQL Server Management Studio 22' -and
            $Product.UninstallString -match '^"([^"]+)"\s+uninstall\s+--installPath\s+"([^"]+)"') {

        $Installer = $Matches[1]
        $InstallPath = $Matches[2]

        if (Test-Path $Installer) {
            $Process = Start-Process -FilePath $Installer `
                -ArgumentList "uninstall --installPath `"$InstallPath`" --quiet --norestart" `
                -Wait -PassThru

            Write-Host "SSMS 22 exit code: $($Process.ExitCode)"

            if ($Process.ExitCode -notin @(0, 3010)) {
                $Failed = $true
            }
        }
        else {
            Write-Warning "SSMS 22 installer not found: $Installer"
            $Failed = $true
        }
    }

    # Other registered products without an MSI product code
    elseif ($Product.QuietUninstallString) {

        if ($Product.QuietUninstallString -match '^"([^"]+)"\s*(.*)$') {
            $Installer = $Matches[1]
            $Arguments = $Matches[2]

            if (Test-Path $Installer) {
                $Process = Start-Process -FilePath $Installer `
                    -ArgumentList $Arguments -Wait -PassThru

                Write-Host "Exit code: $($Process.ExitCode)"

                if ($Process.ExitCode -notin @(0, 3010)) {
                    $Failed = $true
                }
            }
            else {
                Write-Warning "Installer not found: $Installer"
                $Failed = $true
            }
        }
    }
    else {
        Write-Warning "No supported uninstaller found for $Name"
    }
}

Write-Host "`n===== STEP 4: REMOVE STALE CONTROL PANEL PARENT ENTRIES =====" -ForegroundColor Cyan

foreach ($Root in $UninstallRoots) {
    Get-ChildItem $Root -ErrorAction SilentlyContinue | ForEach-Object {
        $Entry = Get-ItemProperty $_.PSPath -ErrorAction SilentlyContinue

        if (
            $Entry.DisplayName -match '^Microsoft SQL Server (2019|2022) \(64-bit\)$' -and
            $_.PSChildName -notmatch '^\{[0-9A-Fa-f-]{36}\}$' -and
            [string]::IsNullOrWhiteSpace($Entry.UninstallString)
        ) {
            Write-Host "Removing stale entry: $($Entry.DisplayName)"
            Remove-Item $_.PSPath -Recurse -Force -ErrorAction SilentlyContinue
        }
    }
}

Write-Host "`n===== STEP 5: REMOVE ORPHANED SQL SERVICES =====" -ForegroundColor Cyan

# Delete only services whose executable is no longer present.
foreach ($Service in (Get-CimInstance Win32_Service | Where-Object {
    $_.Name -match $ServicePattern -or
    $_.DisplayName -match '(?i)SQL Server|Analysis Services|Integration Services|Reporting Services'
})) {
    $Executable = $null

    if ($Service.PathName -match '^\s*"([^"]+)"') {
        $Executable = $Matches[1]
    }
    elseif ($Service.PathName -match '^\s*(\S+\.exe)') {
        $Executable = $Matches[1]
    }

    if ($Executable -and -not (Test-Path $Executable)) {
        Write-Host "Deleting orphaned service: $($Service.Name)"
        sc.exe delete $Service.Name
    }
    elseif ($Executable) {
        Write-Warning "Service executable still exists; leaving service registered: $($Service.Name)"
    }
}

Write-Host "`n===== STEP 6: CHECK FOR DATABASE FILES =====" -ForegroundColor Cyan

$SQLDirectories = @(
    "C:\Program Files\Microsoft SQL Server",
    "C:\Program Files (x86)\Microsoft SQL Server",
    "C:\ProgramData\Microsoft\SQL Server",
    "C:\Program Files\Microsoft SQL Server Management Studio 20",
    "C:\Program Files\Microsoft SQL Server Management Studio 22"
)

$DataExtensions = @("*.mdf", "*.ndf", "*.ldf", "*.bak", "*.trn")

$DataFiles = foreach ($Directory in $SQLDirectories) {
    if (Test-Path $Directory) {
        Get-ChildItem $Directory -Recurse -File -Include $DataExtensions `
            -ErrorAction SilentlyContinue
    }
}

if ($DataFiles) {
    Write-Warning "Database or backup files were found. Directory cleanup is being skipped."
    $DataFiles | Select-Object FullName, Length | Format-Table -AutoSize
}
elseif ($Failed) {
    Write-Warning "At least one uninstall failed. Directory cleanup is being skipped."
}
else {
    Write-Host "No database or backup files found in the standard SQL folders."

    foreach ($Directory in $SQLDirectories) {
        if (Test-Path $Directory) {
            Write-Host "Removing: $Directory"
            Remove-Item $Directory -Recurse -Force -ErrorAction Continue
        }
    }
}

Write-Host "`n===== STEP 7: FINAL VERIFICATION =====" -ForegroundColor Cyan

$RemainingProducts = @(
    Get-ItemProperty $UninstallRoots -ErrorAction SilentlyContinue |
    Where-Object { $_.DisplayName -match $ProductPattern }
)

$RemainingServices = Get-CimInstance Win32_Service |
    Where-Object {
        $_.Name -match $ServicePattern -or
        $_.DisplayName -match '(?i)SQL Server|Analysis Services|Integration Services|Reporting Services'
    }

Write-Host "`nRemaining SQL applications:"
$RemainingProducts | Select-Object DisplayName, DisplayVersion |
    Format-Table -AutoSize

Write-Host "`nRemaining SQL services:"
$RemainingServices | Select-Object Name, State, PathName |
    Format-Table -AutoSize

Write-Host "`nUninstall failure detected: $Failed"
Write-Host "Log directory: $LogRoot"

Stop-Transcript

Write-Host "`nCleanup completed. Review the log before restarting Windows." -ForegroundColor Green

```

### **2. Execute the script**

Open elevated PowerShell in the folder where you saved it:

```
Set-ExecutionPolicy -Scope Process Bypass -Force

.\Remove-SQLServer-All.ps1
```

### **3. After the script finishes**

Restart Windows:

```
Restart-Computer
```

Then verify:

```
Get-Service | Where-Object {
    $_.Name -match 'MSSQL|SQLSERVERAGENT|MSOLAP|SSIS|SSAS'
}

Get-ItemProperty @(
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*",
    "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*"
) -ErrorAction SilentlyContinue |
Where-Object {
    $_.DisplayName -match 'SQL Server 2019|SQL Server 2022|SQL Server Management Studio'
} |
Select-Object DisplayName, DisplayVersion
```

<br>

**Important limitations:**

* The script preserves database and backup files found in the standard SQL installation folders. It does not search every drive for custom database locations.
* It does not reset WMI, delete Windows performance counters, or remove unrelated SQL client software.
* Failed MSI uninstalls are logged and prevent automatic directory cleanup.
* Review `C:\SQL-Removal-Backup` for the logs and registry backup files.

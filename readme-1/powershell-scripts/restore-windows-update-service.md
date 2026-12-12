---
icon: rotate
---

# Restore Windows Update Service

The below script will restore windows server update services if it is corrupted.\
<br>

```ps1
function Restore-WUService {
    param(
        [string]$Name,
        [string]$DisplayName,
        [string]$Description,
        [string]$DllPath,
        [string]$PreferredEntry,
        [string]$StartMode = "delayed-auto",
        [string]$Depend = "rpcss"
    )
 
    if (Get-Service $Name -ErrorAction SilentlyContinue) {
        Write-Host "[OK] $Name already exists." -ForegroundColor Green
        return
    }
    if (-not (Test-Path $DllPath)) {
        Write-Host "[WARN] $DllPath not found for $Name (run DISM /sfc if needed)." -ForegroundColor Yellow
        return
    }
 
    $raw = [System.Text.Encoding]::ASCII.GetString([IO.File]::ReadAllBytes($DllPath))
    $entry = if ($PreferredEntry -and $raw.Contains("`0$PreferredEntry`0")) { $PreferredEntry } else { "ServiceMain" }
 
    sc.exe create $Name binPath= "C:\Windows\System32\svchost.exe -k netsvcs -p" type= share start= $StartMode DisplayName= "$DisplayName" depend= $Depend | Out-Null
    sc.exe description $Name "$Description" | Out-Null
    sc.exe sidtype $Name unrestricted | Out-Null
 
    $regDll = $DllPath -replace "^C:\\Windows", "%SystemRoot%"
    reg.exe add "HKLM\SYSTEM\CurrentControlSet\Services\$Name\Parameters" /v ServiceDll /t REG_EXPAND_SZ /d "$regDll" /f | Out-Null
    reg.exe add "HKLM\SYSTEM\CurrentControlSet\Services\$Name\Parameters" /v ServiceMain /t REG_SZ /d "$entry" /f | Out-Null
    reg.exe add "HKLM\SYSTEM\CurrentControlSet\Services\$Name\Parameters" /v ServiceDllUnloadOnStop /t REG_DWORD /d 1 /f | Out-Null
 
    Write-Host "[FIXED] Restored $Name (DLL: $DllPath, Entry: $entry)" -ForegroundColor Cyan
}
 
# 1. Restore all missing Windows Update services
Restore-WUService -Name "wuauserv" -DisplayName "Windows Update" -Description "Enables the detection, download, and installation of updates for Windows and other programs." -DllPath "C:\Windows\System32\wuaueng.dll" -PreferredEntry "WUServiceMain" -StartMode "demand"
 
$usoDll = if (Test-Path "C:\Windows\System32\usocore.dll") { "C:\Windows\System32\usocore.dll" } else { "C:\Windows\System32\usosvc.dll" }
Restore-WUService -Name "UsoSvc" -DisplayName "Update Orchestrator Service" -Description "Manages Windows Updates." -DllPath $usoDll -PreferredEntry "UsoServiceMain" -StartMode "delayed-auto"
 
Restore-WUService -Name "BITS" -DisplayName "Background Intelligent Transfer Service" -Description "Transfers files in the background using idle network bandwidth." -DllPath "C:\Windows\System32\qmgr.dll" -PreferredEntry "ServiceMain" -StartMode "delayed-auto"
 
Restore-WUService -Name "DoSvc" -DisplayName "Delivery Optimization" -Description "Performs content delivery optimization tasks" -DllPath "C:\Windows\System32\dosvc.dll" -PreferredEntry "DoServiceMain" -StartMode "delayed-auto"
 
# 2. Ensure all 4 are in Svchost\netsvcs
$svchostPath = "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Svchost"
$netsvcs = (Get-ItemProperty $svchostPath).netsvcs
$missing = @("wuauserv", "UsoSvc", "BITS", "DoSvc") | Where-Object { $netsvcs -notcontains $_ }
if ($missing.Count -gt 0) {
    Set-ItemProperty -Path $svchostPath -Name "netsvcs" -Value ($netsvcs + $missing)
    Write-Host "[NOTE] Added $($missing -join ', ') to Svchost\netsvcs. Reboot recommended." -ForegroundColor Yellow
}
 
# 3. Start and verify
Start-Service wuauserv, UsoSvc, BITS, DoSvc -ErrorAction SilentlyContinue
Get-Service wuauserv, UsoSvc, BITS, DoSvc -ErrorAction SilentlyContinue
```



{% hint style="info" %}
If you face issues graphically then need to update by "sconfig"

&#x20;

Run **sconfig** in cmd and select 6 for update security patches
{% endhint %}

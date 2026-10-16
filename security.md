
* **DCOM 的網路存取(EnableDCOM 從 Y 改成 N)**

也就是「別台電腦透過網路,遠端呼叫你電腦上的 COM 元件」這個功能


***
* 1 .防火牆: 封鎖常見資安攻擊 Port

* 2 .服務: 停用不必要服務

* 3 .Win 不需要服務，VSCode 不需要服務，停用

* 4 . 關閉 Wake-on-LAN  

* 5 .資源監視器: 查看異常網路流量
```
New-NetFirewallRule -DisplayName "永久封鎖 RPC TCP 135" -Direction Inbound -Protocol TCP -LocalPort 135 -Action Block -Profile Any
New-NetFirewallRule -DisplayName "永久封鎖 NetBIOS TCP 139" -Direction Inbound -Protocol TCP -LocalPort 139 -Action Block -Profile Any
New-NetFirewallRule -DisplayName "永久封鎖 SMB TCP 445" -Direction Inbound -Protocol TCP -LocalPort 445 -Action Block -Profile Any
```

```
把 <PID> 換成你看到的那個實際數字

Get-CimInstance Win32_Service -Filter "ProcessId=<PID>" | Select-Object Name, DisplayName, State

Get-CimInstance Win32_Service -Filter "ProcessId=3364" | Select-Object Name, DisplayName, State
```

* vm 封鎖 135


1 .先建立規則:


```
New-NetFirewallRule -DisplayName "Block VM to Host and LAN" -Direction Outbound -Action Block -Protocol Any -RemoteAddress 192.168.0.0/24,192.168.56.0/24,192.168.64.1 -Profile Any -Enabled True
```
成功會印出規則內容,沒有紅字。

2 .再確認規則存在:


```
Get-NetFirewallRule -DisplayName "Block VM to Host and LAN" | Select DisplayName,Enabled,Action,Direction
```
3 .最後測試(整段複製貼上):

```
foreach ($p in 135,49664,49665,49666,49667,49669) {
  $r = Test-NetConnection 192.168.0.245 -Port $p -WarningAction SilentlyContinue
  "{0} -> {1}" -f $p,$r.TcpTestSucceeded
}
```

***


* **3389 (RDP)、445 (SMB)、5900 (VNC) 絕對不該暴露在公網**

* **明確封鎖規則**

新增 Inbound Block 規則（TCP+UDP），涵蓋 FTP(21)、Telnet(23)、SMB/RPC(135,137-139,445)、RDP(3389)、VNC(5900)、MSSQL(1433/1434)、MySQL(3306)、PostgreSQL(5432)、Redis(6379)、MongoDB(27017)、NFS/RPCbind(111,2049)、經典後門埠(4444,31337,6666-6667) — 套用在所有網路設定檔

***

**指令**

LLMNR (Link-Local Multicast Name Resolution，連結本地多點傳送名稱解析) 是微軟設計的一套協定，用在 Port UDP 5355。

微軟自己的 STIG/CIS 安全基準也建議關閉。

```
# TCP 封鎖規則
$blockPorts = @(21,23,135,137,138,139,445,512,513,514,1433,1434,2049,3306,3389,4444,5432,5900,6379,6666,6667,27017,31337,111)

New-NetFirewallRule -DisplayName "PersonalHardening-Block-Inbound" `
    -Direction Inbound -Action Block -Protocol TCP -LocalPort $blockPorts `
    -Profile Any -Enabled True `
    -Description "Explicit block of high-risk/attack-prone ports for personal-use hardening"

# UDP 封鎖規則
$udpBlockPorts = @(137,138,111,2049,1434)

New-NetFirewallRule -DisplayName "PersonalHardening-Block-Inbound-UDP" `
    -Direction Inbound -Action Block -Protocol UDP -LocalPort $udpBlockPorts `
    -Profile Any -Enabled True `
    -Description "Explicit block of high-risk UDP ports for personal-use hardening"

```

***

**Print Spooler（列印服務）是知名的高風險服務——著名的 PrintNightmare 漏洞（CVE-2021-34527）** 就是透過這個服務達成遠端程式碼執行/權限提升，微軟至今仍持續修補相關漏洞。你沒有印表機需求的話，直接關閉是正確的做法。

***

| 檢查項 | 結果 |
| --- | --- |
| NetBIOS（137/138/139） | ✅ 完全消失（這次連 VMware 虛擬網卡都沒出現，可能是 VMnet 服務還沒啟動） |
| LLMNR（5355） | ✅ 消失 |
| mDNS（5353） | ✅ 消失 |
| 高風險 Port 清單（21/22/23/3389/445/3306…等） | ✅ 一個都沒出現 |

***

* **Edge/Chromium 有一個官方支援的企業原則(Policy)可以直接停用 Google Cast/區網裝置投放功能(這連帶會停用它的 mDNS 本機探索),叫做 EnableMediaRouter。**

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
```
```
EnableMediaRouter : 0
PSPath            : Microsoft.PowerShell.Core\Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge
PSParentPath      : Microsoft.PowerShell.Core\Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft
PSChildName       : Edge
PSDrive           : HKLM
PSProvider        : Microsoft.PowerShell.Core\Registry
```
設定完成:EnableMediaRouter = 0 已寫入 HKLM:\SOFTWARE\Policies\Microsoft\Edge。


關閉並重開 Edge 後,可以在網址列輸入 edge://policy 查看 EnableMediaRouter 是否顯示為已套用,或再跑一次 netstat -ano 確認 5353 不再出現。

```
Write-Host "--- 登錄機碼確認 ---"
Get-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Edge" -Name "EnableMediaRouter" -ErrorAction SilentlyContinue

Write-Host "--- 是否還有 Edge 背景行程殘留 ---"
Get-Process -Name msedge* -ErrorAction SilentlyContinue | Select-Object Id, Path

Write-Host "--- 5353 是否還在監聽 ---"
netstat -ano | findstr ":5353"
```

all

```
# 1. 封鎖 SMB (445) 對外連入
Get-NetFirewallRule -DisplayName "Block-SMB-445-In" -ErrorAction SilentlyContinue | Remove-NetFirewallRule
New-NetFirewallRule -DisplayName "Block-SMB-445-In" -Direction Inbound -Action Block -Protocol TCP -LocalPort 445 -Profile Any -Enabled True

# 2. 停用所有啟用中網卡的 NetBIOS over TCP/IP (關閉 137/138/139)
Get-WmiObject -Class Win32_NetworkAdapterConfiguration -Filter "IPEnabled=True" | ForEach-Object {
    $r = $_.SetTcpipNetbios(2)
    Write-Host ("Interface {0} -> SetTcpipNetbios(2) ReturnValue: {1}" -f $_.Description, $r.ReturnValue)
}

# 3. 停用 LLMNR
$dnsPolicyPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $dnsPolicyPath)) { New-Item -Path $dnsPolicyPath -Force | Out-Null }
New-ItemProperty -Path $dnsPolicyPath -Name "EnableMulticast" -PropertyType DWord -Value 0 -Force | Out-Null
Write-Host "LLMNR disabled"

# 4. 停用 SSDP Discovery (關閉 1900)
Set-Service -Name SSDPSRV -StartupType Disabled
Stop-Service -Name SSDPSRV -Force -ErrorAction SilentlyContinue
Write-Host "SSDP service disabled"

Write-Host ""
Write-Host "=== Summary ==="
Get-NetFirewallRule -DisplayName "Block-SMB-445-In" | Select-Object DisplayName, Enabled
Get-ItemProperty -Path $dnsPolicyPath -Name "EnableMulticast"
Get-Service -Name SSDPSRV | Select-Object Name, Status, StartType
```

| 項目 | 方式 |
| --- | --- |
| 445(SMB) | 服務直接停用(LanmanServer) |
| 137/138/139(NetBIOS) | NetBIOS over TCP/IP 停用 |
| LLMNR(5355) | 登錄機碼原則 |
| mDNS(5353) | 登錄機碼(Dnscache) |
| SSDP(1900) | 服務停用 |
| Delivery Optimization(7680) | 原則設定 |

***

* **查看網路影像流量**

在 VM 裡:

```
按 Win + R,輸入 resmon,開啟「資源監視器」
切到 「網路」 分頁
找到 TEAMModelOS.exe 這一行
觀察右邊的 「傳送 (B/秒)」 和 「接收 (B/秒)」 欄位,持續看個 1-2 分鐘
```

***

「限制成只允許本機(127.0.0.1/localhost)存取」這個防護,擋的是別人從 VM 的實際網路 IP 連進來,但你自己用 localhost 存取時,走的本來就是本機迴圈(loopback)這條路——這條路不會被防火牆規則擋到。

用個比喻:

你現在的用法 = 從家裡走到自己家的廚房(localhost → 永遠暢通)

我們要擋的 = 別人從外面按你家門鈴進來(192.168.64.133:5001 → 這條路才會被擋)

```
Get-NetFirewallRule -DisplayName "Block-DevServer-5000-5001-In" -ErrorAction SilentlyContinue | Remove-NetFirewallRule
New-NetFirewallRule -DisplayName "Block-DevServer-5000-5001-In" -Direction Inbound -Action Block -Protocol TCP -LocalPort 5000,5001 -Profile Any -Enabled True

Get-NetFirewallRule -DisplayName "Block-DevServer-5000-5001-In" | Select-Object DisplayName, Enabled, Action, Direction
```

***

```
# 1. SMB - 直接停用服務(比防火牆封鎖更徹底)
Set-Service -Name LanmanServer -StartupType Disabled
Stop-Service -Name LanmanServer -Force -ErrorAction SilentlyContinue

# 2. 停用所有啟用中網卡的 NetBIOS over TCP/IP (關閉 137/138/139)
Get-WmiObject -Class Win32_NetworkAdapterConfiguration -Filter "IPEnabled=True" | ForEach-Object {
    $r = $_.SetTcpipNetbios(2)
    Write-Host ("Interface {0} -> SetTcpipNetbios(2) ReturnValue: {1}" -f $_.Description, $r.ReturnValue)
}

# 3. 停用 LLMNR
$dnsPolicyPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $dnsPolicyPath)) { New-Item -Path $dnsPolicyPath -Force | Out-Null }
New-ItemProperty -Path $dnsPolicyPath -Name "EnableMulticast" -PropertyType DWord -Value 0 -Force | Out-Null

# 4. 停用系統層級 mDNS
$mdnsPath = "HKLM:\SYSTEM\CurrentControlSet\Services\Dnscache\Parameters"
if (-not (Test-Path $mdnsPath)) { New-Item -Path $mdnsPath -Force | Out-Null }
New-ItemProperty -Path $mdnsPath -Name "EnableMDNS" -PropertyType DWord -Value 0 -Force | Out-Null

# 5. 停用 SSDP Discovery (關閉 1900)
Set-Service -Name SSDPSRV -StartupType Disabled
Stop-Service -Name SSDPSRV -Force -ErrorAction SilentlyContinue

# 6. 關閉 Delivery Optimization P2P 分享 (關閉 7680 對應的功能)
$doPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeliveryOptimization"
if (-not (Test-Path $doPath)) { New-Item -Path $doPath -Force | Out-Null }
New-ItemProperty -Path $doPath -Name "DODownloadMode" -PropertyType DWord -Value 0 -Force | Out-Null

Write-Host ""
Write-Host "=== Summary ==="
Get-Service -Name LanmanServer, SSDPSRV | Select-Object Name, Status, StartType
Get-ItemProperty -Path $dnsPolicyPath -Name "EnableMulticast"
Get-ItemProperty -Path $mdnsPath -Name "EnableMDNS"
Get-ItemProperty -Path $doPath -Name "DODownloadMode"
```

* [seclog](https://github.com/daniel-qa/main-job/wiki/seclog)


***

```
Stop-Process -Name "PerfWatson2" -Force -ErrorAction SilentlyContinue
```

***

* 關掉 oneDrive

* 效能相關(可考慮關閉)

```
Recall — Windows 11 24H2/25H2 內建的 AI 螢幕記錄功能，持續截圖並索引，隱私疑慮大，多數人用不到
背景 Copilot 服務 — 非必要時可透過 GPO/登錄機碼關閉，省電且減少背景資源佔用
Widgets(小工具) — 佔用啟動資源，多數人不常用
Xbox Game Bar 相關服務 — 沒在玩遊戲可停用
已連線的使用者體驗與遙測(DiagTrack) — 這是微軟蒐集診斷/遙測資料的服務，關閉可減少背景資源與網路傳輸(注意：這跟資安關係較小，主要是隱私與效能)

隱私相關(建議關閉)

廣告識別碼(用於個人化廣告投放)
「傳送選用診斷資料」(設定 → 隱私權與安全性 → 診斷與意見反應)
建議內容 / 動態磚建議 / 「取得使用這台裝置的相關提示」
```


* **關閉 Chrome 的 EnableMediaRouter 原則**

```
IN
$scriptPath = "C:\Users\adam\AppData\Local\Temp\claude\C--Users-adam\6cee7682-582e-48be-a886-d1da16292be3\scratchpad\harden8.ps1"
Start-Process powershell.exe -Verb RunAs -ArgumentList "-NoExit","-ExecutionPolicy","Bypass","-File","`"$scriptPath`""
Write-Output "Elevation prompt triggered - please click Yes on the UAC dialog"

OUT
Elevation prompt triggered - please click Yes on the UAC dialog
```

***

* **Windows 搜尋整合網頁/Bing 結果」這個功能關掉**

WebView2 行程是被 SearchHost.exe 呼叫的(--webview-exe-name=SearchHost.exe)，也就是 Windows 開始功能表/工作列搜尋在用它來顯示「網頁搜尋結果」(整合 Bing 搜尋、新聞卡片這類內容)。

***

* 找到真正原因了：Realtek 網卡驅動昨天被 Windows Update 更新過(驅動日期 2025-12-24)，新版驅動把「Shutdown Wake-On-Lan」這個選項改名/替換成一個新屬性 S5WakeOnLan(關機網路喚醒)，而這個新屬性預設是「開啟」，導致 Wake-on-LAN 又被重新啟用了 — 這不是設定被入侵或誰動了手腳，是驅動更新的副作用。

我現在把新的 S5WakeOnLan 也關掉。

***

這是完整的 harden-all.ps1，你可以複製存到固定位置（例如 C:\Users\daniel\harden-all.ps1），重設後用系統管理員身分執行：

```
$log = Join-Path $PSScriptRoot 'harden-all.log'
Start-Transcript -Path $log -Force | Out-Null
$ErrorActionPreference = 'Continue'
function Step($m) { Write-Host "`n== $m" -ForegroundColor Cyan }
function SetReg($path, $name, $val, $type = 'DWord') {
    if (-not (Test-Path $path)) { New-Item -Path $path -Force | Out-Null }
    New-ItemProperty -Path $path -Name $name -PropertyType $type -Value $val -Force | Out-Null
}
function NetOk { try { [bool](Resolve-DnsName api.anthropic.com -Type A -DnsOnly -ErrorAction Stop) -and (Test-NetConnection api.anthropic.com -Port 443 -InformationLevel Quiet -WarningAction SilentlyContinue) } catch { $false } }

Step '1. Firewall'
Get-NetFirewallRule -DisplayName 'PersonalHardening-*' -ErrorAction SilentlyContinue | Remove-NetFirewallRule
$tcp = 21,23,135,137,138,139,445,512,513,514,1433,1434,2049,3306,3389,4444,5432,5900,6379,6666,6667,27017,31337,111
$udp = 137,138,111,2049,1434
New-NetFirewallRule -DisplayName 'PersonalHardening-Block-Inbound-TCP' -Direction Inbound -Action Block -Protocol TCP -LocalPort $tcp -Profile Any -Enabled True | Out-Null
New-NetFirewallRule -DisplayName 'PersonalHardening-Block-Inbound-UDP' -Direction Inbound -Action Block -Protocol UDP -LocalPort $udp -Profile Any -Enabled True | Out-Null
New-NetFirewallRule -DisplayName 'PersonalHardening-LAN-TCP' -Direction Inbound -Action Block -Protocol TCP -RemoteAddress LocalSubnet -Profile Any -Enabled True | Out-Null
New-NetFirewallRule -DisplayName 'PersonalHardening-NoPing-v4' -Direction Inbound -Action Block -Protocol ICMPv4 -IcmpType 8 -Profile Any -Enabled True | Out-Null
New-NetFirewallRule -DisplayName 'PersonalHardening-NoPing-v6' -Direction Inbound -Action Block -Protocol ICMPv6 -IcmpType 128 -Profile Any -Enabled True | Out-Null
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True -DefaultInboundAction Block
Get-NetConnectionProfile | Set-NetConnectionProfile -NetworkCategory Public
Set-NetFirewallRule -DisplayGroup 'Network Discovery','網路探索' -Enabled False -ErrorAction SilentlyContinue

Step '2. Services'
foreach ($s in 'LanmanServer','Spooler','SSDPSRV','DiagTrack','upnphost','RemoteRegistry','CDPSvc','CDPUserSvc*','FDResPub','fdPHost','WcnSvc','lltdsvc','SharedAccess','WlanSvc') {
    Get-Service -Name $s -ErrorAction SilentlyContinue | ForEach-Object {
        Stop-Service $_ -Force -ErrorAction SilentlyContinue
        Set-Service $_.Name -StartupType Disabled -ErrorAction SilentlyContinue
    }
}
SetReg 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\System' 'EnableCdp' 0

Step '3. NetBIOS / LLMNR / mDNS / DO P2P / Cast'
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter 'IPEnabled=True' |
    Invoke-CimMethod -MethodName SetTcpipNetbios -Arguments @{TcpipNetbiosOptions=2} | Out-Null
SetReg 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' 'EnableMulticast' 0
SetReg 'HKLM:\SYSTEM\CurrentControlSet\Services\Dnscache\Parameters' 'EnableMDNS' 0
SetReg 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeliveryOptimization' 'DODownloadMode' 0
SetReg 'HKLM:\SOFTWARE\Policies\Google\Chrome' 'EnableMediaRouter' 0
SetReg 'HKLM:\SOFTWARE\Policies\Microsoft\Edge' 'EnableMediaRouter' 0
foreach ($c in 'ms_rspndr','ms_lltdio','ms_server') {
    Get-NetAdapterBinding -ComponentID $c -ErrorAction SilentlyContinue | Where-Object Enabled |
        ForEach-Object { Disable-NetAdapterBinding -Name $_.Name -ComponentID $c -ErrorAction SilentlyContinue }
}

Step '4. Wake-on-LAN + Wi-Fi off'
Get-NetAdapter -Physical | ForEach-Object {
    Set-NetAdapterPowerManagement -Name $_.Name -WakeOnMagicPacket Disabled -WakeOnPattern Disabled -ErrorAction SilentlyContinue
    Get-NetAdapterAdvancedProperty -Name $_.Name -ErrorAction SilentlyContinue |
        Where-Object { $_.RegistryKeyword -match 'WakeOn|WOL|S5Wake|PME' -and $_.DisplayValue -in 'Enabled','Enable' } |
        ForEach-Object { Set-NetAdapterAdvancedProperty -Name $_.Name -RegistryKeyword $_.RegistryKeyword -RegistryValue 0 -ErrorAction SilentlyContinue }
}
Get-NetAdapter -Physical | Where-Object { $_.PhysicalMediaType -match '802.11' } | Disable-NetAdapter -Confirm:$false -ErrorAction SilentlyContinue

Step '5. Defender / SmartScreen / UAC / AutoRun / SMBv1 / remote access'
Set-MpPreference -DisableRealtimeMonitoring $false -DisableBehaviorMonitoring $false -DisableIOAVProtection $false -DisableScriptScanning $false
Set-MpPreference -MAPSReporting Advanced -SubmitSamplesConsent SendSafeSamples -PUAProtection Enabled -CloudBlockLevel High -EnableNetworkProtection Enabled
$asr = 'BE9BA2D9-53EA-4CDC-84E5-9B1EEEE46550','D3E037E1-3EB8-44C8-A917-57927947596D','5BEB7EFE-FD9A-4556-801D-275E5FFC04CC','92E97FA1-2EDF-4476-BDD6-9DD0B4DDDC7B','75668C1F-73B5-4CF0-BB93-3ECF5CB7CC84','9E6C4E1F-7D60-472F-BA1A-A39EF669E4B2','E6DB77E5-3DF2-4CF1-B95A-636979351E5B'
Add-MpPreference -AttackSurfaceReductionRules_Ids $asr -AttackSurfaceReductionRules_Actions ($asr | ForEach-Object { 'Enabled' })
SetReg 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' 'RunAsPPL' 1
SetReg 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\System' 'EnableSmartScreen' 1
SetReg 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\System' 'ShellSmartScreenLevel' 'Block' 'String'
SetReg 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' 'EnableLUA' 1
SetReg 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' 'ConsentPromptBehaviorAdmin' 2
SetReg 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer' 'NoDriveTypeAutoRun' 255
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -NoRestart -ErrorAction SilentlyContinue | Out-Null
SetReg 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' 'fDenyTSConnections' 1
SetReg 'HKLM:\SYSTEM\CurrentControlSet\Control\Remote Assistance' 'fAllowToGetHelp' 0

Step 'Connectivity check before the risky steps'
Start-Sleep 3
$ok1 = NetOk
Write-Host "net ok after steps 1-5: $ok1"

Step '6. IPv6 off + block LAN UDP (auto-rollback if network breaks)'
if ($ok1) {
    Get-NetAdapterBinding -ComponentID ms_tcpip6 -ErrorAction SilentlyContinue | Where-Object Enabled |
        ForEach-Object { Disable-NetAdapterBinding -Name $_.Name -ComponentID ms_tcpip6 -ErrorAction SilentlyContinue }
    SetReg 'HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters' 'DisabledComponents' 255
    New-NetFirewallRule -DisplayName 'PersonalHardening-LAN-UDP-All' -Direction Inbound -Action Block -Protocol UDP -RemoteAddress LocalSubnet -LocalPort 1-67,69-65535 -Profile Any -Enabled True | Out-Null
    Start-Sleep 5
    $ok2 = NetOk
    Write-Host "net ok after step 6: $ok2"
    if (-not $ok2) {
        Write-Host 'NETWORK BROKEN -> rolling back step 6' -ForegroundColor Red
        Remove-NetFirewallRule -DisplayName 'PersonalHardening-LAN-UDP-All' -ErrorAction SilentlyContinue
        Enable-NetAdapterBinding -Name * -ComponentID ms_tcpip6 -ErrorAction SilentlyContinue
        Remove-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters' -Name DisabledComponents -ErrorAction SilentlyContinue
    }
} else { Write-Host 'Skipped step 6: network already not OK' -ForegroundColor Yellow }

Step 'Summary'
Get-NetFirewallRule -DisplayName 'PersonalHardening-*' | Select-Object DisplayName,Enabled,Action | Format-Table -AutoSize
Get-Service LanmanServer,Spooler,SSDPSRV,DiagTrack,CDPSvc,WlanSvc | Select-Object Name,Status,StartType | Format-Table -AutoSize
Get-NetAdapter -Physical | Select-Object Name,Status | Format-Table -AutoSize
Write-Host 'DONE' -ForegroundColor Green
Stop-Transcript | Out-Null
```
使用方式：以系統管理員開 PowerShell，執行 powershell -ExecutionPolicy Bypass -File C:\Users\daniel\harden-all.ps1。

還原（需要時）
```
防火牆：Get-NetFirewallRule -DisplayName 'PersonalHardening-*' | Remove-NetFirewallRule
IPv6：Enable-NetAdapterBinding -Name * -ComponentID ms_tcpip6，並刪除 DisabledComponents 後重開機
Wi-Fi：Set-Service WlanSvc -StartupType Automatic; Start-Service WlanSvc; Enable-NetAdapter -Name 'Wi-Fi'
```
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
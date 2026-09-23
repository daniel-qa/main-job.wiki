* 1 .防火牆: 封鎖常見資安攻擊 Port

* 2 .服務: 停用不必要服務

```
New-NetFirewallRule -DisplayName "永久封鎖 RPC TCP 135" -Direction Inbound -Protocol TCP -LocalPort 135 -Action Block -Profile Any
New-NetFirewallRule -DisplayName "永久封鎖 NetBIOS TCP 139" -Direction Inbound -Protocol TCP -LocalPort 139 -Action Block -Profile Any
New-NetFirewallRule -DisplayName "永久封鎖 SMB TCP 445" -Direction Inbound -Protocol TCP -LocalPort 445 -Action Block -Profile Any
```
***


* **3389 (RDP)、445 (SMB)、5900 (VNC) 絕對不該暴露在公網**

* **明確封鎖規則**

新增 Inbound Block 規則（TCP+UDP），涵蓋 FTP(21)、Telnet(23)、SMB/RPC(135,137-139,445)、RDP(3389)、VNC(5900)、MSSQL(1433/1434)、MySQL(3306)、PostgreSQL(5432)、Redis(6379)、MongoDB(27017)、NFS/RPCbind(111,2049)、經典後門埠(4444,31337,6666-6667) — 套用在所有網路設定檔
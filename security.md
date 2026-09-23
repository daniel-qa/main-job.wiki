* 1 .防火牆: 封鎖常見資安攻擊 Port

* 2 .服務: 停用不必要服務

```
New-NetFirewallRule -DisplayName "永久封鎖 RPC TCP 135" -Direction Inbound -Protocol TCP -LocalPort 135 -Action Block -Profile Any
New-NetFirewallRule -DisplayName "永久封鎖 NetBIOS TCP 139" -Direction Inbound -Protocol TCP -LocalPort 139 -Action Block -Profile Any
New-NetFirewallRule -DisplayName "永久封鎖 SMB TCP 445" -Direction Inbound -Protocol TCP -LocalPort 445 -Action Block -Profile Any
```
***


* **3389 (RDP)、445 (SMB)、5900 (VNC) 絕對不該暴露在公網**

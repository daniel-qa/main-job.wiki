```
New-NetFirewallRule -DisplayName "永久封鎖 RPC TCP 135" -Direction Inbound -Protocol TCP -LocalPort 135 -Action Block -Profile Any
New-NetFirewallRule -DisplayName "永久封鎖 NetBIOS TCP 139" -Direction Inbound -Protocol TCP -LocalPort 139 -Action Block -Profile Any
New-NetFirewallRule -DisplayName "永久封鎖 SMB TCP 445" -Direction Inbound -Protocol TCP -LocalPort 445 -Action Block -Profile Any
```
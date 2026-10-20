* **TRIM / UNMAP**

試讓 Dev2 裡面的 Windows 11 通知 VMware：「這些磁碟區塊已經沒有資料了，可以回收空間。」

這個機制叫做 TRIM / UNMAP。


你的環境應該走 A：TRIM／UNMAP，理由有三個：

```
DisableDeleteNotify = 0
```
表示 Windows 會把 TRIM 送出去。

虛擬磁碟是 NVMe，Windows 認成 SSD，代表虛擬層有宣告支援 TRIM。

VMware Tools 的 shrink 被停用，所以 B 不能用。

* **執行回收**

```
Optimize-Volume -DriveLetter C -ReTrim -Verbose
```
最後應該會看到類似 Retrim: 100% complete 的訊息，並列出修剪掉多少空間。

執行後在 host 端確認

````
TRIM 只是 guest 把釋放區塊的通知送出去，.vmdk 有沒有真的變小，要從 host 端看：

ESXi：看 datastore 上這台 VM 磁碟的實際使用量。前提是磁碟為精簡佈建（thin）。如果是 thick，空間不會回收。
Workstation：看 VM 資料夾裡 .vmdk 檔案的大小。如果沒有變小，可以把 VM 關機，再用 VM → Manage → Clean Up Disks 或 Defragment 試試。
如果 host 端大小沒變
shrink 的錯誤訊息列出的幾個原因，同樣可能擋住 UNMAP：

有快照：最常見的原因。先在快照管理員刪除或合併快照，再跑一次 -ReTrim。
磁碟是預先配置（thick／preallocated）：要先轉成精簡佈建，ESXi 用 Storage vMotion，Workstation 用 vmware-vdiskmanager -r ... -t 0。
linked clone：父磁碟的空間無法從這台 VM 回收。
另外，你上一則沒有貼出空間比較的結果。可以在 ReTrim 前後各跑一次這行，就知道 guest 內實際省下多少：


Get-PSDrive C | Select @{n='UsedGB';e={[math]::Round($_.Used/1GB,1)}},@{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}
```
如果還想從資源回收筒或開發快取多清出空間（第三節），請在 ReTrim 之前做完。
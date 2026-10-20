
* **VM Clean UP Disk**

```
 Manage -> VM Clean UP Disk
```

*  **最佳化磁碟機 C 槽並執行清理（TRIM）與詳細記錄**

```
Optimize-Volume -DriveLetter C -ReTrim -Verbose
```

或者更直白地說：

對 C 槽進行 TRIM 效能最佳化（顯示詳細過程）

詞彙對照表

```
Optimize-Volume：最佳化磁碟機 / 磁碟最佳化

-DriveLetter C：指定磁碟機代號 C 槽

-ReTrim：重新執行 TRIM（針對 SSD 的空間清理與效能維護指令）

-Verbose：詳細資料 / 詳細輸出
```

**Optimize-Volume -DriveLetter C -ReTrim -Verbose**

在 VM（虛擬機器） 環境中，執行這個指令（特別是針對 SSD 或是使用動態配置磁碟的虛擬化環境）其實非常重要，它的作用和實體電腦有些許不同，主要體現在以下幾個方面：

1. 釋放虛擬硬碟（VHD/VMDK）佔用的真實空間
這是它在 VM 中最常見、也最具實用價值的效果：

動態配置磁碟（Dynamically Expanding / Thin Provisioning）：很多人建立 VM 時會設定虛擬硬碟是「動態成長」的。當你在 VM 內刪除大量檔案或解除安裝軟體時，VM 內部的作業系統會釋放空間，但「實體主機（Host）」上的虛擬硬碟檔案（如 .vhdx、.vmdk）通常不會自動縮小。

配合 -ReTrim 指令，作業系統會告訴虛擬化平台：「這個區塊已經空了」，有助於後續的虛擬硬碟壓縮（Compact），把佔用實體主機的過大空間瘦身回來。

2. 維持虛擬 SSD 的效能
現在很多虛擬化平台（如 Hyper-V、VMware ESXi、VirtualBox）底層的實體儲存設備都是高效能的 SSD / NVMe。

當你在 VM 內執行 -ReTrim，TRIM 訊號會穿透（Pass-through）或透過虛擬化層傳遞到底層的硬碟，確保實體 SSD 知道哪些虛擬區塊已經失效，從而維持整台實體主機與 VM 的讀寫效能，避免虛擬硬碟隨著時間越跑越慢。

3. 常見的應用情境
Hyper-V 虛擬機：在 Windows 宿主機上管理 Hyper-V 時，常會聽到「最佳化虛擬硬碟」或「收縮磁碟」。如果在 VM 裡面定期跑這個指令，搭配宿主機的重組/收縮指令，可以有效避免 VM 把實體主機的硬碟塞滿。

💡 總結
在 VM 裡面，這個指令不只是在維護虛擬的效能，它更是幫實體主機「省硬碟空間」的重要好幫手！


***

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
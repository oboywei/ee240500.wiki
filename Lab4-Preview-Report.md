# Lab1 Preview Report 
### Topics
* Network file systems 

### Network file systems 
* **Introduction**  
 NFS全名Network file system，最早之前是由 Sun 這家公司所發展出來的。它最大的功能就是可以透過網路，讓不同的機器、不同的作業系統、可以彼此分享個別的檔案 (share files)。 NFS 伺服器可以讓 PC 將網路遠端的 NFS 伺服器分享的目錄，掛載到本地端的機器當中，使得此分享目錄就如同自己的一個磁碟分割槽一樣 (partition)。
* **Related parts of our lab**  
 我們用Linux host上NFS伺服器所分享的目錄，掛載到Nitorgen 6X上，再藉由此目錄中的rootfs進行開機。以前開機是藉由SD卡，但因為這種方法會對SD卡造成損傷，因此如果藉由NFS伺服器網路開機的方式就可避免傷害到SD卡。
我們也藉由NFS控制Board上的攝影機。現在board上安裝camera modules後，可藉由NFS將攝影機所錄下的畫面經由NFS stream回host上播放。
* **Questions about the topic or our lab**


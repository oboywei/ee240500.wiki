# Lab5 Preview Report 
### Topics
* Source code debugger
* System emulator 

### Source code debugger
* **Introduction**  
當我們在編寫程式時會出現一些語法或語意上的錯誤，藉由debugger可以快速的找到這些錯誤所在的地方，若在開發程式時沒有debugger，將會大大的降低工作效率(如其中project時.....)。常見的軟體開發程式如dev C++都有內建debbuger。     
debugger常見用以偵測錯誤的方式像是逐行執行、設定breakpoint、偵測語法錯誤等等。   
而本Lab中所使用的debugger為GDB，全名為GNU Debugger，能針對電腦程式的執行進行追蹤與警告，可以監督及修改程式的內部變數值，甚至監督與修改獨立於主程式運作外，以獨立個體型態呼用的函式。      
* **Related parts of our lab**  
藉由debbuger可提升之後我們在ubuntu host上編寫程式的效率。本次lab中我們測試性的用GDB為holloworld.c進行除錯。   
* **Questions about the topic or our lab**  
如果只是要用到debugger「逐行執行」的功能，那GDB是否也能運用在javascript或其他程式語言?

### System emulator 
* **Introduction**  
模擬處理器的軟體可以在一平台上模擬執行另一平台上的軟體，藉此就在另一硬體平台不available時仍可以進行開發。   
本lab中使用的模擬器是QEMU，其主要有兩種模式:    
1. User mode: 可以啟動那些為不同中央處理器編譯的Linux程式。    
2. System mode:可以模擬整個電腦系統，像是中央處理器等等，也能在一台電腦上模擬其他的虛擬電腦。    

* **Related parts of our lab**  
我們將要在板子上的執行halloworld程式進行cross-compile後，在QEMU中模擬在板子上執行，並在host端執行GDB，QEMU上執行gdbserver，此動作稱為「remote debug」，如此一來在板子執行程式之前就可以先在模擬器中把程式中的bug去除，當板子真正執行程式時，就不用擔心程式本身的bug，而可以專注解決在硬體上的問題。
* **Questions about the topic or our lab**
什麼是softfloat與hardfloat?

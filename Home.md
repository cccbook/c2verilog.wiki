# c2verilog -- 從軟體到硬體的具體而微設計

[c2verilog 專案](https://github.com/cccbook/c2verilog) 是一個『具體而微的電腦軟硬體系統』，目的在展示一台完整電腦的設計原理。在本專案中，我們實作了以下程式，並透過串接的方式，形成一套完整的軟硬體工具鏈。

說明                        | 實作語言  | 程式碼
----------------------------|----------|---------------
編譯器 (Compiler)           | C         | [cc](https://github.com/cccbook/c2verilog/tree/master/src/cc)
中間碼解譯器 (IR Interpreter) | C        | [ir](https://github.com/cccbook/c2verilog/tree/master/src/ir)
巨集處理器 (Macro Processor) | C        | [ma](https://github.com/cccbook/c2verilog/tree/master/src/ma)
組譯器 (Assembler)           | C       | [as](https://github.com/cccbook/c2verilog/tree/master/src/as)
虛擬機 (Virtual Machine)     | C       | [vm](https://github.com/cccbook/c2verilog/tree/master/src/vm) 
作業系統 (Operating System)  | C       | [os](https://github.com/cccbook/c2verilog/tree/master/src/os)
硬體電腦 (CPU + Computer)    | Verilog | [hm](https://github.com/cccbook/c2verilog/tree/master/src/hm)

本專案受到 [nand2tetris 網路課程](https://www.nand2tetris.org/) 的啟發，採用了其中的 HackCPU 並加以延伸，但是 nand2tetris 的高階語言採用類似 Java 的 Jack 語言，而不是類似 C 的語言，這讓我在金門大學上『計算機結構＋系統程式』課程時感到困擾！ 

為了讓同學們更容易吸收，我決定改掉 nand2tetris 的軟體部分，以 C 語言實作一個具體而微的 C0 語言編譯器，組譯器與虛擬機等軟體，然後再串接以 Verilog 實作的 HackCPU 硬體，形成一個以『 C+Verilog 』串接的軟硬體實作架構，於是我創建了本專案。

另外，相較於 nand2tetris 課程的『Java 版工具鏈』，我們的 C 語言工具鏈主要採用『命令列』執行方式，雖然沒有視窗介面，但是比較方便習慣 gcc 的讀者學習。

我們透過『延伸 HackCPU 指令集，並加入軟硬體中斷的方式支援作業系統功能』，然後在虛擬機上串接 printf 的輸出入，讓使用者可以輕易地在Windows/Linux/Mac 等桌上型電腦環境中執行這些工具進行實驗並觀察其結果，然後就能直接透過原始碼學會整台電腦的軟硬體設計方式。



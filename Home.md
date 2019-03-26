# 從 C 到 Verilog

本專案是一個具體而微的『完整電腦系統』，從『處理器，虛擬機，組譯器，巨集處理器，編譯器到作業系統』通通涵蓋，目的在展示一台完整的電腦設計原理。

本專案受到 [nand2tetris 網路課程](https://www.nand2tetris.org/) 的啟發，採用了其中的 HackCPU 並加以延伸，但是 nand2tetris 的高階語言採用類似 Java 的 Jack 語言，而不是類似 C 的語言，這讓我在金門大學上『計算機結構＋系統程式』課程時感到困擾！ 

為了讓同學們更容易吸收，我決定改掉 nand2tetris 的軟體部分，以 C 語言實作一個具體而微的 C0 語言編譯器，組譯器與虛擬機等軟體，然後再串接以 Verilog 實作的 HackCPU 硬體，形成一個以『 C+Verilog 』串接的軟硬體實作架構，於是我創建了本專案。

在本專案中，我們實作了以下程式，並透過串接的方式，形成一套完整的軟硬體工具鏈。

程式         | 說明                          | 語言
------------|------------------------------|-------------
[cc0](cc0)  | 編譯器 (Compiler)             | C
[ir0](ir0)  | 中間碼解譯器 (Interpreter)     | C
[ma0](ma0)  | 巨集處理器 (Macro Processor)   | C
[as0](as0)  | 組譯器 (Assembler)            | C
[vm0](vm0)  | 虛擬機 (Virtual Machine)      | C
[hm0](hm0)  | 硬體電腦 (CPU + Computer)     | Verilog





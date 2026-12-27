# OS 深夜食堂：作業系統互動模擬器
GitHub Pages：https://jasperkk3.github.io/OS-Simulator-Project/

## 專題介紹
以深夜食堂比喻作業系統：主廚是 CPU、客人是 Process、帳本是共享變數、鑰匙是 Mutex、料理檯是 Frame。

## 已實作功能
- CPU 排程：自訂 Arrival/Burst Time、FCFS、SJF（非搶先）、RR（可調 Quantum）、Gantt Chart、平均 Waiting Time
- 程序同步：兩個 Thread 逐步 LOAD/ADD/STORE、顯示共享值與暫存值、無鎖與 Mutex
- 頁面置換：自訂 Reference String 與 Frame 數量、FIFO、LRU、每步 Frame 內容、Hit/Fault 次數

## 操作方式
從首頁選擇任務。任務 1、3 輸入資料後按開始，再逐步觀看；任務 2 選擇模式後按各 Thread 的按鈕。

## 創意設計
客人排隊動畫與耐心表情、店長排程遊戲、店員與鑰匙動畫、等待佇列、Producer–Consumer 蒸籠、置換原因提示、備料員遊戲、Clock 演算法。

## 測試紀錄
| 任務 | 參數 | 預期結果 | 實際結果 |
|---|---|---|---|
| CPU | (0,5)(1,3)(2,1)，q=2 | FCFS 3.33、SJF 2.67、RR 3.33 |  FCFS 3.33、SJF 2.67、RR 3.33 |
| CPU | (0,8)(1,4)(2,9)(3,5)，q=4 | FCFS 8.75、SJF 7.75、RR 11.75 | FCFS 8.75、SJF 7.75、RR 11.75 |
| 同步 | 無鎖：A,B,A,B,A,B | counter = 1 | counter = 1  |
| 同步 | Mutex：A,B,A,A,B,B,B | counter = 2 |counter = 2 |
| 置換 | 1 2 3 4 1 2 5 1 2 3 4 5，3 frames | FIFO 9、LRU 10 |  FIFO 9、LRU 10 |
| 置換 | 7 0 1 2 0 3 0 4 2 3 0 3 2，3 frames | FIFO 10、LRU 9 |  FIFO 10、LRU 9 |

## AI 使用
工具：Claude。用途：產生網頁原始碼、README 草稿與上傳步驟說明。
自行修改與驗證內容：依測試紀錄逐項操作網頁並核對結果

## 參考來源
- Google Fonts：Noto Serif TC

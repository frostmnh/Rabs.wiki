# 個人前言。
我這個人的初衷/宗旨就是讓所有的人都可以明白 我所發明/開發的是什麼運作的，因此我會用很長一個篇幅告訴你們這是什麼運作的，所有的程式碼他們到底做什麼。

# 簡短描述。
你(用戶) 當使用 rabs install <軟體包名字> ，你就在傳送一個請求給伺服器。



白話文翻譯：你(用戶) 告訴 工作坊(伺服器) 你(用戶) 需要安裝，最新的，xxx軟體包。

****
伺服器收到你的請求會去查詢他目前是否有 當前最新已建構的安裝包。



白話文翻譯：伺服器 會去倉庫找 現在是否有你需要的。
***
如果沒有就會去建構他。



白話文翻譯：沒有就去買材料，DIY一個。
***
好了就傳送給你。



白話文翻譯：DIY完成，就寄給你。
****
rabs會半 or 自動(安全問題)幫你安裝。



白話文翻譯： 你是否同意工人自動進去你的家，動你的東西。
****

## 這是這個Rabs軟體的簡易流程圖。
**數據流和交互示例 (簡化版 - 更新一個 AUR 包):**
這是一個比較宏觀的架構設想。在實際開發中，每個模組內部還會有更細緻的設計。
1.  **Client (UI):** 使用者執行 `rabs update <package_name>`。
2.  **Client (Logic):** 獲取 `<package_name>` 的當前版本 (如果已安裝)。
3.  **Client (Network):** 向 Server 發送「請求檢查更新並建構 `<package_name>`」的指令，可能附帶當前版本。
4.  **Server (Network):** 接收指令。
5.  **Server (AUR Interaction):** 查詢 AUR 獲取 `<package_name>` 的最新版本和 PKGBUILD。
6.  **Server (Dependency Resolution):** 解析 PKGBUILD，檢查其 AUR 依賴。如果依賴也需要更新或尚未建構，將依賴加入建構隊列（優先）。
7.  **Server (Task Queue):** 將 `<package_name>` (及其依賴) 加入建構隊列。
8.  **Server (Scheduler):** 從隊列中取出任務。
9.  **Server (Build Executor):** 啟動 `makepkg` 在 PTY 中運行。實時輸出通過 **Server (Network)** -> **Client (Network)** -> **Client (UI)** 顯示。
10. **Server (Build Executor - Interaction):** 如果 `makepkg` 輸出匹配到互動提示：
    *   **Server (Network):** 向 Client 發送「需要互動」消息及提示內容。
    *   **Client (Network):** 接收消息。
    *   **Client (UI):** 彈出對話框顯示提示，等待使用者輸入。
    *   **Client (Logic):** 使用者輸入「Y」。
    *   **Client (Network):** 向 Server 發送「用戶輸入 Y」。
    *   **Server (Network):** 接收輸入。
    *   **Server (Build Executor):** 將「Y」寫入 PTY 的 `stdin`。
11. **Server (Build Executor):** `makepkg` 完成，生成 `.pkg.tar.zst`。
12. **Server (File Management):** 存儲包。
13. **Server (Network):** 向 Client 發送「建構成功，包路徑為 X」的消息。
14. **Client (Network):** 接收消息。
15. **Client (Logic):** 觸發下載，通過 **Client (Network)** <-> **Server (Network/File Management)** 傳輸文件。
16. **Client (Logic):** 下載完成後，調用 `sudo pacman -U /path/to/downloaded.pkg.tar.zst`。
17. **Client (Local AUR Pkg Mgmt):** 更新本地記錄。

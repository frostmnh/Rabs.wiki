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
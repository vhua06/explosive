### 分析此專案目錄的程式,生成系統架構圖、詳細系統部署操作說明、前後端程式碼詳細解說：
# 前後端程式碼詳細解說

## 後端程式碼 (`backend/`)

後端是基於 FastAPI 的 Python 應用程式，是整個系統的大腦。

*   **主要檔案**: `backend/main.py`
*   **功能**:
    1.  **Web 伺服器**: 使用 `FastAPI` 框架，提供一個高效能的異步 API 伺服器。
    2.  **路由定義**: 在 `main.py` 中，您可以看到使用 `@app.get(...)` 和 `@app.post(...)` 等裝飾器定義的 API 端點 (Endpoints)。這些端點是前端與後端溝通的入口。
        *   例如 `POST /api/ChemiSearch/getStatistics`: 接收前端的查詢條件，執行統計計算。
        *   例如 `POST /api/ChemiSearch/download`: 根據查詢條件生成 Excel 檔案並提供下載。
    3.  **資料庫互動**:
        *   `backend/db/mongo_tools.py`: 封裝了所有與 MongoDB 互動的邏輯。它使用 `pymongo` 函式庫來執行 CRUD (建立、讀取、更新、刪除) 操作。
        *   `backend/db/sql_tools.py`: 封裝了與 SQL Server 互動的邏輯，可能使用 `pyodbc` 或 `pymssql` 函式庫。
    4.  **業務邏輯與資料處理**:
        *   `backend/explosive/func.py`: 包含了核心的化學品資料處理函式。當 API 被呼叫時，會調用此處的函式來執行複雜的資料查詢、篩選和格式化。
        *   **資料模型**: `backend/model/` 目錄定義了 API 請求和回應的資料結構 (使用 Pydantic 模型)，這有助於資料驗證和自動生成 API 文件。

## 前端程式碼 (`web/`)

前端是基於 Vue.js 框架的單頁應用程式，負責提供互動式的使用者介面。

*   **主要檔案**:
    *   `web/src/main.js`: 應用程式的進入點，負責初始化 Vue 實例和路由。
    *   `web/src/App.vue`: 根組件，包含了應用的主要佈局。
    *   `web/vite.config.js`: Vite 的設定檔，其中 `server.proxy` 設定是關鍵，它將所有 `/api` 開頭的請求代理到後端伺服器，解決了開發環境下的跨域問題。
*   **功能**:
    1.  **UI 組件化**:
        *   `web/src/components/`: 這個目錄存放了所有可重用的 UI 組件。
        *   `Controller.vue`: 可能是控制面板或查詢表單，讓使用者可以輸入篩選條件。
        *   `backgroundMap.vue`: 使用 Leaflet 或其他地圖函式庫，負責在地圖上視覺化資料點或熱區。
        *   `ChemiTable.vue`: 用於以表格形式顯示查詢結果。
    2.  **狀態管理**: 雖然沒有看到 Vuex 或 Pinia 的明確檔案，但通常複雜的 Vue 應用會使用它們來管理共享的應用狀態 (例如使用者輸入的查詢條件、查詢結果、地圖狀態等)。
    3.  **API 串接**: 在組件的 `<script>` 部分 (通常在 `methods` 或 `setup` 函式中)，會使用 `axios` 或 `fetch` API 來呼叫後端定義的 API。
        *   例如，當使用者點擊查詢按鈕時，`Controller.vue` 會收集表單資料，然後發送一個 `POST` 請求到 `/api/ChemiSearch/getStatistics`。
        *   當請求成功後，它會將返回的資料更新到組件的狀態中，從而觸發 `ChemiTable.vue` 和 `backgroundMap.vue` 等組件的重新渲染，顯示最新的資料。

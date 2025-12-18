詳述 docker-compose.yml 內容，並相關文件檔案關係，以及如何維運此系統


Context
我將詳細分析 docker-compose.yml 的內容、相關檔案關係，以及系統維運方式。

7 files read
docker-compose.yml
Dockerfile.backend
Dockerfile.web
Dockerfile.nginx
nginx.conf
mongo.env
Docker-Compose.yml 詳細分析
網路架構
networks:
  explosive_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.18.18.0/24
          gateway: 172.18.18.1

Copy
yaml
建立獨立的橋接網路，IP 範圍：172.18.18.0/24

閘道：172.18.18.1

服務架構
1. explosive_backend (172.18.18.2:8001)
容器: Python FastAPI 後端服務

映像: 基於 Ubuntu 20.04 + Miniconda

掛載: ./backend → /usr/src/main

啟動: Uvicorn ASGI 伺服器

2. mongodb (172.18.18.4:27017)
容器: MongoDB 資料庫

映像: mongo:latest

掛載: ./data → /data/db (持久化資料)

依賴: explosive_backend

3. explosive_web (172.18.18.3:8002)
容器: Vue.js 前端 + Nginx

映像: 多階段建構 (Node.js 建構 + Nginx 服務)

依賴: explosive_backend

相關檔案關係圖
explosive_v3/
├── docker-compose.yml          # 主要編排檔案
├── Dockerfile.backend          # 後端容器建構
├── Dockerfile.web             # 前端容器建構
├── nginx.conf                 # Nginx 設定 (容器內)
├── nginx_system.conf          # 系統層 Nginx 設定
├── mongo.env                  # MongoDB 環境變數
├── backend/                   # 後端程式碼 (掛載到容器)
├── web/                      # 前端程式碼 (建構時複製)
└── data/                     # MongoDB 資料目錄 (掛載)

Copy
系統維運指南
啟動系統
# 建構並啟動所有服務
docker-compose up -d --build

# 僅啟動 (不重新建構)
docker-compose up -d

# 查看服務狀態
docker-compose ps

Copy
bash
服務管理
# 重啟特定服務
docker-compose restart explosive_backend
docker-compose restart explosive_web

# 查看日誌
docker-compose logs -f explosive_backend
docker-compose logs -f mongodb

# 進入容器除錯
docker exec -it explosive_backend bash
docker exec -it explosive_mongo mongo

Copy
資料備份與還原
# MongoDB 備份
docker exec explosive_mongo mongodump --out /data/db/backup

# 資料還原
docker exec explosive_mongo mongorestore /data/db/backup

Copy
bash
更新部署
# 更新後端程式碼 (熱更新，因為有 volume 掛載)
# 直接修改 ./backend/ 下的檔案即可

# 更新前端程式碼 (需重新建構)
docker-compose build explosive_web
docker-compose up -d explosive_web

# 完整重新部署
docker-compose down
docker-compose up -d --build

Copy
bash
監控與維護
# 系統資源監控
docker stats

# 清理未使用的映像和容器
docker system prune -f

# 查看網路狀態
docker network inspect explosive_v3_explosive_network

Copy
bash
故障排除
後端服務無法啟動: 檢查 Python 依賴和 MongoDB 連線

前端無法存取: 檢查 Nginx 設定和路由規則

資料庫連線問題: 確認 MongoDB 容器狀態和網路連通性

埠號衝突: 修改 docker-compose.yml 中的 ports 對應

生產環境建議
使用 docker-compose.prod.yml 分離開發/生產設定

設定 MongoDB 認證 (目前註解掉的 mongo.env)

配置 SSL/TLS 憑證

實施日誌輪轉和監控告警

定期備份資料庫"# explosive" 

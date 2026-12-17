# Anser-Tutorial-Workerman

Anser Workerman 開發教學專案

這個專案示範如何在 [Workerman](https://github.com/walkor/workerman)（搭配 [Swow](https://github.com/swow/swow) 協程擴充）環境中，使用 [Anser](https://github.com/SDPM-lab/Anser)（`sdpmlab/anser`）來連線與編排微服務。

> **專案狀態**：最後一次提交為 2023-10-06，之後沒有再更新，目前不再維護。專案停留在初始階段：已有服務類別、過濾器、一個編排器範例與 Swow 事件驅動，但還沒有啟動 Workerman 伺服器的入口程式。

## 環境需求

* Docker 與 Docker Compose
* 這個開發教學專案依賴 Anser 其他的 Demo Service 服務，請先確認其他服務已經啟動：
  * [User_service](https://github.com/SDPM-lab/User_service)
  * [Production_service](https://github.com/SDPM-lab/Production_service)
  * [Order_service](https://github.com/SDPM-lab/Order_service)

`composer.json` 相依套件：

| 套件 | 版本 |
| --- | --- |
| `workerman/workerman` | `^4.1` |
| `swow/swow` | `^1.2` |
| `sdpmlab/anser` | `^0.2.6` |

容器映像以 `webdevops/php:8.1-alpine` 為基礎，`Dockerfile` 會另外安裝 `event` 與 `swow` PHP 擴充。

## 指令

### 初次部署
初次部署環境請記得建立 `anser_project_network` 網路，以利服務間的溝通。

```bash
docker network create anser_project_network
```

### 啟動環境

```bash
docker compose up
# 或
docker compose up -d
```

> 初次部署涉及到本地的映像檔建立，請耐心等待。

`docker-compose.yml` 會啟動兩個容器：

* `app`：專案容器，主機埠 `8085` 對應容器埠 `8080`，專案目錄掛載到 `/app`
* `anser_redis`：Redis，主機埠 `6379`，供 Anser 編排器的備援機制使用

### 關閉開發環境

```bash
docker compose down
```

### 進入容器

```bash
docker compose exec app bash
```

### 初始化專案

* 進入容器後，請執行以下指令：
    ```bash
    composer install
    ```
* 或是在容器外執行：
    ```bash
    docker compose exec app composer install
    ```

## 專案設定

`init.php` 負責載入 Composer autoload，並完成以下設定：

* 以 `ServiceList::addLocalService()` 註冊三個服務：`ProductionService`（`production-service:8080`）、`UserService`（`user-service:8080`）、`OrderService`（`order-service:8080`）
* 定義 `LOG_PATH` 常數為專案根目錄下的 `Logs/`，過濾器會把錯誤寫入這個資料夾（此資料夾不在版本庫中）
* 以 `CacheFactory::initCacheDriver(CacheFactory::CACHE_DRIVER_PREDIS, ...)` 設定編排器備援用的 Redis（主機 `anser_redis`、埠 `6379`、db `1`、serverName `AnserTutorialService`）

## 專案結構

```
Filters/
├── JsonDoneHandlerFilter.php   # 將服務回應的 JSON 解析後存入 Action 的 meaning data
└── FailHandlerFilter.php       # 處理 4XX / 5XX 錯誤並寫入 Log
Orchestrators/
├── UserLoginOrchestrator.php   # 範例編排器：登入 → 取得使用者資訊 → 取得錢包資訊
└── Sagas/                      # 預留給 Saga 補償類別（目前是空的）
Services/
├── UserService.php             # 使用者登入、使用者資訊、錢包相關 Action
├── ProductionService.php       # 產品列表 / 資訊 / 新增 / 更新、庫存增減 Action
├── OrderService.php            # 訂單列表 / 資訊 / 建立 / 補償 Action
└── Models/                     # 傳遞資料用的模型（ModifyProduct、OrderProductDetail）
System/
└── SwowDriver.php              # 讓 Workerman 以 Swow 協程作為事件驅動的 EventInterface 實作
init.php                        # 服務清單、Log 路徑與 Redis 快取設定
```

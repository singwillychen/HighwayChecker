# 高速公路塞不塞（HighwayChecker）

輸入起訖點（可細到交流道或地標），查看兩地之間各條國道的壅塞程度。

- 只有 `index.html`：純靜態，示範資料（GitHub Pages 即可）。
- 加上後端（`server.js`）：接上交通部 TDX，「現在時間」情境改用即時時速。金鑰只放在後端。

## 在 NAS 上用 Docker 部署

```bash
git clone https://github.com/singwillychen/HighwayChecker.git && cd HighwayChecker
cp .env.example .env        # 填入 TDX_CLIENT_ID / TDX_CLIENT_SECRET
docker compose up -d --build
```

打開 `http://NAS的IP:8080/`。檢查：

```bash
curl http://NAS的IP:8080/api/health                      # tdxKey 應為 configured
docker exec highway-checker node scripts/tdx-test.js      # 測 TDX 介接
```

`/api/tdx/raw?kind=section` 與 `kind=live` 會回傳 TDX 原始資料前 3 筆，用來核對欄位名稱。

## 個人作品集（`portfolio/`）

純靜態頁面，展示 18 件 AI 作品（分四類），含中英切換與「快速檢視」快照。

- Docker / NAS：與上面同一個容器，打開 `http://NAS的IP:8080/portfolio/`。
- GitHub Pages：Settings → Pages → Source 選「Deploy from a branch」，選分支與 `/ (root)`，
  網址為 `https://<帳號>.github.io/HighwayChecker/portfolio/`（根目錄就是高速公路塞不塞）。
- 作品資料（名稱、說明、痛點、做法、連結）在 `portfolio/works.js`；截圖與示意畫面的對應在 `portfolio/index.html` 的 `SNAPS`。

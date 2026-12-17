# Ccwhyao 影片 EDA 儀表板（PWA）

西西歪 Ccwhyao YouTube 頻道 575 支公開長影片的 EDA（探索式數據分析）互動儀表板，打包為 PWA，可安裝到手機/電腦主畫面，離線也能開啟已快取的版本。

## 固定連結

- 線上版（GitHub Pages）：https://edwimtiongyuanxie.github.io/ccwhyao-eda-pwa/
- 原始碼（版本管理）：https://github.com/edwimtiongyuanxie/ccwhyao-eda-pwa

## 內容

- 描述統計、缺失值（共 4 格）、分布與離群值
- 相關係數矩陣、年度／每月趨勢
- 每分鐘觀看與互動率排行榜、影片明細表
- 可按年份、時長、最低觀看數、標題關鍵字篩選，圖表即時重算
- 可下載篩選後 CSV

## 資料

- 來源：YouTube 頻道 [@ccwhyao](https://www.youtube.com/@ccwhyao)「影片」分頁，不含 Shorts 與直播
- 筆數：575 支，範圍 2012-01-13 至 2026-12-03，擷取於 2026-12-10
- 欄位：`video_id, title, publish_date, duration_sec, views, likes, comments, url`
- 原始資料檔：[`ccwhyao_videos.csv`](ccwhyao_videos.csv)
- 缺失：年齡限制影片 `AlwGLdVsnBY` 缺 `publish_date`、`likes`、`comments`；`D4TaWyPT30o` 缺 `comments`

## PWA

- `manifest.webmanifest`：應用名稱、主題色、圖示（`icon.svg`）
- `sw.js`：service worker，快取 `index.html`、`manifest.webmanifest`、`icon.svg`
- 安裝方式：用 Chrome/Edge 開啟線上版，網址列選「安裝」；iOS Safari 選「分享 → 加入主畫面」

## 版本管理

每次更新資料或儀表板，修改 `index.html` / `ccwhyao_videos.csv` 後 commit 並 push 到 `main` 分支，GitHub Pages 會自動更新固定連結的內容。更新快取版本時，記得同步改 `sw.js` 裡的 `CACHE` 版本號（例如 `ccwhyao-eda-v2`）。

## 本機預覽

```bash
python3 -m http.server 8000
# 開啟 http://localhost:8000/
```

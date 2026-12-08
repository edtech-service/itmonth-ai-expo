# 資訊月 AI主題館・線上虛擬展場

2026 資訊月「共創AI新時代」AI主題館的線上體驗版。操控角色在主題館平面上走動，走進六站、16 個攤位查看展品介紹與 AI 時代講堂議程，並收集 AI 護照印章。

- 線上網址：https://edtech-service.github.io/itmonth-ai-expo/
- 單一檔案：`index.html`（純 HTML + Canvas，無需建置）
- 資料來源：[ai2026.itmonth.tw](https://ai2026.itmonth.tw/) 主題館規劃資料（11/09 最終版平面圖）、EDTECH INDEX

## 操作

| 操作 | 電腦 | 手機 |
|---|---|---|
| 走動 | WASD／方向鍵（Shift 快走） | 左下角搖桿 |
| 自動前往 | 點地板、點攤位、導覽清單、小地圖 | 同左 |
| 查看展品 | E／空白鍵 | 「查看」按鈕 |
| 導覽／AI 護照 | M／P | 右上角按鈕 |

## 部署

推送到 `main` 後，GitHub Actions（`.github/workflows/pages.yml`）會自動部署到 GitHub Pages。
第一次使用需在 repo 的 Settings → Pages → Source 選擇「GitHub Actions」。

## 修改資料

展品、攤位與講堂資料都在 `index.html` 的 `<script>` 開頭：

- `ST`：六站名稱、說明、話題
- `P`：展品內容
- `B`：攤位位置（平面圖座標）與對應展品
- `LEC`：講堂議程

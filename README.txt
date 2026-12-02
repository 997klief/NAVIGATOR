NAVIGATOR V0.1
將本資料夾內全部檔案（含 modules 資料夾）部署至 HTTPS 靜態網站，例如 GitHub Pages。Safari 開啟網站後，分享 > 加入主畫面。首次連線載入後可使用離線快取。不要直接開啟本機 index.html，ES modules 和 service worker 需要網站環境。
15 個入口，1/13/14/15 為基礎原型，其餘尚未實作。所有圖表數據均為模擬。無即時行情、新聞、帳戶串接。交易試算與自訂入口存於 localStorage，請定期匯出備份。
擴充：modules/registry.js 管理入口，modules/industry.js 管理分類，app.js 管理路由與功能。新增實際模組需修改程式，更新 sw.js 快取版本及資源清單。未來可遷移至 React/TypeScript 與 IndexedDB；目前採原生 JS 以降低部署複雜度。

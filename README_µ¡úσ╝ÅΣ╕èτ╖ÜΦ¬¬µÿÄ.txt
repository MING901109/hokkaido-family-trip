北海道家庭之旅｜GitHub Pages 正式上線包

內容
- index.html：網站首頁（由 V34 原始 HTML 複製，未重新設計）
- images/spots/：景點圖片
- images/food/：美食圖片
- .nojekyll：避免 GitHub Pages 對靜態資源執行 Jekyll 處理

部署建議
1. 在 GitHub 建立一個新的 Public repository，例如 hokkaido-family-trip。
2. 將本資料夾內所有內容（包含 .nojekyll）上傳到 repository 根目錄。
3. Repository > Settings > Pages > Build and deployment。
4. Source 選 Deploy from a branch；Branch 選 main；Folder 選 /(root)，按 Save。
5. 等待 GitHub Pages 完成部署，再由 Settings > Pages 顯示的 Visit site 開啟網址。

圖片說明
本包沿用 V34 隨附的 37 張 WebP 圖片，路徑已整理為 images/spots/ 與 images/food/。
這批圖片目前沒有逐張完成網路原始來源、攝影者及授權條款核實，因此不可標示為已驗證的網路實拍授權圖片；若要替換為可合法公開使用的真實照片，需逐張確認來源及授權後再加入。

重要
- GitHub Pages 網站內容會公開供網路瀏覽；請勿放入個資、密碼或 Token。
- 網站目前的新增/編輯資料仍以瀏覽器本機儲存為主，不會自動同步到其他家人的裝置。
- 上傳完成後，仍需實際檢查網站、圖片、Google Maps 外部連結、天氣 API、手機 Safari 等項目。

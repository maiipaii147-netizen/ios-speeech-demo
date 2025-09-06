# iOS English Speech Test (Web Speech API)

這是一個可直接部署到 **GitHub Pages** 的純前端示範，使用 `window.speechSynthesis` 把文字轉為語音。
支援 iOS Safari（需使用者點擊才會發聲）。

## 檔案
- `index.html`：主頁面，選擇 Voice / Rate / Pitch，並可朗讀自訂文字。

## 如何部署到 GitHub Pages
1. 在 GitHub 建立一個新的 Repository（例如：`ios-speech-demo`）。
2. 將本資料夾內的檔案（至少 `index.html`）上傳到該 Repo 的 **main** 分支根目錄。
3. 在 GitHub 專案頁面，進入 **Settings → Pages**：
   - **Source** 選擇 `Deploy from a branch`
   - **Branch** 選擇 `main`、資料夾選 `/** root`，按 **Save**。
4. 幾十秒後，你會得到一個 Pages 網址，例如：
   `https://<你的 GitHub 帳號>.github.io/ios-speech-demo/`
5. 用 iPhone 的 Safari 開啟該網址，點「測試語音」即可聽見朗讀。

## 常見問題
- **看不到任何 Voice？**    
  iOS 可能需要一點時間載入語音清單；請稍後再按一次或重新整理。
- **第一次沒聲音？**    
  iOS 需要使用者互動才能發聲；多點擊一次按鈕，或輸入自訂文字再按「朗讀」。
- **支援其他語言嗎？**    
  視裝置語音套件而定，從下拉選單選擇不同的 `(lang)` 試試。

---
Happy hacking! 🎧

# NextWave_AI法創黑客松 網站

這是一個完全重新設計的 NextWave_AI法創黑客松活動網站，參考 DIGITIMES 生成式AI黑客松的現代化設計風格，採用單頁面應用程式架構。

## 📁 檔案結構

```
NextWave/
├── index.html          # 單頁面網站主檔案
├── style.css           # 現代化 CSS 樣式檔案
├── script.js           # 互動功能 JavaScript 檔案
├── website-readme.md   # 網站說明文件
└── README.md           # 原始活動資訊
```

## 🚀 快速開始

1. **直接開啟網站**
   - 雙擊 `index.html` 檔案即可在瀏覽器中開啟網站
   - 或者在瀏覽器中輸入檔案路徑

2. **使用本地伺服器（推薦）**
   ```bash
   # 使用 Python 3
   python -m http.server 8000
   
   # 使用 Python 2
   python -m SimpleHTTPServer 8000
   
   # 使用 Node.js
   npx http-server
   ```
   然後在瀏覽器中開啟 `http://localhost:8000`

## 🎨 設計特色

### 參考設計
本網站完全參考 [DIGITIMES 生成式AI黑客松](https://www.digitimes.com.tw/seminar/generativeai_hackathon/) 的現代化設計風格：

- **單頁面應用** - 流暢的滾動體驗，所有內容在一頁呈現
- **動態背景** - 多彩漸層背景 + 浮動形狀動畫
- **豐富色彩** - 使用多種鮮豔的漸層色彩搭配
- **現代化 UI** - 圓角設計、毛玻璃效果、動態按鈕
- **互動體驗** - 滑鼠懸停效果、滾動動畫、平滑導航

### 頁面區塊
- **主視覺區** - 動態背景、浮動卡片、統計數據
- **活動介紹** - 三色漸層卡片展示活動目標、資格、技術
- **活動時程** - 彩色時間軸設計，清楚展示各階段
- **獎項展示** - 立體卡片設計，突出獎金資訊
- **主辦單位** - 簡潔的組織資訊展示
- **報名區塊** - 醒目的 CTA 區域，包含聯絡資訊

## ⚙️ 設定 Google 表單連結

目前報名按鈕設定為顯示聯絡資訊，您需要：

1. **建立 Google 表單**
   - 前往 [Google Forms](https://forms.google.com)
   - 建立新表單，包含以下欄位：
     - 團隊名稱
     - 隊長姓名
     - 隊長聯絡電話
     - 隊長 Email
     - 團隊成員資訊
     - 學校科系
     - 競賽動機說明
     - 企劃書上傳

2. **更新連結**
   - 在 `index.html` 中找到報名按鈕
   - 將 `href="#"` 改為您的 Google 表單連結
   - 移除 `onclick` 屬性

## 🎨 客製化設計

### 修改顏色主題
在 `style.css` 中修改 CSS 變數：
```css
:root {
    --primary-color: #1a365d;      /* 主要深藍色 */
    --secondary-color: #3182ce;    /* 次要藍色 */
    --accent-color: #e53e3e;       /* 強調紅色 */
    --text-primary: #2d3748;       /* 主要文字色 */
    --text-secondary: #4a5568;     /* 次要文字色 */
}
```

### 修改內容
- **活動資訊**：編輯各 HTML 檔案中的文字內容
- **聯絡資訊**：更新所有頁面 footer 中的聯絡資訊
- **時程安排**：修改 `schedule.html` 中的時間與內容
- **獎項金額**：更新 `guideline.html` 中的獎金資訊

### 新增功能
- **社群媒體連結**：在 `contact.html` 中已預留社群媒體區塊
- **贊助商 Logo**：在 `sponsor.html` 中可新增實際 logo 圖片
- **地圖整合**：可在 `contact.html` 中嵌入 Google Maps

## 📱 響應式設計

網站已針對以下裝置進行優化：
- 桌面電腦 (1200px+)
- 平板電腦 (768px - 1199px)
- 手機 (< 768px)

## 🔧 技術特色

- **單頁面應用**：流暢的使用者體驗，無頁面跳轉
- **純靜態網站**：無需後端伺服器，可部署至任何靜態網站託管服務
- **響應式設計**：完美支援桌面、平板、手機等各種裝置
- **CSS3 動畫**：豐富的動態效果、漸層背景、浮動動畫
- **JavaScript 互動**：平滑滾動、導航高亮、進入動畫
- **現代化 UI**：毛玻璃效果、動態按鈕、立體卡片設計
- **效能優化**：CSS 變數、硬體加速、優化載入速度
- **無障礙設計**：語意化 HTML、鍵盤導航支援

## 🌐 部署選項

### GitHub Pages
1. 將檔案上傳至 GitHub repository
2. 在 Settings > Pages 中啟用 GitHub Pages
3. 選擇 main branch 作為來源

### Netlify
1. 將檔案拖拽至 [Netlify](https://netlify.com) 部署頁面
2. 或連接 GitHub repository 進行自動部署

### Vercel
1. 安裝 Vercel CLI：`npm i -g vercel`
2. 在專案目錄執行：`vercel`

## 📞 技術支援

如果您需要修改網站或遇到技術問題，請聯絡：
- **Email**: ai.scu.club@gmail.com
- **電話**: 0906-831-267

## 📝 更新日誌

- **v3.0** (2025-08-07)
  - 完全重新設計，參考 DIGITIMES 生成式AI黑客松風格
  - 改為單頁面應用程式架構
  - 動態漸層背景 + 浮動形狀動畫
  - 豐富的色彩搭配與視覺效果
  - 現代化 UI 設計：毛玻璃、立體卡片、動態按鈕
  - 完整的 JavaScript 互動功能
  - 優化響應式設計與動畫效果

- **v2.0** (2025-08-07)
  - 多頁面架構設計
  - 參考 SCUAI-Hackathon 設計風格
  - 深藍色主調設計

- **v1.0** (2025-08-07)
  - 初始版本

## 🔄 未來改進

- [ ] 新增參賽作品展示區
- [ ] 整合 Google Analytics
- [ ] 新增實際贊助商 Logo
- [ ] 嵌入 Google Maps 地圖
- [ ] 新增活動照片輪播
- [ ] 社群媒體連結啟用
- [ ] 多語言支援（英文版）

---

**注意事項**：
- 請確保在正式使用前測試所有連結和功能
- 建議定期備份網站檔案
- 如需修改內容，請保持一致的設計風格

# what to wear today
🌤️ Liquid Glass Weather Wear
"依照真實天氣，找到今天最舒服的穿搭。" A responsive, glassmorphism-based weather and outfit recommendation tool powered by Open-Meteo API.
一個結合現代 Liquid Glass 視覺風格的智慧天氣穿搭助手。它不僅提供精確的天氣預報，還能根據當前的溫度、降雨、風力和紫外線指數，為您生成智能的每日穿搭建議。支援繁體中文、簡體中文及英文介面，並具備完整的 Dark/Light 模式切換功能。

✨ 主要特點 (Features)
	•	🖤 Liquid Glass UI: 採用半透明磨砂玻璃質感設計，背景動效流暢柔和，極致輕量化。
	•	🌍 全球天氣預報: 透過 Open-Meteo API 獲取即時天氣、未來 24 小時逐時變化及未來 5 天預報。
	•	👕 AI 風格穿搭推薦: 根據當前天氣狀態（冷熱/雨天/風力）提供四種不同風格的穿搭提案（Daily, Minimal, Smart Casual, Workwear）。
	•	🌐 多語言支援: 支援繁體中文 (zh-TW)、简体中文 (zh-CN) 和英文 (en)。
	•	☀️ 主題切換: 一鍵切換淺色/深色模式，並支援記憶使用者偏好。
	•	📍 精確定位: 支援搜尋城市名稱（含中文/英文關鍵字）或使用瀏覽器地理位置功能。
	•	🎨 SVG 動態插圖: 純程式碼生成穿搭示意圖，無需外部圖片資源，加載速度快且無權限問題。

🚀 技術棧 (Tech Stack)
類別
技術描述
Language
Vanilla HTML5, CSS3, JavaScript (ES6+)
UI Design
Custom Glassmorphism CSS Variables, Flexbox & Grid
Data Source
Open-Meteo API (Weather & Geocoding)
Icons
System Fonts / Emoji (for weather), Inline SVG (for outfits)
No Frameworks
零依賴庫，純原生代碼，輕量極致

🏁 快速開始 (How to Run)
此專案為單一靜態 HTML 文件，不需要 Node.js 或其他後端服務。您可以透過以下任一方式運行：
1. 直接預覽
直接將 index.html 檔案雙擊在瀏覽器中打開即可使用（需注意部分瀏覽器對 geolocation API 的權限限制）。
2. GitHub Pages (推薦)
推送到 GitHub 後，開啟 GitHub Pages 可部署至 HTTPS 環境：
# 安裝 global 工具 (若需要)
npm install -g gh-pages

# 推送並預覽
ghp-import index-phase3chinese-city-fix.html
git remote add origin https://github.com/your-username/your-repo.git
git push -u origin main
(請根據您的 git 設定調整命令)
3. VS Code Live Server
在 VS Code 中安裝 "Live Server" 插件，點擊右鍵 -> Open with Live Server。這能確保 http://localhost 環境下定位功能運作順利。

💡 核心功能說明
智慧穿搭邏輯 (Outfit Logic)
根據系統解析的溫度 (apparent_temperature) 與天氣狀況 (weather_code, wind_speed_10m, precipitation_probability_max) 動態調整推薦清單：
	•	Temperature: 依據冷熱自動切換內層、外套與鞋款。
	•	Rain: 若降雨機率 ≥40%，自動建議防潑水衣物。
	•	Wind: 若風速 ≥30 km/h，增加防風提醒。
	•	UV: 若紫外線指數 ≥6，提供遮陽配件建議。
視覺設計 (CSS)
	•	背景動畫: linear-gradient 配合 animation: drift 創造流動的色彩過渡。
	•	Glassmorphism: backdrop-filter: blur() + rgba 半透明背景。
	•	Responsive: 支援從桌面到手機的全面適配 (Media Queries)。

📱 介面截圖示意 (Placeholder)
￼<img width="804" height="7898" alt="IMG_BE727FAAD92E-1" src="https://github.com/user-attachments/assets/a5be0d42-840b-4cf1-8f8f-bfd3e0aa2ceb" />

🛠️ 開發細節 (Development Notes)
	•	API Key: 本專案使用 Open-Meteo API，目前為免費且無需 API Key。請留意非商業使用條款（見頁底）。
	•	Localization: 支援 zh-TW, zh-CN, en 即時切換文案與數值單位格式。
	•	Geocoding: 處理了中文城市名稱至英文路徑的轉換 (e.g., "台北" -> "Taipei", "东京" -> "Tokyo")。

📄 授權 (License)
本專案僅供個人學習與非商業展示用途，遵循 Open-Meteo API 條款。
MIT License - For non-commercial educational purposes only.
Weather data provided by Open-Meteo.

📝 版本歷史 (Changelog)
	•	v1.0 
	•	完成 UI 液態玻璃視覺設計。
	•	實現四種風格穿搭推薦生成邏輯。
	•	整合 Open-Meteo 天氣 API。
	•	完成多語言切換與深色模式。

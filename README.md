# 🌤️ Weather Wear

### Dress for the weather. Feel good every day.

**依照真實天氣，找到今天最舒服的穿搭。**

Weather Wear is a lightweight, responsive weather and outfit recommendation web app powered by the [Open-Meteo API](https://open-meteo.com/). It combines real-time weather forecasts with intelligent outfit suggestions in a modern **Liquid Glass** interface.

支援繁體中文、簡體中文及英文，並提供全球城市天氣查詢、GPS 定位、逐時預報，以及四種風格的智慧穿搭建議。

<p align="center">
  <a href="https://hector-y.github.io/what-to-wear-today/"><strong>🌐 Live Demo</strong></a>
  ·
  <a href="https://github.com/hector-y/what-to-wear-today"><strong>📦 GitHub Repository</strong></a>
</p>

---

## ✨ Features

### 🌦️ Weather Forecast
- Global city weather search.
- Real-time weather conditions.
- 24-hour hourly forecast.
- 5-day weather forecast.
- Browser-based GPS geolocation.
- Weather data powered by Open-Meteo.

### 👕 Smart Outfit Recommendations
Generate daily outfit suggestions based on weather conditions, including:

| Style | Description |
|---|---|
| Daily | Comfortable everyday outfits |
| Japanese Minimal | Clean and minimalist styling |
| Smart Casual | Relaxed yet polished outfits |
| Workwear | Practical and functional styling |

Each outfit recommendation includes:
- Top
- Outerwear
- Bottoms
- Footwear
- Accessories

Recommendations consider apparent temperature, precipitation probability, wind speed, and UV index.

### 🎨 Liquid Glass UI
- Modern glassmorphism interface.
- Translucent surfaces and background blur.
- Smooth animated gradient background.
- Responsive layout for desktop and mobile.
- Light Mode and Dark Mode.
- SVG-based outfit illustrations.

### 🌐 Multilingual Support
- Traditional Chinese (`zh-TW`)
- Simplified Chinese (`zh-CN`)
- English (`en`)

---

## 🧠 Smart Outfit Logic

Weather Wear analyzes weather conditions to generate practical outfit suggestions.

| Weather factor | Recommendation logic |
|---|---|
| Apparent Temperature | Adjusts clothing layers and footwear |
| Rain Probability | At 40% or above, suggests water-resistant clothing |
| Wind Speed | At 30 km/h or above, adds wind protection advice |
| UV Index | At 6 or above, suggests sun-protection accessories |

The recommendation engine combines these factors to help users choose suitable clothing for the day.

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Language | HTML5, CSS3, JavaScript (ES6+) |
| UI Design | Custom CSS, Glassmorphism |
| Layout | Flexbox, CSS Grid, Media Queries |
| Weather API | Open-Meteo Weather API |
| Geocoding | Open-Meteo Geocoding API |
| Geolocation | Browser Geolocation API |
| Illustrations | Inline SVG |
| Icons | System Fonts, Emoji |
| Deployment | GitHub Pages |

**No frameworks. No build tools. No unnecessary dependencies.**

Built with vanilla HTML, CSS, and JavaScript.

---

## 🚀 Getting Started

Weather Wear is a static web application. It does not require Node.js, a backend server, or a build process.

### 1. Clone the repository

```bash
git clone https://github.com/hector-y/what-to-wear-today.git
```

### 2. Open the project

```bash
cd what-to-wear-today
```

Open `index.html` directly in your browser.

Alternatively, start a local development server:

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

Using localhost is recommended when testing browser geolocation.

### 3. GitHub Pages Deployment

1. Push your project to GitHub.
2. Open your repository's **Settings**.
3. Navigate to **Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder.
6. Save and wait for deployment.

Your website will be available at:

```text
https://hector-y.github.io/what-to-wear-today/
```

---

## 🔌 API & Data Sources

Weather Wear uses Open-Meteo to retrieve weather and location information.

| Service | Purpose |
|---|---|
| Open-Meteo Weather API | Current weather and forecasts |
| Open-Meteo Geocoding API | City search and location lookup |

- No API key is currently required for the Open-Meteo integration.
- Weather information is retrieved dynamically.
- Geolocation requires browser permission.
- Geolocation generally requires HTTPS or localhost.

For API details and usage conditions, visit [Open-Meteo](https://open-meteo.com/).

---

## 🌍 Localization

Weather Wear supports multiple languages and localized city searches.

| Language | Code |
|---|---|
| Traditional Chinese | `zh-TW` |
| Simplified Chinese | `zh-CN` |
| English | `en` |

The city search also supports common Chinese and English city names, including aliases such as:

- 台北 / Taipei
- 东京 / Tokyo
- 上海 / Shanghai

---

## 📸 Screenshots

| Weather Dashboard | Outfit Recommendations |

---

## 🗺️ Roadmap

- [x] Liquid Glass interface
- [x] Open-Meteo weather integration
- [x] Global city search
- [x] GPS geolocation
- [x] 24-hour hourly forecast
- [x] 5-day weather forecast
- [x] Four-style outfit recommendation engine
- [x] SVG outfit illustrations
- [x] Multilingual interface
- [x] Light Mode / Dark Mode
- [x] Chinese city search improvements
- [ ] Personal wardrobe management
- [ ] Personalized outfit recommendations
- [ ] AI clothing recognition
- [ ] Cloud synchronization

*Roadmap items may change as the project evolves. Unreleased features are not necessarily available in the live demo.*

---

## 🔒 Privacy

Weather Wear is designed as a lightweight static web application.

- Weather data is retrieved from Open-Meteo.
- GPS location is accessed only through browser geolocation permission.
- No account registration is currently required.
- No backend service is required for the current application.

---

## 📄 License

The project currently uses Open-Meteo as its weather data provider.

Please refer to [Open-Meteo's terms](https://open-meteo.com/en/terms) for data usage conditions.

**Project license:** To be specified.

---

<p align="center">
  Made with ☀️ and ☁️
  <br />
  <strong>Weather Wear</strong>
  <br />
  Dress for the weather. Feel good every day.
</p>

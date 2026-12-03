# そらくらべ天気

6つの天気予報をくらべて、当たりやすい予報を出す天気アプリです。

📱 **アプリを開く：https://ruiroad2.github.io/sorakurabe-weather/**

Androidでは、Chromeで開いて「アプリを入れる」ボタン（またはChromeの「︙」→「アプリをインストール」）でホーム画面に入れられます。

## できること

- 🔍 地域の名前で検索して、その場所の天気を見る
- ☀️ いまの天気・気温、今日の最高と最低、雨の確率、ひとことアドバイス
- ⏰ 1時間ごとの天気（日付をタップすると、その日の分に切り替わる）
- 🌧️ 雨雲レーダー（ここ2時間の雨雲の動き）
- 📅 7日間の予報
- 📊 予報くらべ（6つの予報を1つずつ見られる）

## 6つの予報

気象庁（日本）、ECMWF（ヨーロッパ）、NOAA（アメリカ）、DWD（ドイツ）、英国気象局（イギリス）、フランス気象局（フランス）。

6つの予報の真ん中の値（中央値）を「みんなの予報」として表示します。予報どうしがどれくらい合っているかを「一致度」（高・中・低）で表します。

## ほかのパソコンで続きを作るとき

1. そのパソコンのブラウザで、GitHubにログインする（アカウント：ruiroad2）
2. 同じアカウントでClaudeにログインする
3. Claudeに「GitHubの ruiroad2/sorakurabe-weather の天気アプリを直して」とたのむ

---

## Notes for Claude (technical)

- **The whole app is `index.html`** (HTML + CSS + JS in one file, no build step). Served by GitHub Pages from the `main` branch root.
- `manifest.webmanifest` + `sw.js` make it an installable PWA. `sw.js` is network-first for same-origin files only.
- `icon.svg` is the source icon. `.github/workflows/icons.yml` turns it into `icon-192.png` and `icon-512.png` (needed by Android) whenever `icon.svg` changes. Do not edit the PNGs by hand.
- Data sources (all free, no API keys):
  - Forecast: Open-Meteo `/v1/forecast` with `models=jma_seamless,ecmwf_ifs025,gfs_seamless,icon_seamless,ukmo_seamless,meteofrance_seamless`. Daily and hourly fields come back suffixed per model (e.g. `temperature_2m_jma_seamless`). **`current` is NOT per-model** when several models are requested, so "now" uses the hourly consensus for the current hour.
  - Place search: Open-Meteo geocoding (`language=ja`). Japanese names often need 市/区/町, so the app also tries those suffixes.
  - Radar: RainViewer `weather-maps.json`, past frames only; tiles stop at zoom 7 (`maxNativeZoom: 7`). Map: Leaflet 1.9.4 from cdnjs on OpenStreetMap tiles.
- The owner is a beginner who reads Japanese only. Explain changes in very simple Japanese, and check changes at phone width before publishing.

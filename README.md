# Vue 3 + Vite + Bootstrap 專案

這是一個使用 Vue 3、Vite 和 Bootstrap 5 建立的現代化前端專案模板。

## 🚀 技術堆疊

- **Vue 3.4.38** - 漸進式 JavaScript 框架
- **Vite** - 新世代前端建置工具
- **Bootstrap 5.3** - 強大的 CSS 框架
- **Google Sans** - 優雅的字型設計
- **Sass** - CSS 預處理器

## 📦 安裝

```bash
npm install
```

## 🔧 開發

啟動開發伺服器：

```bash
npm run dev
```

開發伺服器將在 `http://localhost:5173` 運行

## 🏗️ 建置

建置生產版本：

```bash
npm run build
```

## 👀 預覽

預覽生產版本：

```bash
npm run preview
```

## 📂 專案結構

```
my-vue-project/
├── public/              # 靜態資源
├── src/
│   ├── assets/         # 圖片、字型等資源
│   ├── components/     # Vue 組件
│   ├── styles/         # 樣式檔案
│   │   └── main.scss   # 主要樣式（包含 Bootstrap）
│   ├── App.vue         # 根組件
│   └── main.js         # 應用程式入口
├── index.html          # HTML 模板
├── package.json        # 專案配置
└── vite.config.js      # Vite 配置
```

## ✨ 特色

- ⚡️ 使用 Vite 提供極速的 HMR（熱模塊替換）
- 🎨 整合 Bootstrap 5 的完整功能
- 🔤 使用 Google Sans 字型
- 📱 完全響應式設計
- 🎯 使用 Vue 3 Composition API

## 📝 自訂 Bootstrap

您可以在 `src/styles/main.scss` 中自訂 Bootstrap 變數：

```scss
// 在 @import "bootstrap/scss/bootstrap"; 之前設定
$primary: #your-color;
$font-family-base: 'Your Font', sans-serif;
```

## 📄 授權

MIT
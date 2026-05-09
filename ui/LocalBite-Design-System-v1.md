# LocalBite 旅遊美食探索平台 - 設計系統 V1

> **用途：** 本文件為 LocalBite 網頁所有 UI 設計、開發與組件規範的標準參考。
> **目標：** 確保所有生成畫面呈現「輕盈優雅的旅遊美食探索體驗」，具備高資訊密度、直覺導航與完美響應式設計。
> **部署環境：** React (Next.js) + Tailwind CSS，支援 Desktop 與 Mobile 完美切換。

---

## 1. 核心設計定位 (Core Positioning)

本系統定位為：**「旅遊美食探索平台 + 在地推薦系統 + 互動地圖」**。

### 風格準則
- **必須：** 溫暖親切、視覺豐富、高資訊密度、輕鬆探索感、真實感、在地化。
- **核心特色：** 美食圖片優先，評分與用戶信任感突出，地理位置與導航便捷。
- **禁止：** 冷硬工業風、過度簡約、單調配色、缺乏視覺層次。

---

## 2. 視覺風格與關鍵字

- **UI 關鍵字：** Discovery, Local Recommendations, Food Explorer, Travel Guide, Community Ratings, Interactive Map.
- **視覺感受：** 應像「旅遊雜誌與美食評論網站的結合」，溫暖、可信、充滿探索欲望。

---

## 3. 色彩系統 (Color System)

| 類別 | 色碼 | 用途描述 |
| :--- | :--- | :--- |
| **主背景** | `#f8f7f5` | 頁面整體底色 (淺灰米色，溫暖) |
| **次背景** | `#ffffff` | 卡片、Panel 背景 (純白) |
| **品牌色 (主強調)** | `#e74c3c` | Logo、Icon、重點按鈕、星評 (溫暖紅/橙) |
| **輔助強調色** | `#3498db` | 搜尋框焦點、Link、篩選標籤 (天藍) |
| **成功色** | `#2ecc71` | 確認按鈕、完成狀態 (綠色) |
| **主文字** | `#2c3e50` | 標題、主要內容 (深灰藍) |
| **次文字** | `#7f8c8d` | 小標籤、說明文字 (灰色) |
| **邊框 (Border)** | `#e0ddd9` | 卡片邊框、分割線 (淺灰) |
| **淡灰背景** | `#f3f1ef` | 篩選區塊、標籤背景 |

---

## 4. 字體與排版 (Typography)

- **字型：** `Inter`, `Noto Sans TC`, `-apple-system, BlinkMacSystemFont, 'Segoe UI'` (親切、易讀)。
- **字重：** Regular (400), Medium (500), SemiBold (600), Bold (700)。
- **字級規範：**
    - **H1 (Hero Title):** 42–48px, Bold, 主文字色
    - **H2 (Section Title):** 28–32px, SemiBold, 主文字色
    - **H3 (Card Title):** 18–20px, SemiBold, 主文字色
    - **H4 (Subtitle):** 16px, Medium, 次文字色
    - **Body:** 14–16px, Regular, 主文字色
    - **Small / Caption:** 12px, Regular, 次文字色
    - **Tiny (Tag):** 11px, Regular, 次文字色

---

## 5. 頁面架構與佈局 (Layout Architecture)

### 強制頁面結構

1. **頂部導航列 (Fixed Header)**
   - 左側：Logo + Brand Name
   - 中央：空白 / 桌面版搜尋框
   - 右側：Icon Nav (收藏 ❤️, 瀏覽記錄 👀, 帳戶 👤)
   - 高度：60px (桌面) / 48px (手機)
   - 背景：白色，下方浅灰邊框

2. **Hero Section**
   - 全寬背景圖（城市景觀，如新加坡海濱花園）
   - 上方浮層：大標題 + 副標題
   - 中央：主搜尋框 (地點切換 + 關鍵字輸入)
   - 高度：320px (桌面) / 240px (手機)

3. **搜尋與篩選區 (Filter Bar)**
   - 上層：排序選項 (推薦 / 評分 / 距離 / 價格)
   - 下層：篩選標籤 (推薦、新開幕、外帶...等)
   - 右側：搜尋按鈕 (藍色)
   - 背景：淡灰
   - 高度：100px (可摺疊)

4. **分類圖示列 (Category Icons Row)**
   - 圓形圖示：全部美食、當地小吃、中式料理、東南亞、甜點、飲品、夜市、更多...
   - 手機版：橫向可捲動
   - 桌面版：固定顯示 8 個，溢出用 "更多" 代替

5. **主體內容 (Main Content Area)**

   **桌面版 (Desktop)：** 雙欄佈局
   - 左欄 (65%)：餐廳列表
   - 右欄 (35%)：互動地圖

   **手機版 (Mobile)：** 單欄 + 切換
   - 預設顯示列表
   - 頂部提供「列表 / 地圖」切換按鈕
   - 列表與地圖獨立全寬顯示

6. **底部區域 (Footer Section)**
   - 熱門城市卡片列
   - 平台特色介紹區 (4 大亮點)
   - Footer Links

---

## 6. 組件設計規範 (Component Standards)

### 6.1 餐廳卡片 (Restaurant Card)

```
【卡片結構】
┌─────────────────────────────┐
│   [圖片區]                  │ (高度: 160px)
├─────────────────────────────┤
│ ★★★★★ (4.8)  [收藏 ♥]      │
│ 天天海南雞飯 Tian Tian      │ (SemiBold, 18px)
│ 海南雞 | 新加坡料理          │ (Small, 次文字色)
├─────────────────────────────┤
│ 🏪 金牌推薦 | 3 條評論       │ (小標籤)
│                              │
│ 距離 350m                   │ (灰色，12px)
├─────────────────────────────┤
│ [查看詳情] [查看路線]        │ (按鈕)
└─────────────────────────────┘
```

- **背景：** 白色 (#ffffff)
- **圓角：** 12px
- **邊框：** 1px 淡灰 (#e0ddd9)
- **陰影：** 0 2px 8px rgba(0,0,0,0.08)
- **間距：** 內部 Padding 16px
- **Hover 效果：** 陰影加深、卡片微微上升、縮放 1.02

### 6.2 搜尋框 (Search Bar)

```
【搜尋框結構】
┌─ 新加坡 ─┬──────────────────────┬─ 🔍 ─┐
│  (下拉)   │ 輸入關鍵字...        │ 按鈕 │
└──────────┴──────────────────────┴─────┘
```

- **背景：** 白色
- **邊框：** 1px 藍色 (#3498db) on focus，其他時間灰色
- **圓角：** 8px
- **高度：** 48px (桌面) / 44px (手機)
- **字型大小：** 16px
- **Icon 大小：** 20px

### 6.3 分類圓形圖示 (Category Icon)

```
【圖示結構】
    🍜
  全部美食
  
尺寸: 64px × 64px (桌面) / 56px × 56px (手機)
邊框: 2px, 灰色, 圓形
Hover: 邊框變藍色，背景微淡藍
Active: 邊框變紅色 (#e74c3c)
```

- **字體：** 12px, Regular, 居中對齊
- **圖示：** 32px Emoji 或 Lucide Icon
- **間距：** 8px (圖示與文字)

### 6.4 星評與評分 (Rating & Reviews)

- **星星圖示：** ★ 實心 (#e74c3c) / ☆ 空心 (#bdc3c7)
- **評分數字：** 大字體 (18px, Bold), 旁邊小字 "(評論數)" 灰色
- **格式：** ★★★★★ 4.8 (305 則評論)

### 6.5 按鈕 (Button)

**Primary Button (查看詳情 / 開始導航)**
- 背景：暗藍 (#2c3e50)
- 文字：白色
- 圓角：6px
- 高度：40px
- Hover：背景稍淡 + 陰影加深

**Secondary Button (查看路線)**
- 背景：白色
- 邊框：1px 灰色
- 文字：主文字色
- 圓角：6px
- Hover：背景淡灰

**Tertiary Button (篩選標籤 / Tag)**
- 背景：淡灰 (#f3f1ef)
- 邊框：無
- 文字：次文字色 (12px)
- 圓角：20px (Pill style)
- Padding：6px 12px
- Hover：背景變藍色 (#ecf0f6) + 文字藍色

### 6.6 互動地圖 (Interactive Map)

- **容器：** 白色背景、圓角 12px、邊框同卡片
- **地圖高度：** 600px (桌面) / 400px (手機)
- **標記點 (Pin)：** 圓形，品牌紅色 (#e74c3c)，點擊展開地址卡片
- **交通方式切換：** 按鈕組 (步行 / 地鐵 / 公車 / 開車)
- **導航按鈕：** 底部藍色 CTA (開始導航)

### 6.7 篩選區塊 (Filter Panel)

```
【篩選結構】
[排序方式 ▼]  [類別 ▼]  [價格 ▼]  [其他 ▼]  [搜尋]

推薦  新開幕  外帶  停車  銀行卡  親子友善  [搜尋熱點]
```

- **背景：** 淡灰 (#f3f1ef)
- **高度：** 100px
- **間距：** 16px Padding
- **標籤圓角：** 20px

### 6.8 城市卡片 (City Card)

```
【城市卡片】
┌──────────────────┐
│  [背景圖]        │ (高: 200px)
├──────────────────┤
│ 新加坡           │ (18px, Bold)
│ 25 間推薦餐廳    │ (12px, 灰色)
└──────────────────┘
```

- 圓角：12px
- Hover：圖片縮放 1.05

### 6.9 特色區塊 (Features Section)

4 個特色並排（桌面版），垂直堆疊（手機版）：
- 圖示 (32px)
- 標題 (16px, Bold)
- 說明文字 (14px, 灰色)

---

## 7. 互動行為 (Interaction & Animation)

| 行為 | 動畫時間 | 說明 |
| :--- | :--- | :--- |
| Hover on Card | 200ms | 卡片陰影加深，縮放 1.02 |
| Hover on Button | 150ms | 背景顏色微調，陰影加深 |
| Click Category | 200ms | Icon 邊框變紅，背景淡紅 |
| Click Restaurant | Instant | 左側高亮，右側地圖聚焦該點 |
| Scroll Reveal | 300ms | 卡片淡入 |
| Tab Switch | 200ms | 平滑切換 (opacity 與 transform) |
| Map Pin Popup | 250ms | 地址卡片淡入滑出 |

- **緩動函數：** `ease-in-out` (Tailwind: `ease-in-out`)
- **禁止：** 過度華麗的動畫，避免分散注意力

---

## 8. 響應式設計斷點 (Responsive Breakpoints)

| 裝置 | 寬度範圍 | 主要特性 |
| :--- | :--- | :--- |
| **Mobile** | < 640px | 單欄、漢堡菜單、完整圖片、縮小文字 |
| **Tablet** | 640px – 1024px | 雙欄開始、篩選橫排、部分功能隱藏 |
| **Desktop** | ≥ 1024px | 完整雙欄、全功能、側邊導航 |

### Mobile First 開發原則
- 從手機版開始設計，逐步向上擴展
- 使用 Tailwind 的 `sm:`, `md:`, `lg:` 前綴控制斷點

---

## 9. 數據結構範例 (Data Schema)

### 餐廳資料

```javascript
{
  id: "rest_001",
  name: "天天海南雞飯 Tian Tian",
  category: "海南雞",
  cuisine: ["海南雞", "新加坡料理"],
  rating: 4.8,
  reviewCount: 305,
  image: "https://...",
  description: "新加坡最知名的海南雞飯，每日現做...",
  price: "$$",
  distance: "350m",
  coordinates: { lat: 1.2965, lng: 103.8513 },
  address: "中峇魯 Tiong Bahru",
  openingHours: "10:00 – 20:30",
  tags: ["金牌推薦", "新開幕", "外帶"],
  transportation: {
    walk: "5 分鐘",
    mrt: "2 站 (Tiong Bahru Station)",
    bus: "7, 145, 166 號"
  }
}
```

### 分類資料

```javascript
{
  id: "cat_001",
  name: "全部美食",
  icon: "🍜",
  count: 250
}
```

---

## 10. 文案與語氣 (Copy & Tone)

- **主標題：** 「發現在地好味道」 - 親切、邀請式、充滿期待
- **副標題：** 「在地美食、真實評價、在地推薦」 - 建立信任
- **按鈕文案：** 「查看詳情」「查看路線」「開始導航」 - 簡潔、行動導向
- **標籤文案：** 「金牌推薦」「新開幕」「外帶」 - 簡短、易掃讀

---

## 11. 禁止事項 (Highest Priority)

1. **嚴禁** 使用冷硬的工業配色或無菜單式設計
2. **嚴禁** 缺乏美食圖片視覺，過度文字化
3. **嚴禁** 複雜的多層導航，應保持簡潔直覺
4. **嚴禁** 使用超過 3 種強調色 (品牌紅、藍色、綠色)
5. **嚴禁** 過度動畫，影響性能與用戶體驗

---

## 12. 技術實現 (Technical Implementation)

### 框架與工具
- **前端框架：** React (Next.js 14+)
- **樣式框架：** Tailwind CSS 3.x
- **圖示庫：** Lucide React
- **地圖整合：** Google Maps API / Mapbox GL
- **狀態管理：** React Context / Zustand
- **資料庫：** Firebase Firestore (未來)

### 組件拆分清單

```
LocalBite App
├── Layout
│   ├── Header / Navbar
│   ├── Hero Section
│   └── Footer
├── Search & Filter
│   ├── SearchBar
│   ├── FilterPanel
│   └── CategoryIcons
├── Content
│   ├── RestaurantList
│   │   └── RestaurantCard
│   ├── MapView
│   └── CityCardsSlider
├── Detail Pages
│   ├── RestaurantDetail
│   └── NavigationView
└── Auth
    └── UserAccount
```

### Tailwind 樣式類別慣例

```javascript
// Card 基礎
className="bg-white rounded-lg border border-gray-200 shadow-sm hover:shadow-md transition-shadow"

// 文字階層
className="text-2xl font-semibold text-gray-900" // H2
className="text-sm text-gray-500" // Caption

// 按鈕
className="px-4 py-2 bg-blue-500 text-white rounded-md hover:bg-blue-600 transition-colors"

// 響應式
className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"
```

---

## 13. 開發流程 (Development Checklist)

- [ ] 設置 Next.js + Tailwind 基礎架構
- [ ] 建立 Layout 組件 (Header, Footer)
- [ ] 實現 Hero Section 與搜尋框
- [ ] 開發分類圖示列與篩選面板
- [ ] 構建餐廳卡片列表與詳情頁
- [ ] 整合 Google Maps API
- [ ] 實現響應式設計 (Mobile-first)
- [ ] 測試交互效果與動畫
- [ ] 優化性能 (圖片懶載、代碼分割)
- [ ] 部署至 Vercel / GitHub Pages

---

## 14. AI 生成指令 (For Claude / AI Assistant)

當開發人員要求 Claude 生成 UI 代碼時：

1. **優先保持設計一致性**：所有組件必須符合上述色值、圓角、字體規範
2. **衝突處理**：具體需求 vs. 本規範發生衝突時，**以本規範為準**
3. **響應式檢查**：確保 Mobile / Tablet / Desktop 三個斷點都符合設計
4. **動畫適度**：僅使用 transition (200–300ms)，避免過度 CSS 動畫
5. **溫暖感確保**：檢查配色是否溫暖親切，而非冷硬；圖片優先於文字
6. **可及性 (A11y)：** 確保按鈕有正確的 `aria-label`，顏色對比度符合 WCAG AA

---

## 附錄 A：色彩速查表

```css
/* 品牌色 */
--brand-red: #e74c3c;
--brand-blue: #3498db;
--brand-green: #2ecc71;

/* 灰度系統 */
--text-primary: #2c3e50;
--text-secondary: #7f8c8d;
--bg-primary: #f8f7f5;
--bg-secondary: #ffffff;
--border: #e0ddd9;
--border-light: #f3f1ef;
```

---

## 附錄 B：組件 Tailwind 快速參考

| 組件 | Tailwind 類別 |
| :--- | :--- |
| 主按鈕 | `bg-gray-900 text-white px-4 py-2 rounded-md hover:bg-gray-800 transition-colors` |
| 卡片 | `bg-white rounded-xl border border-gray-200 shadow-sm hover:shadow-md` |
| 標籤 | `bg-gray-100 text-gray-700 px-3 py-1 rounded-full text-sm` |
| 搜尋框 | `w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:border-blue-500 focus:outline-none` |
| 響應式網格 | `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6` |

---

**版本履歷**
- **V1.0** (2026-05-09) - 初始設計系統，基於 LocalBite 截圖建立


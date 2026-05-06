# Coffee-Who Industrial Portal UI System V3

> **用途：** 本文件為所有 AI 網頁生成、Dashboard 設計、Portal 系統開發的最高 UI 規範。
> **最終目標：** 確保所有生成畫面呈現「工業級 3D 列印設備控制 Portal」，具備高資訊密度與工程系統感。

---

## 1. 核心設計定位 (Core Positioning)

本系統定位為：**「工業級設備管理 Portal + 3D 列印控制系統 + Dashboard UI」**。

### 風格準則
- **必須：** 專業、冷靜、工程感、模組化、高資訊密度、高可讀性。
- **禁止：** 行銷網站、Apple 官網風、Material Design、過度 SaaS Startup 風、卡通風、過度科技炫光風。

---

## 2. 視覺風格與關鍵字

- **UI 關鍵字：** Industrial Dashboard, Engineering Portal, Control Center, Monitoring System, Technical Interface.
- **視覺感受：** 應像「工業設備控制中心」或「MES / ERP 監控系統」，而非「購物網站」或「Landing Page」。

---

## 3. 色彩系統 (Color System)

| 類別 | 色碼 | 用途描述 |
| :--- | :--- | :--- |
| **主背景** | `#0f172a` | 整體頁面底色 (深藍黑色) |
| **次背景** | `#111827` | Sidebar, Topbar, Panel 區域 |
| **卡片背景** | `#1f2937` | Card 內容區塊 |
| **強調色 (Accent)** | `#38bdf8` | **唯一 Accent**：Active Tab, 按鈕, 進度條, Hover, Icon |
| **主文字** | `#e5e7eb` | 主要內容資訊 |
| **次文字** | `#9ca3af` | 標籤、說明文字 |
| **邊框 (Border)** | `rgba(255,255,255,0.08)` | 區塊分割線 |

---

## 4. 字體與排版 (Typography)

- **字型：** `Inter`, `Noto Sans TC`, `system-ui` (禁止手寫、裝飾或過細字體)。
- **字級規範：**
    - **H1:** 30px
    - **H2:** 22px
    - **H3:** 18px
    - **Body:** 14–16px
    - **Caption:** 12px

---

## 5. Layout 架構與導航 (Navigation)

### 頁面架構 (強制)
1. **Top Navigation:** 系統狀態、Logo、用戶資訊。
2. **Sidebar Navigation:** 主要功能切換。
3. **Page Header:** 當前頁面標題。
4. **Tab Navigation:** 頁面內內容切換核心。
5. **Content Panels:** 模組化資訊區塊。

### Sidebar 規則
- **寬度：** 220–260px，固定於左側。
- **風格：** 深色、扁平、極簡、Icon + Label。
- **禁止：** 彩色 Icon、大型插圖、漸層背景。

### Tab 系統 (核心切換)
- 水平排列，Active 狀態必須高亮 (`#38bdf8`) 並加底線。
- 不可刷新頁面，必須在同區塊切換內容。

---

## 6. 組件規範 (Component Standards)

### Card 系統
- **外觀：** 背景 `#1f2937`，圓角 8–12px，極細微邊框。
- **用途：** 機台資訊、數據監控、列印狀態、Logs、系統設定。

### Data Block (數據優先)
- 採用 **Label (小灰字) + Value (大白字)** 模式。
- 例如：`噴頭溫度 / 210°C`。數據重要性高於描述文字。

### 表格 (Table)
- 必須深色、扁平、高可讀性。禁止使用花哨的 Striped 或彩虹色特效。

### 按鈕 (Button)
- **Primary:** 背景 `#38bdf8`，文字 `#0f172a`。
- **Secondary:** 透明背景 + 線框風格。

---

## 7. 響應式與技術要求 (Technical Requirements)

- **響應式設計：** 網頁必須同時兼容 **電腦 (Desktop)** 與 **手機 (Mobile)** 瀏覽。
- **部署環境：** 預計部署於 GitHub Pages，代碼應簡潔且資源路徑正確。
- **動畫限制：** 僅限 `transition: 200ms–300ms`。禁止大型漂浮、Glow 或 3D 複雜特效。

---

## 8. 禁止事項 (Highest Priority)

1. **嚴禁** 使用 Apple UI 或 Material Design 圓潤風格。
2. **嚴禁** 過度使用玻璃擬態 (Glassmorphism) 或重陰影。
3. **嚴禁** 出現 Hero Section 或行銷型大圖。
4. **嚴禁** 使用多種強調色 (僅限 `#38bdf8`)。

---

## 9. AI 生成指令 (AI Instruction)

當 Claude / AI 生成 UI 代碼時：
- **優先維持一致性**：所有組件必須符合上述色值與結構。
- **衝突處理**：若具體需求與本規範衝突，**以本規範為準**。
- **工業感確保**：檢查畫面是否具備「控制台」的厚重專業感，而非「應用程式」的輕快感。

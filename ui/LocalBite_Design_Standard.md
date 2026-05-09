# LocalBite 網頁設計規範標準 v1.0

**專案:** LocalBite - 在地美食探索平台  
**版本:** 1.0.0  
**日期:** 2026年5月9日  
**維護:** GitHub Pages  
**資料庫:** Firebase Realtime Database  
**狀態:** 生產環境標準

---

## 📑 目錄

1. [設計概述](#設計概述)
2. [色彩系統](#色彩系統)
3. [排版與字型](#排版與字型)
4. [間距與網格](#間距與網格)
5. [元件規範](#元件規範)
6. [頁面佈局](#頁面佈局)
7. [響應式設計](#響應式設計)
8. [交互與動畫](#交互與動畫)
9. [Firebase資料同步](#firebase資料同步)
10. [技術實現](#技術實現)

---

## 設計概述

### 平台定位
LocalBite 是一個**位置型美食探索與推薦平台**，幫助使用者在地區內快速發現、評價並分享在地美食。

### 核心特性
- 🗺️ **地圖整合** - 實時位置顯示與距離計算
- 📱 **跨裝置** - 手機、平板、桌機無縫體驗
- ⭐ **社群評分** - 用戶評分、評論、收藏
- 🔄 **實時同步** - Firebase 驅動的即時資料同步
- 🏪 **豐富分類** - 肉骨茶、海南飯、咖啡等多元分類

### 設計原則
1. **資訊優先** - 清晰的內容層次，快速找到所需
2. **地圖為中心** - 視覺化位置關係
3. **卡片設計** - 模組化、可重用、易掃描
4. **親民風格** - 溫暖、親切、好用

---

## 色彩系統

### 主色板 (Primary Palette)

```
色系              色碼          RGB值                用途
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
主橙色 (Primary)  #FF6B35      rgb(255, 107, 53)   按鈕、強調、CTA
深海藍 (Dark)     #1A2B4A      rgb(26, 43, 74)     導航、頁頭背景
純白 (White)      #FFFFFF      rgb(255, 255, 255) 背景
淡灰背景          #F5F5F5      rgb(245, 245, 245) 次背景
邊框灰 (Border)   #E0E0E0      rgb(224, 224, 224) 邊框、分隔線
文字黑 (Dark)     #2C3E50      rgb(44, 62, 80)     標題、正文
文字灰 (Light)    #7A8A9A      rgb(122, 138, 154) 副文本、提示
```

### 功能色

```
成功綠           #27AE60     營業中、成功狀態
警告黃           #F39C12     新增、預告
評分金           #FFB800     五星評分、重點
距離藍           #3498DB     距離、輔助信息
```

### 暗色模式支援

```css
@media (prefers-color-scheme: dark) {
  --color-bg-primary: #0F1419;
  --color-bg-secondary: #1A1F26;
  --color-text-primary: #FFFFFF;
  --color-text-secondary: #A0A8B8;
  --color-border: #2A3038;
  --color-card-bg: #151A21;
}
```

### 應用範例

| 元素 | 亮色模式 | 暗色模式 | 說明 |
|------|---------|---------|------|
| 頁面背景 | #FFFFFF | #0F1419 | 主背景 |
| 卡片背景 | #FFFFFF | #151A21 | 卡片容器 |
| 文字主色 | #2C3E50 | #FFFFFF | 標題、主文本 |
| 文字副色 | #7A8A9A | #A0A8B8 | 說明文字 |
| 邊框 | #E0E0E0 | #2A3038 | 分隔線 |
| 按鈕主色 | #FF6B35 | #FF7A4F | CTA按鈕 |

---

## 排版與字型

### 字體堆棧

```css
/* 中英文混合，優先使用系統字體 */
--font-primary: -apple-system, BlinkMacSystemFont, 'Segoe UI', 
                'Microsoft JhengHei', 'PingFang SC', 'Helvetica Neue', sans-serif;

/* 等寬字體（代碼、距離等） */
--font-mono: 'SF Mono', Monaco, 'Courier New', monospace;
```

### 字級定義

```
用途            字號   行高   字重   備註
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
H1 頁面大標     36px   1.2    700    「發現在地好味道」
H2 區域標題     28px   1.3    700    「熱門城市」
H3 卡片標題     20px   1.4    600    餐廳名稱
H4 次標題       18px   1.5    600    分類標題
正文 Large      16px   1.6    400    描述文字
正文 Regular    14px   1.6    400    副文本、評論
標籤 Tag        12px   1.5    500    距離、價位、標籤
提示 Small      11px   1.4    400    輔助提示
```

### 字型應用規則

- **標題** (H1-H4) → 700 粗體，增加視覺層次
- **正文** (16px) → 400 常規，易讀性優先
- **副文本** (14px) → 400 常規，略淡
- **標籤** (12px) → 500 中等，區分功能
- **行高** → 至少 1.4x 字號，中文內容需足夠間距

---

## 間距與網格

### 間距尺度系統 (8px基準)

```
間距值    像素    用途
━━━━━━━━━━━━━━━━━━━━━━━━
xs        4px     最小內邊距、微調
sm        8px     元素內側間距
md        16px    元素間距、卡片padding
lg        24px    區域間距
xl        32px    大區塊間距
2xl       48px    頁面邊距
3xl       64px    頁面top spacing
```

### 容器規格

```
區域            寬度           說明
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
頁面容器 (PC)   1200px        桌機最大寬度
頁面邊距 (PC)   32px          左右 margin
頁面容器 (平板) 100% - 32px   平板全寬 - margin
頁面容器 (手機) 100% - 16px   手機全寬 - margin
```

### 網格佈局

```css
/* 主網格 */
.grid-main {
  display: grid;
  grid-template-columns: 1fr;  /* 手機 */
  gap: 24px;
}

/* 桌機：左側欄 + 中間卡片 + 右側地圖 */
@media (min-width: 1024px) {
  .grid-main {
    grid-template-columns: 1fr 1fr 1fr;
    gap: 16px;
  }
}
```

---

## 元件規範

### 1. 頁頭 (Header)

#### 結構

```
┌─────────────────────────────────────────────────────┐
│ 📍 LocalBite    搜尋框...          ❤️ 💬 👤       │
└─────────────────────────────────────────────────────┘
```

#### 尺寸規格
- **桌機版:** 高度 64px，固定頂部
- **手機版:** 高度 56px，固定頂部
- **背景:** 白色 / 暗模式深色
- **陰影:** `0 2px 8px rgba(0,0,0,0.08)`

#### 左側區域
```html
<!-- Logo + 位置選擇器 -->
<div class="header-left">
  <img src="logo.svg" alt="LocalBite" class="logo" />
  <select class="location-selector">
    <option>新加坡</option>
  </select>
</div>
```

- Logo 寬度: 32px
- 位置選擇: 下拉選單，寬度 auto

#### 中央區域 (搜尋框)
```html
<input type="search" 
       placeholder="搜吃什麼？例如：肉骨茶、海南雞飯、咖啡..."
       class="search-input" />
```

- 寬度: 400px (桌機) / 100% - 100px (手機)
- 高度: 44px
- 邊框: 1px solid #E0E0E0
- 圓角: 20px
- 內邊距: 12px 16px
- 焦點: 邊框 #FF6B35, 背景淡白

#### 右側區域
```html
<button class="icon-btn" title="收藏">❤️</button>
<button class="icon-btn" title="溫馨記錄">🕐</button>
<button class="icon-btn" title="帳戶">👤</button>
```

- 圖示按鈕: 44px × 44px
- 按鈕顏色: transparent
- 懸停: 背景 rgba(0,0,0,0.05)

### 2. 頁頭大圖與標題區 (Hero Section)

#### 結構
```
┌────────────────────────────────────┐
│       [背景圖: 新加坡城市景]       │
│  發現在地好味道                  │
│  新加坡・馬來西亞美食探索指南      │
│  [位置選擇 ▼] [搜尋框...] [搜尋]   │
└────────────────────────────────────┘
```

#### 尺寸規格
- **高度:** 320px (桌機) / 240px (手機)
- **背景:** 漸層疊加 + 背景圖 (覆蓋率 cover)
- **背景漸層:** `linear-gradient(135deg, rgba(26,43,74,0.7), rgba(255,107,53,0.3))`
- **標題色:** 白色
- **H1 字號:** 36px, 700 粗體

#### 搜尋區域 (位置選擇 + 搜尋框)
```html
<div class="hero-search">
  <div class="location-input">
    📍 <select>新加坡</select> <span class="dropdown-arrow">▼</span>
  </div>
  <input type="search" placeholder="搜吃什麼？..." />
  <button class="btn-primary">搜尋</button>
</div>
```

- 背景: 白色，圓角 12px
- 邊距: 24px (內邊距)
- 陰影: `0 4px 16px rgba(0,0,0,0.1)`

### 3. 分類標籤列 (Category Tags)

#### 結構
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🍖肉骨茶 🏪攤位小吃 🥡中式料理 🍲馬來料理 🍛印度料理 
☕咖啡館 🌙宵夜 🎯更多分類 ➜
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

#### 尺寸規格
- **高度:** 48px (含上下 padding 8px)
- **標籤寬度:** auto, padding 12px 16px
- **邊框:** 1px solid #E0E0E0
- **圓角:** 24px
- **字號:** 14px, 500 粗體

#### 狀態
```
未選中: 背景 transparent, 文字 #2C3E50, 邊框 #E0E0E0
已選中: 背景 #FF6B35, 文字 white, 邊框 #FF6B35
懸停:   背景 rgba(255,107,53,0.1), 邊框 #FF6B35
```

#### 響應式
- **手機版:** 水平捲動容器 (overflow-x: auto)
- **桌機版:** 折行網格 (flex-wrap: wrap)

### 4. 篩選與排序欄 (Filter Bar)

#### 結構
```
┌─────────────────────────────────────────────────────┐
│ [排序方式▼] [價格範圍▼] [評分▼] [距離▼] [營業中▼] 
│                                              [清除篩選]
│ ☑️ 顯示地圖
└─────────────────────────────────────────────────────┘
找到 128 間餐廳
```

#### 下拉選單規格
- **按鈕樣式:** 邊框 1px #E0E0E0, 背景 transparent, 高度 40px
- **圓角:** 8px
- **字號:** 14px
- **內邊距:** 8px 12px
- **下拉圖示:** ▼ (margin-left: 8px)

#### 排序選項
```
推薦 (預設)
評分最高
距離最近
新上線
```

#### 篩選選項
- **價格:** $ / $$ / $$$ (下拉)
- **評分:** 4.0+ / 4.5+ (下拉)
- **距離:** 1km / 2km / 5km (下拉)
- **營業狀態:** 營業中 (toggle switch)

### 5. 餐廳卡片 (Restaurant Card)

#### 結構
```
┌─────────────────────────────┐
│     [卡片圖片 (200px)]  [♡] │
├─────────────────────────────┤
│ 天天海南雞飯 Tian Tian    │
│ ⭐ 4.4 (8,765) ・ 香港小吃 │
│ 新加坡最有名的海南雞飯...  │
├─────────────────────────────┤
│ $ ・ 牛車水              │
│ 距離 350 m                │
├─────────────────────────────┤
│ [查看詳情]  [查看地點]    │
└─────────────────────────────┘
```

#### 尺寸規格
- **寬度:** 100% (響應式)
- **圓角:** 12px
- **邊框:** 1px solid #E0E0E0
- **背景:** 白色 (#FFFFFF)
- **陰影:** `0 2px 8px rgba(0,0,0,0.08)`
- **懸停陰影:** `0 8px 24px rgba(0,0,0,0.16)`
- **過渡:** `all 0.3s ease-out`

#### 圖片區域
```
高度: 200px
物件填充: cover
邊框底: 1px solid #E0E0E0
收藏按鈕: 位置 absolute top-right, 40px × 40px, 背景 rgba(255,255,255,0.9)
```

#### 內容區域
```
padding: 16px

標題 (h3):
  字號: 18px, 700 粗體
  顏色: #2C3E50
  邊距: 0 0 8px 0

評分區:
  格式: ⭐ 4.4 (8,765) ・ 香港小吃
  星號: #FFB800, 字號 14px
  評分: 16px, 700 粗體
  評論數: 14px, #7A8A9A
  分類: 12px, #7A8A9A, 灰背景 badge

描述文字:
  字號: 14px
  顏色: #7A8A9A
  行數: 2 (text-overflow: ellipsis)
  邊距: 8px 0

副信息 (價位/位置/距離):
  字號: 12px
  顏色: #7A8A9A
  格式: $ ・ 牛車水
  距離: 距離 350 m
  邊距: 12px 0 8px 0

按鈕區:
  [查看詳情] - 次按鈕, 寬度 48%
  [查看地點] - 主按鈕, 寬度 48%
  間距: 16px gap
```

#### 互動效果
```
Hover: 卡片上升 2px (transform: translateY(-2px))
       陰影加深
       背景略微變亮
Click: 卡片活躍反饋 (transform: scale(0.98))
```

### 6. 按鈕規範 (Button Styles)

#### 主按鈕 (Primary Button)
```css
.btn-primary {
  background: #FF6B35;
  color: white;
  border: none;
  height: 44px;
  padding: 0 24px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: none;
}

.btn-primary:hover {
  background: #E85A25;
  box-shadow: 0 4px 12px rgba(255, 107, 53, 0.3);
}

.btn-primary:active {
  transform: scale(0.98);
}
```

#### 次按鈕 (Secondary Button)
```css
.btn-secondary {
  background: transparent;
  color: #2C3E50;
  border: 1px solid #E0E0E0;
  height: 44px;
  padding: 0 24px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-secondary:hover {
  border-color: #FF6B35;
  color: #FF6B35;
  background: rgba(255, 107, 53, 0.05);
}
```

#### 文字按鈕 (Text Button)
```css
.btn-text {
  background: transparent;
  color: #FF6B35;
  border: none;
  padding: 0;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: color 0.2s ease;
}

.btn-text:hover {
  color: #E85A25;
  text-decoration: underline;
}
```

#### 圖示按鈕 (Icon Button)
```css
.btn-icon {
  width: 44px;
  height: 44px;
  border: none;
  background: transparent;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  transition: background 0.2s ease;
}

.btn-icon:hover {
  background: rgba(0, 0, 0, 0.05);
}
```

### 7. 地圖區域 (Map Container)

#### 桌機版佈局
```
┌──────────────────────────────────────────┐
│           Google Maps 整合                │
│  - 標記: 餐廳位置 (紅色 pin + icon)     │
│  - 中心: 使用者位置 (藍色圓點)          │
│  - 縮放控制: 右下角 +/- 按鈕            │
│  - 交通方式: 底部 5 個選項               │
│    (步行/地圖/公車/開車/運輸)            │
└──────────────────────────────────────────┘
```

#### 手機版佈局
```
上層: 卡片 (可拖動調整高度)
下層: 地圖 (100% - 卡片高度)
拖動把手: 卡片頂部中央, 寬 40px, 高 4px
```

#### 尺寸規格
- **高度 (桌機):** 100vh 或固定 600px
- **高度 (手機):** 可動態調整, 最小 200px, 最大 100vh
- **邊框:** 1px solid #E0E0E0
- **圓角:** 12px (手機卡片模式)

#### 標記 (Marker)
```
圖示: 餐廳分類 emoji
背景: 紅色圓形 (#FF6B35)
邊框: 2px white
大小: 48px × 48px
懸停: 放大 (scale: 1.2)
```

#### 交通選項
```
┌─────┬─────┬─────┬─────┬─────┐
│ 🚶  │ 🗺️  │ 🚌  │ 🚗  │ 🚕  │
│步行 │地圖 │公車 │開車 │運輸 │
│12分鐘│8分鐘│15分鐘│6分鐘│     │
└─────┴─────┴─────┴─────┴─────┘
```

### 8. 評分與評論 (Rating & Reviews)

#### 評分顯示格式
```
⭐ 4.4 (8,765) ・ 香港小吃

- ⭐ 星號: #FFB800, 字號 14px
- 分數: 16px, 700 粗體, #2C3E50
- 評論數: 14px, #7A8A9A
- 分類標籤: 12px, 灰色背景 badge
```

#### 評論卡片
```
┌─────────────────────────────┐
│ 👤 使用者名稱  ⭐⭐⭐⭐⭐  │
│    2天前                    │
│                             │
│ 超正的海南雞飯！必點阿     │
│ 雞肉非常嫩，醬汁也很夠道！  │
│                             │
│ [有幫助] [沒幫助]           │
└─────────────────────────────┘
```

---

## 頁面佈局

### 首頁 (Index Page)

#### 結構順序
```
1. 頁頭 (Header) - 固定頂部
2. 頁頭大圖 Hero Section - 地點選擇 + 搜尋
3. 分類標籤列 - 水平捲動
4. 篩選欄 - 排序、價格、評分等
5. 主容器:
   - 左側: 篩選欄 (桌機, 隱藏手機)
   - 中心: 卡片列表
   - 右側: 地圖容器 (桌機, 底部抽屜手機)
6. 頁尾 (Footer) - 熱門城市、功能說明
```

#### 主容器分佈
```
桌機 (1024px+):
┌─────────┬──────────────┬──────────┐
│ 篩選欄  │  卡片列表   │   地圖   │
│ 240px   │    40%      │  固定寬  │
└─────────┴──────────────┴──────────┘

手機 (< 768px):
┌──────────────────┐
│    卡片列表      │
├──────────────────┤
│   地圖 (抽屜)    │
└──────────────────┘
```

### 詳情頁 (Detail Page)

#### 結構
```
1. 頁頭 Header
2. 多張圖片走馬燈
3. 基本資訊
   - 餐廳名稱 + 評分
   - 分類、價位
4. 地圖與距離
5. 營業時間 & 聯絡
6. 評論列表
7. 相關推薦
```

### 頁尾 (Footer)

#### 結構
```
┌──────────────────────────────────┐
│ 在地推薦  真實評價  交通便利  收藏功能 │
│                                  │
│ 新加坡 (128間)  吉隆坡 (156間)  │
│ 檳城 (142間)    馬六甲 (98間)   │
│                                  │
│ © 2026 LocalBite. All rights reserved
└──────────────────────────────────┘
```

---

## 響應式設計

### 斷點 (Breakpoints)

```css
$mobile-sm:   320px   /* 小手機 */
$mobile:      480px   /* 標準手機 */
$tablet-sm:   600px   /* 小平板 */
$tablet:      768px   /* 平板 */
$desktop:     1024px  /* 桌機 */
$desktop-lg:  1440px  /* 大桌機 */
$desktop-xl:  1920px  /* 超寬桌機 */
```

### 布局斷點

#### 320px - 479px (小手機)
```
單欄佈局
頁頭高度: 56px
搜尋框: 全寬
分類標籤: 水平滾動
卡片: 單列, 全寬
地圖: 底部 40% 高度可拖動
篩選: 底部 modal/drawer
```

#### 480px - 767px (大手機/小平板)
```
單欄或可考慮雙欄
卡片: 1 列或 2 列 (依寬度)
地圖: 可拖動面板或 40% 分割
側邊欄: 隱藏, 用 modal 代替
```

#### 768px - 1023px (平板)
```
雙欄佈局
左: 卡片列表 (60%)
右: 地圖 (40%)
卡片: 2 列
篩選: 左側側欄 (寬 240px)
```

#### 1024px+ (桌機)
```
三欄佈局
左: 篩選側欄 (240px, 固定)
中: 卡片列表 (40%)
右: 地圖 (固定 100% 高度)
卡片: 2 列, padding 16px
```

### 響應式代碼範例

```css
/* 卡片網格 */
.card-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
  padding: 16px;
}

@media (min-width: 768px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr);
    padding: 24px;
  }
}

@media (min-width: 1024px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
  }
}

/* 主容器 */
.main-container {
  display: flex;
  flex-direction: column;
}

@media (min-width: 1024px) {
  .main-container {
    flex-direction: row;
    gap: 16px;
  }
  
  .sidebar {
    width: 240px;
    flex-shrink: 0;
  }
  
  .content {
    flex: 1;
  }
  
  .map {
    width: 50%;
    position: sticky;
    top: 64px;
  }
}
```

---

## 交互與動畫

### 過渡效果 (Transitions)

```css
/* 快速反饋 (UI 元素) */
--transition-fast: 0.15s ease;

/* 標準過渡 (懸停、焦點) */
--transition-base: 0.2s ease;

/* 較長過渡 (模態框、抽屜) */
--transition-slow: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
```

### 懸停效果 (Hover States)

#### 卡片懸停
```css
.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.16);
  transition: all 0.3s ease-out;
}
```

#### 按鈕懸停
```css
.btn-primary:hover {
  background: #E85A25;
  box-shadow: 0 4px 12px rgba(255, 107, 53, 0.3);
}

.btn-primary:active {
  transform: scale(0.98);
}
```

#### 標籤選中
```css
.tag.active {
  background: #FF6B35;
  color: white;
  border-color: #FF6B35;
  animation: scaleIn 0.2s ease;
}

@keyframes scaleIn {
  from {
    transform: scale(0.95);
    opacity: 0.8;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}
```

### 進場動畫 (Load Animations)

#### 卡片列表進場
```css
.card {
  animation: slideUp 0.4s ease-out both;
}

.card:nth-child(1) { animation-delay: 0.1s; }
.card:nth-child(2) { animation-delay: 0.2s; }
.card:nth-child(3) { animation-delay: 0.3s; }

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

#### 頁面淡入
```css
.page-enter {
  animation: fadeIn 0.3s ease-in;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

### 加載狀態 (Loading States)

```css
.skeleton {
  background: linear-gradient(
    90deg,
    #f0f0f0 25%,
    #e0e0e0 50%,
    #f0f0f0 75%
  );
  background-size: 200% 100%;
  animation: loading 2s infinite;
}

@keyframes loading {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

---

## Firebase資料同步

### 資料庫結構

```
firebase-database/
├── restaurants/
│   ├── {restaurantId}/
│   │   ├── name: "天天海南雞飯 Tian Tian"
│   │   ├── category: "香港小吃"
│   │   ├── rating: 4.4
│   │   ├── reviewCount: 8765
│   │   ├── price: "$"
│   │   ├── location: { lat: 1.2896, lng: 103.8475 }
│   │   ├── address: "牛車水"
│   │   ├── distance: 350
│   │   ├── description: "新加坡最有名的海南雞飯..."
│   │   ├── image: "url"
│   │   ├── status: "營業中"
│   │   ├── createdAt: timestamp
│   │   └── updatedAt: timestamp
│   │
│   └── ...
│
├── reviews/
│   ├── {reviewId}/
│   │   ├── restaurantId: "{restaurantId}"
│   │   ├── userId: "{userId}"
│   │   ├── username: "使用者名稱"
│   │   ├── rating: 5
│   │   ├── comment: "超正的海南雞飯！..."
│   │   ├── timestamp: 1715342212000
│   │   └── helpful: { likes: 10, dislikes: 2 }
│   │
│   └── ...
│
├── favorites/
│   ├── {userId}/
│   │   ├── {restaurantId}: true
│   │   └── ...
│   │
│   └── ...
│
└── users/
    ├── {userId}/
    │   ├── name: "使用者名稱"
    │   ├── email: "user@example.com"
    │   ├── avatar: "url"
    │   ├── createdAt: timestamp
    │   └── preferences: { ... }
    │
    └── ...
```

### 實時同步機制

#### 監聽餐廳列表變化
```javascript
const restaurantsRef = database.ref('restaurants');

restaurantsRef.on('value', (snapshot) => {
  const restaurants = snapshot.val() || {};
  // 更新UI
  renderRestaurants(restaurants);
}, (error) => {
  console.error('同步失敗:', error);
});
```

#### 寫入新評論
```javascript
const newReviewRef = database.ref('reviews').push();

newReviewRef.set({
  restaurantId: restaurantId,
  userId: currentUser.id,
  username: currentUser.name,
  rating: rating,
  comment: commentText,
  timestamp: firebase.database.ServerValue.TIMESTAMP,
  helpful: { likes: 0, dislikes: 0 }
}).then(() => {
  // 成功寫入
  showNotification('評論已發布');
}).catch((error) => {
  // 處理錯誤
  showError('發布失敗: ' + error.message);
});
```

#### 實時收藏同步
```javascript
// 加入收藏
function addFavorite(restaurantId) {
  const favoritePath = `favorites/${currentUser.id}/${restaurantId}`;
  database.ref(favoritePath).set(true);
}

// 監聽使用者的收藏列表
database.ref(`favorites/${currentUser.id}`).on('value', (snapshot) => {
  const favorites = snapshot.val() || {};
  updateFavoriteButtons(favorites);
});
```

### 離線支持

```javascript
// 啟用離線持久化
firebase.database().setPersistenceEnabled(true);

// 離線時的隊列更新
const updates = {};
updates[`/restaurants/${id}/lastViewed`] = firebase.database.ServerValue.TIMESTAMP;

database.ref().update(updates).catch((error) => {
  if (error.code === 'PERMISSION_DENIED') {
    console.log('離線模式: 將在連線時同步');
  }
});
```

---

## 技術實現

### 推薦技術棧

```
Frontend:
├── HTML5 + CSS3
├── JavaScript (ES6+) 或 React 18+
├── Firebase SDK (Realtime Database + Auth)
├── Google Maps API
└── Responsive Design (Mobile First)

Backend:
├── Firebase Realtime Database
├── Firebase Authentication
├── Firebase Hosting (GitHub Pages 部署)
└── Firebase Rules (安全規則)

工具:
├── Git + GitHub
├── Webpack 或 Vite
├── ESLint + Prettier
└── Jest (單元測試)
```

### 性能優化

#### 圖片優化
```
- 使用 WebP 格式 (fallback to JPG)
- 懶加載 (Lazy Loading)
- 圖片壓縮 (80-90% 品質)
- 響應式圖片 (srcset)
```

#### 程式碼分割
```javascript
// 使用動態 import
const DetailPage = () => import('./pages/DetailPage');
```

#### 快取策略
```javascript
// Service Worker 快取
const CACHE_NAME = 'localbite-v1';
const urlsToCache = [
  '/',
  '/css/style.css',
  '/js/app.js',
  // ...
];
```

### 安全規則 (Firebase Security Rules)

```javascript
{
  "rules": {
    "restaurants": {
      ".read": true,
      ".write": false
    },
    "reviews": {
      ".read": true,
      ".write": "auth != null",
      "$reviewId": {
        ".validate": "newData.hasChildren(['restaurantId', 'userId', 'rating', 'comment'])",
        "userId": {
          ".validate": "newData.val() === auth.uid"
        }
      }
    },
    "favorites": {
      "$userId": {
        ".read": "$userId === auth.uid || root.child('users').child($userId).child('public').val() === true",
        ".write": "$userId === auth.uid"
      }
    }
  }
}
```

### 環境變數配置 (.env)

```
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_DATABASE_URL=your_database_url
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_GOOGLE_MAPS_API_KEY=your_maps_key
VITE_API_BASE_URL=https://your-domain.com
```

---

## 開發流程

### Git 工作流

```bash
# 新功能分支
git checkout -b feature/餐廳篩選

# 開發、測試、提交
git add .
git commit -m "feat: 增加價格篩選功能"

# 推送到 GitHub
git push origin feature/餐廳篩選

# 建立 Pull Request
# PR 審核 → Merge to main → 自動部署到 GitHub Pages
```

### 部署流程

```
開發分支 → 提交 PR → 程式碼審核 → Merge
   ↓
main 分支
   ↓
GitHub Actions (自動構建測試)
   ↓
GitHub Pages (自動部署)
   ↓
https://your-username.github.io/localbite/
```

### 測試清單

- [ ] 桌機版本 (1024px+) 功能測試
- [ ] 平板版本 (768px-1023px) 功能測試
- [ ] 手機版本 (< 768px) 功能測試
- [ ] Firebase 實時同步
- [ ] 收藏/評論功能
- [ ] 地圖互動
- [ ] 搜尋與篩選
- [ ] 暗色模式
- [ ] 離線模式
- [ ] 性能測試 (Lighthouse)
- [ ] 無障礙測試 (a11y)
- [ ] 跨瀏覽器相容性

---

## 更新日誌

### v1.0.0 (2026-05-09)
- ✅ 初版設計規範完成
- ✅ 色彩系統、排版、間距定義
- ✅ 核心元件規範 (卡片、按鈕、輸入框)
- ✅ 響應式斷點定義
- ✅ Firebase 資料結構設計
- ✅ 動畫與交互規範
- ✅ 技術棧與開發流程

---

## 維護與反饋

**GitHub Issues:** 提交設計疑問或改進建議  
**主要聯絡:** [你的郵箱]  
**最後更新:** 2026年5月9日


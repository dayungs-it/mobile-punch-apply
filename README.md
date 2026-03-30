# 手機版未刷卡申請（Mobile Punch Apply）

員工未刷卡補申請的手機版介面，採單一 HTML 檔案設計，適配 iOS / Android 行動裝置，整合後台 API 提供完整的申請、查詢與審核流程。

## 特色

- **零依賴前端**：純 HTML5 + CSS3 + Vanilla JS，無需 npm 安裝
- **PWA 友好**：支援 iOS Safe Area Inset，可加入主畫面使用
- **離線 Demo 模式**：測試帳號可在無後端環境下操作展示
- **跨系統 JWT 驗證**：與主系統（mini-app-management）共用認證

## 技術棧

| 項目 | 說明 |
|------|------|
| 前端 | 原生 HTML5 / CSS3 / Vanilla JavaScript |
| 認證 | JWT（sessionStorage 儲存） |
| 後端依賴 | 後台-未刷卡申請 或 後台-主系統 API |
| 部署 | 靜態 HTML（可直接掛載或嵌入 iframe） |

## 目錄結構

```
├── mobile.html          # 主應用（單一 HTML 檔）
└── .claude/
    └── settings.local.json
```

## 功能說明

### 底部 Tab 導航

| Tab | 功能 |
|-----|------|
| 查詢 | 個人申請列表（依月份分組） |
| 核定 | 主管審核待核准申請 |
| 個人 | 登入帳號資訊 / 登出 |

### 申請查詢

- 依月份分組顯示個人所有申請
- 狀態色彩標示：待審核（橘）/ 核准（綠）/ 駁回（紅）/ HR完成（藍）
- 點擊申請可查看詳細資訊

### 申請新增/編輯

- 填寫補刷日期、打卡類型（上班/下班/其他）、實際時間、申請原因
- 僅「待審核」狀態的申請可修改或取消

### 核定作業（主管）

- 顯示管轄部門所有待審核申請
- 可直接核准或駁回，並填寫審核意見

## API 整合

手機版直接呼叫後台 API，需設定正確的 API Base URL。

```javascript
// 設定於 config 或 mobile.html 頂部
const API_BASE = 'https://mini-app-management.onrender.com';
// 或
const API_BASE = 'https://punch-apply.onrender.com';
```

**使用的 API：**

| 操作 | 方法 | 路徑 |
|------|------|------|
| 登入 | POST | `/api/auth/login` |
| 查詢申請 | GET | `/api/punch-apply?emp_no=...&month=...` |
| 新增申請 | POST | `/api/punch-apply` |
| 修改申請 | PATCH | `/api/punch-apply/:id` |
| 取消申請 | DELETE | `/api/punch-apply/:id` |
| 主管核定 | POST | `/api/punch-apply/:id/approve` |

## 認證流程

```
1. 使用者輸入帳號 / 密碼
2. POST /api/auth/login
3. 取得 JWT Token → 存入 sessionStorage
4. 後續所有請求帶入 Authorization: Bearer <token>
5. 關閉瀏覽器/分頁後自動登出
```

**Demo 帳號（離線模式）：**

| 帳號 | 密碼 | 角色 |
|------|------|------|
| demo | demo | 一般員工 |
| manager | demo | 主管 |

## 手機版樣式特色

```css
/* iOS 安全區域適配 */
padding-bottom: env(safe-area-inset-bottom);

/* 響應式設計 */
max-width: 480px;
margin: 0 auto;

/* 大苑子品牌配色 */
--primary: #2E7D32;   /* 深綠 */
--accent: #C8A84B;    /* 金色 */
```

## 部署方式

### 方式一：獨立靜態頁面

直接將 `mobile.html` 放置於 Web Server 靜態目錄，或透過 CDN 提供服務。

### 方式二：嵌入後台系統（iframe）

主系統可透過 iframe 嵌入：

```html
<iframe src="https://your-domain.com/mobile.html"
        style="width:100%;height:100vh;border:none;">
</iframe>
```

### 方式三：加入手機主畫面（PWA）

在手機瀏覽器開啟頁面後，選擇「加入主畫面」即可作為類 App 使用。

## 與相關系統的關係

```
後台-主系統（mini-app-management）
  └── 提供 API 服務
        │
手機版-未刷卡申請（本系統）
  └── 呼叫 API，提供員工手機操作介面

後台-未刷卡申請（punch-apply）
  └── 另一個 API 服務選項（獨立部署版）
```

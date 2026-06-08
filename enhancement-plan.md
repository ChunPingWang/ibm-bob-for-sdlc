# Orchestrator 與 Advanced 模式補強計畫

## 📋 整體架構設計

### 1. 更新現有章節（第 137-214 行）

#### 1.1 Advanced 模式增強內容
- 擴充「主要功能」說明
- 新增「核心能力」區塊
- 豐富「使用時機」的具體場景
- 增加 5-7 個實際範例指令
- 新增「與 Code 模式的差異」說明

#### 1.2 Orchestrator 模式增強內容
- 詳細說明協調機制
- 新增「工作流程編排」說明
- 擴充使用場景與實例
- 增加 5-7 個實際範例指令
- 新增「模式切換策略」說明

### 2. 新增專門章節：「進階模式深度指南」

插入位置：在「實戰案例：微服務電商系統」之後（約第 700 行之前）

#### 章節結構：

```
## 🚀 進階模式深度指南

### 🛠️ Advanced 模式完整指南

#### 核心能力詳解
1. MCP 工具整合
2. 瀏覽器自動化
3. 第三方服務整合
4. 複雜系統整合

#### 實戰案例 1：整合 Stripe 支付系統
- 完整的步驟說明
- 程式碼範例
- 常見問題處理

#### 實戰案例 2：建立 E2E 自動化測試
- 瀏覽器操作範例
- 測試腳本實作
- 最佳實踐

#### 實戰案例 3：AWS S3 檔案管理系統
- MCP 工具使用
- 檔案上傳下載
- 權限管理

#### 實戰案例 4：多服務資料同步
- 複雜整合場景
- 錯誤處理機制
- 效能優化

### 🔀 Orchestrator 模式完整指南

#### 協調機制詳解
1. 任務分解策略
2. 模式切換時機
3. 進度追蹤方法
4. 團隊協作模式

#### 實戰案例 1：全端電商平台開發
- 完整 SDLC 流程
- 多階段協調
- 團隊分工

#### 實戰案例 2：微服務架構遷移
- 大型重構專案
- 風險管理
- 漸進式遷移

#### 實戰案例 3：多團隊協作專案
- 跨團隊溝通
- 依賴管理
- 整合測試

#### 實戰案例 4：CI/CD Pipeline 建置
- DevOps 流程
- 自動化部署
- 監控告警

### 📊 模式選擇決策指南

#### 決策流程圖
[Mermaid 流程圖]

#### 模式比較表
| 特性 | Code | Advanced | Orchestrator |
|------|------|----------|--------------|
| ... | ... | ... | ... |

#### 常見場景對照表

### 🔧 進階模式疑難排解

#### Advanced 模式常見問題
1. MCP 工具連接失敗
2. 瀏覽器操作超時
3. API 整合錯誤

#### Orchestrator 模式常見問題
1. 任務分解不當
2. 模式切換時機
3. 進度追蹤困難
```

## 📝 詳細內容規劃

### Advanced 模式範例內容

#### 範例 1：Stripe 支付整合

**場景描述**：
為電商平台整合 Stripe 支付功能，包含信用卡支付、訂閱管理、退款處理。

**完整對話流程**：
```
使用者：「請幫我整合 Stripe 支付 API，需要支援信用卡支付和訂閱功能」

Bob（Advanced 模式）：
1. 分析需求並規劃架構
2. 安裝必要套件
3. 建立 Stripe 服務層
4. 實作支付端點
5. 建立 webhook 處理器
6. 撰寫測試案例
7. 建立使用文件
```

**程式碼範例**：
```typescript
// services/stripe.service.ts
import Stripe from 'stripe';

export class StripeService {
  private stripe: Stripe;
  
  constructor() {
    this.stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
      apiVersion: '2023-10-16',
    });
  }
  
  async createPaymentIntent(amount: number, currency: string) {
    return await this.stripe.paymentIntents.create({
      amount,
      currency,
      automatic_payment_methods: { enabled: true },
    });
  }
  
  // ... 更多方法
}
```

**關鍵步驟說明**：
1. 環境設定與 API 金鑰配置
2. 支付流程設計
3. Webhook 安全驗證
4. 錯誤處理與重試機制
5. 測試環境設定

**最佳實踐**：
- 使用環境變數管理敏感資訊
- 實作冪等性確保支付安全
- 完整的錯誤處理
- 記錄所有交易日誌

#### 範例 2：E2E 自動化測試

**場景描述**：
建立完整的端到端測試，包含使用者註冊、登入、購物流程。

**完整對話流程**：
```
使用者：「建立自動化測試腳本，測試完整的購物流程」

Bob（Advanced 模式）：
1. 設定測試環境（Playwright/Puppeteer）
2. 建立測試基礎架構
3. 實作頁面物件模式
4. 撰寫測試案例
5. 設定 CI/CD 整合
6. 建立測試報告
```

**程式碼範例**：
```typescript
// tests/e2e/shopping-flow.spec.ts
import { test, expect } from '@playwright/test';

test.describe('完整購物流程', () => {
  test('使用者可以完成購買', async ({ page }) => {
    // 1. 訪問首頁
    await page.goto('https://example.com');
    
    // 2. 搜尋商品
    await page.fill('[data-testid="search-input"]', 'iPhone');
    await page.click('[data-testid="search-button"]');
    
    // 3. 選擇商品
    await page.click('[data-testid="product-card"]:first-child');
    
    // 4. 加入購物車
    await page.click('[data-testid="add-to-cart"]');
    
    // 5. 前往結帳
    await page.click('[data-testid="checkout-button"]');
    
    // 6. 填寫資訊
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="cardNumber"]', '4242424242424242');
    
    // 7. 完成購買
    await page.click('[data-testid="submit-order"]');
    
    // 8. 驗證結果
    await expect(page.locator('[data-testid="success-message"]'))
      .toBeVisible();
  });
});
```

#### 範例 3：AWS S3 檔案管理

**場景描述**：
建立完整的檔案管理系統，支援上傳、下載、刪除、權限管理。

**MCP 工具使用**：
```
使用者：「建立 AWS S3 檔案管理系統，支援大檔案上傳和權限控制」

Bob（Advanced 模式）會使用 MCP 工具：
1. aws-s3 MCP 工具進行 S3 操作
2. 實作分段上傳
3. 設定 CORS 和權限
4. 建立預簽名 URL
```

### Orchestrator 模式範例內容

#### 範例 1：全端電商平台開發

**專案背景**：
從零開始建立一個完整的電商平台，包含前端、後端、資料庫、部署。

**完整協調流程**：

```
使用者：「建立一個完整的電商平台，包含商品管理、購物車、訂單系統」

Bob（Orchestrator 模式）：

階段 1：需求分析與規劃（Plan 模式）
- 分析業務需求
- 建立 BRD 文件
- 定義功能範圍
- 規劃技術架構

階段 2：系統設計（Plan 模式）
- 設計資料庫架構
- 設計 API 規格
- 建立 TECH.md
- 規劃前端架構

階段 3：後端開發（Code 模式）
子任務 3.1：建立專案結構
子任務 3.2：實作資料模型
子任務 3.3：實作 API 端點
子任務 3.4：實作業務邏輯

階段 4：前端開發（Code 模式）
子任務 4.1：建立 React 專案
子任務 4.2：實作頁面元件
子任務 4.3：整合 API
子任務 4.4：實作狀態管理

階段 5：整合與測試（Advanced 模式）
子任務 5.1：E2E 測試
子任務 5.2：效能測試
子任務 5.3：安全測試

階段 6：部署（Code 模式）
子任務 6.1：Docker 容器化
子任務 6.2：CI/CD 設定
子任務 6.3：雲端部署
```

**工作流程圖**：
```mermaid
graph TD
    A[開始專案] --> B[需求分析 - Plan]
    B --> C[系統設計 - Plan]
    C --> D[後端開發 - Code]
    C --> E[前端開發 - Code]
    D --> F[整合測試 - Advanced]
    E --> F
    F --> G[部署 - Code]
    G --> H[專案完成]
```

**每個階段的詳細說明**：

**階段 1：需求分析（Plan 模式）**
```
Orchestrator 切換到 Plan 模式：
「請分析電商平台的業務需求，建立 BRD 文件」

Plan 模式輸出：
- 功能需求清單
- 使用者故事
- 系統邊界
- 非功能需求
```

**階段 2：系統設計（Plan 模式）**
```
Orchestrator 繼續使用 Plan 模式：
「根據 BRD，設計系統架構和技術規格」

Plan 模式輸出：
- 系統架構圖
- 資料庫 ERD
- API 規格文件
- 技術選型說明
```

#### 範例 2：微服務架構遷移

**專案背景**：
將單體應用遷移到微服務架構，需要漸進式重構。

**協調策略**：
```
使用者：「協助我們將現有的單體應用遷移到微服務架構」

Bob（Orchestrator 模式）：

第 1 週：評估與規劃
- 分析現有系統（Ask 模式）
- 識別服務邊界（Plan 模式）
- 制定遷移策略（Plan 模式）

第 2-3 週：基礎設施準備
- 建立 Docker 環境（Code 模式）
- 設定服務網格（Advanced 模式）
- 建立 CI/CD（Code 模式）

第 4-8 週：漸進式遷移
- 拆分第一個服務（Code 模式）
- 建立 API Gateway（Advanced 模式）
- 資料庫分離（Code 模式）
- 逐步遷移其他服務

第 9-10 週：測試與優化
- 整合測試（Advanced 模式）
- 效能調優（Code 模式）
- 監控告警（Advanced 模式）
```

#### 範例 3：多團隊協作專案

**專案背景**：
大型專案需要前端、後端、DevOps 三個團隊協作。

**協調機制**：
```
使用者：「協調前端、後端、DevOps 團隊開發新功能」

Bob（Orchestrator 模式）：

並行任務管理：

團隊 A（後端）：
- 設計 API（Plan 模式）
- 實作端點（Code 模式）
- 撰寫測試（Code 模式）

團隊 B（前端）：
- 設計 UI（Plan 模式）
- 實作元件（Code 模式）
- 整合 API（Code 模式）

團隊 C（DevOps）：
- 準備環境（Code 模式）
- 設定監控（Advanced 模式）
- 建立部署流程（Code 模式）

整合點：
1. API 規格確認（所有團隊）
2. 整合測試（Advanced 模式）
3. 部署驗證（所有團隊）
```

### 模式選擇決策指南

#### 決策流程圖

```mermaid
graph TD
    Start[收到任務] --> Q1{需要修改程式碼?}
    Q1 -->|否| Ask[Ask 模式]
    Q1 -->|是| Q2{是否為複雜專案?}
    Q2 -->|是| Q3{需要多階段協調?}
    Q3 -->|是| Orch[Orchestrator 模式]
    Q3 -->|否| Q4{需要 MCP/瀏覽器?}
    Q4 -->|是| Adv[Advanced 模式]
    Q4 -->|否| Code[Code 模式]
    Q2 -->|否| Q5{需要 MCP/瀏覽器?}
    Q5 -->|是| Adv
    Q5 -->|否| Q6{只是規劃?}
    Q6 -->|是| Plan[Plan 模式]
    Q6 -->|否| Code
```

#### 模式比較表

| 特性 | Plan | Code | Advanced | Orchestrator | Ask |
|------|------|------|----------|--------------|-----|
| 修改程式碼 | ❌ | ✅ | ✅ | ✅ (透過其他模式) | ❌ |
| MCP 工具 | ❌ | ❌ | ✅ | ✅ (透過 Advanced) | ❌ |
| 瀏覽器操作 | ❌ | ❌ | ✅ | ✅ (透過 Advanced) | ❌ |
| 多任務協調 | ❌ | ❌ | ❌ | ✅ | ❌ |
| 模式切換 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 規劃文件 | ✅ | ❌ | ❌ | ✅ (透過 Plan) | ❌ |
| 適合專案規模 | 中小型 | 中小型 | 中型 | 大型 | 任何 |
| 學習曲線 | 低 | 低 | 中 | 高 | 低 |

#### 常見場景對照表

| 場景 | 推薦模式 | 理由 |
|------|---------|------|
| 撰寫 BRD/TECH 文件 | Plan | 專注於規劃，不修改程式碼 |
| 實作新功能 | Code | 標準開發任務 |
| 整合第三方 API | Advanced | 需要複雜的外部整合 |
| E2E 測試 | Advanced | 需要瀏覽器自動化 |
| 全端專案開發 | Orchestrator | 需要協調多個階段 |
| 程式碼重構 | Code | 標準開發任務 |
| 微服務遷移 | Orchestrator | 大型複雜專案 |
| 技術諮詢 | Ask | 不需要修改程式碼 |
| Bug 修復 | Code | 標準開發任務 |
| 效能優化 | Code/Advanced | 視複雜度而定 |

### 疑難排解

#### Advanced 模式常見問題

**問題 1：MCP 工具連接失敗**

症狀：
```
Error: Failed to connect to MCP server
```

解決方案：
1. 檢查 MCP 伺服器是否啟動
2. 驗證連接配置
3. 確認網路連線
4. 查看錯誤日誌

**問題 2：瀏覽器操作超時**

症狀：
```
TimeoutError: Waiting for selector timed out
```

解決方案：
1. 增加等待時間
2. 使用更具體的選擇器
3. 檢查頁面載入狀態
4. 使用重試機制

**問題 3：API 整合錯誤**

症狀：
```
Error: API authentication failed
```

解決方案：
1. 驗證 API 金鑰
2. 檢查請求格式
3. 確認 API 版本
4. 查看 API 文件

#### Orchestrator 模式常見問題

**問題 1：任務分解不當**

症狀：
- 子任務過於龐大
- 依賴關係混亂
- 難以追蹤進度

解決方案：
1. 使用 SMART 原則分解任務
2. 明確定義任務邊界
3. 建立清晰的依賴關係
4. 使用待辦清單追蹤

**問題 2：模式切換時機不當**

症狀：
- 頻繁切換模式
- 工作流程中斷
- 效率降低

解決方案：
1. 在階段開始前規劃模式使用
2. 完成一個階段再切換
3. 使用 Orchestrator 統一協調
4. 參考決策流程圖

**問題 3：進度追蹤困難**

症狀：
- 不清楚當前進度
- 遺漏某些任務
- 無法評估完成時間

解決方案：
1. 使用待辦清單功能
2. 定期更新任務狀態
3. 設定里程碑
4. 建立進度報告

## 📊 實施計畫

### 第一階段：更新現有章節
1. 擴充 Advanced 模式說明（第 137-161 行）
2. 擴充 Orchestrator 模式說明（第 191-214 行）

### 第二階段：新增專門章節
1. 在第 700 行前插入新章節
2. 包含所有詳細範例和說明

### 第三階段：更新目錄
1. 在目錄中新增「進階模式深度指南」連結

### 第四階段：審查與優化
1. 檢查所有連結
2. 驗證 Mermaid 圖表
3. 確保範例完整性
4. 統一格式與風格

## ✅ 品質檢查清單

- [ ] 所有範例都有完整的程式碼
- [ ] 每個場景都有清晰的步驟說明
- [ ] Mermaid 圖表正確渲染
- [ ] 連結都正確無誤
- [ ] 格式統一一致
- [ ] 中英文標點符號正確
- [ ] 程式碼語法正確
- [ ] 範例實用且貼近實際
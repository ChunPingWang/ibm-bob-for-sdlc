# 產品銷售應用系統 - 業務需求文件 (BRD)

## 1. 專案概述

### 1.1 專案目標
建立一個基於微服務架構的產品銷售應用系統，支援商品查詢、購買、退貨等核心業務功能，並確保分散式環境下的資料一致性。

### 1.2 系統範圍
本系統包含三個核心微服務：
- **銷售微服務 (Sales Service)**：處理商品查詢、購買、退貨等銷售相關業務
- **帳務微服務 (Payment Service)**：處理信用卡付款、退款、金額預佔等財務操作
- **庫存微服務 (Inventory Service)**：管理商品庫存數量、扣抵、增加等庫存操作

### 1.3 關鍵業務規則
- 預佔金額有效期：5 分鐘
- 退貨期限：購買後 7 天內
- 支援部分退貨
- 庫存扣抵時機：扣款成功後
- 支援多種商品，價格動態查詢

---

## 2. 系統架構

### 2.1 整體架構圖

```mermaid
graph TB
    Consumer[消費者]
    
    subgraph 微服務架構
        Sales[銷售微服務<br/>Sales Service]
        Payment[帳務微服務<br/>Payment Service]
        Inventory[庫存微服務<br/>Inventory Service]
        
        SalesDB[(銷售資料庫<br/>訂單/商品資訊)]
        PaymentDB[(帳務資料庫<br/>交易記錄)]
        InventoryDB[(庫存資料庫<br/>庫存數量)]
    end
    
    Consumer -->|1. 查詢商品| Sales
    Consumer -->|2. 購買商品| Sales
    Consumer -->|3. 退貨| Sales
    
    Sales -->|查詢庫存| Inventory
    Sales -->|預佔金額| Payment
    Sales -->|扣款| Payment
    Sales -->|退款| Payment
    Sales -->|扣抵庫存| Inventory
    Sales -->|增加庫存| Inventory
    
    Sales --> SalesDB
    Payment --> PaymentDB
    Inventory --> InventoryDB
```

### 2.2 微服務職責

#### 2.2.1 銷售微服務 (Sales Service)
**核心職責：**
- 商品資訊管理（商品名稱、價格、描述）
- 訂單生命週期管理
- 協調購買和退貨流程
- 作為消費者的統一入口

**提供的 API：**
- `GET /api/products/{productId}/stock` - 查詢商品庫存
- `POST /api/orders` - 建立訂單（購買商品）
- `POST /api/orders/{orderId}/refund` - 退貨

#### 2.2.2 帳務微服務 (Payment Service)
**核心職責：**
- 信用卡金額預佔
- 信用卡扣款
- 信用卡退款
- 交易記錄管理
- 預佔金額時效管理（5分鐘）

**提供的 API：**
- `POST /api/payments/hold` - 預佔金額
- `POST /api/payments/capture` - 扣款（確認預佔）
- `POST /api/payments/release` - 釋放預佔金額
- `POST /api/payments/refund` - 退款

#### 2.2.3 庫存微服務 (Inventory Service)
**核心職責：**
- 商品庫存數量管理
- 庫存查詢
- 庫存扣抵（銷售）
- 庫存增加（退貨）
- 庫存預留機制（可選）

**提供的 API：**
- `GET /api/inventory/{productId}` - 查詢庫存數量
- `POST /api/inventory/{productId}/deduct` - 扣抵庫存
- `POST /api/inventory/{productId}/increase` - 增加庫存

---

## 3. 業務流程設計

### 3.1 商品查詢流程

**業務場景：** 消費者查詢 iPhone 17 的庫存數量

```mermaid
sequenceDiagram
    participant Consumer as 消費者
    participant Sales as 銷售微服務
    participant Inventory as 庫存微服務
    
    Consumer->>Sales: GET /api/products/iphone17/stock
    activate Sales
    
    Sales->>Inventory: GET /api/inventory/iphone17
    activate Inventory
    Inventory-->>Sales: 回傳庫存數量: 100
    deactivate Inventory
    
    Sales-->>Consumer: 回傳: iPhone 17 庫存 100 支
    deactivate Sales
```

**流程說明：**
1. 消費者向銷售微服務查詢商品庫存
2. 銷售微服務轉發請求至庫存微服務
3. 庫存微服務查詢資料庫並回傳庫存數量
4. 銷售微服務將結果回傳給消費者

---

### 3.2 商品購買流程（含 Saga 補償機制）

**業務場景：** 消費者購買 2 支 iPhone 17

```mermaid
sequenceDiagram
    participant Consumer as 消費者
    participant Sales as 銷售微服務
    participant Payment as 帳務微服務
    participant Inventory as 庫存微服務
    
    Consumer->>Sales: POST /api/orders<br/>{productId: iphone17, quantity: 2}
    activate Sales
    
    Note over Sales: 1. 建立訂單<br/>狀態: PENDING
    Sales->>Sales: 查詢商品價格<br/>iPhone 17 = 30,000 元
    
    Note over Sales: 2. 預佔金額階段
    Sales->>Payment: POST /api/payments/hold<br/>{amount: 60000, orderId: xxx}
    activate Payment
    Payment->>Payment: 預佔金額 60,000 元<br/>有效期: 5 分鐘
    Payment-->>Sales: 預佔成功<br/>{holdId: hold-123}
    deactivate Payment
    
    Note over Sales: 3. 檢查庫存階段
    Sales->>Inventory: GET /api/inventory/iphone17
    activate Inventory
    Inventory-->>Sales: 當前庫存: 100 支
    deactivate Inventory
    
    alt 庫存充足 (100 >= 2)
        Note over Sales: 4. 扣款階段
        Sales->>Payment: POST /api/payments/capture<br/>{holdId: hold-123}
        activate Payment
        Payment->>Payment: 執行扣款 60,000 元
        Payment-->>Sales: 扣款成功<br/>{transactionId: txn-456}
        deactivate Payment
        
        Note over Sales: 5. 扣抵庫存階段
        Sales->>Inventory: POST /api/inventory/iphone17/deduct<br/>{quantity: 2, orderId: xxx}
        activate Inventory
        Inventory->>Inventory: 扣抵庫存 2 支<br/>100 -> 98
        Inventory-->>Sales: 扣抵成功
        deactivate Inventory
        
        Note over Sales: 6. 更新訂單狀態
        Sales->>Sales: 訂單狀態: COMPLETED
        Sales-->>Consumer: 購買成功<br/>{orderId: xxx, status: COMPLETED}
        
    else 庫存不足
        Note over Sales: 補償流程: 釋放預佔金額
        Sales->>Payment: POST /api/payments/release<br/>{holdId: hold-123}
        activate Payment
        Payment->>Payment: 釋放預佔金額
        Payment-->>Sales: 釋放成功
        deactivate Payment
        
        Sales->>Sales: 訂單狀態: FAILED
        Sales-->>Consumer: 購買失敗: 庫存不足
    end
    
    deactivate Sales
```

**流程說明：**

**正常流程：**
1. **建立訂單**：銷售微服務建立訂單，狀態為 PENDING，並查詢商品價格
2. **預佔金額**：向帳務微服務預佔總金額（30,000 × 2 = 60,000 元），有效期 5 分鐘
3. **檢查庫存**：向庫存微服務查詢當前庫存數量
4. **驗證庫存**：確認庫存數量 >= 購買數量
5. **扣款**：向帳務微服務確認扣款（capture 預佔金額）
6. **扣抵庫存**：向庫存微服務扣抵相應數量
7. **完成訂單**：更新訂單狀態為 COMPLETED，回傳成功訊息

**補償流程（庫存不足）：**
- 釋放預佔金額
- 訂單狀態更新為 FAILED
- 回傳失敗訊息給消費者

**補償流程（扣款失敗）：**
```mermaid
sequenceDiagram
    participant Sales as 銷售微服務
    participant Payment as 帳務微服務
    
    Note over Sales: 扣款失敗場景
    Sales->>Payment: POST /api/payments/capture
    activate Payment
    Payment-->>Sales: 扣款失敗<br/>餘額不足
    deactivate Payment
    
    Note over Sales: 補償: 釋放預佔
    Sales->>Payment: POST /api/payments/release<br/>{holdId: hold-123}
    activate Payment
    Payment-->>Sales: 釋放成功
    deactivate Payment
    
    Sales->>Sales: 訂單狀態: FAILED
```

---

### 3.3 商品退貨流程

**業務場景：** 消費者退貨 1 支 iPhone 17（原購買 2 支）

```mermaid
sequenceDiagram
    participant Consumer as 消費者
    participant Sales as 銷售微服務
    participant Inventory as 庫存微服務
    participant Payment as 帳務微服務
    
    Consumer->>Sales: POST /api/orders/{orderId}/refund<br/>{quantity: 1}
    activate Sales
    
    Note over Sales: 1. 驗證退貨條件
    Sales->>Sales: 檢查訂單狀態<br/>- 訂單必須是 COMPLETED<br/>- 購買日期 <= 7 天<br/>- 退貨數量 <= 購買數量
    
    alt 驗證通過
        Note over Sales: 2. 增加庫存
        Sales->>Inventory: POST /api/inventory/iphone17/increase<br/>{quantity: 1, orderId: xxx}
        activate Inventory
        Inventory->>Inventory: 增加庫存 1 支<br/>98 -> 99
        Inventory-->>Sales: 增加成功
        deactivate Inventory
        
        Note over Sales: 3. 退款
        Sales->>Payment: POST /api/payments/refund<br/>{transactionId: txn-456, amount: 30000}
        activate Payment
        Payment->>Payment: 執行退款 30,000 元
        Payment-->>Sales: 退款成功<br/>{refundId: ref-789}
        deactivate Payment
        
        Note over Sales: 4. 更新訂單
        Sales->>Sales: 更新訂單<br/>- 已退貨數量: 1<br/>- 退款金額: 30,000<br/>- 狀態: PARTIAL_REFUNDED
        
        Sales-->>Consumer: 退貨成功<br/>{refundAmount: 30000}
        
    else 驗證失敗
        Sales-->>Consumer: 退貨失敗<br/>原因: 超過退貨期限/訂單狀態不符
    end
    
    deactivate Sales
```

**流程說明：**

**退貨驗證條件：**
1. 訂單狀態必須是 COMPLETED
2. 購買日期在 7 天內
3. 退貨數量 <= 原購買數量 - 已退貨數量
4. 訂單未被取消

**正常流程：**
1. **驗證退貨條件**：檢查訂單狀態、時間限制、數量限制
2. **增加庫存**：向庫存微服務增加退貨數量
3. **執行退款**：向帳務微服務退款（退貨數量 × 單價）
4. **更新訂單**：記錄已退貨數量、退款金額，更新訂單狀態
5. **回傳結果**：通知消費者退貨成功

**補償流程（退款失敗）：**
```mermaid
sequenceDiagram
    participant Sales as 銷售微服務
    participant Inventory as 庫存微服務
    participant Payment as 帳務微服務
    
    Note over Sales: 退款失敗場景
    Sales->>Payment: POST /api/payments/refund
    activate Payment
    Payment-->>Sales: 退款失敗<br/>信用卡已失效
    deactivate Payment
    
    Note over Sales: 補償: 回滾庫存
    Sales->>Inventory: POST /api/inventory/iphone17/deduct<br/>{quantity: 1, orderId: xxx}
    activate Inventory
    Inventory-->>Sales: 扣抵成功<br/>99 -> 98
    deactivate Inventory
    
    Sales->>Sales: 訂單狀態維持不變
    Sales-->>Consumer: 退貨失敗: 退款處理失敗
```

---

## 4. 資料模型設計

### 4.1 銷售微服務資料模型

#### 商品資料表 (Products)
```
{
  "productId": "iphone17",
  "name": "iPhone 17",
  "description": "最新款 iPhone",
  "price": 30000,
  "currency": "TWD",
  "createdAt": "2026-01-01T00:00:00Z",
  "updatedAt": "2026-01-01T00:00:00Z"
}
```

#### 訂單資料表 (Orders)
```
{
  "orderId": "ORD-20260606-001",
  "customerId": "CUST-12345",
  "productId": "iphone17",
  "quantity": 2,
  "unitPrice": 30000,
  "totalAmount": 60000,
  "status": "COMPLETED",  // PENDING, COMPLETED, FAILED, PARTIAL_REFUNDED, REFUNDED
  "paymentHoldId": "hold-123",
  "transactionId": "txn-456",
  "refundedQuantity": 0,
  "refundedAmount": 0,
  "createdAt": "2026-06-06T15:00:00Z",
  "completedAt": "2026-06-06T15:01:00Z"
}
```

### 4.2 帳務微服務資料模型

#### 交易記錄表 (Transactions)
```
{
  "transactionId": "txn-456",
  "orderId": "ORD-20260606-001",
  "type": "CHARGE",  // HOLD, CHARGE, RELEASE, REFUND
  "amount": 60000,
  "currency": "TWD",
  "status": "SUCCESS",  // PENDING, SUCCESS, FAILED
  "cardNumber": "****-****-****-1234",
  "holdId": "hold-123",
  "createdAt": "2026-06-06T15:00:30Z",
  "expiresAt": "2026-06-06T15:05:30Z"  // 僅適用於 HOLD 類型
}
```

#### 預佔記錄表 (Holds)
```
{
  "holdId": "hold-123",
  "orderId": "ORD-20260606-001",
  "amount": 60000,
  "status": "CAPTURED",  // ACTIVE, CAPTURED, RELEASED, EXPIRED
  "createdAt": "2026-06-06T15:00:00Z",
  "expiresAt": "2026-06-06T15:05:00Z",
  "capturedAt": "2026-06-06T15:00:30Z"
}
```

### 4.3 庫存微服務資料模型

#### 庫存記錄表 (Inventory)
```
{
  "productId": "iphone17",
  "quantity": 98,
  "reservedQuantity": 0,  // 預留數量（可選功能）
  "availableQuantity": 98,  // 可用數量 = quantity - reservedQuantity
  "updatedAt": "2026-06-06T15:01:00Z"
}
```

#### 庫存異動記錄表 (InventoryTransactions)
```
{
  "transactionId": "INV-TXN-001",
  "productId": "iphone17",
  "orderId": "ORD-20260606-001",
  "type": "DEDUCT",  // DEDUCT, INCREASE
  "quantity": 2,
  "beforeQuantity": 100,
  "afterQuantity": 98,
  "createdAt": "2026-06-06T15:01:00Z"
}
```

---

## 5. API 規格定義

### 5.1 銷售微服務 API

#### 5.1.1 查詢商品庫存
```
GET /api/products/{productId}/stock

Response 200:
{
  "productId": "iphone17",
  "productName": "iPhone 17",
  "price": 30000,
  "currency": "TWD",
  "availableStock": 100
}

Response 404:
{
  "error": "PRODUCT_NOT_FOUND",
  "message": "商品不存在"
}
```

#### 5.1.2 建立訂單（購買商品）
```
POST /api/orders

Request Body:
{
  "customerId": "CUST-12345",
  "productId": "iphone17",
  "quantity": 2,
  "paymentMethod": {
    "type": "CREDIT_CARD",
    "cardNumber": "1234-5678-9012-3456",
    "expiryDate": "12/28",
    "cvv": "123"
  }
}

Response 201:
{
  "orderId": "ORD-20260606-001",
  "status": "COMPLETED",
  "totalAmount": 60000,
  "currency": "TWD",
  "message": "購買成功"
}

Response 400:
{
  "error": "INSUFFICIENT_STOCK",
  "message": "庫存不足"
}

Response 402:
{
  "error": "PAYMENT_FAILED",
  "message": "付款失敗"
}
```

#### 5.1.3 退貨
```
POST /api/orders/{orderId}/refund

Request Body:
{
  "quantity": 1,
  "reason": "商品瑕疵"
}

Response 200:
{
  "orderId": "ORD-20260606-001",
  "refundAmount": 30000,
  "refundedQuantity": 1,
  "message": "退貨成功"
}

Response 400:
{
  "error": "REFUND_NOT_ALLOWED",
  "message": "超過退貨期限"
}

Response 404:
{
  "error": "ORDER_NOT_FOUND",
  "message": "訂單不存在"
}
```

### 5.2 帳務微服務 API

#### 5.2.1 預佔金額
```
POST /api/payments/hold

Request Body:
{
  "orderId": "ORD-20260606-001",
  "amount": 60000,
  "currency": "TWD",
  "cardNumber": "1234-5678-9012-3456",
  "expiryDate": "12/28",
  "cvv": "123"
}

Response 201:
{
  "holdId": "hold-123",
  "amount": 60000,
  "status": "ACTIVE",
  "expiresAt": "2026-06-06T15:05:00Z"
}

Response 402:
{
  "error": "INSUFFICIENT_FUNDS",
  "message": "餘額不足"
}
```

#### 5.2.2 扣款（確認預佔）
```
POST /api/payments/capture

Request Body:
{
  "holdId": "hold-123"
}

Response 200:
{
  "transactionId": "txn-456",
  "amount": 60000,
  "status": "SUCCESS"
}

Response 400:
{
  "error": "HOLD_EXPIRED",
  "message": "預佔已過期"
}
```

#### 5.2.3 釋放預佔金額
```
POST /api/payments/release

Request Body:
{
  "holdId": "hold-123"
}

Response 200:
{
  "holdId": "hold-123",
  "status": "RELEASED"
}
```

#### 5.2.4 退款
```
POST /api/payments/refund

Request Body:
{
  "transactionId": "txn-456",
  "amount": 30000,
  "reason": "商品退貨"
}

Response 200:
{
  "refundId": "ref-789",
  "amount": 30000,
  "status": "SUCCESS"
}

Response 400:
{
  "error": "REFUND_FAILED",
  "message": "退款失敗"
}
```

### 5.3 庫存微服務 API

#### 5.3.1 查詢庫存
```
GET /api/inventory/{productId}

Response 200:
{
  "productId": "iphone17",
  "quantity": 100,
  "availableQuantity": 100
}

Response 404:
{
  "error": "PRODUCT_NOT_FOUND",
  "message": "商品不存在"
}
```

#### 5.3.2 扣抵庫存
```
POST /api/inventory/{productId}/deduct

Request Body:
{
  "orderId": "ORD-20260606-001",
  "quantity": 2
}

Response 200:
{
  "productId": "iphone17",
  "deductedQuantity": 2,
  "remainingQuantity": 98
}

Response 400:
{
  "error": "INSUFFICIENT_STOCK",
  "message": "庫存不足"
}
```

#### 5.3.3 增加庫存
```
POST /api/inventory/{productId}/increase

Request Body:
{
  "orderId": "ORD-20260606-001",
  "quantity": 1
}

Response 200:
{
  "productId": "iphone17",
  "increasedQuantity": 1,
  "currentQuantity": 99
}
```

---

## 6. 錯誤處理與補償機制

### 6.1 Saga 模式設計

本系統採用 **Choreography-based Saga** 模式，每個微服務負責自己的補償邏輯。

#### 6.1.1 購買流程的 Saga 步驟

| 步驟 | 操作 | 補償操作 | 觸發條件 |
|------|------|----------|----------|
| 1 | 建立訂單 (PENDING) | 更新訂單狀態為 FAILED | 任何後續步驟失敗 |
| 2 | 預佔金額 | 釋放預佔金額 | 庫存不足或扣款失敗 |
| 3 | 檢查庫存 | - | - |
| 4 | 扣款 | 釋放預佔金額 | 扣款失敗 |
| 5 | 扣抵庫存 | 增加庫存 | 扣抵失敗（理論上不應發生） |
| 6 | 完成訂單 (COMPLETED) | - | - |

#### 6.1.2 退貨流程的 Saga 步驟

| 步驟 | 操作 | 補償操作 | 觸發條件 |
|------|------|----------|----------|
| 1 | 驗證退貨條件 | - | - |
| 2 | 增加庫存 | 扣抵庫存 | 退款失敗 |
| 3 | 執行退款 | - | - |
| 4 | 更新訂單 | - | - |

### 6.2 錯誤碼定義

#### 6.2.1 銷售微服務錯誤碼
- `PRODUCT_NOT_FOUND`: 商品不存在
- `INSUFFICIENT_STOCK`: 庫存不足
- `PAYMENT_FAILED`: 付款失敗
- `ORDER_NOT_FOUND`: 訂單不存在
- `REFUND_NOT_ALLOWED`: 不允許退貨（超過期限或狀態不符）
- `INVALID_QUANTITY`: 無效的數量

#### 6.2.2 帳務微服務錯誤碼
- `INSUFFICIENT_FUNDS`: 餘額不足
- `HOLD_EXPIRED`: 預佔已過期
- `HOLD_NOT_FOUND`: 預佔記錄不存在
- `TRANSACTION_NOT_FOUND`: 交易記錄不存在
- `REFUND_FAILED`: 退款失敗
- `INVALID_CARD`: 無效的信用卡

#### 6.2.3 庫存微服務錯誤碼
- `PRODUCT_NOT_FOUND`: 商品不存在
- `INSUFFICIENT_STOCK`: 庫存不足
- `INVALID_QUANTITY`: 無效的數量

### 6.3 超時處理

#### 6.3.1 預佔金額超時
- **超時時間**：5 分鐘
- **處理機制**：
  - 帳務微服務定期掃描過期的預佔記錄
  - 自動釋放過期的預佔金額
  - 更新預佔狀態為 EXPIRED

#### 6.3.2 微服務間通訊超時
- **超時時間**：30 秒
- **處理機制**：
  - 重試機制：最多重試 3 次
  - 指數退避：1s, 2s, 4s
  - 超時後觸發補償流程

### 6.4 冪等性設計

所有 API 都應支援冪等性，使用 `orderId` 或 `transactionId` 作為冪等鍵：

- **預佔金額**：相同 `orderId` 的重複請求返回相同的 `holdId`
- **扣款**：相同 `holdId` 的重複請求返回相同的 `transactionId`
- **扣抵庫存**：相同 `orderId` 的重複請求不會重複扣抵
- **退款**：相同 `refundId` 的重複請求返回相同結果

---

## 7. 非功能性需求

### 7.1 效能需求
- **回應時間**：
  - 查詢操作：< 500ms
  - 購買操作：< 3s
  - 退貨操作：< 2s
- **吞吐量**：支援每秒 1000 次查詢請求
- **並發處理**：支援 100 個並發購買請求

### 7.2 可用性需求
- **系統可用性**：99.9% (每月停機時間 < 43 分鐘)
- **資料一致性**：最終一致性（Eventual Consistency）
- **容錯機制**：單一微服務故障不影響其他服務

### 7.3 安全性需求
- **資料加密**：
  - 傳輸層：TLS 1.3
  - 敏感資料：AES-256 加密
- **身份驗證**：JWT Token
- **授權機制**：RBAC (Role-Based Access Control)
- **信用卡資訊**：符合 PCI DSS 標準

### 7.4 可擴展性需求
- **水平擴展**：所有微服務支援水平擴展
- **資料庫分片**：支援資料庫分片以應對大量資料
- **快取機制**：使用 Redis 快取熱門商品資訊

### 7.5 監控與日誌
- **日誌記錄**：
  - 所有 API 請求/回應
  - 錯誤和異常
  - 補償操作
- **監控指標**：
  - API 回應時間
  - 錯誤率
  - 系統資源使用率
- **告警機制**：
  - 錯誤率超過 5%
  - 回應時間超過閾值
  - 系統資源不足

---

## 8. 部署架構建議

### 8.1 容器化部署
```
每個微服務獨立容器化：
- sales-service:latest
- payment-service:latest
- inventory-service:latest

資料庫：
- sales-db (PostgreSQL)
- payment-db (PostgreSQL)
- inventory-db (PostgreSQL)

快取：
- Redis Cluster

訊息佇列（可選）：
- RabbitMQ / Kafka
```

### 8.2 服務發現與負載平衡
- **服務發現**：Consul / Eureka
- **負載平衡**：Nginx / HAProxy
- **API Gateway**：Kong / Spring Cloud Gateway

### 8.3 資料庫策略
- **讀寫分離**：主從架構
- **備份策略**：每日全量備份 + 增量備份
- **災難恢復**：RPO < 1 小時，RTO < 4 小時

---

## 9. 測試策略

### 9.1 單元測試
- 每個微服務的業務邏輯
- 覆蓋率目標：> 80%

### 9.2 整合測試
- 微服務間的 API 整合
- 資料庫操作
- 補償機制

### 9.3 端到端測試
- 完整的購買流程
- 完整的退貨流程
- 各種失敗場景

### 9.4 效能測試
- 負載測試：模擬正常負載
- 壓力測試：找出系統極限
- 穩定性測試：長時間運行

### 9.5 混沌工程
- 隨機關閉微服務
- 網路延遲模擬
- 資料庫故障模擬

---

## 10. 實施計畫

### 10.1 第一階段：基礎建設（2 週）
- 建立開發環境
- 設定 CI/CD 流程
- 建立資料庫架構
- 實作基礎框架

### 10.2 第二階段：核心功能（4 週）
- 實作庫存微服務
- 實作帳務微服務（基礎功能）
- 實作銷售微服務（查詢功能）
- 整合測試

### 10.3 第三階段：購買流程（3 週）
- 實作預佔金額機制
- 實作購買流程
- 實作 Saga 補償機制
- 端到端測試

### 10.4 第四階段：退貨流程（2 週）
- 實作退貨驗證
- 實作退貨流程
- 實作退貨補償機制
- 整合測試

### 10.5 第五階段：優化與上線（2 週）
- 效能優化
- 安全性加固
- 監控與告警設定
- 生產環境部署

**總計：13 週**

---

## 11. 風險評估

### 11.1 技術風險
| 風險 | 影響 | 機率 | 緩解措施 |
|------|------|------|----------|
| 分散式事務複雜度高 | 高 | 中 | 採用成熟的 Saga 模式，充分測試 |
| 微服務間通訊延遲 | 中 | 中 | 使用快取、優化網路配置 |
| 資料一致性問題 | 高 | 低 | 完善的補償機制、監控告警 |

### 11.2 業務風險
| 風險 | 影響 | 機率 | 緩解措施 |
|------|------|------|----------|
| 庫存超賣 | 高 | 低 | 樂觀鎖、庫存預留機制 |
| 重複扣款 | 高 | 低 | 冪等性設計、交易記錄 |
| 退款失敗 | 中 | 中 | 重試機制、人工介入流程 |

---

## 12. 附錄

### 12.1 術語表
- **Saga**：分散式事務管理模式
- **補償 (Compensation)**：撤銷已完成操作的機制
- **冪等性 (Idempotency)**：多次執行相同操作產生相同結果
- **預佔 (Hold)**：暫時凍結金額但未實際扣款
- **最終一致性**：系統最終會達到一致狀態

### 12.2 參考資料
- Microservices Patterns by Chris Richardson
- Building Microservices by Sam Newman
- Saga Pattern Documentation

### 12.3 變更歷史
| 版本 | 日期 | 變更內容 | 作者 |
|------|------|----------|------|
| 1.0 | 2026-06-06 | 初始版本 | Bob |

---

**文件結束**
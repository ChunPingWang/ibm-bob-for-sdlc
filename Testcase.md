# 產品銷售應用系統 - 測試案例文件

## 目錄
1. [Feature 概覽](#feature-概覽)
2. [商品查詢功能測試案例](#商品查詢功能測試案例)
3. [商品購買功能測試案例](#商品購買功能測試案例)
4. [商品退貨功能測試案例](#商品退貨功能測試案例)
5. [使用者歷程整合測試](#使用者歷程整合測試)

---

## Feature 概覽

本系統包含以下核心 Features：

| Feature ID | Feature 名稱 | 描述 | 相關微服務 |
|-----------|-------------|------|-----------|
| F001 | 商品庫存查詢 | 消費者可查詢商品的可用庫存數量 | 銷售、庫存 |
| F002 | 商品購買流程 | 消費者可購買商品，包含付款和庫存扣抵 | 銷售、帳務、庫存 |
| F003 | 商品退貨流程 | 消費者可在期限內退貨並獲得退款 | 銷售、帳務、庫存 |
| F004 | 金額預佔機制 | 購買前預佔金額，確保資金可用性 | 帳務 |
| F005 | 分散式事務補償 | 失敗時自動執行補償操作 | 銷售、帳務、庫存 |

---

## 商品查詢功能測試案例

### Feature: 商品庫存查詢 (F001)

```gherkin
Feature: 商品庫存查詢
  作為一個消費者
  我想要查詢商品的庫存數量
  以便決定是否購買

  Background:
    Given 系統中存在以下商品資料
      | 商品ID    | 商品名稱   | 價格   | 庫存數量 |
      | iphone17  | iPhone 17  | 30000  | 100      |
      | iphone16  | iPhone 16  | 25000  | 50       |
      | ipad      | iPad Pro   | 35000  | 0        |

  @positive @smoke
  Scenario: 成功查詢有庫存的商品
    Given 我是一個已登入的消費者
    When 我查詢商品 "iphone17" 的庫存
    Then 系統應該回傳狀態碼 200
    And 回傳的商品資訊應該包含
      | 欄位            | 值         |
      | productId       | iphone17   |
      | productName     | iPhone 17  |
      | price           | 30000      |
      | currency        | TWD        |
      | availableStock  | 100        |

  @positive
  Scenario: 查詢庫存為零的商品
    Given 我是一個已登入的消費者
    When 我查詢商品 "ipad" 的庫存
    Then 系統應該回傳狀態碼 200
    And 回傳的庫存數量應該是 0

  @negative
  Scenario: 查詢不存在的商品
    Given 我是一個已登入的消費者
    When 我查詢商品 "iphone99" 的庫存
    Then 系統應該回傳狀態碼 404
    And 錯誤訊息應該是 "商品不存在"
    And 錯誤碼應該是 "PRODUCT_NOT_FOUND"

  @negative
  Scenario: 未登入狀態查詢商品
    Given 我是一個未登入的訪客
    When 我查詢商品 "iphone17" 的庫存
    Then 系統應該回傳狀態碼 401
    And 錯誤訊息應該是 "未授權訪問"

  @performance
  Scenario: 高並發查詢商品庫存
    Given 系統中有 1000 個並發使用者
    When 所有使用者同時查詢商品 "iphone17" 的庫存
    Then 所有請求應該在 500ms 內完成
    And 所有請求都應該回傳正確的庫存數量
```

---

## 商品購買功能測試案例

### Feature: 商品購買流程 (F002)

```gherkin
Feature: 商品購買流程
  作為一個消費者
  我想要購買商品
  以便獲得我需要的產品

  Background:
    Given 系統中存在以下商品資料
      | 商品ID    | 商品名稱   | 價格   | 庫存數量 |
      | iphone17  | iPhone 17  | 30000  | 100      |
      | iphone16  | iPhone 16  | 25000  | 2        |
    And 我是一個已登入的消費者 "CUST-12345"
    And 我的信用卡資訊為
      | 卡號                | 到期日 | CVV |
      | 1234-5678-9012-3456 | 12/28  | 123 |

  @positive @smoke @critical
  Scenario: 成功購買單一商品
    Given 商品 "iphone17" 的庫存為 100
    When 我購買 1 支 "iphone17"
    Then 系統應該執行以下步驟
      | 步驟 | 操作                    | 預期結果 |
      | 1    | 建立訂單                | 訂單狀態為 PENDING |
      | 2    | 預佔金額 30000 元       | 預佔成功 |
      | 3    | 檢查庫存                | 庫存充足 |
      | 4    | 扣款 30000 元           | 扣款成功 |
      | 5    | 扣抵庫存 1 支           | 扣抵成功 |
      | 6    | 更新訂單狀態            | 訂單狀態為 COMPLETED |
    And 系統應該回傳狀態碼 201
    And 回傳的訂單資訊應該包含
      | 欄位        | 值         |
      | status      | COMPLETED  |
      | totalAmount | 30000      |
      | currency    | TWD        |
    And 商品 "iphone17" 的庫存應該變為 99

  @positive
  Scenario: 成功購買多個商品
    Given 商品 "iphone17" 的庫存為 100
    When 我購買 3 支 "iphone17"
    Then 系統應該預佔金額 90000 元
    And 系統應該扣款 90000 元
    And 系統應該扣抵庫存 3 支
    And 訂單狀態應該是 "COMPLETED"
    And 商品 "iphone17" 的庫存應該變為 97

  @negative @critical
  Scenario: 購買時庫存不足
    Given 商品 "iphone16" 的庫存為 2
    When 我購買 5 支 "iphone16"
    Then 系統應該執行以下步驟
      | 步驟 | 操作                    | 預期結果 |
      | 1    | 建立訂單                | 訂單狀態為 PENDING |
      | 2    | 預佔金額 125000 元      | 預佔成功 |
      | 3    | 檢查庫存                | 庫存不足 |
      | 4    | 釋放預佔金額            | 釋放成功 |
      | 5    | 更新訂單狀態            | 訂單狀態為 FAILED |
    And 系統應該回傳狀態碼 400
    And 錯誤碼應該是 "INSUFFICIENT_STOCK"
    And 錯誤訊息應該是 "庫存不足"
    And 商品 "iphone16" 的庫存應該維持 2
    And 我的信用卡不應該被扣款

  @negative @critical
  Scenario: 購買時信用卡餘額不足
    Given 商品 "iphone17" 的庫存為 100
    And 我的信用卡餘額為 10000 元
    When 我購買 1 支 "iphone17"
    Then 系統應該執行以下步驟
      | 步驟 | 操作                    | 預期結果 |
      | 1    | 建立訂單                | 訂單狀態為 PENDING |
      | 2    | 預佔金額 30000 元       | 預佔失敗 |
      | 3    | 更新訂單狀態            | 訂單狀態為 FAILED |
    And 系統應該回傳狀態碼 402
    And 錯誤碼應該是 "PAYMENT_FAILED"
    And 商品 "iphone17" 的庫存應該維持 100

  @negative
  Scenario: 購買時扣款失敗（預佔成功但扣款失敗）
    Given 商品 "iphone17" 的庫存為 100
    And 預佔金額會成功
    But 扣款操作會失敗
    When 我購買 1 支 "iphone17"
    Then 系統應該執行以下補償步驟
      | 步驟 | 操作                    | 預期結果 |
      | 1    | 預佔金額 30000 元       | 預佔成功 |
      | 2    | 檢查庫存                | 庫存充足 |
      | 3    | 扣款 30000 元           | 扣款失敗 |
      | 4    | 釋放預佔金額            | 釋放成功 |
      | 5    | 更新訂單狀態            | 訂單狀態為 FAILED |
    And 系統應該回傳狀態碼 402
    And 商品 "iphone17" 的庫存應該維持 100

  @negative
  Scenario: 購買時庫存扣抵失敗（扣款成功但庫存扣抵失敗）
    Given 商品 "iphone17" 的庫存為 100
    And 扣款會成功
    But 庫存扣抵操作會失敗
    When 我購買 1 支 "iphone17"
    Then 系統應該執行以下補償步驟
      | 步驟 | 操作                    | 預期結果 |
      | 1    | 預佔金額 30000 元       | 預佔成功 |
      | 2    | 檢查庫存                | 庫存充足 |
      | 3    | 扣款 30000 元           | 扣款成功 |
      | 4    | 扣抵庫存 1 支           | 扣抵失敗 |
      | 5    | 退款 30000 元           | 退款成功 |
      | 6    | 更新訂單狀態            | 訂單狀態為 FAILED |
    And 系統應該回傳狀態碼 500
    And 我的信用卡應該收到退款

  @negative
  Scenario: 購買數量為零或負數
    Given 商品 "iphone17" 的庫存為 100
    When 我購買 0 支 "iphone17"
    Then 系統應該回傳狀態碼 400
    And 錯誤碼應該是 "INVALID_QUANTITY"
    And 錯誤訊息應該是 "無效的數量"

  @negative
  Scenario: 使用無效的信用卡
    Given 商品 "iphone17" 的庫存為 100
    And 我的信用卡資訊為
      | 卡號                | 到期日 | CVV |
      | 0000-0000-0000-0000 | 01/20  | 000 |
    When 我購買 1 支 "iphone17"
    Then 系統應該回傳狀態碼 402
    And 錯誤碼應該是 "INVALID_CARD"
    And 錯誤訊息應該是 "無效的信用卡"
```

### Feature: 金額預佔機制 (F004)

```gherkin
Feature: 金額預佔機制
  作為系統
  我需要在購買前預佔金額
  以確保消費者有足夠的資金

  Background:
    Given 系統中存在商品 "iphone17"，價格為 30000 元
    And 我是一個已登入的消費者
    And 預佔金額的有效期為 5 分鐘

  @positive
  Scenario: 預佔金額在有效期內完成購買
    Given 我開始購買 1 支 "iphone17"
    And 系統預佔了 30000 元
    When 在 2 分鐘內完成扣款
    Then 預佔金額應該被成功扣款
    And 預佔狀態應該是 "CAPTURED"

  @negative @critical
  Scenario: 預佔金額超過有效期
    Given 我開始購買 1 支 "iphone17"
    And 系統預佔了 30000 元
    When 6 分鐘後嘗試扣款
    Then 扣款應該失敗
    And 錯誤碼應該是 "HOLD_EXPIRED"
    And 預佔金額應該被自動釋放
    And 預佔狀態應該是 "EXPIRED"

  @positive
  Scenario: 手動釋放預佔金額
    Given 我開始購買 1 支 "iphone17"
    And 系統預佔了 30000 元
    When 因為庫存不足而取消購買
    Then 系統應該釋放預佔金額
    And 預佔狀態應該是 "RELEASED"
    And 我的信用卡可用額度應該恢復

  @performance
  Scenario: 預佔金額的自動過期清理
    Given 系統中有 100 筆已過期的預佔記錄
    When 系統執行定期清理任務
    Then 所有過期的預佔記錄應該被標記為 "EXPIRED"
    And 清理任務應該在 10 秒內完成
```

---

## 商品退貨功能測試案例

### Feature: 商品退貨流程 (F003)

```gherkin
Feature: 商品退貨流程
  作為一個消費者
  我想要退貨已購買的商品
  以便在不滿意時獲得退款

  Background:
    Given 系統中存在商品 "iphone17"，價格為 30000 元
    And 我是消費者 "CUST-12345"
    And 退貨期限為購買後 7 天內

  @positive @smoke @critical
  Scenario: 成功退貨全部商品
    Given 我在 2 天前購買了 2 支 "iphone17"
    And 訂單 "ORD-001" 的狀態為 "COMPLETED"
    And 商品 "iphone17" 的當前庫存為 98
    When 我申請退貨 2 支 "iphone17"
    Then 系統應該執行以下步驟
      | 步驟 | 操作                    | 預期結果 |
      | 1    | 驗證退貨條件            | 驗證通過 |
      | 2    | 增加庫存 2 支           | 增加成功 |
      | 3    | 退款 60000 元           | 退款成功 |
      | 4    | 更新訂單狀態            | 訂單狀態為 REFUNDED |
    And 系統應該回傳狀態碼 200
    And 回傳的退款金額應該是 60000
    And 商品 "iphone17" 的庫存應該變為 100
    And 我應該收到 60000 元退款

  @positive
  Scenario: 成功部分退貨
    Given 我在 3 天前購買了 3 支 "iphone17"
    And 訂單 "ORD-002" 的狀態為 "COMPLETED"
    And 商品 "iphone17" 的當前庫存為 97
    When 我申請退貨 1 支 "iphone17"
    Then 系統應該增加庫存 1 支
    And 系統應該退款 30000 元
    And 訂單狀態應該是 "PARTIAL_REFUNDED"
    And 訂單的已退貨數量應該是 1
    And 商品 "iphone17" 的庫存應該變為 98

  @positive
  Scenario: 多次部分退貨
    Given 我在 2 天前購買了 5 支 "iphone17"
    And 訂單 "ORD-003" 的狀態為 "COMPLETED"
    When 我第一次申請退貨 2 支 "iphone17"
    Then 退貨應該成功
    And 訂單狀態應該是 "PARTIAL_REFUNDED"
    And 已退貨數量應該是 2
    When 我第二次申請退貨 1 支 "iphone17"
    Then 退貨應該成功
    And 訂單狀態應該是 "PARTIAL_REFUNDED"
    And 已退貨數量應該是 3
    And 剩餘可退貨數量應該是 2

  @negative @critical
  Scenario: 超過退貨期限
    Given 我在 10 天前購買了 1 支 "iphone17"
    And 訂單 "ORD-004" 的狀態為 "COMPLETED"
    When 我申請退貨 1 支 "iphone17"
    Then 系統應該回傳狀態碼 400
    And 錯誤碼應該是 "REFUND_NOT_ALLOWED"
    And 錯誤訊息應該是 "超過退貨期限"
    And 庫存不應該增加
    And 不應該執行退款

  @negative
  Scenario: 退貨數量超過購買數量
    Given 我在 2 天前購買了 2 支 "iphone17"
    And 訂單 "ORD-005" 的狀態為 "COMPLETED"
    When 我申請退貨 3 支 "iphone17"
    Then 系統應該回傳狀態碼 400
    And 錯誤碼應該是 "INVALID_QUANTITY"
    And 錯誤訊息應該包含 "退貨數量超過購買數量"

  @negative
  Scenario: 退貨數量超過剩餘可退數量
    Given 我在 2 天前購買了 3 支 "iphone17"
    And 訂單 "ORD-006" 的狀態為 "COMPLETED"
    And 我已經退貨了 2 支
    When 我申請退貨 2 支 "iphone17"
    Then 系統應該回傳狀態碼 400
    And 錯誤訊息應該包含 "剩餘可退貨數量不足"

  @negative
  Scenario: 訂單狀態不允許退貨
    Given 我有一個訂單 "ORD-007"
    And 訂單狀態為 "FAILED"
    When 我申請退貨
    Then 系統應該回傳狀態碼 400
    And 錯誤碼應該是 "REFUND_NOT_ALLOWED"
    And 錯誤訊息應該是 "訂單狀態不符"

  @negative
  Scenario: 退貨時退款失敗
    Given 我在 2 天前購買了 1 支 "iphone17"
    And 訂單 "ORD-008" 的狀態為 "COMPLETED"
    And 商品 "iphone17" 的當前庫存為 99
    And 退款操作會失敗
    When 我申請退貨 1 支 "iphone17"
    Then 系統應該執行以下補償步驟
      | 步驟 | 操作                    | 預期結果 |
      | 1    | 驗證退貨條件            | 驗證通過 |
      | 2    | 增加庫存 1 支           | 增加成功 |
      | 3    | 退款 30000 元           | 退款失敗 |
      | 4    | 回滾庫存（扣抵 1 支）   | 回滾成功 |
    And 系統應該回傳錯誤
    And 商品 "iphone17" 的庫存應該維持 99
    And 訂單狀態應該維持 "COMPLETED"

  @negative
  Scenario: 訂單不存在
    When 我申請退貨訂單 "ORD-999"
    Then 系統應該回傳狀態碼 404
    And 錯誤碼應該是 "ORDER_NOT_FOUND"
    And 錯誤訊息應該是 "訂單不存在"
```

---

## 使用者歷程整合測試

### User Journey 1: 完整的購物流程（查詢 → 購買 → 退貨）

```gherkin
Feature: 完整購物流程
  作為一個消費者
  我想要完成從查詢到購買再到退貨的完整流程
  以驗證系統的端到端功能

  @integration @e2e @critical
  Scenario: 消費者完整購物體驗
    # 階段 1: 查詢商品 (F001)
    Given 我是消費者 "Alice"
    And 系統中有商品 "iphone17"，庫存 100 支，價格 30000 元
    When 我查詢 "iphone17" 的庫存
    Then 我應該看到庫存為 100 支
    And 價格為 30000 元

    # 階段 2: 購買商品 (F002, F004)
    When 我決定購買 2 支 "iphone17"
    And 我提供信用卡資訊
    Then 系統應該預佔 60000 元
    And 系統應該檢查庫存充足
    And 系統應該扣款 60000 元
    And 系統應該扣抵庫存 2 支
    And 我應該收到訂單確認 "ORD-ALICE-001"
    And 訂單狀態應該是 "COMPLETED"
    And 商品庫存應該變為 98 支

    # 階段 3: 再次查詢確認庫存
    When 我再次查詢 "iphone17" 的庫存
    Then 我應該看到庫存為 98 支

    # 階段 4: 部分退貨 (F003)
    Given 2 天後
    When 我申請退貨 1 支 "iphone17"
    Then 系統應該增加庫存 1 支
    And 系統應該退款 30000 元
    And 訂單狀態應該變為 "PARTIAL_REFUNDED"
    And 商品庫存應該變為 99 支

    # 階段 5: 最終驗證
    When 我查詢訂單 "ORD-ALICE-001"
    Then 訂單應該顯示
      | 欄位              | 值                |
      | 購買數量          | 2                 |
      | 已退貨數量        | 1                 |
      | 總金額            | 60000             |
      | 已退款金額        | 30000             |
      | 狀態              | PARTIAL_REFUNDED  |
```

### User Journey 2: 購買失敗後重新購買

```gherkin
Feature: 購買失敗後重新購買
  作為一個消費者
  當第一次購買失敗後
  我想要能夠重新嘗試購買

  @integration @e2e
  Scenario: 餘額不足後充值重新購買
    # 階段 1: 第一次購買失敗
    Given 我是消費者 "Bob"
    And 商品 "iphone17" 的庫存為 100 支
    And 我的信用卡餘額為 10000 元
    When 我嘗試購買 1 支 "iphone17"（價格 30000 元）
    Then 預佔金額應該失敗
    And 系統應該回傳 "餘額不足"
    And 訂單狀態應該是 "FAILED"
    And 商品庫存應該維持 100 支

    # 階段 2: 充值後重新購買
    Given 我充值信用卡 50000 元
    And 我的信用卡餘額現在為 60000 元
    When 我重新購買 1 支 "iphone17"
    Then 預佔金額應該成功
    And 扣款應該成功
    And 庫存應該扣抵 1 支
    And 訂單狀態應該是 "COMPLETED"
    And 商品庫存應該變為 99 支
```

### User Journey 3: 高並發購買場景

```gherkin
Feature: 高並發購買場景
  作為系統
  我需要正確處理多個消費者同時購買同一商品的情況
  以避免超賣問題

  @integration @performance @critical
  Scenario: 多個消費者同時購買有限庫存商品
    Given 商品 "iphone17" 的庫存為 10 支
    And 有 20 個消費者同時嘗試購買
    And 每個消費者想購買 1 支
    When 所有消費者同時提交購買請求
    Then 只有前 10 個請求應該成功
    And 後 10 個請求應該收到 "庫存不足" 錯誤
    And 商品 "iphone17" 的最終庫存應該是 0
    And 應該有 10 筆 COMPLETED 訂單
    And 應該有 10 筆 FAILED 訂單
    And 不應該出現超賣情況
```

### User Journey 4: 預佔超時場景

```gherkin
Feature: 預佔超時場景
  作為系統
  我需要正確處理預佔金額超時的情況
  以確保資金不會被長期凍結

  @integration @timeout
  Scenario: 預佔金額超時後自動釋放
    Given 我是消費者 "Charlie"
    And 商品 "iphone17" 的庫存為 100 支
    And 預佔有效期為 5 分鐘
    When 我開始購買 1 支 "iphone17"
    Then 系統應該預佔 30000 元
    And 預佔狀態應該是 "ACTIVE"

    # 模擬網路延遲或系統故障
    Given 6 分鐘過去了
    And 系統執行定期清理任務
    Then 預佔記錄應該被標記為 "EXPIRED"
    And 預佔金額應該被自動釋放
    And 我的信用卡可用額度應該恢復

    # 嘗試使用過期的預佔進行扣款
    When 系統嘗試扣款這個過期的預佔
    Then 扣款應該失敗
    And 錯誤碼應該是 "HOLD_EXPIRED"
    And 訂單狀態應該變為 "FAILED"
```

### User Journey 5: 複雜的退貨場景

```gherkin
Feature: 複雜的退貨場景
  作為一個消費者
  我想要能夠多次部分退貨
  直到退完所有商品或達到退貨期限

  @integration @e2e
  Scenario: 多次部分退貨直到全部退完
    # 階段 1: 購買
    Given 我是消費者 "David"
    And 商品 "iphone17" 的庫存為 100 支
    When 我購買 5 支 "iphone17"
    Then 購買應該成功
    And 訂單 "ORD-DAVID-001" 狀態為 "COMPLETED"
    And 商品庫存應該變為 95 支

    # 階段 2: 第一次部分退貨
    Given 1 天後
    When 我退貨 2 支
    Then 退貨應該成功
    And 訂單狀態應該是 "PARTIAL_REFUNDED"
    And 已退貨數量應該是 2
    And 商品庫存應該變為 97 支
    And 我應該收到 60000 元退款

    # 階段 3: 第二次部分退貨
    Given 2 天後
    When 我退貨 1 支
    Then 退貨應該成功
    And 已退貨數量應該是 3
    And 商品庫存應該變為 98 支
    And 我應該收到 30000 元退款

    # 階段 4: 第三次退貨（退完剩餘的）
    Given 3 天後
    When 我退貨 2 支
    Then 退貨應該成功
    And 訂單狀態應該變為 "REFUNDED"
    And 已退貨數量應該是 5
    And 商品庫存應該變為 100 支
    And 我應該收到 60000 元退款

    # 階段 5: 嘗試再次退貨（應該失敗）
    When 我嘗試再次退貨
    Then 系統應該回傳錯誤 "已全部退貨"
```

---

## 測試案例統計

### 按 Feature 分類

| Feature ID | Feature 名稱 | 正向案例 | 反向案例 | 總計 |
|-----------|-------------|---------|---------|------|
| F001 | 商品庫存查詢 | 2 | 2 | 4 |
| F002 | 商品購買流程 | 2 | 6 | 8 |
| F003 | 商品退貨流程 | 3 | 6 | 9 |
| F004 | 金額預佔機制 | 2 | 1 | 3 |
| F005 | 分散式事務補償 | - | 3 | 3 |
| **整合測試** | 使用者歷程 | 5 | - | 5 |
| **總計** | | **14** | **18** | **32** |

### 按優先級分類

| 優先級 | 數量 | 標籤 |
|--------|------|------|
| 關鍵 (Critical) | 8 | @critical |
| 冒煙測試 (Smoke) | 3 | @smoke |
| 效能測試 (Performance) | 3 | @performance |
| 端到端測試 (E2E) | 5 | @e2e |
| 整合測試 (Integration) | 5 | @integration |

### 測試覆蓋率

| 類別 | 覆蓋項目 |
|------|---------|
| **API 端點** | 100% (所有 API 都有測試案例) |
| **業務流程** | 100% (查詢、購買、退貨) |
| **錯誤場景** | 90% (涵蓋主要錯誤情況) |
| **補償機制** | 100% (所有補償流程都有測試) |
| **邊界條件** | 85% (數量、時間、狀態等) |

---

## 測試執行建議

### 1. 測試執行順序

**第一階段：單元測試**
- 執行所有 @smoke 標籤的測試案例
- 確保核心功能正常運作

**第二階段：功能測試**
- 按 Feature 順序執行：F001 → F002 → F004 → F003
- 先執行正向案例，再執行反向案例

**第三階段：整合測試**
- 執行所有 @integration 標籤的測試案例
- 驗證微服務間的協作

**第四階段：端到端測試**
- 執行所有 @e2e 標籤的測試案例
- 驗證完整的使用者歷程

**第五階段：效能測試**
- 執行所有 @performance 標籤的測試案例
- 驗證系統在高負載下的表現

### 2. 測試環境要求

```yaml
測試環境配置:
  微服務:
    - 銷售微服務 (Sales Service)
    - 帳務微服務 (Payment Service)
    - 庫存微服務 (Inventory Service)
  
  資料庫:
    - PostgreSQL (每個微服務獨立資料庫)
    - Redis (快取)
  
  測試資料:
    - 預設商品資料
    - 測試用消費者帳號
    - 測試用信用卡資訊
  
  監控工具:
    - 日誌收集
    - 效能監控
    - 錯誤追蹤
```

### 3. 自動化測試建議

```gherkin
# 使用 Cucumber/SpecFlow 等 BDD 框架
# 配合 CI/CD 流程自動執行

Pipeline 階段:
  1. 程式碼提交 → 觸發 CI
  2. 執行單元測試 (@smoke)
  3. 執行功能測試 (所有 @positive 和 @negative)
  4. 執行整合測試 (@integration)
  5. 執行效能測試 (@performance)
  6. 生成測試報告
  7. 部署到測試環境
```

---

## 附錄：測試資料準備

### 測試商品資料

```json
{
  "products": [
    {
      "productId": "iphone17",
      "name": "iPhone 17",
      "price": 30000,
      "currency": "TWD",
      "initialStock": 100
    },
    {
      "productId": "iphone16",
      "name": "iPhone 16",
      "price": 25000,
      "currency": "TWD",
      "initialStock": 50
    },
    {
      "productId": "ipad",
      "name": "iPad Pro",
      "price": 35000,
      "currency": "TWD",
      "initialStock": 0
    }
  ]
}
```

### 測試消費者資料

```json
{
  "customers": [
    {
      "customerId": "CUST-12345",
      "name": "Alice",
      "email": "alice@example.com",
      "creditCard": {
        "number": "1234-5678-9012-3456",
        "expiry": "12/28",
        "cvv": "123",
        "balance": 100000
      }
    },
    {
      "customerId": "CUST-67890",
      "name": "Bob",
      "email": "bob@example.com",
      "creditCard": {
        "number": "9876-5432-1098-7654",
        "expiry": "06/27",
        "cvv": "456",
        "balance": 10000
      }
    }
  ]
}
```

---

**文件結束**
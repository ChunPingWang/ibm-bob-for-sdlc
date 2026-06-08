# 產品銷售應用系統 - 技術規格文件 (TECH.md)

## 文件資訊
- **版本**: 1.0
- **日期**: 2026-06-06
- **作者**: Bob
- **狀態**: Draft

---

## 目錄
1. [技術堆疊概覽](#技術堆疊概覽)
2. [專案結構設計](#專案結構設計)
3. [架構設計](#架構設計)
4. [領域驅動設計 (DDD)](#領域驅動設計-ddd)
5. [六角形架構實作](#六角形架構實作)
6. [SAGA Pattern 實作](#saga-pattern-實作)
7. [測試策略](#測試策略)
8. [資料庫設計](#資料庫設計)
9. [API 設計規範](#api-設計規範)
10. [安全性設計](#安全性設計)
11. [監控與日誌](#監控與日誌)
12. [部署架構](#部署架構)
13. [開發工作流程](#開發工作流程)

---

## 技術堆疊概覽

### 核心技術
| 技術 | 版本 | 用途 |
|------|------|------|
| Java | 23 | 主要開發語言 |
| Spring Boot | 4.x | 微服務框架 |
| Spring Cloud | 2024.x | 微服務治理 |
| Apache Camel | 4.x | SAGA 編排與整合 |
| PostgreSQL | 16.x | 關聯式資料庫 |
| Gradle | 8.x | 建構工具 |

### 測試框架
| 技術 | 版本 | 用途 |
|------|------|------|
| JUnit 5 | 5.10.x | 單元測試框架 |
| Testcontainers | 1.19.x | 整合測試容器化 |
| Spring Cloud Contract | 4.x | 契約測試 |
| Mockito | 5.x | Mock 框架 |
| AssertJ | 3.x | 斷言庫 |
| REST Assured | 5.x | REST API 測試 |
| Cucumber | 7.x | BDD 測試框架 |

### 基礎設施
| 技術 | 版本 | 用途 |
|------|------|------|
| Docker | 24.x | 容器化 |
| Docker Compose | 2.x | 本地開發環境 |
| Liquibase | 4.x | 資料庫版本控制 |
| Redis | 7.x | 快取與分散式鎖 |
| Prometheus | 2.x | 監控指標收集 |
| Grafana | 10.x | 監控視覺化 |
| ELK Stack | 8.x | 日誌收集與分析 |

---

## 專案結構設計

### Mono Repo 結構

採用 **Gradle 多子模組（Multi-project）** 架構：

```
ibm-bob/
├── settings.gradle.kts                 # Gradle 設定
├── build.gradle.kts                    # 根專案建構腳本
├── gradle.properties                   # Gradle 屬性
├── docker-compose.yml                  # 本地開發環境
├── README.md
├── BRD.md
├── TECH.md
├── Testcase.md
│
├── buildSrc/                           # 共用建構邏輯
│   └── src/main/kotlin/
│       ├── Dependencies.kt             # 依賴版本管理
│       └── Plugins.kt                  # 插件配置
│
├── shared/                             # 共用模組（Shared Kernel）
│   ├── shared-domain/                  # 共用領域模型
│   │   └── src/main/java/
│   │       └── com/ibm/shared/domain/
│   │           ├── Money.java          # 金額值物件
│   │           ├── ProductId.java      # 商品 ID 值物件
│   │           ├── OrderId.java        # 訂單 ID 值物件
│   │           └── CustomerId.java     # 客戶 ID 值物件
│   │
│   ├── shared-events/                  # 共用事件定義
│   │   └── src/main/java/
│   │       └── com/ibm/shared/events/
│   │           ├── OrderCreatedEvent.java
│   │           ├── PaymentCompletedEvent.java
│   │           └── InventoryDeductedEvent.java
│   │
│   └── shared-utils/                   # 共用工具類
│       └── src/main/java/
│           └── com/ibm/shared/utils/
│               ├── DateTimeUtils.java
│               └── ValidationUtils.java
│
├── services/                           # 微服務模組
│   ├── sales-service/                  # 銷售微服務
│   │   ├── build.gradle.kts
│   │   └── src/
│   │       ├── main/
│   │       │   ├── java/com/ibm/sales/
│   │       │   │   ├── SalesServiceApplication.java
│   │       │   │   ├── domain/         # 領域層
│   │       │   │   │   ├── model/      # 領域模型
│   │       │   │   │   ├── service/    # 領域服務
│   │       │   │   │   └── repository/ # 倉儲介面（Port）
│   │       │   │   │
│   │       │   │   ├── application/    # 應用層
│   │       │   │   │   ├── usecase/    # 用例
│   │       │   │   │   ├── dto/        # 資料傳輸物件
│   │       │   │   │   └── saga/       # SAGA 協調器
│   │       │   │   │
│   │       │   │   └── infrastructure/ # 基礎設施層
│   │       │   │       ├── adapter/    # 適配器（Adapter）
│   │       │   │       │   ├── inbound/  # 入站適配器
│   │       │   │       │   └── outbound/ # 出站適配器
│   │       │   │       └── config/     # 配置
│   │       │   │
│   │       │   └── resources/
│   │       │       ├── application.yml
│   │       │       └── db/changelog/
│   │       │
│   │       └── test/
│   │           ├── java/com/ibm/sales/
│   │           │   ├── unit/           # 單元測試
│   │           │   ├── integration/    # 整合測試
│   │           │   └── contract/       # 契約測試
│   │           └── resources/
│   │
│   ├── payment-service/                # 帳務微服務
│   │   └── [類似 sales-service 結構]
│   │
│   └── inventory-service/              # 庫存微服務
│       └── [類似 sales-service 結構]
│
├── saga-orchestrator/                  # SAGA 協調器（獨立模組）
│   ├── build.gradle.kts
│   └── src/main/java/
│       └── com/ibm/saga/
│           ├── orchestrator/
│           ├── compensation/
│           └── routes/
│
└── infrastructure/                     # 基礎設施配置
    ├── docker/
    │   ├── postgres/
    │   ├── redis/
    │   └── monitoring/
    └── k8s/                           # Kubernetes 配置（未來擴展）
```

### Gradle 配置

#### `settings.gradle.kts`
```kotlin
rootProject.name = "ibm-bob"

// 共用模組
include("shared:shared-domain")
include("shared:shared-events")
include("shared:shared-utils")

// 微服務
include("services:sales-service")
include("services:payment-service")
include("services:inventory-service")

// SAGA 協調器
include("saga-orchestrator")
```

#### 根 `build.gradle.kts`
```kotlin
plugins {
    java
    id("org.springframework.boot") version "4.0.0" apply false
    id("io.spring.dependency-management") version "1.1.4" apply false
}

allprojects {
    group = "com.ibm"
    version = "1.0.0-SNAPSHOT"
    
    repositories {
        mavenCentral()
    }
}

subprojects {
    apply(plugin = "java")
    apply(plugin = "io.spring.dependency-management")
    
    java {
        sourceCompatibility = JavaVersion.VERSION_23
        targetCompatibility = JavaVersion.VERSION_23
    }
    
    dependencies {
        testImplementation("org.junit.jupiter:junit-jupiter:5.10.1")
        testImplementation("org.mockito:mockito-core:5.8.0")
        testImplementation("org.assertj:assertj-core:3.24.2")
    }
    
    tasks.test {
        useJUnitPlatform()
    }
}
```

---

## 架構設計

### 整體架構圖

```mermaid
graph TB
    subgraph "Client Layer"
        Client[消費者/API 客戶端]
    end
    
    subgraph "API Gateway Layer"
        Gateway[API Gateway<br/>Spring Cloud Gateway]
    end
    
    subgraph "Microservices Layer"
        Sales[Sales Service<br/>銷售微服務]
        Payment[Payment Service<br/>帳務微服務]
        Inventory[Inventory Service<br/>庫存微服務]
    end
    
    subgraph "SAGA Orchestration Layer"
        Orchestrator[SAGA Orchestrator<br/>Apache Camel]
    end
    
    subgraph "Data Layer"
        SalesDB[(Sales DB<br/>PostgreSQL)]
        PaymentDB[(Payment DB<br/>PostgreSQL)]
        InventoryDB[(Inventory DB<br/>PostgreSQL)]
        Cache[(Redis Cache)]
    end
    
    subgraph "Infrastructure Layer"
        Monitor[Prometheus/Grafana]
        Logging[ELK Stack]
    end
    
    Client --> Gateway
    Gateway --> Sales
    Gateway --> Payment
    Gateway --> Inventory
    
    Sales --> Orchestrator
    Payment --> Orchestrator
    Inventory --> Orchestrator
    
    Sales --> SalesDB
    Payment --> PaymentDB
    Inventory --> InventoryDB
    
    Sales --> Cache
    Payment --> Cache
    Inventory --> Cache
    
    Sales --> Monitor
    Payment --> Monitor
    Inventory --> Monitor
    
    Sales --> Logging
    Payment --> Logging
    Inventory --> Logging
```

---

## 領域驅動設計 (DDD)

### Bounded Context 劃分

#### 1. Sales Context（銷售上下文）
**核心職責**: 訂單管理、商品資訊、購買流程協調

**聚合根 (Aggregate Root)**:
- `Order`: 訂單聚合
- `Product`: 商品聚合

**值物件 (Value Object)**:
- `OrderId`, `ProductId`, `Money`, `OrderStatus`, `Quantity`

**領域服務 (Domain Service)**:
- `OrderService`: 訂單領域服務
- `PricingService`: 定價服務

#### 2. Payment Context（帳務上下文）
**核心職責**: 金額預佔、扣款、退款、交易記錄

**聚合根**:
- `Transaction`: 交易聚合
- `Hold`: 預佔聚合

**值物件**:
- `TransactionId`, `HoldId`, `Money`, `CardInfo`, `TransactionStatus`

#### 3. Inventory Context（庫存上下文）
**核心職責**: 庫存數量管理、扣抵、增加

**聚合根**:
- `Inventory`: 庫存聚合

**值物件**:
- `ProductId`, `Quantity`, `InventoryTransactionType`

### Shared Kernel（共用核心）

```java
// shared-domain 模組
package com.ibm.shared.domain;

public record Money(BigDecimal amount, Currency currency) {
    public Money {
        if (amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Amount cannot be negative");
        }
    }
    
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new IllegalArgumentException("Currency mismatch");
        }
        return new Money(this.amount.add(other.amount), this.currency);
    }
}

public record ProductId(String value) {
    public ProductId {
        if (value == null || value.isBlank()) {
            throw new IllegalArgumentException("ProductId cannot be empty");
        }
    }
}
```

---

## 六角形架構實作

### 架構概念

```
                    ┌─────────────────────┐
                    │   Domain Layer      │
                    │  (Business Logic)   │
                    └──────────┬──────────┘
                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
    ┌───────▼────────┐  ┌──────▼──────┐  ┌──────▼──────┐
    │  Inbound Port  │  │ Domain Port │  │Outbound Port│
    │  (Use Cases)   │  │(Repositories)│  │  (Clients)  │
    └───────┬────────┘  └──────┬──────┘  └──────┬──────┘
            │                  │                  │
    ┌───────▼────────┐  ┌──────▼──────┐  ┌──────▼──────┐
    │Inbound Adapter │  │   Adapter   │  │Outbound     │
    │ (REST/Events)  │  │(Persistence)│  │  Adapter    │
    └────────────────┘  └─────────────┘  └─────────────┘
```

### Port 定義（按業務領域分組）

```java
// domain/service/OrderService.java (Domain Service)
package com.ibm.sales.domain.service;

public interface OrderService {
    Order createOrder(CreateOrderCommand command);
    Order processRefund(RefundCommand command);
    Optional<Order> findById(OrderId orderId);
}

// application/port/PaymentPort.java (Outbound Port)
package com.ibm.sales.application.port;

public interface PaymentPort {
    HoldResult holdAmount(HoldAmountCommand command);
    CaptureResult capturePayment(CapturePaymentCommand command);
    ReleaseResult releaseHold(ReleaseHoldCommand command);
    RefundResult refundPayment(RefundPaymentCommand command);
}
```

---

## SAGA Pattern 實作

### Orchestration-based SAGA 架構

使用 **Apache Camel** 實作中央協調器模式：

```java
// saga-orchestrator/src/main/java/com/ibm/saga/routes/OrderPurchaseSagaRoute.java
package com.ibm.saga.routes;

@Component
public class OrderPurchaseSagaRoute extends RouteBuilder {
    
    @Override
    public void configure() throws Exception {
        
        // SAGA 定義
        from("direct:orderPurchaseSaga")
            .saga()
                .propagation(SagaPropagation.REQUIRES_NEW)
                .option("orderId", header("orderId"))
                .compensation("direct:compensateOrder")
            .to("direct:holdPayment")
            .to("direct:checkInventory")
            .to("direct:capturePayment")
            .to("direct:deductInventory")
            .to("direct:completeOrder");
        
        // Step 1: Hold Payment
        from("direct:holdPayment")
            .saga()
                .compensation("direct:releaseHold")
            .log("Holding payment for order: ${header.orderId}")
            .to("http://payment-service/api/payments/hold")
            .choice()
                .when(simple("${body.success} == false"))
                    .throwException(new PaymentHoldFailedException())
                .otherwise()
                    .setHeader("holdId", simple("${body.holdId}"));
        
        // Compensation: Release Hold
        from("direct:releaseHold")
            .log("Compensating: Releasing hold for order: ${header.orderId}")
            .setBody(simple("{ \"holdId\": \"${header.holdId}\" }"))
            .to("http://payment-service/api/payments/release");
    }
}
```

### SAGA 狀態管理

```java
@Entity
@Table(name = "saga_state")
public class SagaState {
    @Id
    private String sagaId;
    private String orderId;
    
    @Enumerated(EnumType.STRING)
    private SagaStatus status; // STARTED, COMPLETED, COMPENSATING, COMPENSATED, FAILED
    
    private String currentStep;
    private String lastCompletedStep;
    
    @Column(columnDefinition = "jsonb")
    private String context;
    
    private Instant startedAt;
    private Instant completedAt;
    
    @Version
    private Long version; // 樂觀鎖
}
```

---

## 測試策略

### 測試金字塔

```
                    ┌─────────┐
                    │   E2E   │  5%
                    │  Tests  │
                ┌───┴─────────┴───┐
                │   Integration   │  15%
                │      Tests      │
            ┌───┴─────────────────┴───┐
            │    Component Tests      │  30%
        ┌───┴─────────────────────────┴───┐
        │         Unit Tests              │  50%
        └─────────────────────────────────┘
```

### 1. 單元測試 (Unit Tests)

**目標覆蓋率**: 80%+

**測試範圍**:
- 領域模型（Entities, Value Objects）
- 領域服務（Domain Services）
- 用例（Use Cases）

**測試框架**: JUnit 5, Mockito, AssertJ

```java
@DisplayName("Order Domain Model Tests")
class OrderTest {
    
    @Test
    @DisplayName("Should create order with valid data")
    void shouldCreateOrderWithValidData() {
        // Given
        var orderId = new OrderId("ORD-001");
        var customerId = new CustomerId("CUST-001");
        var productId = new ProductId("iphone17");
        var quantity = 2;
        var unitPrice = new Money(new BigDecimal("30000"), Currency.getInstance("TWD"));
        
        // When
        var order = Order.create(orderId, customerId, productId, quantity, unitPrice);
        
        // Then
        assertThat(order.getOrderId()).isEqualTo(orderId);
        assertThat(order.getStatus()).isEqualTo(OrderStatus.PENDING);
        assertThat(order.getTotalAmount().amount())
            .isEqualByComparingTo(new BigDecimal("60000"));
    }
}
```

### 2. 整合測試 (Integration Tests)

**測試範圍**:
- Repository 與資料庫互動
- REST API 端點
- 微服務間通訊

**測試框架**: Testcontainers, Spring Boot Test, REST Assured

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
@ActiveProfiles("test")
public abstract class AbstractIntegrationTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16")
        .withDatabaseName("sales_test")
        .withUsername("test")
        .withPassword("test");
    
    @Container
    static GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine")
        .withExposedPorts(6379);
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.data.redis.host", redis::getHost);
        registry.add("spring.data.redis.port", redis::getFirstMappedPort);
    }
}
```

### 3. 契約測試 (Contract Tests)

**使用 Spring Cloud Contract**:

```groovy
// Provider 端契約定義
Contract.make {
    description "Should hold payment amount successfully"
    
    request {
        method POST()
        url "/api/payments/hold"
        headers {
            contentType(applicationJson())
        }
        body([
            orderId: "ORD-001",
            amount: 60000,
            currency: "TWD"
        ])
    }
    
    response {
        status 201
        headers {
            contentType(applicationJson())
        }
        body([
            holdId: "HOLD-123",
            amount: 60000,
            status: "ACTIVE",
            expiresAt: "2026-06-06T15:05:00Z"
        ])
    }
}
```

### 4. BDD 測試 (Cucumber)

```gherkin
Feature: 商品購買流程
  
  Scenario: 成功購買單一商品
    Given 商品 "iphone17" 的庫存為 100
    When 我購買 1 支 "iphone17"
    Then 系統應該預佔金額 30000 元
    And 系統應該扣款 30000 元
    And 系統應該扣抵庫存 1 支
    And 訂單狀態應該是 "COMPLETED"
    And 商品 "iphone17" 的庫存應該變為 99
```

---

## 資料庫設計

### 資料庫策略

- **每個微服務獨立資料庫**
- **使用 Liquibase 進行版本控制**
- **支援讀寫分離（未來擴展）**

### Sales Service 資料庫

#### Products 表
```sql
CREATE TABLE products (
    product_id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(19, 4) NOT NULL,
    currency VARCHAR(3) NOT NULL DEFAULT 'TWD',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_products_name ON products(name);
```

#### Orders 表
```sql
CREATE TABLE orders (
    order_id VARCHAR(50) PRIMARY KEY,
    customer_id VARCHAR(50) NOT NULL,
    product_id VARCHAR(50) NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(19, 4) NOT NULL,
    total_amount DECIMAL(19, 4) NOT NULL,
    status VARCHAR(20) NOT NULL,
    payment_hold_id VARCHAR(50),
    transaction_id VARCHAR(50),
    refunded_quantity INTEGER DEFAULT 0,
    refunded_amount DECIMAL(19, 4) DEFAULT 0,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    CONSTRAINT fk_orders_product FOREIGN KEY (product_id) REFERENCES products(product_id)
);

CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at);
```

### Payment Service 資料庫

#### Transactions 表
```sql
CREATE TABLE transactions (
    transaction_id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    type VARCHAR(20) NOT NULL, -- HOLD, CHARGE, RELEASE, REFUND
    amount DECIMAL(19, 4) NOT NULL,
    currency VARCHAR(3) NOT NULL DEFAULT 'TWD',
    status VARCHAR(20) NOT NULL, -- PENDING, SUCCESS, FAILED
    card_number_encrypted VARCHAR(255),
    hold_id VARCHAR(50),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP
);

CREATE INDEX idx_transactions_order ON transactions(order_id);
CREATE INDEX idx_transactions_type ON transactions(type);
CREATE INDEX idx_transactions_status ON transactions(status);
```

#### Holds 表
```sql
CREATE TABLE holds (
    hold_id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,
    amount DECIMAL(19, 4) NOT NULL,
    status VARCHAR(20) NOT NULL, -- ACTIVE, CAPTURED, RELEASED, EXPIRED
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    captured_at TIMESTAMP,
    released_at TIMESTAMP
);

CREATE INDEX idx_holds_order ON holds(order_id);
CREATE INDEX idx_holds_status ON holds(status);
CREATE INDEX idx_holds_expires_at ON holds(expires_at);
```

### Inventory Service 資料庫

#### Inventory 表
```sql
CREATE TABLE inventory (
    product_id VARCHAR(50) PRIMARY KEY,
    quantity INTEGER NOT NULL CHECK (quantity >= 0),
    reserved_quantity INTEGER DEFAULT 0 CHECK (reserved_quantity >= 0),
    available_quantity INTEGER GENERATED ALWAYS AS (quantity - reserved_quantity) STORED,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    version BIGINT NOT NULL DEFAULT 0 -- 樂觀鎖
);

CREATE INDEX idx_inventory_available ON inventory(available_quantity);
```

#### Inventory Transactions 表
```sql
CREATE TABLE inventory_transactions (
    transaction_id VARCHAR(50) PRIMARY KEY,
    product_id VARCHAR(50) NOT NULL,
    order_id VARCHAR(50) NOT NULL,
    type VARCHAR(20) NOT NULL, -- DEDUCT, INCREASE
    quantity INTEGER NOT NULL,
    before_quantity INTEGER NOT NULL,
    after_quantity INTEGER NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_inv_trans_product FOREIGN KEY (product_id) REFERENCES inventory(product_id)
);

CREATE INDEX idx_inv_trans_product ON inventory_transactions(product_id);
CREATE INDEX idx_inv_trans_order ON inventory_transactions(order_id);
CREATE INDEX idx_inv_trans_created_at ON inventory_transactions(created_at);
```

### Liquibase 變更集範例

```xml
<!-- db/changelog/db.changelog-master.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
    xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
    http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-4.20.xsd">

    <include file="db/changelog/v1.0/001-create-products-table.xml"/>
    <include file="db/changelog/v1.0/002-create-orders-table.xml"/>
    <include file="db/changelog/v1.0/003-insert-initial-data.xml"/>
</databaseChangeLog>
```

---

## API 設計規範

### RESTful API 設計原則

1. **使用標準 HTTP 方法**
   - GET: 查詢資源
   - POST: 建立資源
   - PUT: 完整更新資源
   - PATCH: 部分更新資源
   - DELETE: 刪除資源

2. **使用標準 HTTP 狀態碼**
   - 200 OK: 成功
   - 201 Created: 建立成功
   - 400 Bad Request: 請求錯誤
   - 401 Unauthorized: 未授權
   - 404 Not Found: 資源不存在
   - 500 Internal Server Error: 伺服器錯誤

3. **統一錯誤回應格式**

```json
{
  "error": "INSUFFICIENT_STOCK",
  "message": "庫存不足",
  "timestamp": "2026-06-06T15:00:00Z",
  "path": "/api/orders",
  "details": {
    "productId": "iphone17",
    "requestedQuantity": 5,
    "availableQuantity": 2
  }
}
```

### API 版本控制

使用 URL 路徑版本控制：
- `/api/v1/orders`
- `/api/v2/orders`

### API 文件

使用 **OpenAPI 3.0 (Swagger)** 自動生成 API 文件：

```java
@Configuration
public class OpenApiConfig {
    
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
            .info(new Info()
                .title("Sales Service API")
                .version("1.0.0")
                .description("產品銷售應用系統 - 銷售微服務 API")
                .contact(new Contact()
                    .name("IBM Team")
                    .email("team@ibm.com")))
            .servers(List.of(
                new Server().url("http://localhost:8080").description("開發環境"),
                new Server().url("https://api.ibm.com").description("生產環境")
            ));
    }
}
```

---

## 安全性設計

### 1. 認證與授權

**使用 JWT Token**:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/orders/**").hasRole("USER")
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthenticationConverter()))
            );
        
        return http.build();
    }
}
```

### 2. 資料加密

- **傳輸層加密**: TLS 1.3
- **敏感資料加密**: AES-256
- **信用卡資訊**: 符合 PCI DSS 標準

```java
@Component
public class CardEncryptionService {
    
    @Value("${encryption.key}")
    private String encryptionKey;
    
    public String encrypt(String cardNumber) {
        // AES-256 加密實作
        return encryptedCardNumber;
    }
    
    public String decrypt(String encryptedCardNumber) {
        // AES-256 解密實作
        return cardNumber;
    }
}
```

### 3. API 限流

使用 **Redis + Spring Cloud Gateway** 實作限流：

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: sales-service
          uri: lb://sales-service
          predicates:
            - Path=/api/orders/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 10
                redis-rate-limiter.burstCapacity: 20
```

---

## 監控與日誌

### 1. 監控指標 (Prometheus)

```java
@Configuration
public class MetricsConfig {
    
    @Bean
    public MeterRegistryCustomizer<MeterRegistry> metricsCommonTags() {
        return registry -> registry.config()
            .commonTags("application", "sales-service")
            .commonTags("environment", "production");
    }
}

// 自訂指標
@Component
public class OrderMetrics {
    
    private final Counter orderCreatedCounter;
    private final Timer orderProcessingTimer;
    
    public OrderMetrics(MeterRegistry registry) {
        this.orderCreatedCounter = Counter.builder("orders.created")
            .description("Total number of orders created")
            .register(registry);
        
        this.orderProcessingTimer = Timer.builder("orders.processing.time")
            .description("Order processing time")
            .register(registry);
    }
    
    public void recordOrderCreated() {
        orderCreatedCounter.increment();
    }
    
    public void recordProcessingTime(Duration duration) {
        orderProcessingTimer.record(duration);
    }
}
```

### 2. 日誌設計

**使用結構化日誌 (JSON 格式)**:

```java
@Slf4j
@Component
public class OrderService {
    
    public Order createOrder(CreateOrderCommand command) {
        log.info("Creating order", 
            kv("orderId", command.orderId()),
            kv("customerId", command.customerId()),
            kv("productId", command.productId()),
            kv("quantity", command.quantity())
        );
        
        try {
            // 業務邏輯
            var order = processOrder(command);
            
            log.info("Order created successfully",
                kv("orderId", order.getOrderId()),
                kv("status", order.getStatus())
            );
            
            return order;
        } catch (Exception e) {
            log.error("Failed to create order",
                kv("orderId", command.orderId()),
                kv("error", e.getMessage()),
                e
            );
            throw e;
        }
    }
}
```

**Logback 配置**:

```xml
<configuration>
    <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            <includeMdcKeyName>traceId</includeMdcKeyName>
            <includeMdcKeyName>spanId</includeMdcKeyName>
        </encoder>
    </appender>
    
    <root level="INFO">
        <appender-ref ref="JSON"/>
    </root>
</configuration>
```

### 3. 分散式追蹤 (Distributed Tracing)

使用 **Spring Cloud Sleuth + Zipkin**:

```yaml
spring:
  sleuth:
    sampler:
      probability: 1.0
  zipkin:
    base-url: http://zipkin:9411
```

---

## 部署架構

### Docker Compose 配置

```yaml
version: '3.8'

services:
  # 銷售微服務
  sales-service:
    build: ./services/sales-service
    ports:
      - "8081:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev
      SPRING_DATASOURCE_URL: jdbc:postgresql://sales-db:5432/sales
      SPRING_REDIS_HOST: redis
    depends_on:
      - sales-db
      - redis
    networks:
      - app-network

  # 帳務微服務
  payment-service:
    build: ./services/payment-service
    ports:
      - "8082:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev
      SPRING_DATASOURCE_URL: jdbc:postgresql://payment-db:5432/payment
      SPRING_REDIS_HOST: redis
    depends_on:
      - payment-db
      - redis
    networks:
      - app-network

  # 庫存微服務
  inventory-service:
    build: ./services/inventory-service
    ports:
      - "8083:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev
      SPRING_DATASOURCE_URL: jdbc:postgresql://inventory-db:5432/inventory
      SPRING_REDIS_HOST: redis
    depends_on:
      - inventory-db
      - redis
    networks:
      - app-network

  # SAGA 協調器
  saga-orchestrator:
    build: ./saga-orchestrator
    ports:
      - "8084:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev
    depends_on:
      - sales-service
      - payment-service
      - inventory-service
    networks:
      - app-network

  # 資料庫
  sales-db:
    image: postgres:16
    environment:
      POSTGRES_DB: sales
      POSTGRES_USER: sales_user
      POSTGRES_PASSWORD: sales_pass
    volumes:
      - sales-data:/var/lib/postgresql/data
    networks:
      - app-network

  payment-db:
    image: postgres:16
    environment:
      POSTGRES_DB: payment
      POSTGRES_USER: payment_user
      POSTGRES_PASSWORD: payment_pass
    volumes:
      - payment-data:/var/lib/postgresql/data
    networks:
      - app-network

  inventory-db:
    image: postgres:16
    environment:
      POSTGRES_DB: inventory
      POSTGRES_USER: inventory_user
      POSTGRES_PASSWORD: inventory_pass
    volumes:
      - inventory-data:/var/lib/postgresql/data
    networks:
      - app-network

  # Redis
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - app-network

  # Prometheus
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./infrastructure/docker/monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    networks:
      - app-network

  # Grafana
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana-data:/var/lib/grafana
    depends_on:
      - prometheus
    networks:
      - app-network

volumes:
  sales-data:
  payment-data:
  inventory-data:
  prometheus-data:
  grafana-data:

networks:
  app-network:
    driver: bridge
```

---

## 開發工作流程

### 1. 本地開發環境設置

```bash
# 1. Clone 專案
git clone https://github.com/ibm/ibm-bob.git
cd ibm-bob

# 2. 啟動基礎設施
docker-compose up -d postgres redis

# 3. 建構專案
./gradlew clean build

# 4. 執行測試
./gradlew test

# 5. 啟動服務
./gradlew :services:sales-service:bootRun
```

### 2. Git 工作流程

採用 **Git Flow** 分支策略：

```
main (生產環境)
  ├── develop (開發環境)
  │   ├── feature/order-creation
  │   ├── feature/refund-process
  │   └── feature/saga-implementation
  ├── release/v1.0.0
  └── hotfix/critical-bug-fix
```

### 3. CI/CD Pipeline

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [ develop, main ]
  pull_request:
    branches: [ develop, main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up JDK 23
        uses: actions/setup-java@v3
        with:
          java-version: '23'
          distribution: 'temurin'
      
      - name: Build with Gradle
        run: ./gradlew clean build
      
      - name: Run Unit Tests
        run: ./gradlew test
      
      - name: Run Integration Tests
        run: ./gradlew integrationTest
      
      - name: Run Contract Tests
        run: ./gradlew contractTest
      
      - name: Generate Test Report
        run: ./gradlew jacocoTestReport
      
      - name: Upload Coverage to Codecov
        uses: codecov/codecov-action@v3
```

### 4. 程式碼品質檢查

```kotlin
// build.gradle.kts
plugins {
    id("checkstyle")
    id("pmd")
    id("jacoco")
    id("org.sonarqube") version "4.0.0"
}

checkstyle {
    toolVersion = "10.12.0"
    configFile = file("${rootDir}/config/checkstyle/checkstyle.xml")
}

jacoco {
    toolVersion = "0.8.10"
}

tasks.jacocoTestReport {
    reports {
        xml.required.set(true)
        html.required.set(true)
    }
}

sonarqube {
    properties {
        property("sonar.projectKey", "ibm-bob")
        property("sonar.coverage.jacoco.xmlReportPaths", "build/reports/jacoco/test/jacocoTestReport.xml")
    }
}
```

---

## 附錄

### A. SOLID 原則應用

1. **Single Responsibility Principle (SRP)**
   - 每個類別只負責一個職責
   - 領域模型、服務、倉儲各司其職

2. **Open/Closed Principle (OCP)**
   - 使用介面和抽象類別
   - 透過策略模式擴展功能

3. **Liskov Substitution Principle (LSP)**
   - 子類別可以替換父類別
   - 介面實作遵循契約

4. **Interface Segregation Principle (ISP)**
   - 細粒度的介面設計
   - Port 介面專注特定功能

5. **Dependency Inversion Principle (DIP)**
   - 依賴抽象而非具體實作
   - 使用依賴注入

### B. 設計模式應用

| 模式 | 應用場景 | 範例 |
|------|---------|------|
| Factory | 領域物件建立 | `OrderFactory` |
| Strategy | 支付方式選擇 | `PaymentStrategy` |
| Repository | 資料存取抽象 | `OrderRepository` |
| Saga | 分散式事務 | `OrderPurchaseSaga` |
| Adapter | 外部系統整合 | `PaymentServiceClient` |
| Observer | 領域事件發布 | `DomainEventPublisher` |

### C. 效能優化建議

1. **資料庫優化**
   - 適當的索引設計
   - 連線池配置
   - 查詢優化

2. **快取策略**
   - Redis 快取熱門商品
   - 本地快取配置
   - 快取失效策略

3. **非同步處理**
   - 使用訊息佇列
   - 非同步事件處理
   - 批次處理

### D. 參考資料

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Apache Camel Documentation](https://camel.apache.org/)
- [Domain-Driven Design by Eric Evans](https://www.domainlanguage.com/ddd/)
- [Microservices Patterns by Chris Richardson](https://microservices.io/)
- [Building Microservices by Sam Newman](https://samnewman.io/books/building_microservices/)

---

**文件結束**

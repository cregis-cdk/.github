<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cregis-cdk/.github/main/assets/logo-horizontal-white.svg">
    <img src="https://raw.githubusercontent.com/cregis-cdk/.github/main/assets/logo-horizontal.svg" width="360" alt="Cregis CDK">
  </picture>
</p>

<p align="center">
  <a href="https://cregis-cdk.github.io"><strong>官网主页</strong></a> ·
  简体中文 ·
  <a href="./README.en.md">English</a>
</p>

# Cregis Custody Dev Kit

**Cregis Custody Dev Kit** 是 Cregis Custody（银行级加密资产托管开放平台）的**官方开发工具管理组织** —— 提供 Java、Node.js、WebKit、Go、PHP、Rust、Python、Ruby 官方 SDK，覆盖 OAuth 授权、财务单元（Treasury Unit）、地址管理、出金/归集、审批与回调验签，供机构与企业系统快速接入开放平台网关。

欢迎使用！我们希望接入托管的过程尽可能清晰、安心：同一套签名规范、同一套错误模型、同步更新的中英文文档，无论你选择哪种语言，都能从容完成从授权到出金归集的每一步。

## 三种业务场景接入说明

根据你在 Custody 侧的企业身份与客户关系，选择对应场景；三种场景使用同一套 SDK、签名规范与回调验签。

### 场景一 · 目标企业授权开发者代操作

目标企业已在 Custody 有企业身份，由目标企业授权你的应用代其操作金库。

1. 创建应用并保存 `appId` / `appSecret`（仅在服务端使用）。
2. 调用 `oauth/authorizeUrl` 获取授权地址，由目标企业在授权页完成授权。
3. 保存授权页返回的 `authorizationId`，以它调用财务单元、地址、出金等业务接口。
4. 金库运行环境由目标企业决定；回调使用 SDK 内置 HMAC-SHA256 验签。

### 场景二 · 开发者自有企业，创建财务单元供目标客户使用

你的企业已在 Custody 开户，为目标客户提供金库能力，客户无需在 Custody 有企业身份。

1. 开发者企业创建应用并保存 `appId` / `appSecret`。
2. 调用 `oauth/authorizeUrl`，由开发者企业授权自己的应用，保存返回的 `authorizationId`。
3. 使用 `authorizationId` 调用 `treasury/create`（或 `treasury/create-custom`）创建财务单元并生成地址，直接提供给目标客户使用。
4. 金库运行环境由开发者企业决定；出金、归集、审批与回调验签按标准流程使用。

### 场景三 · 开发者自有企业，代目标客户创建企业

你的企业已在 Custody 开户，需要由平台代目标客户创建其名下企业、金库与项目。

1. 宿主企业（开发者自己的企业）创建应用并完成授权，获取 `authorizationId`。
2. 调用 `merchant/register`（携带宿主企业授权得到的 `authorizationId`）代客户创建企业与金库，返回 `ecode` / `authorizedId`。
3. 使用返回的 `authorizedId` 为客户企业创建财务单元、地址并发起业务调用。
4. 客户企业的金库运行环境由宿主企业的授权自动确定，无需传入环境参数；回调验签同标准流程。

### 金库运行环境（TEE）

- **DEDICATED 独立 TEE**：在 Custody 平台直接创建的企业，拥有独立 TEE 环境。
- **SHARED 共享 TEE**：通过三方平台接口（`merchant/register`）创建的企业，按授权共享：
  - **公共安全域**：没有独立的 DEDICATED 企业提供 TEE 环境时，共享平台公共 TEE 安全环境；
  - **私有安全域**：业务服务商（开发者）注册了 DEDICATED 企业时，为其商户代建的企业共享该独立 TEE。

## SDK 一览

| SDK | 仓库 | 安装 | 适用场景 |
|-----|------|------|---------|
| **Java** | [cregis-cdk/openplatform-java](https://github.com/cregis-cdk/openplatform-java) | Maven Central `io.github.cregis-cdk:openplatform-sdk` · JitPack | 服务端接入（JDK 21） |
| **Node.js** | [cregis-cdk/openplatform-node](https://github.com/cregis-cdk/openplatform-node) | `npm install @cregis-cdk/openplatform-node` | 服务端接入（Node.js ≥ 18） |
| **WebKit** | [cregis-cdk/openplatform-webkit](https://github.com/cregis-cdk/openplatform-webkit) | `npm install @cregis-cdk/openplatform-webkit` | 浏览器内嵌 OAuth 授权页 |
| **Go** | [cregis-cdk/openplatform-go](https://github.com/cregis-cdk/openplatform-go) | `go get github.com/cregis-cdk/openplatform-go` | 服务端接入（Go 1.21+） |
| **PHP** | [cregis-cdk/openplatform-php](https://github.com/cregis-cdk/openplatform-php) | `composer require cregis-cdk/openplatform-php` | 服务端接入（PHP ≥ 8.1） |
| **Rust** | [cregis-cdk/openplatform-rust](https://github.com/cregis-cdk/openplatform-rust) | `openplatform-sdk = "0.1.0"`（cargo） | 服务端接入（Rust 2021） |
| **Python** | [cregis-cdk/openplatform-python](https://github.com/cregis-cdk/openplatform-python) | `pip install cregis-cdk-openplatform` | 服务端接入（Python ≥ 3.9） |
| **Ruby** | [cregis-cdk/openplatform-ruby](https://github.com/cregis-cdk/openplatform-ruby) | `gem install cregis-cdk-openplatform` | 服务端接入（Ruby ≥ 2.6） |

## 快速安装

### Java

```xml
<dependency>
  <groupId>io.github.cregis-cdk</groupId>
  <artifactId>openplatform-sdk</artifactId>
  <version>2.0.2</version>
</dependency>
```

版本以 [Maven Central](https://central.sonatype.com/artifact/io.github.cregis-cdk/openplatform-sdk) 为准；也可通过 JitPack 按 tag 构建：
`com.github.cregis-cdk:openplatform-java:<tag>`（如 `java-sdk-v2.0.2`）。

### Node.js

```bash
npm install @cregis-cdk/openplatform-node
```

```typescript
import { CregisCdkClient } from '@cregis-cdk/openplatform-node';

const sdk = new CregisCdkClient({
  baseUrl: 'https://custody-sit.cregis.ae/openplatform',
  appId: 'your-app-id',
  appSecret: 'your-app-secret',
});
```

### WebKit

```bash
npm install @cregis-cdk/openplatform-webkit
```

```typescript
import { CregisCdkWebKit } from '@cregis-cdk/openplatform-webkit';
```

### Go

```go
client, err := openplatform.NewCregisCdkClient(openplatform.Config{
    BaseURL:   "https://custody-sit.cregis.ae/openplatform",
    AppID:     "your-app-id",
    AppSecret: "your-app-secret",
})
```

### PHP

```php
$sdk = new CregisCdkClient(new Config(
    baseUrl: 'https://custody-sit.cregis.ae/openplatform',
    appId: 'your-app-id',
    appSecret: 'your-app-secret',
));
```

### Rust

```rust
let config = SdkConfig::builder()
    .base_url("https://custody-sit.cregis.ae/openplatform")
    .app_id("your-app-id")
    .app_secret("your-app-secret")
    .build()?;
let client = CregisCdkClient::new(config)?;
```

### Python

```python
from cregis_kit_openplatform import CregisCdkClient

sdk = CregisCdkClient(
    base_url="https://custody-sit.cregis.ae/openplatform",
    app_id="your-app-id",
    app_secret="your-app-secret",
)
```

### Ruby

```ruby
require 'cregis_kit_openplatform'

client = CregisKit::OpenPlatform::Client.new(
  base_url: 'https://custody-sit.cregis.ae/openplatform',
  app_id: 'your-app-id',
  app_secret: 'your-app-secret'
)
```

## 安全与安心

- **官方维护**：由 Cregis Custody 团队维护，与开放平台网关同步演进。
- **自动签名与防重放**：Basic / Resource 签名由 SDK 自动完成（参数递归排序与网关一致），时间戳 + 随机 nonce 防重放。
- **最小权限**：授权页按标准 Scope 勾选，网关逐接口校验权限（40310 表示授权范围不足）。
- **回调验签**：内置 HMAC-SHA256 验签与时间窗校验，帮助拦截伪造与篡改。
- **密钥只留在服务端**：`appSecret` 仅保存在后端；浏览器端使用 WebKit 授权页，无需接触密钥。
- **环境隔离**：SIT 沙箱（`https://custody-sit.cregis.ae/openplatform`）、Keyfort 沙箱（`https://custody.cregis.ae/openplatform`）与 Keyfort 生产（`https://keyfort.cregis.com/openplatform`）分离，先联调、再验收、后上线。
- **可追踪的错误**：统一错误模型保留业务码与 `traceId`，便于快速定位与沟通。

## 覆盖能力

- **OAuth 授权**：获取授权地址、授权记录，授权页 / WebKit 返回 `authorizationId`
- **财务单元**：Treasury Unit、账户与地址查询、链上余额
- **资金操作**：出金 / 归集 / 审批与任务查询
- **回调验签**：HMAC-SHA256 回调签名校验
- **统一错误模型**：保留网关业务码与 `traceId`

## 链接

- Maven Central：<https://central.sonatype.com/artifact/io.github.cregis-cdk/openplatform-sdk>
- npm：<https://www.npmjs.com/package/@cregis-cdk/openplatform-node> · <https://www.npmjs.com/package/@cregis-cdk/openplatform-webkit>
- JitPack：<https://jitpack.io/#cregis-cdk/openplatform-java>
- 各 SDK 的完整 API Reference、认证与签名说明见各自仓库的 `README.md`（English: `README.en.md`）

---

<sub>© Cregis · 详细接口与签名规范以各 SDK 仓库文档为准。</sub>

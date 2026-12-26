<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cregis-cdk/.github/main/assets/logo-horizontal-white.svg">
    <img src="https://raw.githubusercontent.com/cregis-cdk/.github/main/assets/logo-horizontal.svg" width="360" alt="Cregis CDK">
  </picture>
</p>

<p align="center">
  <a href="https://cregis-cdk.github.io"><strong>官网 / Website</strong></a> ·
  <a href="#zh">简体中文</a> ·
  <a href="#en">English</a>
</p>

<a id="zh"></a>

# Cregis Custody Dev Kit

官网主页：<https://cregis-cdk.github.io> · English: [English](#en)

**Cregis Custody Dev Kit** 是 Cregis Custody（银行级加密资产托管开放平台）的**官方开发工具管理组织** —— 提供 Java、Node.js、WebKit、Go、PHP、Rust、Python、Ruby 官方 SDK，覆盖 OAuth 授权、财务单元（Treasury Unit）、地址管理、出金/归集、审批与回调验签，供机构与企业系统快速接入开放平台网关。

欢迎使用！我们希望接入托管的过程尽可能清晰、安心：同一套签名规范、同一套错误模型、同步更新的中英文文档，无论你选择哪种语言，都能从容完成从授权到出金归集的每一步。

## 三步接入

1. **创建应用**：在开发者平台创建应用，拿到 `appId` / `appSecret`（`appSecret` 只保存在你的服务端）。
2. **获取授权**：调用 `oauth/authorizeUrl` 生成授权地址，用户完成授权后把返回的 `authorizationId` 交给后端保存。
3. **调用业务接口**：用 `authorizationId` 查询财务单元 / 地址、发起出金与审批；回调事件使用 SDK 内置验签。

> 更多说明与示例见官网 <https://cregis-cdk.github.io> 与各 SDK 仓库的 `README.md`（English: `README.en.md`）。

## 三种接入模式与金库环境

先确认接入模式，再决定用哪个企业身份发起授权。**金库运行环境（TEE）随创建方式与授权主体确定**：

| 接入模式 | 授权与调用 | 金库环境由谁决定 |
|---------|-----------|----------------|
| 1. 目标企业授权开发者代操作 | 目标企业完成授权页授权，开发者用 `authorizationId` 代目标企业操作 | **目标企业** |
| 2. 开发者自有企业，创建财务单元供目标客户使用 | 开发者企业授权自己的应用，再创建财务单元给目标客户使用 | **开发者企业**（DEDICATED 企业使用独立 TEE） |
| 3. 开发者自有企业，代目标客户创建企业 | 宿主企业先完成授权，再调用 `merchant/register` 代建客户企业、金库与项目 | **宿主企业授权决定共享范围** |

- 通过 **Custody 平台直接创建**的企业是 **DEDICATED 企业**，拥有独立 TEE 环境。
- 通过**三方平台接口**（`merchant/register`）创建的企业都是 **SHARED 共享 TEE 类型**：
  - **公共安全域**：没有独立的 DEDICATED 企业提供 TEE 环境时，共享平台公共 TEE 安全环境。
  - **私有安全域**：业务服务商（开发者）在 Custody 注册了 DEDICATED 企业时，其为商户代建的企业共享该独立 TEE。
- 模式 3 的 `belongToResourceKey` 由网关按授权记录 / 应用绑定自动注入，调用方不能自行指定 `envMode` / `hostEcode`（网关会剥离这两个字段）。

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
  <version>1.2.9</version>
</dependency>
```

版本以 [Maven Central](https://central.sonatype.com/artifact/io.github.cregis-cdk/openplatform-sdk) 为准；也可通过 JitPack 按 tag 构建：
`com.github.cregis-cdk:openplatform-java:<tag>`（如 `java-sdk-v1.2.9`）。

### Node.js

```bash
npm install @cregis-cdk/openplatform-node
```

```typescript
import { CregisSDK } from '@cregis-cdk/openplatform-node';

const sdk = new CregisSDK({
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
import { CregisWebSDK } from '@cregis-cdk/openplatform-webkit';
```

### Go

```go
client, err := openplatform.NewClient(openplatform.Config{
    BaseURL:   "https://custody-sit.cregis.ae/openplatform",
    AppID:     "your-app-id",
    AppSecret: "your-app-secret",
})
```

### PHP

```php
$sdk = new CregisSDK(new Config(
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
let client = CregisClient::new(config)?;
```

### Python

```python
from cregis_kit_openplatform import CregisSDK

sdk = CregisSDK(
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

<a id="en"></a>

# Cregis Custody Dev Kit (English)

Website: <https://cregis-cdk.github.io> · 简体中文: [简体中文](#zh)

**Cregis Custody Dev Kit** is the **official developer tools organization** of Cregis Custody (bank-grade crypto custody open platform). It provides the official Java, Node.js, WebKit, Go, PHP, Rust, Python and Ruby SDKs covering OAuth authorization, Treasury Units, address management, payouts/pooling, approvals and callback verification, so institutions and enterprises can integrate with the open platform gateway quickly.

Welcome! We want custody integration to be as clear and reassuring as possible: one signing spec, one error model and synchronised Chinese/English documentation — whichever language you choose, you can comfortably complete every step from authorization to payouts and pooling.

## Three-step integration

1. **Create an app**: create an app on the developer platform to get `appId` / `appSecret` (keep `appSecret` on your server).
2. **Get authorization**: call `oauth/authorizeUrl` to generate the authorization URL; after the user approves, store the returned `authorizationId` on your backend.
3. **Call business APIs**: use `authorizationId` to query treasury units / addresses and initiate payouts and approvals; verify callbacks with the SDK's built-in helpers.

> For more details and examples, see the website <https://cregis-cdk.github.io> and each SDK repository's `README.md` / `README.en.md`.

## Three access modes and vault environment

Choose your access mode first, then decide which enterprise identity authorizes the app. **The vault runtime environment (TEE) depends on how the enterprise is created and who authorizes it**:

| Access mode | Authorization & calls | Who decides the vault environment |
|-------------|----------------------|-----------------------------------|
| 1. Target enterprise authorizes your app | The target enterprise approves the authorization page; your app acts on its behalf with `authorizationId` | **Target enterprise** |
| 2. Your own enterprise creates treasury units for customers | Your enterprise authorizes its own app, then creates treasury units for customers | **Developer enterprise** (DEDICATED enterprises use their own TEE) |
| 3. Your own enterprise onboards customer enterprises | The host enterprise authorizes first, then calls `merchant/register` to create the customer enterprise, vault and project | **Sharing scope decided by the host enterprise authorization** |

- Enterprises created **directly on the Custody platform** are **DEDICATED** and own a dedicated TEE environment.
- Enterprises created via **third-party APIs** (`merchant/register`) are all **SHARED TEE**:
  - **Public security domain**: when no dedicated DEDICATED enterprise provides a TEE environment, they share the platform's public TEE security environment.
  - **Private security domain**: when the service provider (developer) has registered a DEDICATED enterprise in Custody, the enterprises it hosts for merchants share that dedicated TEE.
- For mode 3, `belongToResourceKey` is injected by the gateway from the authorization record / app binding; callers cannot set `envMode` / `hostEcode` (the gateway strips both fields).

## SDK overview

| SDK | Repository | Install | Use case |
|-----|------------|---------|----------|
| **Java** | [cregis-cdk/openplatform-java](https://github.com/cregis-cdk/openplatform-java) | Maven Central `io.github.cregis-cdk:openplatform-sdk` · JitPack | Server-side (JDK 21) |
| **Node.js** | [cregis-cdk/openplatform-node](https://github.com/cregis-cdk/openplatform-node) | `npm install @cregis-cdk/openplatform-node` | Server-side (Node.js ≥ 18) |
| **WebKit** | [cregis-cdk/openplatform-webkit](https://github.com/cregis-cdk/openplatform-webkit) | `npm install @cregis-cdk/openplatform-webkit` | Embed the OAuth authorization page in browsers |
| **Go** | [cregis-cdk/openplatform-go](https://github.com/cregis-cdk/openplatform-go) | `go get github.com/cregis-cdk/openplatform-go` | Server-side (Go 1.21+) |
| **PHP** | [cregis-cdk/openplatform-php](https://github.com/cregis-cdk/openplatform-php) | `composer require cregis-cdk/openplatform-php` | Server-side (PHP ≥ 8.1) |
| **Rust** | [cregis-cdk/openplatform-rust](https://github.com/cregis-cdk/openplatform-rust) | `openplatform-sdk = "0.1.0"` (cargo) | Server-side (Rust 2021) |
| **Python** | [cregis-cdk/openplatform-python](https://github.com/cregis-cdk/openplatform-python) | `pip install cregis-cdk-openplatform` | Server-side (Python ≥ 3.9) |
| **Ruby** | [cregis-cdk/openplatform-ruby](https://github.com/cregis-cdk/openplatform-ruby) | `gem install cregis-cdk-openplatform` | Server-side (Ruby ≥ 2.6) |

## Quick install

### Java

```xml
<dependency>
  <groupId>io.github.cregis-cdk</groupId>
  <artifactId>openplatform-sdk</artifactId>
  <version>1.2.9</version>
</dependency>
```

Versions follow [Maven Central](https://central.sonatype.com/artifact/io.github.cregis-cdk/openplatform-sdk); you can also build by tag with JitPack:
`com.github.cregis-cdk:openplatform-java:<tag>` (e.g. `java-sdk-v1.2.9`).

### Node.js

```bash
npm install @cregis-cdk/openplatform-node
```

```typescript
import { CregisSDK } from '@cregis-cdk/openplatform-node';

const sdk = new CregisSDK({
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
import { CregisWebSDK } from '@cregis-cdk/openplatform-webkit';
```

### Go

```go
client, err := openplatform.NewClient(openplatform.Config{
    BaseURL:   "https://custody-sit.cregis.ae/openplatform",
    AppID:     "your-app-id",
    AppSecret: "your-app-secret",
})
```

### PHP

```php
$sdk = new CregisSDK(new Config(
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
let client = CregisClient::new(config)?;
```

### Python

```python
from cregis_kit_openplatform import CregisSDK

sdk = CregisSDK(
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

## Security & peace of mind

- **Officially maintained**: maintained by the Cregis Custody team, evolving together with the open platform gateway.
- **Automatic signing & replay protection**: Basic / Resource signatures are computed by the SDK (recursive key sorting identical to the gateway); timestamps plus random nonces prevent replay.
- **Least privilege**: standard scopes are selected on the authorization page and verified per route by the gateway (40310 means insufficient scope).
- **Callback verification**: built-in HMAC-SHA256 verification with a timestamp window to block forgery and tampering.
- **Secrets stay server-side**: keep `appSecret` on your server only; the browser-side WebKit authorization page never touches secrets.
- **Environment isolation**: SIT sandbox (`https://custody-sit.cregis.ae/openplatform`), Keyfort sandbox (`https://custody.cregis.ae/openplatform`) and Keyfort production (`https://keyfort.cregis.com/openplatform`) are isolated — integrate first, validate next, go live last.
- **Traceable errors**: the unified error model preserves business codes and `traceId` for quick troubleshooting and communication.

## Covered capabilities

- **OAuth authorization**: get authorization URLs and authorization records; the authorization page / WebKit returns `authorizationId`
- **Treasury Units**: Treasury Unit, account and address queries, on-chain balances
- **Fund operations**: payouts / pooling / approvals and task queries
- **Callback verification**: HMAC-SHA256 callback signature verification
- **Unified error model**: preserves gateway business codes and `traceId`

## Links

- Maven Central: <https://central.sonatype.com/artifact/io.github.cregis-cdk/openplatform-sdk>
- npm: <https://www.npmjs.com/package/@cregis-cdk/openplatform-node> · <https://www.npmjs.com/package/@cregis-cdk/openplatform-webkit>
- JitPack: <https://jitpack.io/#cregis-cdk/openplatform-java>
- Full API reference and signing documentation live in each SDK repository's `README.md` / `README.en.md`

---

<sub>© Cregis · Refer to each SDK repository's documentation for detailed API and signing specs.</sub>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cregis-cdk/.github/main/assets/logo-horizontal-white.svg">
    <img src="https://raw.githubusercontent.com/cregis-cdk/.github/main/assets/logo-horizontal.svg" width="360" alt="Cregis CDK">
  </picture>
</p>

<p align="center">
  <a href="https://cregis-cdk.github.io"><strong>Website</strong></a> ·
  <a href="./README.md">简体中文</a> ·
  English
</p>

# Cregis Custody Dev Kit

**Cregis Custody Dev Kit** is the **official developer tools organization** of Cregis Custody (bank-grade crypto custody open platform). It provides the official Java, Node.js, WebKit, Go, PHP, Rust, Python and Ruby SDKs covering OAuth authorization, Treasury Units, address management, payouts/pooling, approvals and callback verification, so institutions and enterprises can integrate with the open platform gateway quickly.

Welcome! We want custody integration to be as clear and reassuring as possible: one signing spec, one error model and synchronised Chinese/English documentation — whichever language you choose, you can comfortably complete every step from authorization to payouts and pooling.

## Three-step integration

1. **Create an app**: create an app on the developer platform to get `appId` / `appSecret` (keep `appSecret` on your server).
2. **Get authorization**: call `oauth/authorizeUrl` to generate the authorization URL; after the user approves, store the returned `authorizationId` on your backend.
3. **Call business APIs**: use `authorizationId` to query treasury units / addresses and initiate payouts and approvals; verify callbacks with the SDK's built-in helpers.

> For more details and examples, see the website <https://cregis-cdk.github.io> and each SDK repository's `README.md` / `README.en.md`.

## Three access modes and vault environment

Choose your access mode first, then decide which enterprise identity authorizes the app:

| Access mode | Authorization & calls | Vault environment |
|-------------|----------------------|-------------------|
| 1. Target enterprise authorizes your app | The target enterprise approves the authorization page; your app acts on its behalf with `authorizationId` | Decided by the target enterprise |
| 2. Your own enterprise creates treasury units for customers | Your enterprise authorizes its own app, then creates treasury units for customers | Decided by the developer enterprise |
| 3. Your own enterprise onboards customer enterprises | The host enterprise authorizes first, then calls `merchant/register` to create the customer enterprise, vault and project | Determined automatically by the host enterprise authorization |

Vault runtime environment (TEE):

- **DEDICATED dedicated TEE**: enterprises created directly on the Custody platform own a dedicated TEE environment.
- **SHARED shared TEE**: enterprises created via third-party APIs (`merchant/register`) share by authorization:
  - **Public security domain**: when no dedicated DEDICATED enterprise provides a TEE environment, they share the platform's public TEE security environment;
  - **Private security domain**: when the service provider (developer) has registered a DEDICATED enterprise, the enterprises it hosts for merchants share that dedicated TEE.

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

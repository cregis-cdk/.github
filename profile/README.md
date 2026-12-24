# Cregis OpenPlatform SDKs

官网主页：<https://cregis-kit.github.io>

Cregis Custody OpenPlatform（银行级加密资产托管开放平台）官方 SDK —— 覆盖 OAuth 授权、财务单元（Treasury Unit）、地址管理、出金/归集、审批与回调验签，供机构与企业系统快速接入开放平台网关。

## SDK 一览

| SDK | 仓库 | 安装 | 适用场景 |
|-----|------|------|---------|
| **Java** | [cregis-kit/openplatform-java](https://github.com/cregis-kit/openplatform-java) | Maven Central `io.github.cregis-kit:openplatform-sdk` · JitPack | 服务端接入（JDK 21） |
| **Node.js** | [cregis-kit/openplatform-node](https://github.com/cregis-kit/openplatform-node) | `npm install @cregis-kit/openplatform-node` | 服务端接入（Node.js ≥ 18） |
| **WebKit** | [cregis-kit/openplatform-webkit](https://github.com/cregis-kit/openplatform-webkit) | `npm install @cregis-kit/openplatform-webkit` | 浏览器内嵌 OAuth 授权页 |

## 快速安装

### Java

```xml
<dependency>
  <groupId>io.github.cregis-kit</groupId>
  <artifactId>openplatform-sdk</artifactId>
  <version>1.2.9</version>
</dependency>
```

版本以 [Maven Central](https://central.sonatype.com/artifact/io.github.cregis-kit/openplatform-sdk) 为准；也可通过 JitPack 按 tag 构建：
`com.github.cregis-kit:openplatform-java:<tag>`（如 `java-sdk-v1.2.9`）。

### Node.js

```bash
npm install @cregis-kit/openplatform-node
```

```typescript
import { CregisSDK } from '@cregis-kit/openplatform-node';

const sdk = new CregisSDK({
  baseUrl: 'https://custody-sit.cregis.ae/openplatform',
  appId: 'your-app-id',
  appSecret: 'your-app-secret',
});
```

### WebKit

```bash
npm install @cregis-kit/openplatform-webkit
```

```typescript
import { CregisWebSDK } from '@cregis-kit/openplatform-webkit';
```

## 覆盖能力

- **OAuth 授权**：获取授权地址、授权记录，授权页 / WebKit 返回 `authorizeId`
- **财务单元**：Treasury Unit、账户与地址查询、链上余额
- **资金操作**：出金 / 归集 / 审批与任务查询
- **回调验签**：HMAC-SHA256 回调签名校验
- **统一错误模型**：保留网关业务码与 `traceId`

## 链接

- Maven Central：<https://central.sonatype.com/artifact/io.github.cregis-kit/openplatform-sdk>
- npm：<https://www.npmjs.com/package/@cregis-kit/openplatform-node> · <https://www.npmjs.com/package/@cregis-kit/openplatform-webkit>
- JitPack：<https://jitpack.io/#cregis-kit/openplatform-java>
- 各 SDK 的完整 API Reference、认证与签名说明见各自仓库的 `README.md`

---

<sub>© Cregis · 详细接口与签名规范以各 SDK 仓库文档为准。</sub>

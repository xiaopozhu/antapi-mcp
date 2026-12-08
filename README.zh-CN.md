# AntAPI MCP 服务

> 托管式 **Streamable HTTP MCP 服务**（`https://api.antapi.dev/mcp`），通过浏览器 OAuth 一次为 AI Agent 接入 16 个生产级工具：覆盖 **WHOIS/RDAP、DNS 与邮件安全体检（SPF/DMARC/DKIM/MTA-STS/BIMI）、SSL/TLS 证书检测、IP/ASN 情报、网页搜索抓取、OCR 与语音（ASR/TTS）**——零本地部署、统一按量美元余额。

[English](./README.md) · [简体中文](./README.zh-CN.md) · [MCP 接入页](https://antapi.dev/zh-CN/mcp) · [完整接入文档](https://antapi.dev/zh-CN/docs/connect/mcp)

---

## 核心特性

- **零本地进程**：远程 Streamable HTTP 端点，无需在本地安装 Node/Python/Docker 或手动维护多套第三方密钥。
- **浏览器 OAuth 2.1 授权**：按项目与细粒度 Scope 授权（同时支持项目 API Key `Authorization: Bearer ak_live_...`）。
- **面向 Agent 的计费与风控护栏**：
  - 发现工具（`tools/list`）**免费**；
  - 验证邮箱注册即赠 **$2.00 永久有效美元体验余额**（无需信用卡、无需月度订阅）；
  - 付费工具强制校验 `idempotency_key` 防止重试重复扣费，失败调用自动释放预留余额；
  - 可在 [AntAPI Console](https://app.antapi.dev) 为每个项目设置月度硬预算上限。

---

## 1 分钟快速接入

- **服务地址**：`https://api.antapi.dev/mcp`
- **传输方式**：`Streamable HTTP`
- **认证方式**：浏览器 OAuth（推荐）或项目 API Key

### Claude Code

```bash
claude mcp add --transport http antapi https://api.antapi.dev/mcp
```

### Cursor / VS Code / Windsurf (`mcp.json`)

```json
{
  "mcpServers": {
    "antapi": {
      "url": "https://api.antapi.dev/mcp"
    }
  }
}
```

### 一句话交给 Agent 自动配置

```text
阅读 https://antapi.dev/zh-CN/docs/connect/mcp，为我当前使用的客户端配置 AntAPI MCP，地址为 https://api.antapi.dev/mcp，使用 Streamable HTTP。请我完成 OAuth 登录和授权，最后列出可用工具以验证连接。不要执行付费任务来检查连接。
```

---

## 16 个已开放工具与公开单价

| 工具 | 能力说明 | 公开单价 | Scope |
| --- | --- | --- | --- |
| `whois_lookup` | 实时 RDAP/WHOIS 注册状态、注册商、到期时间、NS 与质量提示 | `$0.001 / 域名` | `whois:lookup` |
| `whois_tlds` | 查询支持的 TLD 覆盖范围 | **免费** | `whois:tlds` |
| `whois_batch_create` | 创建异步 WHOIS 批量任务（终态仅按成功域名计费） | `$0.001 / 域名` | `whois:batch:create` |
| `whois_batch_status` / `results` / `cancel` | 查批量进度、分页读结果、取消任务 | **免费** | `whois:batch:read` / `cancel` |
| `dns_lookup` | 实时解析 A/AAAA/CNAME/MX/TXT/NS/SOA/CAA 与 DNSSEC AD | `$0.001 / 次` | `dns:lookup` |
| `dns_email_security` | 一键体检 MX/SPF/DMARC/MTA-STS/TLS-RPT/BIMI/DKIM（A–F 评级） | `$0.003 / 次` | `dns:email_security` |
| `ssl_inspect` | 实时 TLS 握手检测证书链、过期天数、SAN、加密套件、OCSP 与 HTTP 头 | `$0.002 / 次` | `ssl:inspect` |
| `ip_lookup` | IPv4/IPv6 或公网域名归属地、BGP ASN、云/CDN/爬虫/Tor 标签与 PTR | `$0.001 / 次` | `ip:lookup` |
| `ip_batch` | 单次同步批量查询最多 100 个去重 IP | `$0.0008 / IP` | `ip:batch` |
| `web_search` / `web_fetch` | 公开网页搜索与干净 Markdown 正文提取 | `$0.005` / `$0.002` | `web:search` / `fetch` |
| `ocr_recognize` | PDF / Word / PPT / 图片文字与富版面提取（最高 100 MiB） | `$0.002 / 页` | `ocr:recognize` |
| `asr_transcribe` / `tts_synthesize` | 短录音转文字与 WAV 语音合成 | `$0.12/小时` · `$0.15/万加权字符` | `asr:transcribe` / `tts:synthesize` |

---

## 先免登录体验 5 个免费在线工具

- [WHOIS 域名查询](https://antapi.dev/zh-CN/tools/whois)
- [DNS 记录查询](https://antapi.dev/zh-CN/tools/dns)
- [域名邮件安全检测](https://antapi.dev/zh-CN/tools/email-security)
- [SSL 证书检测](https://antapi.dev/zh-CN/tools/ssl-checker)
- [IP 与域名归属地 / ASN 查询](https://antapi.dev/zh-CN/tools/ip-lookup)

## 开源许可

MIT

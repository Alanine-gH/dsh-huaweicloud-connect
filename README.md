<div align="center">

<!-- 可选：将自定义图标放到 docs/logo.png 后，把下方 img src 改为 docs/logo.png -->
<img src="https://avatars.githubusercontent.com/u/203503002?v=4" width="120" alt="DSH 华为云连接器 · dsh-huaweicloud-connect" />

# DSH 华为云连接器 · dsh-huaweicloud-connect

**复用本地登录态，将华为云 CodeArts 与 OfficeAce 模型接入 DeepSeek Harness**

通过本地 127.0.0.1 OpenAI 兼容回环 shim 自动完成 APIG 签名与自定义请求头转换。
支持 OfficeAce（21 个模型）与 CodeArts（推荐 CLI 长期 IAM AK/SK 授权，9 个模型端到端实测通过）。

[![Release](https://img.shields.io/github/v/release/Alanine-gH/dsh-huaweicloud-connect?style=flat-square&label=release&color=4C8BF5)](https://github.com/Alanine-gH/dsh-huaweicloud-connect/releases/latest) [![Stars](https://img.shields.io/github/stars/Alanine-gH/dsh-huaweicloud-connect?style=flat-square&logo=github&color=4C8BF5)](https://github.com/Alanine-gH/dsh-huaweicloud-connect/stargazers) [![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](./LICENSE) ![Node.js](https://img.shields.io/badge/Node.js-%3E%3D22.19-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![DSH](https://img.shields.io/badge/DSH-plugin-4C8BF5?style=flat-square) ![provider](https://img.shields.io/badge/provider-HuaweiCloud-FF0000?style=flat-square)

[简介](#简介) · [工作机制](#工作原理) · [授权说明](#codearts-授权说明) · [安装](#快速开始) · [许可](#许可证)

</div>

---

> **隐私与凭据安全**：插件仅复用客户端既有登录态或用户本地环境变量中的 AK/SK，不做额外 OAuth，不读取也不保存用户明文密码；请勿将 `credentials.csv` 提交至任何公开仓库。

> 本插件遵循 **MIT** 开源协议，非华为云官方插件，仅供个人学习与本地开发测试使用。

## 简介

`dsh-huaweicloud-connect` 是面向 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的模型接入插件，用于将 **华为云 CodeArts（码道）** 与 **OfficeAce（果办）** 桌面客户端已登录的模型无缝接入 DSH 工作流：

- **OfficeAce 分组**：直连华为云模型网关（实测 21 个模型，含 DeepSeek-V4 / GLM-5.x / Kimi / Pangu / Qwen）。
- **CodeArts 分组**：直连 `snap-access` 网关，采用 APIG `SDK-HMAC-SHA256` 签名；支持官方 CLI 长期 IAM AK/SK 授权。

## 工作原理

由于两个产品的鉴权并非普通 Bearer Token，插件在本地启动轻量级回环 shim，将私有协议封装为标准 OpenAI 兼容接口：

```text
PiAiAdapter (pi-ai) <-> 127.0.0.1 回环 shim (OpenAI 兼容) <-> 华为云私有 HTTP 网关
```

## CodeArts 授权说明

| 凭据方式 | 是否签 `maas_type: benefit` | 实测结果 |
| :--- | :--- | :--- |
| 客户端临时 STS（约 1 小时） | 是 | `benefit not found` |
| IAM 长期 AK/SK（CLI 授权） | **否** | 正常返回正文，永不过期 |

推荐通过环境变量配置长期 AK/SK（修改后重启 DSH）：

```powershell
$env:CODEARTS_CLI_AK = "<Access Key Id>"
$env:CODEARTS_CLI_SK = "<Secret Access Key>"
```

或将华为云 IAM 控制台导出的 `credentials.csv` 放置于 `~/.dsh/.huaweicloud-connect/credentials.csv`（建议限制 ACL 仅当前用户可读）。

## 快速开始

前置要求：Node.js `>=22.19.0`（或 `>=24.0.0`），DSH 版本满足 `package.json` 的 `engines.dsh` 范围。

```sh
# 通过 DSH 插件命令安装 npm 包
dsh plugin add dsh-huaweicloud-connect
```

发布说明与变更记录见 [RELEASE_NOTES_v0.5.0.md](RELEASE_NOTES_v0.5.0.md) 与 `docs/`。

## 许可证

本项目基于 [MIT](./LICENSE) 协议开源。

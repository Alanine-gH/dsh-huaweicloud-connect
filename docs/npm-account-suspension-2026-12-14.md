# npm 账号临时挂起事件记录（2026-12-14）

## 现象

发布 `dsh-huaweicloud-connect@0.9.0` 时被拒：

```
npm error code E403
npm error 403 Forbidden - PUT https://registry.npmjs.org/dsh-huaweicloud-connect
  Your account has been temporarily suspended due to a recent security-sensitive action.
```

## 诊断（事实）

| 检查项 | 结果 |
|---|---|
| npm 全站状态 | All Systems Operational（非平台故障） |
| `npm whoami` | 正常返回 `alanine`（token 仍可读） |
| 失败面 | 仅发布 `PUT` 被 403，账号级临时挂起 |
| 发布历史 | 9 个版本 / 约 6 周（0.8.3→0.8.5 间隔一个多月），非频率风控 |
| 本地状态 | 0.9.0 已通过本地 tgz 装入 profile，**使用不受影响** |

## 原因分析（推测）

错误文案只说「近期安全敏感操作」，npm 未在错误里给出具体行为。最可能的触发点：

**当天用 GitHub Git Data API 重建提交**（本地 git 代理 `127.0.0.1:33210` 掉线，直连 GitHub 被重置，
于是用 `gh api` 依次 `create blob → create tree → create commit → PATCH refs/heads/master`
重建了提交 `1653aac`）。该操作形式上与常规 `git push` 不同，可能被 GitHub 侧标记为可疑行为；
npm 与 GitHub 同属一家且支持关联登录，风控可能存在联动。

次要嫌疑：0.8.x 系列发布期间反复触发的浏览器认证循环累积了风控分。

> 确切原因需以 npm 的邮件或工单回复为准，本节为推测。

## 已采取的缓解

1. **本机可用**：profile 已装 0.9.0（`dsh plugin add` 本地 tgz，门禁通过，无 incompatible 警告），
   重启 DSH 即生效，不依赖 npm。
2. **npm 之外的完整分发**：`dsh-huaweicloud-connect-0.9.0.tgz`（75.3 KB / 16 文件）已作为
   附件上传到 GitHub Release `v0.9.0`。
3. **工单（已提交）**：见下节。

## 工单（已提交，2026-12-14 21:04 CST）

经 `https://www.npmjs.com/support` 表单提交成功，页面回执：
*"Thanks! Your support request has been sent. Our team will get back to you by email as soon as possible."*

| 表单字段 | 填写内容 |
|---|---|
| How can we help? | **My package publish is blocked or delayed**（5 个选项中唯一对应本场景的一项） |
| Name | `alanine`（登录态自动带出） |
| Email | `kongshuo2006@163.com`（登录态自动带出，即账号注册邮箱，回复会发到这里） |
| Subject | `Publishing blocked: account "alanine" (package: dsh-huaweicloud-connect)` |
| Package | `dsh-huaweicloud-connect` |
| Version | `0.9.0` |
| Reference ID | 留空（未收到相关邮件，无 ID） |
| Package SHA-512 | `sha512-aL2ZMG0dVXOEVL4gdOilhI6oABdHpSat4fF8HrD5kV5MONhCih2e8x7VxS4dObdQrD8wG8V+rG1wdI/VAT6zrA==` |

表单提示 "include the reference ID and SHA-512 from that email so we can locate it faster"，
SHA-512 已填（与 `npm pack` 输出一致），Reference ID 因未收到邮件而留空。

正文主动交代了 GitHub API 重建提交一事，便于对方快速定位触发点。

## 恢复后的操作

```powershell
cd D:\projects\deepseekherness\dsh-huaweicloud-connect
npm publish
```

tarball 内容已验证：16 文件 / 77.1 kB / `package.json` 无 BOM、`JSON.parse` 通过。

## 教训

**不要用 Git Data API 重建提交来绕过 git 代理故障。** 代理恢复后重试 `git push` 即可，
代价是几分钟等待；走 API 重建虽然当时成功，却可能触及账号级风控，代价远大于收益。
若代理确实长期不可用，优先考虑：
- 换 SSH remote（需配置密钥），或
- 配置可用代理后正常 push，或
- 在 GitHub 网页端手工提交（仅改动极小时）

## 关联记录

- 兼容性与版本声明变更见 `RELEASE_NOTES_v0.9.0.md`
- 索引见 `docs/agents_index.md`

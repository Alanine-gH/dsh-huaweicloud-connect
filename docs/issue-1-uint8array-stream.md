# issue #1：Uint8Array 流块被 String() 成字节列表

- 来源：https://github.com/Alanine-gH/dsh-huaweicloud-connect/issues/1
- 报告人：feidky
- 环境：DSH 0.2.1-rc.5 / Electron 44.7 / Node 24.21 / Windows x64 / 插件 0.8.4
- 修复版本：0.8.5

## 现象

选择任意 CodeArts 模型发送消息，每次尝试都报 `Stream ended without finish_reason`
（DSH 侧 TRANSPORT，usage 0 token），重试 5 次全部失败。会话标题生成同样失败。
绕过 shim 直接调 `drivers/codearts.js` 的 `chat()` 一切正常。

## 根因

`lib/shim.js` 的 `ensureDoneFrame.push()` 原实现：

```js
const text = Buffer.isBuffer(chunk) ? chunk.toString("utf8") : String(chunk);
```

undici 的 `fetch` 中，`response.body.getReader().read().value` 是 **Uint8Array**，
不是 Node `Buffer`。`Buffer.isBuffer(Uint8Array)` 为 false，于是落到 `String(chunk)`，
得到 `"100,97,116,97,58,..."` 这样的十进制字节数字串。shim 把它当 SSE 写给 pi-ai，
下游解析不到任何 `data:` 帧，流结束时判定没有 `finish_reason`。

驱动层 `chat()` 的流块来自 `prependChunk()` 原样透传的 `reader.read().value`，
正是 Uint8Array，所以必然命中此路径。

本地复现（`temp/` 下脚本，已清理）：

```
Buffer.isBuffer(u)   = false
String(Uint8Array)   = 100,97,116,97,58,32,123,34,99,104,111,105,99,101,115,34,58,9
Buffer.from().utf8   = data: {"choices":[{"delta":{"content":"你好"}}]}
```

用 git HEAD 里的旧 `shim.js` 跑同一份 Uint8Array 流，输出以 `100,97,116,...` 开头，
`是否 SSE 帧: false`，确认回归用例能抓到该 bug。

## 修复

新增 `decodeChunk(chunk)`，统一处理三种形态：

- `string`：原样透传（测试代码 / 自定义 dispatch 会直接给文本）
- `Buffer`：直接 `toString("utf8")`
- `Uint8Array` / `ArrayBuffer` / 其它 TypedArray：`Buffer.from(chunk).toString("utf8")`

`ensureDoneFrame.push()` 改为调用 `decodeChunk(chunk)`。

未采用报告里的一行写法 `Buffer.from(chunk).toString("utf8")`，原因是它遇到
`string` 块时会把字符串再编码一次（虽然结果通常相同），且没有保留已有语义；
拆成独立函数可兼顾三种形态并便于单测。

## 回归测试

`test/selftest.mjs` 新增两条（原有用例只 yield 字符串，从未覆盖真实形态）：

- `shim：Uint8Array 流块按 UTF-8 解码，不退化成字节数字串`
  断言以 `data: {` 开头、中文 `你好` 完整、识别到 `[DONE]`、不以 `\d+,\d+,\d+` 开头
- `shim：Buffer 流块仍按 UTF-8 解码`
  防止修一个坏两个

## 验证

- 全套自测 155/155 通过（21→23、25、34、33、40）
- 旧版 shim 跑 Uint8Array 流：输出字节数字串、非 SSE 帧（回归有效）
- `package.json` 0.8.5，无 BOM，`JSON.parse` PASS

## 备注

该问题与模型、工具、`max_tokens`、`stream_options` 无关，只取决于运行时
`fetch` 实现返回的流块类型。Node 18 时代常见 Buffer，Node 24 / Electron 44
下为 Uint8Array，所以旧代码在部分环境可正常工作、在另一些环境全量失败。

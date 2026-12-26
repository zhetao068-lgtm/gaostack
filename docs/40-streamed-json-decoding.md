# 一个汉字跨越两个数据块时，请求体怎样解码

稿栈读取 JSON 请求体时会逐块解码 UTF-8。网络数据块的边界可以落在一个汉字的字节序列中间。Worker 使用同一个 `TextDecoder`，并在每次读取数据块时传入 `stream: true`。这样，解码器会保留块尾还未凑齐的字节，等下一块到达再继续。

流结束后，程序再调用一次 `decode()`，然后解析 JSON。这次调用会处理剩下的解码状态。由于解码器配置了 `fatal: true`，非法字节或没有收齐的字符会造成解码错误，读取函数返回 `null`。完整 UTF-8 仍可能组成语法错误的 JSON，这时 `JSON.parse` 会抛出 `SyntaxError`，交给 Worker 的外层错误处理。

## 本地复现

在仓库根目录把示例交给 `node --input-type=module`。示例读取仓库中的实际函数，以固定的数据块边界检查正常解码、坏字节、末尾不完整和 JSON 语法错误四种情况。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const worker = readFileSync('worker.mjs', 'utf8');
const match = worker.match(/^async function requestBody\(request\) \{[\s\S]*?^\}/m);
assert.ok(match);
const requestBody = runInNewContext(match[0] + '\nrequestBody', { TextDecoder, TypeError });
const encode = value => new TextEncoder().encode(value);
const makeRequest = (...chunks) => new Request('https://editor.example.com', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json; charset=utf-8' },
  body: new ReadableStream({
    start(controller) {
      for (const chunk of chunks) controller.enqueue(chunk);
      controller.close();
    },
  }),
  duplex: 'half',
});

const text = '\u7532';
const prefix = '{"body":"';
const bytes = encode(prefix + text + '"}');
const boundary = encode(prefix).length + 1;
const decoded = await requestBody(makeRequest(
  bytes.slice(0, boundary), bytes.slice(boundary),
));
assert.equal(decoded.body, text);
assert.equal(await requestBody(makeRequest(Uint8Array.of(0xff))), null);
assert.equal(await requestBody(makeRequest(bytes.slice(0, boundary))), null);
await assert.rejects(requestBody(makeRequest(encode('{'))), { name: 'SyntaxError' });
```

四种本地断言通过。示例验证的是解码函数在指定分块下的结果。字节上限和超限处理另见[为什么请求体上限要按字节算](04-request-byte-limits.md)。

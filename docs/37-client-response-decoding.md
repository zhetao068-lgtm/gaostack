# 接口返回错误时，编辑器从哪里取得提示

稿栈的浏览器客户端把稿件请求集中在 `web/client.js` 的 `api()` 中。它先读取响应中的 JSON，再判断 HTTP 状态。响应状态成功时，函数把解码结果交给调用方。响应状态失败且 JSON 带有 `error` 时，该字段会成为异常消息。若字段缺失或为空，异常消息为“请求失败”。

解码发生在判断状态之前。如果客户端收到一份 HTML 错误页，JSON 解析会先失败。对由 `guarded()` 包装的操作，界面此时展示的是解析异常的消息。排查这类反馈时，可以在浏览器网络面板同时核对响应状态和实际响应格式。

## 本地复现

在仓库根目录用 `node --input-type=module` 运行以下示例。它调用客户端的实际函数，用合成响应检查四种结果。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const source = readFileSync('web/client.js', 'utf8');
const start = source.indexOf('async function api(');
const end = source.indexOf('function guarded(', start);
assert.ok(start >= 0 && end > start);

let next;
const api = runInNewContext(source.slice(start, end) + '\napi', {
  fetch: async () => next,
});
next = Response.json({ id: 'sample' }, { status: 201 });
assert.equal((await api('articles', 'POST', {})).id, 'sample');
next = Response.json({ error: 'Draft rejected' }, { status: 409 });
await assert.rejects(api('articles'), /Draft rejected/);
next = Response.json({}, { status: 500 });
await assert.rejects(api('articles'), /\u8bf7\u6c42\u5931\u8d25/);
next = new Response('<html>Unavailable</html>', {
  status: 502,
  headers: { 'Content-Type': 'text/html' },
});
await assert.rejects(api('articles'), { name: 'SyntaxError' });
```

本地四组断言通过。最后一组只核对异常类型，解析器报错的具体措辞可能因运行环境而异。

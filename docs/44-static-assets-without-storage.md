# 稿件库不可用时，为什么工作台页面还能打开

稿栈把首页、样式和客户端脚本随 Worker 一起部署。浏览器读取这三个资源时，Worker 在访问验证之后直接返回内置内容。它随后才在稿件 API 的处理分支中检查数据库绑定。这个顺序让页面即使遇到稿件库不可用，也有机会加载界面并展示读取失败的提示。

因此，看到编辑器框架和能读取稿件是两项不同的检查。对于已经通过访问验证的请求，首页、CSS 和客户端脚本可以返回 200，同一环境里的稿件列表接口却会返回 503。页面资源也要通过访问验证。缺少访问凭证时，首页请求就会收到 401。

## 本地复现

在仓库根目录先运行 `node build.mjs`，再把下列示例交给 `node --input-type=module`。它直接调用构建产物中的 Worker，省略数据库绑定，并对照三份源文件核对响应类型和内容。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { handle } from './dist/server/index.js';

const origin = 'https://editor.example.com';
const password = 'fixture_only_0123456789_abcdef_xyz';
const env = { APP_ORIGIN: origin, ACCESS_PASSWORD: password };
const get = (path, authenticated = true) => handle(new Request(origin + path, {
  headers: authenticated ? { Authorization: 'Basic ' + btoa('editor:' + password) } : {},
}), env);
const fixtures = [
  ['/', 'text/html; charset=utf-8', 'web/index.html'],
  ['/style.css', 'text/css; charset=utf-8', 'web/style.css'],
  ['/client.js', 'text/javascript; charset=utf-8', 'web/client.js'],
];

for (const [path, type, source] of fixtures) {
  const response = await get(path);
  assert.equal(response.status, 200);
  assert.equal(response.headers.get('content-type'), type);
  assert.equal(await response.text(), readFileSync(source, 'utf8'));
}
assert.equal((await get('/api/articles')).status, 503);
assert.equal((await get('/', false)).status, 401);
```

五次本地请求均符合预期。实验检查的是无数据库绑定时的 Worker 响应。浏览器实际渲染与线上代理行为需要在对应环境中验证。

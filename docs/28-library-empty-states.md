# 稿件库怎样区分空列表和读取失败

稿件库没有任何可展示的行时，页面需要解释为什么。刚打开工作台时，列表处于 `loading`。初次请求成功后，`refresh` 存下返回的稿件列表并把状态切到 `ready`。如果初次请求失败，启动代码把状态切到 `error` 并重绘列表。

渲染函数先根据搜索词和筛选条件算出应显示的行。没有结果时，它优先展示加载中或读取失败的提示。读取成功后，原始列表为空会提示导入或新建。如果原始列表有稿件但筛选后为零，页面会提示没有符合条件的稿件。这样，读者可以根据提示决定是等待、重新加载，还是调整筛选。

在仓库根目录将以下示例交给 `node --input-type=module`。示例执行公开客户端的实际 `render` 函数，给它传入四种不同的列表状态。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const source = readFileSync('web/client.js', 'utf8');
const start = source.indexOf('function render()');
const end = source.indexOf('function renderRecords()', start);
assert.ok(start >= 0 && end > start);
const rows = [];
const nodes = {
  search: { value: 'missing' }, listCount: {},
  articles: {
    replaceChildren() { rows.length = 0; },
    append(node) { rows.push(node); },
  },
};
const context = {
  $: id => nodes[id], list: [], filter: 'all', loadState: 'loading',
  document: { querySelectorAll: () => [], createElement: () => ({}) },
  renderRecords() {},
};
const render = runInNewContext(source.slice(start, end) + '\nrender', context);
for (const [state, expected] of [
  ['loading', /\u6b63\u5728\u8bfb\u53d6/],
  ['error', /\u6682\u4e0d\u53ef\u7528/],
  ['ready', /\u7a3f\u4ef6\u5e93\u4e3a\u7a7a/],
]) {
  context.loadState = state;
  render();
  assert.equal(rows.length, 1);
  assert.match(rows[0].textContent, expected);
}
context.list = [{ title: 'Example', author: 'Editor', topic: 'Test' }];
render();
assert.match(rows[0].textContent, /\u6ca1\u6709\u7b26\u5408/);
assert.match(nodes.listCount.textContent, /0 \/ 1/);
```

本地四种结果均通过断言。示例直接提供加载状态，覆盖的是界面如何选择提示。真实网络延迟、启动失败后的交互与辅助技术播报需要在浏览器中验证。

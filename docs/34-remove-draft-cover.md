# 移除封面后，什么时候才会保存到稿件库

稿栈把封面和正文一起放进当前编辑表单。点击“移除”时，客户端把内存里的封面值设为空字符串，然后更新配图区。若阅读预览正打开，客户端也会立即重绘预览。因此，同一次操作可以同时清理两处图片。

图片被移除后，配图区会移除预览图的 `src`，隐藏图片并显示“尚未添加配图”。移除按钮随即禁用。这个点击回调只修改当前表单。等编辑者保存，`draft()` 才会把空字符串作为 `image` 提交，覆盖已存稿件的旧封面。若准备发表，需先补上封面并保存，因为发表入口要求稿件带有封面。

在仓库根目录用 `node --input-type=module` 运行下列示例。它执行实际客户端的表单读取、封面同步和移除回调，用模拟节点观察一次点击的效果。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const source = readFileSync('web/client.js', 'utf8');
const line = prefix => {
  const match = source.split('\n').find(value => value.startsWith(prefix));
  assert.ok(match, prefix);
  return match;
};
const start = source.indexOf('function syncCover()');
const end = source.indexOf('function preview(', start);
assert.ok(start >= 0 && end > start);

const nodes = {
  coverPreview: { removeAttribute(name) { delete this[name]; } },
  coverLabel: {}, clearCover: {}, preview: { hidden: false },
  body: { value: 'Example text' },
};
let refreshes = 0;
const context = {
  $: id => nodes[id], fields: ['body'], current: { state: 'draft' },
  cover: 'data:image/png;base64,AA==',
  renderPreview() { refreshes++; },
};
const read = runInNewContext([
  line('const draft ='), source.slice(start, end),
  line("$('clearCover').onclick="), 'syncCover(); draft',
].join('\n'), context);

assert.equal(nodes.coverPreview.src, context.cover);
assert.equal(nodes.clearCover.disabled, false);
nodes.clearCover.onclick();
assert.equal(read().image, '');
assert.equal(read().body, 'Example text');
assert.equal(nodes.coverPreview.src, undefined);
assert.equal(nodes.coverPreview.hidden, true);
assert.equal(nodes.clearCover.disabled, true);
assert.equal(refreshes, 1);
```

本地检查通过，验证了移除后配图区、表单值和阅读预览刷新之间的关系。保存时的数据库更新可通过保存后重新打开测试稿件来检查。

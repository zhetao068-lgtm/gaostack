# 阅读预览如何显示当前编辑内容

稿栈的阅读预览从编辑表单读取内容。标题去除首尾空白，空标题显示“未命名稿件”。作者和摘要也先去除首尾空白，再决定是否隐藏对应区域。预览封面使用当前表单的图片值，清除图片后会移除预览图的 `src`。

正文通过 `textContent` 放进预览节点。输入里的尖括号原样显示，换行和连续空格由 `.preview-copy` 的 `white-space: pre-wrap` 处理。预览因此能反映当前输入中的段落和排版空白。公众号发布时另有转换逻辑，参见[纯文本稿件如何转换成微信图文](06-plain-text-to-wechat.md)。

在仓库根目录把下面的代码交给 `node --input-type=module`。它执行客户端实际的 `renderPreview` 函数，用合成输入核对标题、正文和封面节点的变化。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';
const source = readFileSync('web/client.js', 'utf8');
const start = source.indexOf('function renderPreview(');
const end = source.indexOf('function loadForm(', start);
assert.ok(start >= 0 && end > start);
const nodes = {
  title: { value: '  Example  ' }, author: { value: ' ' },
  summary: { value: ' Summary ' }, body: { value: '<sample>\n\nLine two' },
  previewTitle: {}, previewAuthor: {}, previewSummary: {}, previewBody: {},
  previewCover: { removeAttribute(name) { delete this[name]; } },
};
const context = { $: id => nodes[id], cover: 'data:image/png;base64,AA==' };
const render = runInNewContext(source.slice(start, end) + '\nrenderPreview', context);
render();
assert.equal(nodes.previewTitle.textContent, 'Example');
assert.equal(nodes.previewAuthor.hidden, true);
assert.equal(nodes.previewSummary.textContent, 'Summary');
assert.equal(nodes.previewBody.textContent, nodes.body.value);
assert.equal(nodes.previewCover.src, context.cover);
context.cover = '';
render();
assert.equal(nodes.previewCover.src, undefined);
assert.equal(nodes.previewCover.hidden, true);
```

以上断言已在本地通过。它们验证脚本如何写入节点属性。实际换行、图片解码及不同屏幕宽度下的显示效果需要用浏览器检查。

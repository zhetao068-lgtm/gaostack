# 更改分篇长度后，为什么要重新生成预览

长文拆分窗口把生成预览和另存分稿做成两个动作。打开窗口时，界面清空上次的预览和修订值，并禁用“另存拆分稿”。预览请求成功后，界面显示服务端返回的片段，记录原稿修订值，随后启用另存。

当编辑者更改“每篇约多少字”时，变更回调会清空修订值并禁用另存。此时上一批片段仍显示在窗口里。再次生成预览后，新的片段才会替换旧片段。因此，判断当前预览能否另存时，应以按钮状态为准。这个步骤发生在客户端，服务端在另存时还会单独校对原稿的修订值。两处检查分别对应目标篇幅变化和原稿保存版本变化。

在仓库根目录把下面的代码交给 `node --input-type=module`。示例运行实际的长度选择和预览回调，用模拟页面和 API 验证这条操作顺序。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const source = readFileSync('web/client.js', 'utf8');
const start = source.indexOf("  revision=null;$('splitParts')");
const end = source.indexOf("$('splitSave').onclick=guarded", start);
assert.ok(start >= 0 && end > start);
const rows = [];
const requests = [];
const nodes = {
  splitParts: {
    replaceChildren() { rows.length = 0; },
    append(node) { rows.push(node); },
  },
  splitSize: { value: '800' }, splitPreview: {}, splitSave: {},
  splitDialog: { showModal() {} },
};
const context = {
  $: id => nodes[id], revision: 7, current: { id: 'sample' },
  dirty: () => false, notice() {}, guarded: callback => callback,
  document: {
    createElement: () => ({ append(...children) { this.children = children; } }),
  },
  async api(path, method, input) {
    requests.push(input.target);
    return { parts: ['Part for ' + input.target], revision: 8 };
  },
};
const handlerStart = source.lastIndexOf("$('splitBtn').onclick=", start);
assert.ok(handlerStart >= 0);
nodes.splitBtn = {};
runInNewContext(source.slice(handlerStart, end), context);

nodes.splitBtn.onclick();
assert.equal(nodes.splitSave.disabled, true);
await nodes.splitPreview.onclick();
assert.equal(nodes.splitSave.disabled, false);
assert.equal(context.revision, 8);

nodes.splitSize.value = '1200';
nodes.splitSize.onchange();
assert.equal(nodes.splitSave.disabled, true);
assert.equal(context.revision, null);
assert.equal(rows[0].children[1].textContent, 'Part for 800');

await nodes.splitPreview.onclick();
assert.deepEqual(requests, [800, 1200]);
assert.equal(rows[0].children[1].textContent, 'Part for 1200');
assert.equal(nodes.splitSave.disabled, false);
```

本地断言覆盖预览请求依次完成的路径。快速切换造成的异步交错及真实浏览器交互属于另外的测试场景。

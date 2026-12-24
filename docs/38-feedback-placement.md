# 操作失败时，提示为何出现在不同位置

在稿栈里，从稿件列表打开文章失败，错误提示会留在列表上方。从记录页打开文章失败，提示则出现在记录页。两种操作调用同一个打开函数，提示的位置由各自传给 `guarded()` 的第二个参数决定。

`guarded()` 在开始执行时清除目标区域上次的提示，捕获异常后再把消息交给 `notice()`。未指定目标时，提示写入编辑区。拆分弹窗传入自己的提示区域，所以另存分稿失败时，编辑者可以直接在弹窗里看到原因。

`notice()` 把消息写入节点的 `textContent`，并把错误标记写入 `data-error`。稿件列表和记录页的提示节点只在有文字时显示。这两处在 HTML 中均设有 `role="status"`。下例验证节点状态，实际辅助技术播报需要在浏览器与读屏软件中检查。

## 本地复现

在仓库根目录将以下代码交给 `node --input-type=module`。示例运行客户端的实际提示和异常处理函数，并观察模拟节点。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const source = readFileSync('web/client.js', 'utf8');
const start = source.indexOf('function notice(');
const end = source.indexOf('function date(', start);
assert.ok(start >= 0 && end > start);
const nodes = {
  feedback: { dataset: {}, textContent: 'Unrelated editor notice' },
  scheduleFeedback: { dataset: {}, textContent: 'Old notice', hidden: false },
};
const guarded = runInNewContext(source.slice(start, end) + '\nguarded', {
  $: id => nodes[id], busy: false,
});

await guarded(async () => {
  assert.equal(nodes.scheduleFeedback.hidden, true);
  assert.equal(nodes.scheduleFeedback.textContent, '');
  throw new Error('Record unavailable');
}, 'scheduleFeedback')();
assert.equal(nodes.scheduleFeedback.textContent, 'Record unavailable');
assert.equal(nodes.scheduleFeedback.dataset.error, 'true');
assert.equal(nodes.scheduleFeedback.hidden, false);
assert.equal(nodes.feedback.textContent, 'Unrelated editor notice');

await guarded(async () => {}, 'scheduleFeedback')();
assert.equal(nodes.scheduleFeedback.hidden, true);
assert.equal(nodes.scheduleFeedback.dataset.error, 'false');
```

本地检查通过。记录页错误会显示在指定节点，下一次同区域操作开始时清除，编辑区原有提示在此过程中保留。

# 载入示例后，稿件什么时候进入云端库

空稿件库提供“载入示例”，方便编辑者先看看一篇稿件的表单是什么样。点击后，客户端先调用 `stay()`。当前表单有未保存改动时，用户可以取消切换。允许切换后，客户端初始化空表单，填入示例标题、主题、摘要和正文，再打开编辑区。

示例走的是新稿件的编辑流程。初始化会清除当前稿件编号，示例回调只填表并更新界面。等编辑者按下保存，表单才会发起创建请求。作者仍需由编辑者填写，封面也可以按需要添加。通过这个入口可以先练习编辑和预览，保存是进入稿件库的独立一步。

## 本地复现

在仓库根目录将以下示例交给 `node --input-type=module`。它取出实际的“载入示例”回调，用模拟表单检查取消和继续两种路径。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const source = readFileSync('web/client.js', 'utf8');
const start = source.indexOf("$('sampleBtn').onclick=");
const end = source.indexOf("$('copyBtn').onclick=", start);
assert.ok(start >= 0 && end > start);
const fields = Object.fromEntries(
  ['title', 'topic', 'summary', 'body', 'author'].map(key => [key, { value: 'Existing' }])
);
const button = {};
const steps = [];
let keepEditing = true;
runInNewContext(source.slice(start, end), {
  $: key => key === 'sampleBtn' ? button : fields[key],
  stay: () => keepEditing,
  loadForm() {
    steps.push('initialize');
    for (const field of Object.values(fields)) field.value = '';
  },
  preview: value => steps.push(['preview', value]),
  showView: value => steps.push(['view', value]),
  notice: () => steps.push('notice'),
  api() { throw new Error('Unexpected request'); },
});
button.onclick();
assert.deepEqual(steps, []);
assert.equal(fields.body.value, 'Existing');

keepEditing = false;
button.onclick();
assert.deepEqual(steps, ['initialize', ['preview', false], ['view', 'editor'], 'notice']);
for (const key of ['title', 'topic', 'summary', 'body']) {
  assert.ok(fields[key].value);
  assert.notEqual(fields[key].value, 'Existing');
}
assert.equal(fields.author.value, '');
```

本地断言通过。示例覆盖回调调用顺序和字段变化，初始化由替身模拟。实际创建请求的选择见[复制稿件时，第一次保存会写到哪里](27-copy-as-new-draft.md)。

# 复制稿件时，第一次保存会写到哪里

打开一份允许复制的稿件后，点击复制会读取当前表单中的标题、作者、主题、摘要、正文、来源和封面。若刚改过正文，副本会带上这次修改。程序随后用空表单初始化编辑器，再填回刚读取的内容。

`loadForm()` 在没有传入稿件时将 `current` 设为 `null`。这一步决定了保存请求的去向。有当前稿件编号时，保存使用 `PUT articles/<id>`。副本的首次保存使用 `POST articles`，随后重新读取服务端返回的新编号。复制按钮本身只操作表单。页面对没有打开稿件或已有发表记录的稿件隐藏这个按钮。

在仓库根目录把下面的示例交给 `node --input-type=module`。它提取公开客户端的复制回调及保存函数，模拟表单、初始化和网络接口，观察两次保存发送的数据。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const client = readFileSync('web/client.js', 'utf8');
const copy = client.split('\n').find(line => line.startsWith("$('copyBtn').onclick="));
const start = client.indexOf('async function save()');
const end = client.indexOf('function download()', start);
assert.ok(copy && start >= 0 && end > start);

const nodes = { copyBtn: {}, body: { value: 'Edited text' } };
const requests = [];
const opened = [];
const context = {
  $: id => nodes[id], fields: ['body'],
  cover: 'example-image', current: { id: 'original' },
  draft: () => ({ body: nodes.body.value, image: context.cover }),
  loadForm() {
    context.current = null;
    context.cover = '';
    nodes.body.value = '';
  },
  syncCover() {}, preview() {}, notice() {}, async refresh() {},
  async api(path, method, body) {
    requests.push([path, method, body]);
    return { id: method === 'POST' ? 'new-draft' : 'original' };
  },
  async open(id) { opened.push(id); },
};
const save = runInNewContext(copy + '\n' + client.slice(start, end) + '\nsave', context);
await save();
nodes.copyBtn.onclick();
assert.equal(requests.length, 1);
assert.equal(context.current, null);
await save();
assert.deepEqual(requests, [
  ['articles/original', 'PUT', { body: 'Edited text', image: 'example-image' }],
  ['articles', 'POST', { body: 'Edited text', image: 'example-image' }],
]);
assert.deepEqual(opened, ['original', 'new-draft']);
```

本次示例检查了复制前后的请求选择、封面值和打开的编号。初始化行为由替身模拟，并与 `loadForm` 源码对照。服务端的写库结果需要通过单独的集成测试核对。

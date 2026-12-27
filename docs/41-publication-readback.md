# 发表请求报错后，为什么还要打开原稿

点击发表后，稿栈先校验当前表单和封面，再请编辑者确认。确认后，客户端把已打开稿件的修订值送到发表接口。请求结束时，客户端会重新打开原稿，再刷新列表。

这两次读取放在 `finally` 里。即使发表请求返回错误，客户端也会尝试读回该稿件的最新状态。因为发表经过外部服务，本地记录可能已经写入，而浏览器没能收到正常响应。读回稿件可以让界面显示服务端目前知道的结果。只有发表请求和随后两次读取都完成，回调才显示“发布记录已更新”。

这里还有一个诊断细节。若重新打开稿件本身也失败，列表刷新就不会执行，外层提示收到的是读回失败。判断文章是否已提交时，可先核对稿件的发表记录，再查看公众号后台。

## 本地复现

在仓库根目录用 `node --input-type=module` 执行下面的示例。它运行公开源码里的发表按钮回调，分别模拟拒绝确认、发表请求报错、读回失败和正常完成。网络调用都由替身记录。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const source = readFileSync('web/client.js', 'utf8');
const start = source.indexOf("$('publishBtn').onclick=");
const end = source.indexOf("$('receiptBtn').onclick=", start);
assert.ok(start >= 0 && end > start);

const button = {};
const steps = [];
let confirmPublish = false;
let failWrite = true;
let failRead = false;
runInNewContext(source.slice(start, end), {
  $: () => button,
  guarded: task => task,
  current: { id: 'sample', title: 'Example', updated: 7 },
  dirty: () => false,
  cover: 'fixture-cover',
  confirm: () => confirmPublish,
  notice: () => steps.push('notice'),
  async api(path, method, payload) {
    assert.equal(path, 'articles/sample/publish');
    assert.equal(method, 'POST');
    assert.equal(payload.revision, 7);
    steps.push('submit');
    if (failWrite) throw new Error('submit failed');
  },
  async open(id) {
    assert.equal(id, 'sample');
    steps.push('open');
    if (failRead) throw new Error('read failed');
  },
  async refresh() { steps.push('refresh'); },
});

await button.onclick();
assert.deepEqual(steps, []);

confirmPublish = true;
await assert.rejects(button.onclick(), /submit failed/);
assert.deepEqual(steps.splice(0), ['notice', 'submit', 'open', 'refresh']);

failRead = true;
await assert.rejects(button.onclick(), /read failed/);
assert.deepEqual(steps.splice(0), ['notice', 'submit', 'open']);

failRead = false;
failWrite = false;
await button.onclick();
assert.deepEqual(steps, ['notice', 'submit', 'open', 'refresh', 'notice']);
```

四种情况的本地断言通过。示例核对的是客户端的执行顺序与错误来源，真实发表结果由服务端记录和微信回执确认。

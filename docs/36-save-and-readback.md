# 保存请求成功后，为什么界面还要重新读取稿件

稿栈的保存流程分三步。先向服务端提交表单，再刷新稿件列表，最后用保存响应中的编号重新打开稿件。表单重新加载时会记录新的快照，让后续修改可以与已保存的内容比较。界面在这些步骤都完成后，才显示“已保存到云端”。

如果保存请求成功、列表刷新却失败，流程会在第二步停止，并由界面显示错误。此时最后那条成功提示还没出现，服务端却已经返回了保存成功。新建稿件尤其需要分清这两步。列表可用后先核对是否出现对应稿件，再决定是否再次保存。

在仓库根目录用 `node --input-type=module` 运行以下示例。它提取客户端实际的保存函数，模拟保存成功后列表刷新失败，再比较完整成功的调用顺序。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const source = readFileSync('web/client.js', 'utf8');
const start = source.indexOf('async function save()');
const end = source.indexOf('function download()', start);
assert.ok(start >= 0 && end > start);
const steps = [];
let failRefresh = true;
const context = {
  current: null,
  draft: () => ({ title: 'Example' }),
  async api(path, method, body) {
    steps.push(['write', path, method, body.title]);
    return { id: 'sample' };
  },
  async refresh() {
    steps.push(['refresh']);
    if (failRefresh) throw new Error('list unavailable');
  },
  async open(id) { steps.push(['open', id]); },
  notice() { steps.push(['notice']); },
};
const save = runInNewContext(source.slice(start, end) + '\nsave', context);
await assert.rejects(save(), /list unavailable/);
assert.deepEqual(steps, [
  ['write', 'articles', 'POST', 'Example'], ['refresh'],
]);
steps.length = 0;
failRefresh = false;
await save();
assert.deepEqual(steps, [
  ['write', 'articles', 'POST', 'Example'], ['refresh'],
  ['open', 'sample'], ['notice'],
]);
```

本地示例通过。它检查保存函数如何响应模拟请求结果。数据库是否实际落盘，需要在对应部署环境读取记录确认。

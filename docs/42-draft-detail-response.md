# 打开一篇稿件时，接口怎样附上发表记录

稿栈的详情接口先按工作区和稿件编号查找文章。找到后，服务端从返回对象中移除内部的 `owner` 字段，再把发表记录放进 `article.publication`。所以编辑器用同一次详情请求就能取得正文、封面和发表进度。

发表记录来自单独的查询，包含状态、发表编号、公开地址、提示和更新时间。稿件自身的 `state` 仍保留，两者有各自的用途。例如，稿件状态可以是 `draft`，同时发表记录已经进入 `submitted`。如果数据库接口以 `null` 表示没有发表记录，响应会保留 `publication: null`。稿件本身找不到时则直接返回 404，也不会再查询发表记录。

## 本地复现

在仓库根目录用 `node --input-type=module` 执行以下示例。它用合成数据和数据库替身检查真实 Worker 路由，并记录查询顺序。

```js
import assert from 'node:assert/strict';
import { handle } from './worker.mjs';

const origin = 'https://editor.example.com';
const password = 'fixture_only_0123456789_abcdef_xyz';
const id = '00000000-0000-4000-8000-000000000001';
const row = { id, owner: 'editor', title: 'Example', body: 'Sample', state: 'draft' };
let article = row;
let publication = null;
const reads = [];
const DB = {
  prepare(sql) {
    return { bind: (...args) => ({ first() {
      reads.push(args);
      if (sql.includes('FROM articles')) return article;
      assert.match(sql, /FROM publications/);
      return publication;
    } }) };
  },
};
const open = () => handle(new Request(origin + '/api/articles/' + id, {
  headers: { Authorization: 'Basic ' + btoa('editor:' + password) },
}), { DB, APP_ORIGIN: origin, ACCESS_PASSWORD: password });

let response = await open();
assert.equal(response.status, 200);
let detail = (await response.json()).article;
assert.equal(detail.body, row.body);
assert.equal(Object.hasOwn(detail, 'owner'), false);
assert.equal(detail.publication, null);
assert.deepEqual(reads.splice(0), [['editor', id], [id]]);

publication = { state: 'submitted', publish_id: 'example', updated: 2 };
response = await open();
detail = (await response.json()).article;
assert.equal(detail.state, 'draft');
assert.deepEqual(detail.publication, publication);
assert.deepEqual(reads.splice(0), [['editor', id], [id]]);

article = null;
assert.equal((await open()).status, 404);
assert.deepEqual(reads, [['editor', id]]);
```

本次三个情形的本地断言通过。示例验证详情接口怎样组合数据库结果。发表记录什么时候变成已发表，取决于回执检查流程。参见[查公众号回执时，哪些结果会改变发表状态](30-publication-receipt-outcomes.md)。

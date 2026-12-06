# 长文另存后，每篇分稿带走哪些字段

拆分预览返回正文片段及原稿修订值。确认另存时，稿栈重新计算片段，核对修订值，为每篇新稿分配独立编号，再交给数据库批量写入。

新稿沿用原作者、主题和创作来源。标题末尾追加类似“（1/3）”的篇序，标题过长时为篇序留出空间。摘要从片段中生成，先把连续空白合成一个空格，再截取前 100 个 UTF-16 代码单元。正文直接使用分段结果，所以摘要里的空白整理不会影响正文。新稿的封面字段为空，编辑者可分别配图。插入语句由数据库为新稿设置默认草稿状态。

下面的代码在仓库根目录用 `node --input-type=module` 运行。它调用实际的拆分接口，用内存中的替身捕获批量写入的参数。

```js
import assert from 'node:assert/strict';
import { handle } from './worker.mjs';
const origin = 'https://editor.example.com';
const password = 'fixture_only_0123456789_abcdef_xyz';
const original = {
  title: 'T'.repeat(64), author: 'Editor', topic: 'Test',
  summary: 'Original summary', body: 'Sample sentence!\n\n'.repeat(55),
  source: 'mixed', image: 'fixture cover', updated: 7,
};
let batch;
const DB = {
  prepare(sql) {
    return { bind: (...args) => {
      if (sql.startsWith('SELECT * FROM articles')) return { first: () => original };
      assert.match(sql, /^INSERT INTO articles/);
      return args;
    } };
  },
  batch(statements) { batch = statements; },
};
const request = revision => new Request(
  origin + '/api/articles/00000000-0000-4000-8000-000000000001/split', {
    method: 'POST',
    headers: { Origin: origin, 'Content-Type': 'application/json',
      Authorization: 'Basic ' + btoa('editor:' + password) },
    body: JSON.stringify({ target: 400, mode: 'save', revision }),
  });
const env = { APP_ORIGIN: origin, ACCESS_PASSWORD: password, DB };
assert.equal((await handle(request(6), env)).status, 409);
assert.equal(batch, undefined);
const response = await handle(request(7), env);
assert.equal(response.status, 201);
const { ids } = await response.json();
assert.ok(ids.length > 1);
assert.equal(new Set(ids).size, ids.length);
assert.deepEqual(batch.map(row => row[0]), ids);
assert.equal(batch.map(row => row[6]).join(''), original.body);
for (const [i, row] of batch.entries()) {
  assert.equal(row[2].length, 64);
  assert.ok(row[2].endsWith(`（${i + 1}/${ids.length}）`));
  assert.deepEqual(row.slice(3, 5), [original.author, original.topic]);
  assert.equal(row[5], row[6].trim().replace(/\s+/g, ' ').slice(0, 100));
  assert.deepEqual(row.slice(7, 9), ['mixed', '']);
}
```

本地执行验证了过期预览触发 409、分稿正文可拼回原文，以及继承与重置字段的行为。数据库默认值来自迁移定义。示例只捕获写入参数，生产数据库的事务行为需要另行验证。

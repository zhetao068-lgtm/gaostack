# 取消历史排期时，稿件怎样回到草稿

稿栈关闭了创建新排期的接口，旧数据中仍可能有状态为 `queued` 的稿件。编辑器只对这类稿件显示“取消排期”。操作成功后，页面重新读取列表和当前稿件，让历史排期标签与编辑器都反映数据库里的新状态。

取消请求由 `worker.mjs` 处理。更新语句按工作区、稿件编号和 `queued` 状态定位记录，将状态改为 `draft`，清空 `due`，并刷新 `updated`。正文、作者和封面都沿用原来的值。再次取消同一篇稿件时，状态条件已经不成立，接口返回 409。前端可以重新读取稿件确认它目前处于哪个状态。

在仓库根目录用 `node --input-type=module` 运行以下示例。它用公开迁移建立内存数据库，直接调用取消接口，核对第一次和第二次请求的结果。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { DatabaseSync } from 'node:sqlite';
import { handle } from './worker.mjs';

const origin = 'https://editor.example.com';
const password = 'fixture_only_0123456789_abcdef_xyz';
const id = '00000000-0000-4000-8000-000000000001';
const db = new DatabaseSync(':memory:');
try {
  db.exec(readFileSync('drizzle/0000_workbench.sql', 'utf8'));
  db.prepare(`INSERT INTO articles
    (id,owner,title,author,topic,summary,body,source,image,state,due,updated)
    VALUES (?,?,?,?,?,?,?,?,?,?,?,?)`
  ).run(id, 'editor', 'Sample', 'Editor', '', '', 'Example text',
    'manual', 'fixture-cover', 'queued', 100, 1);

  const DB = {
    prepare(sql) {
      const stmt = db.prepare(sql);
      return { bind: (...args) => ({
        first: () => stmt.get(...args),
        run: () => ({ meta: stmt.run(...args) }),
      }) };
    },
  };
  const cancel = () => handle(new Request(origin + '/api/articles/' + id + '/cancel', {
    method: 'POST',
    headers: { Origin: origin, Authorization: 'Basic ' + btoa('editor:' + password) },
  }), { DB, APP_ORIGIN: origin, ACCESS_PASSWORD: password });
  assert.equal((await cancel()).status, 200);
  const read = () => db.prepare('SELECT * FROM articles WHERE id=?').get(id);
  const saved = read();
  assert.equal(saved.state, 'draft');
  assert.equal(saved.due, null);
  assert.ok(saved.updated > 1);
  assert.equal(saved.body, 'Example text');
  assert.equal(saved.author, 'Editor');
  assert.equal(saved.image, 'fixture-cover');
  assert.equal((await cancel()).status, 409);
  assert.deepEqual(read(), saved);
} finally {
  db.close();
}
```

示例在本地通过，覆盖了旧排期稿恢复为草稿和重复请求被拒绝的路径。检查使用合成稿件与内存 SQLite，适用于核对本地处理函数的行为。

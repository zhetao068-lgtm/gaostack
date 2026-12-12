# 为什么有发表记录的稿件不能直接改正文

一篇稿件在稿件表中仍可标记为 `draft`，而它的发表进度由另一张表保存。编辑器打开稿件时结合这两个信息决定是否禁用表单。服务端保存时也做相应检查，旧页面提交的修改仍要通过数据库条件。

`worker.mjs` 的更新语句要求稿件属于当前工作区、稿件状态仍是草稿，并且 `publications` 里查不到它的记录。最后一个条件只检查记录是否存在，所以待核对或失败的发表记录也会阻止原稿更新。数据库报告改动行数为零时，更新接口返回 409。这个结果本身无法判断是哪条条件未满足。

在仓库根目录用 `node --input-type=module` 运行以下示例。它从公开源码提取实际更新语句，在内存 SQLite 中验证两次相同类型的编辑请求。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { DatabaseSync } from 'node:sqlite';

const source = readFileSync('worker.mjs', 'utf8');
const sql = source.match(/"(UPDATE articles SET title=[^"]+)"/)?.[1];
assert.ok(sql);
const db = new DatabaseSync(':memory:');
try {
  for (const migration of ['0000_workbench', '0002_publication']) {
    db.exec(readFileSync('drizzle/' + migration + '.sql', 'utf8'));
  }
  db.prepare(`INSERT INTO articles
    (id,owner,title,author,topic,summary,body,source,updated)
    VALUES (?,?,?,?,?,?,?,?,?)`
  ).run('sample', 'editor', 'Title', 'Editor', '', '', 'Original', 'manual', 1);
  const update = db.prepare(sql);
  const edit = (body, revision) => update.run(
    'Title', 'Editor', '', '', body, 'manual', '', revision, 'editor', 'sample'
  );
  assert.equal(edit('First edit', 2).changes, 1);
  db.prepare('INSERT INTO publications (article_id,state,updated) VALUES (?,?,?)')
    .run('sample', 'failed', 3);
  assert.equal(edit('Later edit', 4).changes, 0);
  const row = db.prepare('SELECT state,body,updated FROM articles WHERE id=?')
    .get('sample');
  assert.equal(row.state, 'draft');
  assert.equal(row.body, 'First edit');
  assert.equal(row.updated, 2);
} finally { db.close(); }
```

本地断言通过。实验检查了单条更新语句对失败记录的处理，覆盖的是内存 SQLite 中的顺序执行。

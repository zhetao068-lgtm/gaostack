# 稿件列表按更新时间排序时，SQLite 怎样使用索引

打开稿件库时，稿栈只读取当前工作区的稿件，并按 `updated` 从新到旧排列。迁移文件里的 `articles_owner_updated` 索引先放 `owner`，再放降序的 `updated`。SQLite 可以定位到同一个工作区在索引中的区间，再沿索引顺序读取该区间。

可以用 `EXPLAIN QUERY PLAN` 检查查询是否采用了这条路径。下面的例子提取 Worker 使用的列表查询，在内存 SQLite 中准备两组示例稿件。它比较有无该索引时的查询计划，再核对返回的稿件顺序。查询里还包含发表状态子查询，所以执行计划会同时列出读取发表记录的步骤。

在仓库根目录用 `node --input-type=module` 执行以下代码。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { DatabaseSync } from 'node:sqlite';
import { runInNewContext } from 'node:vm';

const worker = readFileSync('worker.mjs', 'utf8');
const projection = worker.split('\n').find(line => line.startsWith('const projection ='));
const template = worker.match(/db\.prepare\((`SELECT \$\{projection\}[\s\S]*?ORDER BY updated DESC`)\)/)?.[1];
assert.ok(projection && template);
const sql = runInNewContext(projection + '\n' + template);
const db = new DatabaseSync(':memory:');
try {
  for (const name of ['0000_workbench', '0002_publication']) {
    db.exec(readFileSync('drizzle/' + name + '.sql', 'utf8'));
  }
  const insert = db.prepare(`INSERT INTO articles
    (id,owner,title,author,topic,summary,body,source,updated)
    VALUES (?,?,?,'Editor','','','Example','manual',?)`);
  for (const [id, owner, updated] of [
    ['old', 'editor', 1], ['other', 'sample', 3], ['new', 'editor', 2],
  ]) {
    insert.run(id, owner, id, updated);
  }
  const plan = () => db.prepare('EXPLAIN QUERY PLAN ' + sql)
    .all('editor').map(row => row.detail).join('\n');
  const ids = () => db.prepare(sql).all('editor').map(row => row.id);
  assert.match(plan(), /articles_owner_updated/);
  assert.doesNotMatch(plan(), /TEMP B-TREE/);
  assert.deepEqual(ids(), ['new', 'old']);

  db.exec('DROP INDEX articles_owner_updated');
  assert.match(plan(), /TEMP B-TREE/);
  assert.deepEqual(ids(), ['new', 'old']);
} finally {
  db.close();
}
```

本次在本地 SQLite 通过。移除索引后，结果顺序相同，查询计划增加了临时排序步骤。这个实验验证执行计划，具体耗时还取决于数据量和部署环境。查询只按更新时间排序，同一毫秒更新的记录没有显式的次级排序规则。

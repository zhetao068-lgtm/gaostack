# 稿件列表为何只读取元数据

列表需要标题、作者、主题和状态，却不需要把每篇正文和封面都拿回来。`worker.mjs` 中的 `projection` 明确列出列表字段：正文被替换成 `length(body) AS words`，图片被替换成 `image<>'' AS hasImage`。`GET /api/articles` 再补充发表记录中的状态，按更新时间倒序返回。

这与详情接口的职责不同。详情读取一篇稿件，返回正文和图片，并附带发表记录；列表返回的是用于浏览和筛选的摘要。这里的字段名 `words` 实际来自 SQLite 的文本长度计算，没有做中文分词或英文单词计数。`hasImage` 只表示图片字段非空，不验证图片能否显示。

## 用合成数据验证投影

以下代码可在仓库根目录用 `node --input-type=module` 执行。需要项目要求的、支持 `node:sqlite` 的 Node.js 版本。数据库仅存在于内存，表结构来自公开迁移文件。

```js
import { DatabaseSync } from 'node:sqlite';
import { readFileSync } from 'node:fs';
import assert from 'node:assert/strict';
const db = new DatabaseSync(':memory:');
try {
  db.exec(readFileSync('drizzle/0000_workbench.sql', 'utf8'));
  db.prepare(`INSERT INTO articles
    (id,owner,title,author,topic,summary,body,source,image,updated)
    VALUES (?,?,?,?,?,?,?,?,?,?)`).run(
      'sample', 'editor', '测试', '编辑', '', '', '甲乙丙', 'manual', 'placeholder', 1);
  const row = db.prepare(`SELECT id,title,length(body) AS words,
    image<>'' AS hasImage FROM articles WHERE owner=?`).get('editor');
  assert.equal(row.words, 3);
  assert.equal(row.hasImage, 1);
  assert.equal(Object.hasOwn(row, 'body'), false);
  assert.equal(Object.hasOwn(row, 'image'), false);
  console.log('list projection probe passed');
} finally { db.close(); }
```

本次断言全部通过。这是投影表达式的最小检查，并未对整个列表接口做端到端测试。也没有测量传输字节数或大规模查询速度，不能据此给出性能提升百分比。

当前实现仍然读取该工作区的全部列表记录，没有分页；客户端搜索也只在已读取的列表上过滤。省去正文和图片解决的是单条列表记录携带什么的问题，不能替代记录数量增长后所需的容量测量与分页设计。

# 同一段正文，为什么有三种长度

在稿栈编辑器输入“甲 😀”后，界面显示 2 字。正文存入数据库后，列表接口给出的 `words` 是 3，而这段正文的 JavaScript 字符串长度是 4。差异来自各处采用的单位与空白规则。

| 位置 | 如何计算 | 示例结果 |
| --- | --- | ---: |
| 编辑器计数 | 去除所有匹配空白的字符，再按 Unicode 码点计数 | 2 |
| 列表接口 | 对已保存正文执行 SQLite 的 `length(body)`，保留中间空格 | 3 |
| 服务端保存校验 | 去除首尾空白后按 UTF-16 代码单元计数 | 4 |

表情 😀 是一个码点，在 JavaScript 的 `.length` 中占两个代码单元。编辑器即使按码点计数，也可能和读者看到的字符数有差异。例如字母及其组合重音是两个码点，通常显示成一个带重音的字母。处理保存失败或设计字数提示时，需要明确数字用于阅读估算还是提交校验。

在仓库根目录，将以下代码交给 `node --input-type=module` 执行。它把合成文本交给实际的编辑器计数函数，并在内存数据库中核对同一文本。样本使用 Unicode 转义，避免终端编码改变输入。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { DatabaseSync } from 'node:sqlite';
import { runInNewContext } from 'node:vm';
const value = '\u7532 \u{1F600}';
const source = readFileSync('web/client.js', 'utf8');
const start = source.indexOf('function preview(');
const end = source.indexOf('function renderPreview(', start);
assert.ok(start >= 0 && end > start);
const fields = { body: { value }, preview: {}, wordCount: {} };
for (const key of ['editTab', 'previewTab']) {
  fields[key] = { classList: { toggle() {} } };
}
runInNewContext(source.slice(start, end) + '\npreview(false)', {
  $: id => fields[id],
});
assert.equal(Number(fields.wordCount.textContent.split(' ')[0]), 2);
const db = new DatabaseSync(':memory:');
try {
  assert.equal(db.prepare('SELECT length(?) AS n').get(value).n, 3);
  assert.equal(value.trim().length, 4);
} finally {
  db.close();
}
```

本次三个结果均通过本地断言。这里验证的是同一份文本在不同计数口径下的数字，未调用真实稿件库或微信接口。

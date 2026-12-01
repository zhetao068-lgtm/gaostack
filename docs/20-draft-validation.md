# 保存草稿时，哪些字段会被接受

请求体能够解析成 JSON，不等于它就是一篇可保存的稿件。`worker.mjs` 的 `validateDraft` 在进入写库步骤前检查字段，并生成一份新的对象。创建和更新接口共用这一步。

标题、作者和正文必须是字符串，去掉首尾空白后不能为空；长度上限分别为 64、16 和 50,000。实现先生成截取后的值，再检查原始字符串去空白后的长度。因此，超长必填字段会被拒绝，并不会悄悄保存一个截断版本。主题和摘要则分别截取到 40 和 120，没有相同的超长拒绝判断。这里的长度来自 JavaScript 字符串，不能直接当作用户看到的字形数量。

来源只接受 `manual`、`ai`、`mixed`。图片可留空；非空时要求 PNG、JPEG 或 WebP 的 Base64 数据地址，并限制数据地址的字符串长度。正则通过并不证明图片可以解码，也不证明图片具有使用授权。保存时接受 WebP，也不代表发布时接受它：发布入口另外要求 PNG 或 JPEG 封面。

## 可复现的本地检查

在仓库根目录，将以下代码交给 `node --input-type=module` 执行。它把当前源码读入内存，为未导出的校验函数添加一个仅存在于内存的导出；不会修改源码、写入数据库或连接微信。

```js
import { readFileSync } from 'node:fs';
import assert from 'node:assert/strict';
const source = readFileSync('worker.mjs', 'utf8');
const { validateDraft } = await import('data:text/javascript;base64,' +
  Buffer.from(source + '\nexport { validateDraft };').toString('base64'));
const base = { title: ' 测试 ', author: ' 编辑 ', body: ' 正文 ', source: 'manual' };
assert.equal(validateDraft(base).title, '测试');
assert.equal(validateDraft({ ...base, title: '字'.repeat(65) }), null);
assert.equal(validateDraft({ ...base, source: 'other' }), null);
assert.equal(validateDraft({ ...base, summary: '字'.repeat(121) }).summary.length, 120);
assert.ok(validateDraft({ ...base, image: 'data:image/webp;base64,AA==' }));
assert.equal(validateDraft({ ...base, image: 'not-an-image' }), null);
console.log('draft validation probe passed');
```

本次这些断言通过。测试说明了字段处理的差异，没有测试图像解码或真实微信提交。维护表单时，应把保存条件和发布条件分别呈现给使用者，避免把“草稿保存成功”解释成“已经具备发表条件”。

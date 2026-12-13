# 手机和桌面的保存按钮怎样共用一个表单

手机界面的保存键位于编辑区上方，桌面按钮则在表单底部。这两个位置都能提交同一份稿件。上方按钮在表单标签之外，HTML 用 `form="draftForm"` 明确指定它提交的表单。底部按钮位于表单内，可以沿用默认关联。两者的 `type` 都是 `submit`。

客户端将保存入口绑定到 `draftForm.onsubmit`，所以两个按钮都走同一条保存流程。加载稿件时，`loadForm` 用同一个锁定条件更新两个按钮的禁用状态。正文旁的编辑和预览按钮使用 `type="button"`，用于切换视图。

在仓库根目录用 `node --input-type=module` 运行以下静态检查。它读取实际 HTML 与客户端代码，核对两处提交按钮和共同的表单入口。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';

const page = readFileSync('web/index.html', 'utf8');
const client = readFileSync('web/client.js', 'utf8');
const form = page.match(/<form id="draftForm">[\s\S]*?<\/form>/)?.[0];
assert.ok(form);
const mobile = page.match(/<button\b[^>]*\bid="mobileSave"[^>]*>/)?.[0];
const desktop = form.match(/<button\b[^>]*\bid="saveBtn"[^>]*>/)?.[0];
assert.ok(mobile && desktop);
assert.ok(!form.includes(mobile));
assert.match(mobile, /\bform="draftForm"/);
assert.match(mobile, /\btype="submit"/);
assert.match(desktop, /\btype="submit"/);
assert.ok(client.includes("$('draftForm').onsubmit=guarded(save)"));
for (const id of ['saveBtn', 'mobileSave']) {
  assert.ok(client.includes("$('" + id + "').disabled=Boolean(locked)"));
}
```

本次本地检查通过，覆盖 HTML 关联和脚本绑定。实际设备上的按钮位置、表单校验反馈和焦点行为可通过浏览器交互检查。

# 查公众号回执时，哪些结果会改变发表状态

稿栈收到发表编号后，将记录保存为 `submitted`。后续查询回执时，只有该状态且带发表编号的记录才会向微信查询。查询结果会先经过应用自身的判断，然后才写入发表记录。

应用收到数值状态 0 时，还要求第一项结果带有符合代码所用格式的公众号文章地址。只有两个条件都满足才写入 `published`。收到数值状态 2 至 6 会写入 `failed`，并在提示中保留状态值。其他状态或缺少文章链接的成功回执会保留当前记录。这里描述的是稿栈的分支行为，状态码在不同接口上的含义应以各自接口为准。

下面的示例在仓库根目录用 `node --input-type=module` 运行。它直接调用 Worker 的回执处理函数，用合成响应和数据库替身观察是否写入状态。

```js
import assert from 'node:assert/strict';
import { handle } from './worker.mjs';

const origin = 'https://editor.example.com';
const password = 'fixture_only_0123456789_abcdef_xyz';
const id = '00000000-0000-4000-8000-000000000001';
let row, receipt, calls = 0;
const DB = {
  prepare(sql) {
    return { bind: (...args) => ({
      first: () => sql.startsWith('SELECT *') ? { id } : row,
      run: () => {
        const state = sql.match(/SET state='(published|failed)'/)?.[1];
        assert.ok(state);
        row = { ...row, state,
          ...(state === 'published' ? { public_url: args[0] } : { message: args[0] }) };
      },
    }) };
  },
};
const env = { DB, APP_ORIGIN: origin, ACCESS_PASSWORD: password,
  ENABLE_PUBLISH: 'true', WECHAT_APP_ID: 'fixture', WECHAT_APP_SECRET: 'fixture' };
const request = () => new Request(origin + '/api/articles/' + id + '/receipt', {
  method: 'POST',
  headers: { Origin: origin, Authorization: 'Basic ' + btoa('editor:' + password) },
});
const previousFetch = globalThis.fetch;
globalThis.fetch = async url => {
  calls++;
  return Response.json(url.pathname.endsWith('/stable_token')
    ? { access_token: 'fixture' } : receipt);
};
try {
  const link = 'https://mp.weixin.qq.com/s/example';
  const detail = { item: [{ article_url: link }] };
  for (const [input, expected] of [
    [{ publish_status: 0 }, 'submitted'],
    [{ publish_status: 1 }, 'submitted'],
    [{ publish_status: 3 }, 'failed'],
    [{ publish_status: 0, article_detail: detail }, 'published'],
  ]) {
    row = { state: 'submitted', publish_id: 'sample' };
    receipt = input;
    const response = await handle(request(), env);
    assert.equal(response.status, 200);
    assert.equal((await response.json()).publication.state, expected);
    if (expected === 'published') assert.equal(row.public_url, link);
    if (expected === 'failed') assert.match(row.message, /3/);
  }
  const previousCalls = calls;
  assert.equal((await (await handle(request(), env)).json()).publication.state, 'published');
  assert.equal(calls, previousCalls);
} finally { globalThis.fetch = previousFetch; }
```

五次本地查询均得到预期结果。示例中的文章地址用于匹配格式，测试重点是状态写入与终态短路。生产回执和文章的实际公开状态仍需通过相应环境核验。

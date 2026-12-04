# 关闭自动执行后，旧接口怎样回应

移除一个界面按钮，无法阻止旧页面继续请求它对应的接口。稿栈在服务端对已经关闭的自动演练和排期入口保留了明确的拒绝分支。本文关注这类旧入口的处理方式，区别于发表功能本身的配置开关。

## 路径匹配与处理顺序

`worker.mjs` 的 `handle` 先检查部署配置、访问地址和认证。通过这些检查后，以下路径直接返回 410，JSON 错误信息为“自动执行与定时排期已关闭。”：

- `/api/automation/rehearse`
- `/api/rehearse`
- 符合 `/api/articles/[^/]+/queue` 模式的完整路径

这个分支位于数据库可用性检查之前，也位于普通写请求的 Origin 检查之前。它没有执行写入，也不会调用微信。分支本身没有区分 GET 和 POST，因此这两种方法都会得到同一拒绝结果。这里不能概括为“所有 API 都先检查数据库和写请求来源”：提前返回的分支需要单独理解。

关闭范围也是明确的。任意含有 `automation` 单词的地址，并不会自动得到 410。例如 `/api/automation/not-a-route` 不匹配该分支，后续仍按普通路由处理。修改或审计接口时，需要检查实际路径模式，不能仅凭名称判断行为。

## 可复现检查

在仓库根目录用 `node --input-type=module` 执行以下代码。环境对象和请求全部为合成测试数据；数据库 getter 和 fetch 被设置为一旦触发就报错，验证旧入口是否会在接触它们之前返回。

```js
import assert from 'node:assert/strict';
import { handle } from './worker.mjs';
const origin = 'https://editor.example.com';
const password = 'probe_fixture_only_0123456789abcdef';
const env = { APP_ORIGIN: origin, ACCESS_PASSWORD: password,
  get DB() { throw new Error('unexpected database access'); } };
const previous = globalThis.fetch;
globalThis.fetch = () => { throw new Error('unexpected network access'); };
try {
  for (const path of ['/api/automation/rehearse', '/api/rehearse',
    '/api/articles/sample/queue']) {
    for (const method of ['GET', 'POST']) {
      const response = await handle(new Request(origin + path, {
        method, headers: { Authorization: 'Basic ' + btoa('editor:' + password) },
      }), env);
      assert.equal(response.status, 410);
      assert.match((await response.json()).error, /已关闭/);
    }
  }
  const unauthorized = await handle(new Request(origin + '/api/rehearse'), env);
  assert.equal(unauthorized.status, 401);
  console.log('retired route probe passed: 6 authenticated requests and 1 rejection');
} finally { globalThis.fetch = previous; }
```

本次七个请求的断言全部通过，仓库已有的四项发表流程测试也全部通过。检查直接调用本地处理函数，没有访问真实公众号，也没有测试线上代理或部署后的行为。

## 拒绝执行与保留历史

旧状态字段仍然出现在列表投影中，`automation_heartbeat` 表仍由迁移创建，取消历史排期的路径也仍然存在。这些兼容性代码不等于自动执行已经恢复。这里的检查只确认上述三个旧入口拒绝执行；它既不清理历史记录，也不能证明其他部署或外部调度器不存在。解释系统状态时，应分别报告入口是否可执行、历史数据是否保留，以及真实环境是否经过核验。

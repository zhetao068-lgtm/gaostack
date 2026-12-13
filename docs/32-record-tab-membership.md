# 回执、历史排期和历史演练取哪些稿件

稿栈的记录页从已经加载的稿件列表读取数据。回执标签按是否存在 `publishState` 选稿，历史排期和历史演练按稿件自己的 `state` 筛选。切换标签时，客户端重新渲染列表，并用 `aria-pressed` 标记当前按钮。

因此，回执页能显示处理中、失败或待核对的记录。历史标签反映稿件在库中的状态。每行的状态文案优先使用已知的发表状态，其次才使用稿件状态。时间取 `due`、`rehearsed`、`updated` 中第一个真值。这里的 `updated` 来自稿件列表，回执页上的日期不能直接用来确定微信确认发表的时间。

在仓库根目录将以下示例交给 `node --input-type=module`。它执行实际渲染函数，用三份合成稿件核对标签归属、选中状态和时间字段。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const source = readFileSync('web/client.js', 'utf8');
const start = source.indexOf('function renderRecords()');
const end = source.indexOf('async function refresh()', start);
assert.ok(start >= 0 && end > start);
const items = [];
const nodes = {
  recordHeading: {},
  scheduleRows: {
    replaceChildren() { items.length = 0; },
    append(item) { items.push(item); },
  },
};
const tabs = ['publication', 'queued', 'rehearsed'].map(record => ({
  dataset: { record },
  setAttribute(key, value) { this[key] = value; },
}));
const context = {
  $: id => nodes[id],
  document: {
    querySelectorAll: () => tabs,
    createElement: () => ({ append(...children) { this.children = children; } }),
  },
  guarded: callback => callback,
  date: String,
  publicationNames: { failed: 'Failed' },
  stateNames: { queued: 'Queued', rehearsed: 'Rehearsed' },
  list: [
    { title: 'Receipt', state: 'draft', publishState: 'failed', updated: 8 },
    { title: 'Queue', state: 'queued', due: 4, updated: 9 },
    { title: 'Rehearsal', state: 'rehearsed', rehearsed: 6, updated: 10 },
  ],
};
const render = runInNewContext(source.slice(start, end) + '\nrenderRecords', context);
for (const [record, title, details] of [
  ['publication', 'Receipt', 'Failed · 8'],
  ['queued', 'Queue', 'Queued · 4'],
  ['rehearsed', 'Rehearsal', 'Rehearsed · 6'],
]) {
  context.record = record;
  render();
  assert.equal(items.length, 1);
  assert.equal(items[0].children[0].textContent, title);
  assert.equal(items[0].children[1].textContent, details);
  for (const tab of tabs) {
    assert.equal(tab['aria-pressed'], String(tab.dataset.record === record));
  }
}
```

三次本地渲染均通过断言。示例只检查记录页对已读数据的使用，发表状态的确认流程另见[查公众号回执时，哪些结果会改变发表状态](30-publication-receipt-outcomes.md)。

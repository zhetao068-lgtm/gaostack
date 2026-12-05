# 切换手机工作台时，焦点去了哪里

手机界面的底栏可以在稿件、编辑和记录之间切换。页面把当前视图写进 `main` 的 `data-mobile-view`，窄屏样式据此显示对应区域。客户端还将 `aria-current="page"` 移到当前按钮，便于辅助技术辨认当前位置。

点击“编辑”切换到另一视图时，`showView` 在不超过 760 像素的视口中先将页面滚回顶部，再把焦点交给编辑区标题。标题设置 `tabIndex=-1`，可以接收脚本设置的焦点，同时保持普通 Tab 顺序。调用 `focus({preventScroll:true})` 是为了让焦点移动不再触发一次额外滚动。再次点击当前视图会提前返回。宽屏仍更新当前按钮，但跳过这里的滚动和焦点移动。

在仓库根目录，将下列代码交给 `node --input-type=module`。它运行公开客户端中的实际切换函数，用模拟页面记录调用次序。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';
const source = readFileSync('web/client.js', 'utf8');
const start = source.indexOf('function showView(');
const end = source.indexOf('const draft =', start);
assert.ok(start >= 0 && end > start);
const main = { dataset: { mobileView: 'library' } };
const calls = [];
const heading = { focus({ preventScroll }) { calls.push(['focus', preventScroll]); } };
const button = view => ({
  dataset: { view },
  setAttribute(name, value) { this[name] = value; },
  removeAttribute(name) { delete this[name]; },
});
const library = button('library');
library['aria-current'] = 'page';
const editor = button('editor');
let narrow = true;
const document = {
  querySelectorAll: () => [library, editor],
  querySelector: selector => selector === 'main' ? main : heading,
};
const showView = runInNewContext(source.slice(start, end) + '\nshowView', {
  document,
  matchMedia: () => ({ matches: narrow }),
  window: { scrollTo: (...args) => calls.push(['scroll', ...args]) },
});
showView('editor');
assert.equal(main.dataset.mobileView, 'editor');
assert.equal(editor['aria-current'], 'page');
assert.equal(library['aria-current'], undefined);
assert.equal(heading.tabIndex, -1);
assert.deepEqual(calls, [['scroll', 0, 0], ['focus', true]]);
showView('editor');
narrow = false;
showView('library');
assert.equal(library['aria-current'], 'page');
assert.equal(calls.length, 2);
```

本次本地断言通过。测试覆盖视图状态和脚本发出的焦点请求。实际屏幕阅读器如何播报标题、虚拟键盘如何调整视口，仍需在真机上检查。

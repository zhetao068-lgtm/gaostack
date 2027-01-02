# 封面压缩结束后，浏览器怎样释放位图

稿栈选取封面后，先检查文件类型和大小，再用 `createImageBitmap()` 解码。解码成功后，画布绘制、JPEG 编码以及体积检查都在同一个 `try` 块内。对应的 `finally` 负责调用位图的 `close()`。

这个位置覆盖了两条常见的退出路径。第一份满足长度限制的编码结果会提前返回，但返回前仍会关闭位图。若画布编码抛出异常，或所有质量档位的结果都超限，位图同样会关闭。文件在检查阶段就被拒绝，或者解码本身失败时，程序还没有取得需要关闭的位图。

## 本地复现

在仓库根目录将下列示例交给 `node --input-type=module`。它运行实际的 `compress()` 函数，用画布和位图替身记录每条路径调用 `close()` 的次数。

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { runInNewContext } from 'node:vm';

const client = readFileSync('web/client.js', 'utf8');
const match = client.match(/^async function compress\(file\) \{[\s\S]*?^\}/m);
assert.ok(match);
let mode = 'success';
let decoded = 0;
let closed = 0;
let encoded = 0;
const file = { type: 'image/png', size: 4 };
const compress = runInNewContext(match[0] + '\ncompress', {
  async createImageBitmap() {
    decoded++;
    if (mode === 'decode-error') throw new Error('decode failed');
    return { width: 10, height: 10, close() { closed++; } };
  },
  document: { createElement() {
    return {
      getContext: () => ({ fillRect() {}, drawImage() {} }),
      toDataURL() {
        encoded++;
        if (mode === 'encode-error') throw new Error('encode failed');
        return mode === 'oversize' ? 'x'.repeat(940000) : 'fixture-image';
      },
    };
  } },
});

await assert.rejects(compress({ ...file, type: 'text/plain' }));
assert.equal(decoded, 0);
mode = 'decode-error';
await assert.rejects(compress(file), /decode failed/);
assert.equal(closed, 0);

mode = 'success';
assert.equal(await compress(file), 'fixture-image');
assert.equal(closed, 1);
mode = 'encode-error';
await assert.rejects(compress(file), /encode failed/);
assert.equal(closed, 2);
mode = 'oversize';
encoded = 0;
await assert.rejects(compress(file));
assert.equal(encoded, 4);
assert.equal(closed, 3);
```

五条路径的断言在本地通过。示例验证资源关闭的调用顺序和次数。实际解码、画布输出及浏览器内存占用需要通过真实图片另行测量。

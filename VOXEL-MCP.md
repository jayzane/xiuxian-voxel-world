# voxel-mcp 本地副本

四个实现共用一份已经构建好的 voxel-mcp，避免各自 clone + npm ci + build。

## 位置

```
/Users/jay/Projects/voxel-mcp
```

- 已 checkout 到固定提交 `80498bd6e7acc4d7f6e33824a96c601f96481f92`（v1.0.0）
- 已执行 `npm ci && npm run build`
- `dist/` 已生成，可以直接被 Node 引用

## 怎么用

**方式一：直接引用（最简单）**

在你的项目里用绝对路径引用构建产物：

```js
// ESM
import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);
const M = require('/Users/jay/Projects/voxel-mcp/dist/model.js');
const V = require('/Users/jay/Projects/voxel-mcp/dist/vox.js');
const { buildQuads } = require('/Users/jay/Projects/voxel-mcp/dist/formats/mesh.js');
```

**方式二：npm 本地依赖**

在 `package.json` 里加：

```json
{
  "dependencies": {
    "magicvoxel-mcp": "file:/Users/jay/Projects/voxel-mcp"
  }
}
```

然后 `npm install` 会在 `node_modules/magicvoxel-mcp` 里放一份副本（会复制 `dist/`，不会联网下载）。注意：不要提交 `node_modules`。

**方式三：只复制 `dist/`**

如果你只想把构建产物 vendor 进仓库，复制 `/Users/jay/Projects/voxel-mcp/dist/` 到项目里即可。`dist/` 约 2.0 MB。

## 常用 API

```js
const reg = new M.ModelRegistry();
const { model: m } = reg.create(sizeX, sizeY, sizeZ);  // 体素坐标：X 右，Y 前后，Z 上
m.palette = V.defaultPalette().slice();

M.fillBox(m, x0, y0, z0, x1, y1, z1, colorIndex);
M.fillCylinder(m, cx, cy, z0, z1, radius, colorIndex);
M.fillPyramid(m, x0, y0, z0, x1, y1, height, colorIndex);

// 合并共面后导出面数据，自己拼 glTF 或转成 three.js 几何体
const quads = buildQuads(m, true);
```

完整工具列表见本地副本的 `README.md` 和 `src/`。

## 注意

- voxel-mcp 自带的 `export_gltf` 会**每个颜色一个 primitive**，颜色多时 draw call 很高。可以自己导出单材质 + 顶点色的 glTF，也可以接受多 primitive。
- voxel-mcp 的 `temple`/`castle` 等生成器是西式形制，中式古建需要自己用 `fillBox` / `fillPyramid` 等拼。
- 不要修改 `/Users/jay/Projects/voxel-mcp`；需要改行为就在自己项目里包一层。

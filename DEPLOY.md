# 部署到游戏柜

四套 demo 各自部署到一个子路径：

| 实现 | 子路径 |
|---|---|
| claude | `/vox-claude/` |
| codex | `/vox-codex/` |
| omp | `/vox-omp/` |
| freehand | `/vox-freehand/` |

## 构建

在各自的 worktree 里：

```bash
npm ci
GAME_BASE=/vox-claude/ npm run build
```

如果实现用的是相对路径而不是 `GAME_BASE`，直接 `npm run build` 也可以，只要部署到子路径后资源能加载。

## 上传

```bash
gcdep vox-claude ./dist
```

`gcdep` 会把 `dist/` 打包上传到游戏柜的部署服务，并写入 `build-id.txt`。

## 卡片

新子路径不会自动出现在游戏柜首页，需要往 `games.json` 里加一张卡，指向对应的 `/<子路径>/`。

## 已知坑

- macOS 扩展属性会在 tar 里生成 `._*` 文件，部署服务会拒绝。`gcdep` 已经设置 `COPYFILE_DISABLE=1`。
- 子路径如果和 Caddy 已有路径重名，上传会返回成功但线上仍是旧内容，换一个不冲突的名字。
- 新包默认没有 `Cache-Control`，验收时可能需要强制刷新。

# voxel-mcp

场景的体素建模用 [voxel-mcp](https://github.com/KaanDRoid/voxel-mcp) 完成。

## 已经装进 magpie，直接用 MCP 工具

magpie 里已经注册了一个名为 `voxel` 的 MCP server，并分发给 claude、codex、freehand、omp 四个 agent。你不需要自己 clone、安装或启动它，agent 启动时会自动拉起下面的命令：

```
command: node
args:    ["/Users/jay/Projects/voxel-mcp/dist/index.js"]
```

注意 `command` 只能写可执行文件名，脚本路径要放在 `args` 里；把 `node /path/...` 整串写进 `command` 会报 `MCP startup failed: No such file or directory (os error 2)`。

连上之后可以直接调用这些工具（共 183 个），不需要写代码去引用：

| 工具 | 用途 |
|---|---|
| `create_model` / `list_models` / `delete_model` | 模型的生命周期 |
| `fill_box` `fill_cylinder` `fill_pyramid` `fill_cone` `fill_sphere` `fill_torus` | 用基本体拼建筑 |
| `set_voxels` `draw_line` `clear_region` `copy_region` `paste_region` | 逐个体素编辑 |
| `transform_translate` `transform_rotate90` `rotate_arbitrary` `mirror_model` `scale_model` | 变换 |
| `crop_to_content` `center_model` `align_to_ground` `hollow_model` `boolean_op` | 整理模型 |
| `export_gltf` `export_obj` `export_ply` `export_stl` `export_qb` `export_minecraft_schematic` | 导出 |
| `save_vox` / `load_vox` | 存成 MagicaVoxel `.vox` |
| `render_model` | 出预览图 |

完整列表用 MCP 的 `tools/list` 看（共 183 个）。

## 源码仓库（只供参考）

```
/Users/jay/Projects/voxel-mcp
```

固定在提交 `80498bd`（v1.0.0），已经 `npm ci && npm run build`。想看实现、或需要确认某个工具的参数，读这里的 `README.md` 和 `src/`。

**不要**在这个目录里改代码，也不要重新 clone。需要不同行为就在自己的项目里包一层。

## 注意

- 体素坐标：`X` 右、`Y` 前后、`Z` 上。尺寸每维 1..256。
- `export_gltf` 会**每个颜色一个 primitive**，颜色多时 draw call 很高。可以自己导出单材质 + 顶点色的 glTF，或者接受多 primitive。
- voxel-mcp 自带的 `temple` / `castle` 之类生成器是西式形制。中式古建用它提供的 `fill_box` / `fill_pyramid` 等基本体自己搭。
- 本机没有装 MagicaVoxel，依赖它的原生预览/渲染工具不可用；只用建模和导出工具即可。

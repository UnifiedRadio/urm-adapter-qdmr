# urm-adapter-qdmr

`urm-adapter-qdmr` 是 OpenRadio 未来公开的 qDMR 适配器项目。

当前状态：

- 目录已初始化
- 许可已确定为 `GPL-3.0-or-later`
- 当前真实代码仍位于 `../urm-app/crates/urm-adapter-qdmr/`

## 目标定位

本项目承载：

- qDMR 适配层
- DMR 机型 codeplug 读写桥接
- 与 `urm-app-core` 对接的 GPL 适配器层

## 边界说明

- 本项目不应并入 `urm-app-core`
- 本项目保持 `GPL-3.0-or-later`
- 目标是作为独立 GPL 仓库或独立 GPL 插件层维护

## 当前来源

在真正拆仓前，当前实现来源为：

- `../urm-app/crates/urm-adapter-qdmr/`

## 参考文档

- [../docs/project-topology.md](../docs/project-topology.md)
- [../docs/design.md](../docs/design.md)

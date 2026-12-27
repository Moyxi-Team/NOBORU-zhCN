# NOBORU v0.911 中文气泡名版

PS Vita 漫画阅读器 **NOBORU v0.911** 的中文标题封装版。

- 原版项目：https://github.com/Creckeryop/NOBORU （最新版 0.911，2023-07-08）
- TITLE_ID：`NOBOR0001`

## 说明（请先读）

这是**封装层汉化**，不是界面汉化：

- `eboot.bin` 与原版 0.911 逐字节一致，功能完全等同官方版；
- `param.sfo` 重建为完整 19 字段，`TITLE` / `STITLE` 改为中文「NOBORU 漫画阅读器」，使 LiveArea 与气泡显示中文名；
- 保留原气泡自定义图标与背景（实机资源，非官方默认图）；
- **应用内部界面仍为英文**——原版采用 Lua parser 架构，界面文本分散在 `assets/libs` 下的 Lua 脚本里，本版未改动。

## 文件

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `NOBORU_v0.911_zhCN.vpk` | 10,848,708 B | 中文气泡名 + 原自定义图标/背景 |

## 安装

VitaShell 安装；若之前装过 0.82 或更早版本，装完会覆盖同一气泡（TITLE_ID 不变）。

## 常见问题

- 装完提示损坏：多为旧包 `param.sfo` 字段不全（缺 `CATEGORY`、`ATTRIBUTE`、`LAREA_TYPE`）导致安装器拒绝，本版已补齐 19 字段。
- LiveArea 变灰：检查 `ur0:/appmeta/NOBOR0001/` 下是否有 livearea 资源；必要时用 VitaShell 刷新气泡。

## 署名

原版版权归 Creckeryop；本仓库只做封装元信息与气泡资源处理，未修改程序本体。

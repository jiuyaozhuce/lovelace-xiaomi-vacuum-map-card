# Home Assistant 内置 Ecovacs 集成（Ecovacs Core）

面向 Home Assistant **内置** `ecovacs` 集成的专用平台。内置集成提供：

- `image.<name>_map`：SVG 格式的实时全家地图（`/api/image_proxy/<entity_id>`）
- `vacuum.<name>`：支持 `vacuum.clean_area`，通过 **HA 区域**（`cleaning_area_id`）选区

## 底图选择

### A. 科沃斯真实分区图（推荐）

把 `image.<name>_map` 内嵌的 PNG 抽出来（153×277 竖图），**向左旋转 90° 存为横图** `config/www/floor/ecovacs_map_land.png`（277×153），用 `local/floor/ecovacs_map_land.png` 作底图。竖长条地图在手机和阔折叠屏上会白白浪费横向空间，横放后可视面积翻倍。

机器人坐标 → 原竖图：

```text
png_x = (coord_x + 774) * 0.02 + 2
png_y = (9875 - coord_y) * 0.021 + 2
```

再套逆时针 90° 旋转（`W = 153`）：

```text
land_x = png_y
land_y = W - png_x
```

9/9 轮廓与 PNG 色块精确贴合。代价：不显示实时机器人图标和轨迹。

### B. 实时 SVG 地图

```yaml
map_source:
  image: /api/image_proxy/image.di_bao_map
```

能看到机器人和清扫轨迹，但 SVG 无固有宽高，房间轮廓需要按浏览器对 `naturalWidth/naturalHeight` 的解析重新校准，容易错位。

## 前置条件

1. 在 设置 → 设备与服务 中添加官方 **Ecovacs** 集成。
2. 打开扫地机实体设置 → 齿轮 → **Map vacuum segments to areas**，把机器人分区映射到 HA 区域。
3. 确认实体属性里有 `rooms`，且 `vacuum.<name>` 支持 `vacuum.clean_area`。
4. `predefined_selections[].id` 必须是 HA 区域 ID。HA 2026.12 的 `clean_area` 会按实体 registry 里的 `options.vacuum.area_mapping` 把区域 ID 转成分段 ID；映射缺失或不包含当前地图分段时，服务不会真正下发清扫命令。

## 模板服务调用

```yaml
service: vacuum.clean_area
service_data:
  entity_id: "[[entity_id]]"
  cleaning_area_id: "[[selection]]"
```

## 本机已部署映射

当前地图 ID `1300688093`，HA 区域 → 机器人分段：

| HA 区域 | 房间 | 分段 |
| --- | --- | --- |
| zou_lang | 走廊一 | 1300688093_1 |
| can_ting | 餐厅一 | 1300688093_2 |
| chu_fang | 厨房一 | 1300688093_3 |
| zhu_wo | 卧室一 · 主卧 | 1300688093_4 |
| yang_tai | 阳台一 | 1300688093_8 |
| zou_lang_er | 走廊二 | 1300688093_10 |
| chang_bei_fang | 卧室二 · 次卧 | 1300688093_11 |
| er_tong_fang | 儿童房一 | 1300688093_12 |
| ke_ting | 客厅一 | 1300688093_13 |

仪表盘入口：`http://192.168.1.53:8123/ecovacs`

## 布局与视觉

底图横放后，布局是**地图在上、控制栏在下**的单列形态（贴近科沃斯 App），不再分左右两栏：

- **卡片**：`height: calc(100vh - 112px)`，flex 纵向居中，`max-width: 1080px`。
- **地图**：`width: min(100% - 40px, (100vh - 306px) × 277 / 153)`，`aspect-ratio: 277/153`。宽度同时受容器和视口高度约束，这是关键——只按宽度算，阔折叠屏（宽高接近正方形）会把地图算成上千像素高，把控制栏顶出首屏。
- **控制栏**：`width: max(760px, min(100% - 40px, (100vh - 306px) × 277 / 153))`。桌面下与地图等宽；内屏等矮高度下地图被压到 400 多 px，控制栏保底 760px，否则 10 个图标挤爆（每项最小 50px，10 × 50 > 431 → 整个 grid 居中溢出，首尾各被切掉 40px）。
- **图标栏**：`grid-template-columns: repeat(10, minmax(0, 1fr))`，子项 `min-width: 0`，才能让列宽收缩到内容最小宽度以下。容器宽必须与地图一致（手机端 `width: 100%`，不要再减 12px，否则比地图和状态块各窄 6px，看着错位）。
- **图标中文标签**：卡片只给图标配 tooltip，手机上既无 hover 也没法看提示，10 个图标全是无字图形。用 `.icons-list > *::after` 绝对定位在图标下方补中文：
  ```
  清扫 / 暂停 / 停止 / 回充 / 定位 / 水量 / 1 次 / 2 次 / 地毯 / 续扫
  ```
  ⚠️ 这些文字按 **nth-child 顺序**硬编码绑定，不是读配置里的 `label`。一旦增删图标（比如补上风速菜单），标签会整体错位，必须同步改这份顺序表。
- **状态块**：桌面 6 列等分、`white-space: nowrap`；手机 3 列两行，6 个全部保留（只显示 3 个会缺信息）；高≤570px 时缩小 padding 与字号而不是减项。
- **手机竖屏（≤640px）**：卡片改 `height: auto` 贴合内容（否则 430×932 这类长屏会在卡片内部上下各留 200px 死空），图标 5 列两行；地图、控制栏、状态块统一 `calc(100% - 28px)`，三者左右边距必须一致。

> 尺寸基准（Pura X Max）：内屏 2584×1828（12.8:9）、外屏 1848×1264（9:13.2），412ppi，DPR 3 → CSS 视口约 861×609 / 421×616；带浏览器地址栏时可用高度约 -80px。

- 房间名用短标签（主卧 / 次卧 / 客厅…），桌面 15px / 移动 13px，加白色 SVG 描边，避免压在地图家具纹理上看不清。
- 高亮色统一 `#0b57d0`；深色下地图 `brightness(.8)`，`.map-wrapper` 背景取卡片色——PNG 有约 2px 透明边，若沿用浅色 secondary 背景会在深色下露出破框。

完整可用配置见 [科沃斯官方风格仪表盘示例](../ecovacs_core_dashboard.yaml)。

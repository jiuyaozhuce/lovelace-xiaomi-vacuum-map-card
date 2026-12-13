# Home Assistant 内置 Ecovacs 集成（Ecovacs Core）

面向 Home Assistant **内置** `ecovacs` 集成的专用平台。内置集成提供：

- `image.<name>_map`：SVG 格式的实时全家地图（`/api/image_proxy/<entity_id>`）
- `vacuum.<name>`：支持 `vacuum.clean_area`，通过 **HA 区域**（`cleaning_area_id`）选区

## 底图选择

### A. 科沃斯真实分区图（推荐）

把 `image.<name>_map` 内嵌的 PNG 抽出来，存为 `config/www/floor/ecovacs_map.png`（153×277），用 `local/floor/ecovacs_map.png` 作底图。房间轮廓直接来自 `deebot_client` 的 `MapSubsetEvent`，坐标变换：

```text
png_x = (coord_x + 774) * 0.02 + 2
png_y = (9875 - coord_y) * 0.021 + 2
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

仪表盘示例带一套响应式 `card_mod`：

- **桌面（>1080px）**：左侧地图按视口高度等比缩放，右侧 356px 控制栏；图标 6 列、状态块 3 列，控制 / 提示 / 状态三段上下分布，一屏不滚动。
- **横向阔屏 / 折叠屏展开（宽>高，≤1080px）**：仍走两栏，卡片收窄到 696px 居中，右栏 300px；右栏隐藏与图标栏重复的水量、音量两个状态块，避免矮高度下第三行被裁。
- **手机竖屏（宽<高，≤900px）**：地图尺寸取 `min(宽度约束, 高度约束)`，不再只按宽度算 —— 否则 16:10 之类的矮屏会把控制栏顶出首屏。控制栏落到地图下方，只保留电量、面积、时长。
- **矮竖屏（高≤720px，如 Pura X Max 外屏）**：地图优先，图标栏改单行横滑，状态块整体让位，一屏不滚动。

> 尺寸基准（Pura X Max 实测）：内屏 2584×1828（12.8:9）、外屏 1848×1264（9:13.2），412ppi，DPR 3 → CSS 视口约 861×609 / 421×616；带浏览器地址栏时可用高度约 -80px。
- 房间名用短标签（主卧 / 次卧 / 客厅…），14px 并加白色描边，避免压在地图家具纹理上看不清。
- 高亮色统一为 `#0b57d0`；深色模式下地图轻微降亮，图标栏跟随 `--primary-text-color` 保持可见。

完整可用配置见 [科沃斯官方风格仪表盘示例](../ecovacs_core_dashboard.yaml)。

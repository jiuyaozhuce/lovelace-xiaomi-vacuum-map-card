# Home Assistant 内置 Ecovacs 集成（Ecovacs Core）

面向 Home Assistant **内置** `ecovacs` 集成的专用平台。与旧的 `DeebotUniverse/Deebot-4-Home-Assistant` 自定义集成不同，内置集成不提供 `camera` 实体，也不接受 `vacuum.send_command` 的房间号；它提供：

- `image.<name>_map`：SVG 格式的实时全家地图（`/api/image_proxy/<entity_id>`）
- `vacuum.<name>`：支持 `vacuum.clean_area`，通过 **HA 区域**（`cleaning_area_id`）选区

## 前置条件

1. 在 设置 → 设备与服务 中添加官方 **Ecovacs** 集成。
2. 打开扫地机实体设置 → 齿轮 → **Map vacuum segments to areas**，把机器人分区映射到 HA 区域。
3. 确认实体属性里有 `rooms`，且 `vacuum.<name>` 支持 `vacuum.clean_area`。

## 配置示例

```yaml
type: custom:xiaomi-vacuum-map-card
entity: vacuum.di_bao
map_source:
  image: /api/image_proxy/image.di_bao_map
calibration_source:
  identity: true
map_locked: true
map_modes:
  - template: vacuum_clean_area
```

`vacuum_clean_area` 模板调用：

```yaml
service: vacuum.clean_area
service_data:
  entity_id: "[[entity_id]]"
  cleaning_area_id: "[[selection]]"
```

`predefined_selections` 中的 `id` 填 **HA 区域 ID**（不是机器人分区号），例如 `ke_ting`、`zou_lang`。

## 推荐用法：房间快捷按钮

SVG 地图的坐标系由 deebot-client 内部生成，直接铺房间轮廓需要人工校准。更稳妥的做法是用 `icons` 做房间按钮，调用同样的服务：

```yaml
icons:
  - icon_id: room_keting
    icon: mdi:sofa
    label: 客厅
    tap_action:
      action: call-service
      service: vacuum.clean_area
      service_data:
        entity_id: vacuum.di_bao
        cleaning_area_id: [ke_ting]
```

完整可用配置见 [科沃斯官方风格仪表盘示例](../ecovacs_core_dashboard.yaml)。

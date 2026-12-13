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
- **控制栏**：`width: min(100% - 40px, (100vh - 306px) × 277 / 153)`，与地图**同一个公式**。别给它单独设保底宽度（旧版保底 760px）：内屏 861×609 下地图只有 549，保底会把控制栏撑到 760，两侧各多出 105px，观感就是地图窄、控制栏宽、三块不在一条中线。
- **次数下拉（input_select 桥接）**：`number.di_bao_clean_count` 是 1–4 档（min 1 / max 4），但 number 实体没有
  `options` 列表属性，卡片 menu 取不到值。做法：HA 里建 `input_select.di_bao_clean_count`（options 1/2/3/4）+
  两条自动化双向同步（input_select→number.set_value；number 变化→select_option，模板里判 `in [1,2,3,4]` 且与当前不同防回声），
  菜单挂 input_select 的 `options`。不写 `current_value_attribute`，靠实体 state 匹配（同水量）。
  ⚠️ configuration.yaml / automations.yaml 追加后要分别 `input_select/reload` 和 `automation/reload`。
- **menu 图标必须写 `current_value_attribute`，否则整格静默消失**：`type: menu` 在 `icons-wrapper.ts` 的 `expandMenu()` 里按
  `available_values_attribute` 展开成 N 条，每条带 `conditions: {attribute: current_value_attribute, value: v}`；没写该字段时
  attribute 为 undefined → 退回比较**实体 state**。select 的 state 就是 low/medium/high 所以水菜单能活；vacuum 的 state 是 idle，
  永远不等于 quiet/normal/max/max_plus → 吸力菜单整格被 `splice` 掉，配置里看起来一切正常但界面上少一个键。
  修法：吸力写 `'current_value_attribute': 'fan_speed'`。⚠️ 反过来别给 select 写 `current_value_attribute: current_option`——
  select 实体没有这个属性，写了水菜单也会整格消失。
- **菜单项中文化与分级图标**：`value_translation_keys: {quiet: 安静, normal: 标准, max: 强力, max_plus: 超强}` +
  `icon_mapping: {quiet: mdi:fan-speed-1, ...}`。菜单格的按钮图标随当前档位变，所以它的中文标签**不能用 `ha-icon[icon=...]` 认**，
  要用 `:has(ha-dropdown.icon-menu-<menu_id>)`（ha-dropdown 的 class 带 menu_id）。
- **标签定位改 `:has()`，弃用 nth-child 硬编码**：`.icons-list > *:has(ha-icon[icon="mdi:play"])::after { content:"清扫" }`。
  旧写法按格子顺序绑文案，配置增删一个图标就整排错位（吸力被过滤那次就是这么掩盖问题的）。`:has()` 在本机 Edge/HA WebView 均可用
  （Chrome 105+）。菜单格认 `icon-menu-*` class，普通格认 mdi 图标名。
- **12 个键的列数**：桌面 `repeat(10, 42px)`（420px 紧凑居中，mushroom button-group 观感）；
  **≤640px 手机档不能沿用固定列宽**——挤中间、两侧留白比键距还宽。改 `repeat(5, minmax(0,1fr))` 全宽均分、
  按钮在每格内居中（10 键正好 5+5）；高≤580px 且宽>640px 同理 `repeat(10, minmax(0,1fr))` + 图标 15px 保单行。
  ⚠️ 1fr 列宽下格子的固有宽度问题依旧要防：`minmax(0,1fr)` 而不是 `1fr`。
- **第 6 个键 = 地图切换下拉**（`select.di_bao_active_map`，select 有 options 列表，和水量同机制，
  不写 current_value_attribute）。用户在"一键清扫房间"和"地图切换"里选了后者。
  清扫首选项被判定切换频率低撤下（其 conditions 双图标互斥显示的写法保留在 git 历史里，commit 936647a 可抄）。
  一键清扫房间的实现路径也已验证：`vacuum.clean_area` 服务、字段 `cleaning_area_id`（HA 区域 slug，
  与卡片 selections 的 id 同一套：ke_ting/can_ting/chu_fang/zhu_wo/...），icon tap_action 直接调即可。
  JSON 协议没有沿边清扫（CleanMode 只有 auto/spotArea/customArea/freeClean），别再找这条。
- **终版结构（吸力/水量/次数在状态块）**：按钮区只剩 5 个运动键（清扫/暂停/停止/回充/定位，单行）；
  **吸力/水量/次数三个选择器做成状态格**，与电量等并列为 9 格：电量/本次面积/累计清扫/本次时长/当前地图/音量/吸力/水量/次数。
  - 三格支持 `attribute`（吸力用 vacuum 的 `fan_speed`）和 `translations`（把 max→强力、medium→中、1→1 次；
    ⚠️ vacuum 的 fan_speed 会被 HA 自己本地化成"最大"，translations 未必抢得过——显示效果反而更好）。
  - **不写 `tap_action` 时 tile 默认就是 more-info**（custom-card-helpers 的行为）：点水量/次数弹选项列表、
    点吸力弹 vacuum 详情（里面有风速按钮）——显示与改档都在状态块完成，按钮区不再需要菜单键。
  - 状态块 9 格统一 **3×3 网格**（所有宽度）。别在桌面排一行 9 列——110px/格标题全是省略号；
    也别用 flex-wrap 5+4 居中——shadow DOM 里 flex-basis 百分比解析不可靠（实测 9 格变 3 行 4 列）。
  - 9 色：电量绿/面积蓝/清扫紫/时长橙/吸力靛/水量青/次数玫红/地图青蓝/音量蓝灰（深色亮档对应）。
  - 状态块多一行后预算重算：609 档 `100vh-380px`+tile padding 6px/圆32、530 档 `100vh-340px`+padding 4px/圆28、
    手机档 `100vh-354px` 不变。每加一行 tile ≈ +56px 预算。
- **键位编排（最终 8 键）**：第一行 运动控制（清扫/暂停/停止/回充/定位），第二行 参数档位（吸力/水量/次数）。
  **吸力/水量/次数三个菜单键做成彩色圆底**（tile shape-icon 风格，和灰方块运动键一眼区分）：
  `.icons-list ha-dropdown[class*="icon-menu-"] paper-button { border-radius:50%; background: color-mix(ink 24%, transparent); color: ink }`，
  ink 用 CSS 变量 `--menu-ink` 按菜单 class 注入（吸力蓝 #1565c0 / 水量青 #00796b / 次数紫 #6a1b9a；深色换亮档 #64b5f6/#4db6ac/#ba68c8）。
  选择器必须挂在 `ha-dropdown.icon-menu-<id>` 上——菜单键的可见按钮是里层 `paper-button.dropdown-menu-button-button`，通配规则管不到颜色差异。
  演变记录：地毯增压/TrueDetect 避障（盲切换无状态反馈）、定点（clean_spot）、续扫（continuous_cleaning）、
  重定位（di_bao_relocate）先后被用户判定没用移除；1次/2次并成次数下拉。
  列数：桌面 `repeat(8, 42px)`；≤640px `repeat(4, minmax(0,1fr))` 4+4；高≤580px `repeat(8, minmax(0,1fr))` 单行。
- **图标栏按钮 = mushroom-button**（不是 shape-icon，别搞混：圆形只给状态块用）。照抄 `src/shared/button.ts`：
  ```css
  /* --control-height 42 / --control-button-ratio 1 → 42x42；--control-border-radius 12px；
     --bg-color: rgba(var(--rgb-primary-text-color), .05)；transition 280ms；图标 = .5em = 21px */
  .icons-list paper-button { width:42px; height:42px; border-radius:12px;
    background-color: rgba(var(--rgb-primary-text-color), .05);
    display:flex; align-items:center; justify-content:center;
    transition: background-color 280ms ease-in-out; overflow:hidden; }
  .icons-list paper-button ha-icon { --mdc-icon-size:21px; }
  ```
  对应 `src/utils/theme.ts`：`--control-border-radius: 12px`、`--control-height: 42px`、`--control-button-ratio: 1`、`--control-icon-size: .5em`、`--control-spacing: 12px`。
  ⚠️ **`--control-border-radius` 是 12px 圆角方块，不是 `50%` 圆形**；圆形是 `--icon-border-radius: 50%`，属于 shape-icon（状态块）。
- **三个中间层坑**（不处理按钮会变成竖长条或直接消失）：
  1. `xvmc-single-icon` 是 shrink-to-fit 的 block，宽会收缩到图标宽度（21px）。`paper-button` 写 `width:100%` 时 100% 指的是这 21px → 按钮被挤成 **21×42 竖条**。要么给按钮写死 `42px`，要么给 `xvmc-single-icon` 补 `display:flex; justify-content:center; width:100%`。
  2. 水量格是 `xvmc-dropdown-icon > xvmc-dropdown-menu > ha-dropdown > .dropdown-menu-button > paper-button`。外层**不能** `overflow:hidden`，否则里面 0 高的 menu 会把真正的按钮裁没（只剩一个黑色三角露在外面）。外层只负责 42×42 占位 + `background:transparent`，底色画在最内层 `paper-button` 上。
  3. 通用 `paper-button` 选择器会同时命中水量格的内层按钮，一套规则两处生效，不用写两遍。
- **列宽固定 + 整组居中**：`grid-template-columns: repeat(10, 42px)` + `justify-content: center`。用 `1fr` 等分会让按钮在 1040px 桌面上均匀散开 62px 间距，看着像十个孤立小点；固定 42 列宽后是"一组紧凑按钮居中"，这才是 mushroom button-group 的观感。
  - ≤640px：`repeat(5, 42px)` + `column-gap:12px` + `row-gap:6px`（5 列 2 行，258px 居中在 377px 控制栏里）。
  - 高≤580px 且宽>640px（控制栏只剩 382px，10×42 单行放不下）：按钮缩到 34×34、radius 10、gap 4、图标 17px，保住单行；此时水量格的内层 `.dropdown-menu-button` 也要同步 34，否则图标偏 4px。
  - 深色模式：`rgba(var(--rgb-primary-text-color), .05)` 在黑底上几乎等于没底，破例抬到 `.08`（hover `.14`）。
- **图标单元**：每格是 `display: flex; flex-direction: column; align-items: center`，图标和中文标签是两个 flex item，天然同一竖轴。**不要**用「`::after` 绝对定位 + `left:50%` + `translateX(-50%)`」补标签——卡片内侧的点击区 `paper-button` 是固定 46px 宽、在更宽的格子里靠左对齐，标签按格子居中就必然比图标右偏 `格宽/2 − 23`px（421 外屏实测偏 13px，肉眼就是「文字全歪在图标右边」）。
- **点击区尺寸**：`paper-button` 统一压到 `46×44`（原本 50×50）。图标 24px 在 50px 框里上下各留 13px，图标到文字的空隙显得过大、像两块分离的内容；44px 收紧到 10px，且触摸目标仍够。
- **图标中文标签**：卡片只给图标配 tooltip，手机上既无 hover 也没法看提示，10 个图标全是无字图形。用 `.icons-list > *::after`（`position: static`，作为 flex 列的第二项）补中文：
  ```
  清扫 / 暂停 / 停止 / 回充 / 定位 / 水量 / 1 次 / 2 次 / 地毯 / 续扫
  ```
  ⚠️ 这些文字按 **nth-child 顺序**硬编码绑定，不是读配置里的 `label`。一旦增删图标（比如补上风速菜单），标签会整体错位，必须同步改这份顺序表。
- **「水量」格特殊**：它是 dropdown 形态，DOM 比别的格子多一个 inline 的 `xvmc-dropdown-menu`（17px 高），会把整行撑高 6px、图标压低 3px。压成 `display: block; height: 0` + 外层 `xvmc-dropdown-icon` 固定 46×44，触发层照旧压在图标位置可点，但不占高度。别改用 `position: absolute` 并在内部居中——外层会塌成 0 高，标签跑到图标上面去。
- **音量格的坑**：`number.di_bao_volume` 量程是 **0–10 档**（step 1，实体无单位），8 就是 80%。
  tile 的 `unit` 是显示用后缀，别标 `%`——会让人以为是 8%。现在标 `/10`，读作「8/10」。想显示 80% 只能加 template sensor。
- **状态块**：左圆形图标 + 右两行文字（注意别放和按钮重复的东西：水量格与水量按钮重复过一次，现在放 `select.di_bao_active_map` 当前地图），规格照抄 mushroom（`mushroom-shape-icon` + `mushroom-state-item` + `mushroom-state-info`）：
  - 圆 36px、图标 20px、`border-radius: 50%`，对应 mushroom 的 `--icon-size` / `--icon-symbol-size` / `--icon-border-radius`；
  - 🔴 **圆变椭圆的两个真凶**（都试过，都踩了）：
    1. 卡片自带 `.tile-icon { padding-right: 5px }`（原本是图标与值之间的间距），而全局是 `box-sizing: content-box`，于是 36×36 实际渲染成 **41×36**，`border-radius: 50%` 画出来就是横向拉长的椭圆。必须 `padding: 0 !important` + `box-sizing: border-box !important`，间距改由 grid 的 `column-gap: 10px` 提供。
    2. `@media (max-width: 640px)` 块里残留一条 `.tile-wrapper { padding: 6px 8px !important }`，排在主规则之后，同优先级后写者胜 → 所有档位的格子 padding 被打回 6px，格子被压到 48px 高，圆上下只剩 6px，看起来"整格被压扁"。删掉它，手机档如需收紧只能写在与主规则同处或给更具体的选择器。
  - 尺寸校验：`getBoundingClientRect()` 的宽高必须相等；`getComputedStyle` 的 `width/height` 相等还不够，`content-box` 下 padding 会加到外框。

  - 标题 13px/500/primary-text，值 12px/400/secondary-text，都 `nowrap + ellipsis`，行高 1.3 / 1.35；
  - 布局 `flex row` + `align-items: center` + `gap: 10px`，右侧文字块 `flex-direction: column`——正是 `state-item` 的 `.container` / `.info` 写法。
  - ⚠️ 卡片原 DOM 把图标和值塞在同一个 `.tile-value-wrapper` 里、标题在外层，所以不能像 mushroom 那样直接 flex。这里用 `display: grid` 把图标提到第 1 列跨两行，并对 `.tile-value-wrapper` 用 `display: contents` 让两个孩子直接进 grid。
  - ⚠️ 圆底颜色：**HA 2026 已经没有 `--rgb-red/--rgb-green/...` 这套色板变量了**（只剩 `--rgb-primary-text-color` 这类语义三元组）。现在用的是 `--ha-color-<name>-<step>` design token，而且只导出了 green / orange / red / primary / neutral 五组，凑不齐 6 色。所以圆底用 `color-mix(in srgb, var(--tile-ink) 24%, transparent)` 从每格自己的 ink 调浅，前面留一条 `rgba(110,110,120,.18)` 兜底（不支持 color-mix 时退成中性灰，图标仍可辨）。实测这台设备 color-mix 是生效的。
  - 卡片用 `--card-background-color` 白底 + `inset 0 0 0 1px var(--divider-color)`；压在灰底上浅彩圆会发闷，白底才清透。
  - 6 色分配：电量绿 / 面积蓝 / 累计清扫紫 / 时长橙 / 水量青 / 音量蓝灰；深色模式把 ink 换成 300 档亮色（#81c784 等），圆底自动跟着变暗彩。
- **列数**：桌面 6 列等分；`max-width: 960px` 起降为 3 列两行（549px 宽的 6 列只剩 91px，圆+两行根本放不下）；`≤640px` 也是 3 列两行，6 个全部保留（只显示 3 个会缺信息）。
- **高≤580px（内屏带地址栏 861×530）**：3 列状态块每格只有 152px，圆收到 30px、字号 11px、padding 4px；同时把地图与控制栏的宽度预算换成 `(100vh - 296px)`。⚠️ 状态块改成两行后，非地图高度变了，306/272 这些老常数会让第二行被卡片底边切掉，必须同步重算。当前值：609 档 `100vh - 338px`、530 档 `100vh - 310px`、≤640px 手机档 `100vh - 354px`。⚠️ 每改一次 tile 的 padding/圆径，这三个常数都要跟着加，否则底部被切或地图白白缩小。
- **手机竖屏（≤640px）**：卡片改 `height: auto` 贴合内容（否则 430×932 这类长屏会在卡片内部上下各留 200px 死空），图标 5 列两行；地图、控制栏、状态块统一 `calc(100% - 28px)`，三者左右边距必须一致。

> 尺寸基准（Pura X Max）：内屏 2584×1828（12.8:9）、外屏 1848×1264（9:13.2），412ppi，DPR 3 → CSS 视口约 861×609 / 421×616；带浏览器地址栏时可用高度约 -80px。

- 房间名用短标签（主卧 / 次卧 / 客厅…），桌面 15px / 移动 13px，加白色 SVG 描边，避免压在地图家具纹理上看不清。
- 高亮色统一 `#0b57d0`；深色下地图 `brightness(.8)`，`.map-wrapper` 背景取卡片色——PNG 有约 2px 透明边，若沿用浅色 secondary 背景会在深色下露出破框。

完整可用配置见 [科沃斯官方风格仪表盘示例](../ecovacs_core_dashboard.yaml)。

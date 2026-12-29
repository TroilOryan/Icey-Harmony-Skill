> **分册：`harmony-slider`** ｜ Slider（调节滑条 + 媒体进度 scrubber）设计口径。2026-12-29 由 Icey-Browser 定案沉淀：
> 用户点名「主页设置 → 图标圆角」滑条为 slider 基本设计原则，Icey 系项目一切调节类滑条照此实现；
> **Icey-Player-Harmony 的 slider 改造以本册为基准口径移植**。改动本口径需用户确认。

# Slider 基本设计原则（Icey 系统一口径）

## 适用范围

- **调节类滑条**（本册主体）：设置页/设置面板里的数值调节控件——图标大小、图标圆角、显示数量、Logo 大小/透明度、
  字号、行距、亮度、倍速、音量等。
- **媒体进度 scrubber**（衍生变体）：视频/音频进度条。交互协议同源（§四.6 强制），视觉允许按播放器深底场景
  适配（§六）。
- 上游组件库里的通用 Slider（如 Icey-Browser `design/` HAR 的 `JuSlider`/`JuSettingGroup`——entry 内零引用）
  不属本口径管辖；应用页面一律用本册口径。

## 参照实现（出处，读代码对齐用）

均在 `D:\Code\Icey-Browser`（aira fork 基座）：

| 场景 | 位置 |
| --- | --- |
| **图标大小 / 图标圆角（基准样板）** | `entry/src/main/ets/app/components/settings/HomeNativeSettingsContent.ets` → buildIconSizeSlider / buildIconRadiusSlider（规格常量在文件头部，40/20/10/16） |
| 最近关闭上限（离散档位变体） | 同文件 → buildRecentlyClosedLimitSlider |
| Logo 大小 / 透明度 | `.../app/components/settings/HomeLogoSettingsScreen.ets` → buildScaleSection / buildOpacitySection |
| 阅读面板 字号 / 行距 / 亮度 | `.../app/components/reading/ReadingSurfaceSettingsPanel.ets` |
| 媒体 scrubber（例外形态） | `.../app/components/browser/BrowserVideoAssistantPlayerOverlay.ets` → buildTimeline + handleTimelineChange |

四处调节滑条规格常量完全同值（40/20/10/16），是事实标准；新增滑条直接复制基准样板属性链。

## 一、视觉规格（硬数字统一，勿自创数值）

| 属性 | 值 | 说明 |
| --- | --- | --- |
| `style` | `SliderStyle.InSet` | 内嵌厚轨形态；**调节滑条禁用默认 OutSet**（唯一 OutSet 是媒体 scrubber 例外） |
| `height` | 40 | 组件总高 |
| `trackThickness` | 20 | 轨道厚度 |
| `trackBorderRadius` + `selectedBorderRadius` | 10（两处都设） | = 厚度一半，全圆角；**漏 selected 会出现直角已选段** |
| `blockSize` | 16×16 | 圆形滑块，宽=高 |
| `step` | 1 | 恒为 1；细粒度用比例换算表达，不改 step |
| `width` | `'100%'` | 水平缩进由容器 padding 给，滑条上不叠 margin |

## 二、色彩三角色（主题管线订阅，禁硬编码色值）

| 角色 | 属性 | Icey-Browser AppStorage 键（默认值） |
| --- | --- | --- |
| 已选轨道 | `selectedColor` | `browserThemeAccentColor`（`#0A59F7`） |
| 滑块 | `blockColor` | `browserThemeOnAccentColor`（`#FFFFFF`） |
| 未选轨道 | `trackColor` | `browserThemeControlBackgroundColor`（`#EEF2F6`） |

- 宿主组件用 `@StorageProp` 订阅三键，深浅色/换主题即时跟随（其他项目用各自主题管线的**同语义角色**对齐，
  不跨项目硬拷键名）。
- 特殊面板（如阅读器自定义纸色）允许替换 trackColor/selectedColor 来源，但必须走主题派生
  （Icey-Browser 参照 ReadingSurfaceSettingsPanel `resolveSliderSelectedColor`），不许裸写色值。

## 三、布局结构（设置卡片内一行）

```
SettingsGroupCard（卡片宿主）
└─ Column({ space: 12 }) + padding { left:16, right:16, top:14, bottom:14 }
   ├─ Row（标题行）
   │  ├─ Text 标题：fontSize 16 / FontWeight.Medium / 主文字色 / layoutWeight(1)
   │  └─ Text 实时值：fontSize 14 / 次文字色（如 "30%"，随拖动即时刷新）
   └─ Slider（§一 规格属性链）
```

- 标题行与滑条间距 12；整行 padding 16/14 与卡片内其他设置行对齐。
- 独立卡片形态（Logo 设置页）：容器 padding 14/14/14/10 + `backgroundColor(controlBackground)` 圆角卡。
- 两侧图标款（亮度）：图标 22 + `margin 8` 夹滑条（`layoutWeight(1)`）。
- 三种形态滑条本体规格一律不变。

## 四、交互协议（改造时逐条核对）

1. **Moving 预览 · End/Click 落盘**：`onChange(value, mode)` 里 `Moving`（含 `Begin`）只更新 `@State` +
   AppStorage（界面实时预览，含标题行右值），**禁写持久层**；`mode === SliderChangeMode.End ||
   mode === SliderChangeMode.Click` 才 commit 到 repository/preferences。
   理由：Moving 高频落盘打爆 IO；End 才预览则拖动全程无反馈。
2. **Click 与 End 同权**：点击轨道跳值漏掉 Click 分支 = 点击跳值不保存。
3. **值域换算收敛 ViewModel/Policy**：比例↔滑条整数双向换算写成纯函数（`ratioToSliderValue` /
   `sliderValueToXxx`）收敛在 ViewModel 或 Policy 层，UI 只调函数，不内联散落。
4. **禁用态成对出现**：`.enabled(false)` 必伴 `.opacity(0.48)`（只给 enabled 视觉零反馈）；级联禁用沿用
   resolveDependentControlEnabled 模式（总开关关 → 子滑条淡出禁用）。
5. **落盘走 commit() 包装**：busy 门控丢弃重入请求 + 成功应用快照 + 失败回滚 `getSnapshot()`
   （参照 HomeNativeSettingsContent.commit）。
6. **scrubber 防回环（媒体进度强制）**：拖动中（Begin/Moving）置 `scrubberActive = true` 屏蔽外部进度回写，
   End/Click 才执行 seek 并复位。不加门控 = 播放进度回写与滑条 onChange 互相触发死循环。

## 五、离散档位变体（枚举档位，如「最近关闭上限」「倍速」）

- 滑条值 = 档位下标（min 0 / max `OPTIONS.length - 1` / step 1），双向换算收敛在 Coordinator
  （`resolveXxxSliderIndex` / `resolveXxxForSliderIndex`）。
- 标题行右侧实时值显示**语义值**（如 "5 项"）。
- 滑条下加**刻度标签行**：每档一个 `Text`（fontSize 11 / 次色 / 居中 / `layoutWeight(1)` 等分），与轨道刻度
  一一对齐。

## 六、媒体 scrubber 变体（player 进度条改造口径）

- §四.6 防回环协议**强制**。
- 视觉按播放器深底场景适配：可保留细轨 OutSet（Icey-Browser 现状：OutSet / 高 22 / 单色控制色）或评估改
  InSet——形态属口径变更，**改前问用户**；但**三色角色、全圆角轨道（radius=厚/2）、16×16 滑块**必须继承。

## 七、封装建议（player 改造时）

现状各处滑条样板重复（三组同值常量 + 同款属性链）。改造 player 时建议先抽共享 `SettingsSliderRow`
构造器/组件（标题/实时值/规格属性链/onChange 协议收敛一处），再按参照实现逐处替换。

## 八、禁忌清单（勿反向"修正"）

1. 调节滑条勿用默认 OutSet（§一）。
2. 勿硬编码色值——主题三角色管线是唯一色源（§二）。
3. 勿在 Moving 里写持久层；勿漏 Click 分支（§四.1/.2）。
4. 勿只设 `trackBorderRadius` 不设 `selectedBorderRadius`（§一）。
5. 勿只写 `.enabled` 不写 `.opacity`（§四.4）。
6. 勿把值域换算散进 UI 层（§四.3）。
7. 现存偏差（Icey-Browser：小说阅读器速度滑条未设规格、阅读亮度滑条 onChange 无 mode 分流）在按本册改造前
   **不算错**，勿顺手统一打乱现状；下次触达该面板时按本册补齐。

## 九、坑点备案

- **7 位非法色值会被运行时静默丢弃**（Icey-Browser v28.4 实锤 `#2B10206`）：颜色字面量必须 3/5/6/8 位 hex，
  写错不报错、渲染直接缺色。
- **设置持久化两条腿**（通用铁律 6 同源）：新键 `AppStorage.setOrCreate`（`set` 对未初始化键静默失败），
  落盘 `applyRecord` + `flushToPrefs` 两处都要有，漏一处 = 重启复原。

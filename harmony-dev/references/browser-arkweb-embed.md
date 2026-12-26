# Browser：ArkWeb 嵌入 + HDS 导航栈迁移 + 系统材质光感（Icey-Browser 实证）

> 适用：鸿蒙浏览器/内嵌 WebView 类 App 的架构搭建与迁移。全部结论来自真机实测迭代（v11~v18 八轮装机取证）。
> 组件真源参照同库 player 工程（`TitleBarStyles` / `MaterialLayer` / `SettingsManager.materialFor`）。

## 1. HdsNavigation 包裹 ArkWeb 全屏主页

- 根包 `HdsNavigation(pathStack)`：**home destination 放浏览器主界面**（Web 全屏沉浸 + 悬浮 chrome），`hideTitleBar` 保沉浸。
- Web 全屏沉浸与 HDS 安全区避让的配平：`ignoreLayoutSafeArea` 会连内容避让一并关掉——子页内容要**手动避让**（首项 padding = safeTop + 标题带高），否则内容被标题栏叠印（真机实锤）。
- 子页跳转栈语义：入口用 `pushPathByName`；**子页内再跳子页用 `replacePathByName`**（Back 恒落主页，防栈叠错序）。API 坑：`replacePathByName(name, param: Object)` 不吃 null，传 `{}`；`pushPathByName(name, param: unknown)` 可 null。
- 自绘标题栏/返回钮/转场动画全删——栈自带（push/pop 转场+返回手势）。返回手势收口：`pathStack.size() > 0` 先 pop 再走页面自己的返回语义。

## 2. 子页标题栏构造器移植模式（player → 新项目）

- 真源：player `TitleBarStyles.ets buildSubPageTitleBar(mainTitle, transparentScrollMask, …)`——HDS 大标题、圆形糊化返回钮、透明滚动蒙层（maskExtraHeight=28）、滚动渐变糊化（`ScrollEffectType.GRADIENT_BLUR`）全内置。逐参数移植成新项目版，参数裁到最小。
- `HdsNavDestinationTitleMode.MINI` release 包无导出 → `titleMode(100)` 数值口径。
- 内容避让：`buildSubPageTitleBar` 挂载后内容区不会自动让出标题带——首项手动 padding 配平，滚动蒙层负责滚过时的过渡。

## 3. 系统材质真光感（禁半透明假光感）

- 统一走 `MaterialLayer`（scope 'system'）+ 档位查询（player `SettingsManager.materialFor`）：
  弹窗标题带、工具栏、胶囊底座、底部操作条同一管线。
- 挂法：`Stack { MaterialLayer(scope 'system') ; 内容 }`，内容文字 `hitTestBehavior(None)` 让点击落 Stack；档位变化用 ForEach key 重建。
- 结构体 `Text.fontColor` 只吃单值不吃数组；档位枚举真机黑块风险见 §6。

## 4. Web 区「硬截断+羽化」方案（vs scrim 注入）

| 方案 | 做法 | 代价 |
|---|---|---|
| 全屏 Web + scrim 染色/糊化层 | Web edge-to-edge，滚动内容透过 chrome 带，靠注入 scrim+inset 避让 | 需要维护 Web 内 CSS 注入 + inset 管线；观感浑浊、渐变范围难收 |
| **硬截断 + 带缘羽化（定案）** | Web 高度截断到 chrome 带上方，带缘 24vp 五档缓变 linearGradient 羽化 | 网页零干预、注入管线整体退役（值归零保留可回切）、观感干净 |

- 互斥语义：布局截断生效时 **inset 注入必须归 0**（双避让会让网页底栏位置错乱）。
- 羽化禁用 Scroll `fadingEdge`（滚动渐隐会吞内容）——用静态 linearGradient Row（`HitTestMode.None`）。
- 常量集中（羽化宽/带高/scrim alpha 各一个模块常量），装机观感迭代只改数值。

## 5. UA 预设与移动版判定

- `Phone` + `Mobile` 是站点判移动版的**决定性字段**（华为官方 FAQ 实证）：带尾→m 站，无尾→桌面站。
- HarmonyOS 手机预设建议：`Mozilla/5.0 (Phone; OpenHarmony 5.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36 ArkWeb/4.1.6.1 Mobile HuaweiBrowser/5.1.7.304`。
- 验收基线要跟预设语义走：手机版预设出 m 站 = **预期行为**，别当 bug 修。
- UA 应用链打点（apply/changed/controllerAttached）常驻 hilog——UA 类 bug 无日志无从定位（实测教训）。

## 6. 编译与取证坑（实锤）

- `sys.symbol.ellipsis` 不在符号表 → `ellipsis_circle`（合法名查 SDK `sysResource.js`）。
- `@Builder` 内禁语句（10905204）——builder 里不放日志/赋值，打点挪调用点。
- `HdsNavDestinationTitleMode.MINI` release 无导出 → 数值 100。
- **增量编译缓存地雷**：零引用文件的旧函数签名不报错，一被引用（或 clean 全量）就炸——改签名后必须 clean 全量验证。
- promptAction：优先 `UIContext.getPromptAction().showDialog`（无弃用告警），回调类型 `promptAction.ShowDialogSuccessResponse`。
- uitest 点击坐标是**物理像素**；snapshot ~1s/帧抓不到转场中段——转场观感转真机肉眼验收。
- hilog 取证统一 AppLogger tag；页内日志可拉应用文档目录落地文件兜底。

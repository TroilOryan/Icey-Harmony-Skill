# PC（2in1）桌面顶带 / 自定义标题栏完整范式

> 源项目：Icey-Browser（HarmonyOS 浏览器，2in1 桌面形态）。全部条目为真机/编译实测沉淀，
> 含用户逐轮口径裁决。手机端沉浸悬浮方案见 `harmony-material-layer.md`——
> **手机=悬浮光感、PC=布局截断顶带，两套方案互斥，勿互相移植。**

## 结论（先读）

1. **PC 顶带 = 布局级硬截断，不做悬浮、不做渐隐。** Web 区 `.padding({ top: pcTopBandVp() })`
   让内容顶到带下缘（内容不滚入带下方）；顶带是**常显截断带**，桌面惯例=硬边。
   用户原话定案：「电脑端顶部栏别做渐隐，内容又没法从它下面滚动过去」→ PC **不画带缘过渡条**，
   过渡条常量只允许手机分支消费。
2. **整带纯色，交互件才上光感。** 顶带 Stack 底 = 纯色（浅 `#E7E8EA` / 深 `#191919`，
   取 player 色板 buttonBg / 深色卡片值——「不是纯白纯黑」）。
   历史教训：整带走 MaterialLayer 真光感 → 常显截断带上光感无从体现且观感发灰，被纯色口径取代。
   但**按钮/胶囊/地址栏等交互件仍必须 MaterialLayer 光感承载**（scope 'system'），「禁半透明假光感」不变。
3. **行高真源单点：宿主模块常量，@Prop 注入组件。** `PC_TOOLBAR_ROW_VP=48` / `PC_TABSTRIP_ROW_VP=40` /
   `PC_BOOKMARK_ROW_VP=36` 只在宿主 Index 声明；组件不持常量（避免双真源漂移）。
   `pcTopBandVp()` = 工具行恒有 + 书签栏（**常驻恒加**）+ 水平标签条（`tabLayout===Horizontal` 才加），
   Web 截断高度与 DesktopTopBar 渲染行**同源求和，永不失配**。
4. **合并标题栏（hideTitleBar）+ 窗口控制按钮让位。** 2in1 合并系统标题栏后，最小化/最大化/关闭
   按钮悬浮在顶带右上——水平标签条 chips 满宽会钻进按钮热区 → 标签条右侧让位
   `PC_TABSTRIP_RIGHT_INSET_VP=96`（只注入标签条一行；工具行/书签栏在按钮区下方不用让位）。
5. **组件全只读、回调单通道。** DesktopTopBar / HorizontalTabStrip / DesktopUrlBar 数据一律 @Prop 快照
   只读渲染，一切变更经回调交宿主操作 @State 源（同 VerticalTabBar 口径）。组件里**禁写数据**。
6. **PC 形态门控**：`DeviceProfile.is2in1()` 静态缓存，宿主 `isPc()` 分支决定整组件挂不挂
   （不挂时手机走悬浮光感地址栏+工具栏，零开销）。

## 架构（Icey-Browser 实装）

```
Index mainContent Stack
├── Web 区（PC 分支 .padding({top: pcTopBandVp()}) —— 布局级避让）
└── DesktopTopBar（Stack 直子，position 钉顶）  ← 仅 isPc() 渲染
    ├── [垂直形态] 页面标题行（tabStripRowVp 高，替代 chip 条位置）
    ├── [水平形态] HorizontalTabStrip（chip 标签条）
    ├── toolbarRow：左簇(后退/前进/刷新/主页) | DesktopUrlBar layoutWeight(1) | 右簇(收藏star/菜单)
    └── bookmarkRow：常驻占高（空态引导文案）
```

- **垂直标签形态**：顶带第一行显示当前页标题（`showPageTitle`），侧栏收起时行首补
  open_sidebar 展开钮（26×26 玻璃钮）。水平/垂直两形态互斥占同一行位。
- **书签栏常驻占高**（空态显示「暂无书签，点击工具栏 ⭐ 收藏当前页」）。教训：曾按
  `bookmarks.length>0` 门控 → 与 `pcTopBandVp()` 恒加 36vp 失配，无书签时 Web 顶部留空洞。
  **渲染行与求和函数的行显隐判据必须逐行一致。**

## 关键实现细则

### 按钮三件套（DesktopToolbarButton）

- 36×36 圆角 18，MaterialLayer scope 'system' 承载层 + SymbolGlyph 图标 20vp。
- **承载层 ForEach key 重建模式**（照抄 BrowserToolbar）：`ForEach([this.materialLevel], …,
  key => `dtopbtn-${kind}-${lv}`)` —— systemMaterial 对同节点换对象**不重应用**，
  材质挡位变化必须整层重建。所有交互件（菜单键/地址栏/新建钮/展开钮）一律此模式。
- hover 反馈 = 壳层 backgroundColor 微染（`#14000000` / `#22FFFFFF`），**不是材质面**——
  材质铁律不约束 hover/press 态。禁用键不响应 hover，disabled 图标 40% 透明。
- 图标**静态映射**（if/三元返回 `$r('sys.symbol.*')`），禁动态拼接符号名（编译期校验，
  写错只显示空白）。符号名先查 SDK `sysResource.js` 符号表。

### 主题深浅锚点

组件不订阅 ThemeManager 实例，用 **`@StorageLink('themeColorsVersion')` 版本号参与求值**：

```ts
private pick(light: string, dark: string): string {
  const stamp = this.themeVersion;               // 依赖收集锚点，防被 tree-shake
  return (stamp >= 0 && ThemeManager.isDark) ? dark : light;
}
```

版本号由 ThemeManager.applyThemeMode `setOrCreate` 递增。⚠️ 不写锚点直接读静态 isDark，
深浅切换不会触发重渲染。

### DesktopUrlBar（地址栏，两态）

- 与手机 AddressBar **演化解耦**：手机=纯展示+搜索入口；PC=真输入框。两态：展示（URL Text）
  ↔ 编辑（TextInput 全选，Enter 提交，失焦退出）；搜索/网址归一由宿主 navigate 负责，组件透传原文。
- 两态同 Stack 叠放 → **各包一层 Row** 承担横向排布（Stack 子组件全叠同一位置，曾出
  「图标和文字重叠」）。去 `.alignContent(Alignment.Start)`——Start 对齐把子组件钉在完整边界
  x=0、**无视 padding**，padding 改多大都没用（贴边问题四轮反馈的根因）。
- 编辑态细节：`requestFocus('desktopUrlInput')` + 延迟 300ms `setTextSelection` 全选
  （防 IME bind 时序）；xmark `onTouch Down` 置 `suppressBlur` 守卫（pointerdown 先于 blur，
  blur 延迟 120ms 退出时据此跳过一次，防「点 × 先触发 blur 把 × 的 onClick 吃掉」）。
- **跨组件焦点请求走 AppStorage 信号键**：struct 无 ref 不能被宿主直调 → 宿主把
  `pcUrlBarFocusRequest` 版本号 +1，组件 `@StorageLink + @Watch` 触发 requestFocus（Ctrl+L 用此通道）。
  信号键由宿主 aboutToAppear `setOrCreate`（@StorageLink 初值时序口径）。

### HorizontalTabStrip（chip 标签条）

- chip = favicon/占位字母块 + 标题 + xmark 关闭；活跃 chip = 8 位色高亮底（带为纯色，
  chip 不叠材质；若带是材质则高亮底是既定语言，**勿双材质过深**）。
- 关闭钮 Stack 壳 `hitTestBehavior(Block)` 阻断冒泡，防「点关误触切签」。
- **chip 宽度按视口均分**：每枚份额 = `(条视口宽 - 60) / 枚数 - 56`，区间 [96, 280]；
  viewW 由 Scroll `onAreaChange` 实时回写（窗口缩放自动重排）。历史口径：固定 140 起步
  按枚数递减 → 用户实测「还有空间却提前截断」后改为均分。
- 新建钮双位：内联紧跟末枚 chip（随内容滚走）+ 内容满宽后钉住条尾一枚接管（Chrome 同款），
  `onAreaChange` 比内容宽/视口宽判溢出。
- 增删动画：chip 挂 `TransitionEffect` 非对称入场（缩放+淡入）/退场（淡出+缩放），ForEach 自动触发。
- 右键菜单（`bindContextMenu(builder, ResponseType.RightClick)`）：@Builder + MenuItem.onClick
  纯文字铁律；**builder 值参数非响应式**（菜单弹出时重建无碍，勿把随状态变化的 UI 封值参数）。
  菜单项动作全部走宿主回调单通道（重新加载/复制链接/关闭/关闭其他/关闭右侧）。

### 宿主接线（单通道映射表）

| 组件回调 | 宿主动作 |
| --- | --- |
| onSubmitUrl | navigate(u)（归一 → controller.loadUrl + 记历史） |
| onBack / onForward | controllerOf(activeTabId) + accessBackward/Forward 判定 + 转场包裹 |
| onReload / onHome | controller.refresh() / navigate(HOME_URL) |
| onToggleBookmark | BookmarkManager.toggleBookmark + refreshBookmarks |
| onOpenBookmark / onDeleteBookmark / onCopyBookmark | navigate / removeByUrl / 剪贴板 |
| canGoBack / canGoForward | **histVersion 锚点驱动**的派生函数（Web 事件不直接刷 UI，第二层观察坑兜底） |
| onSelectTab / onCloseTab / onCloseOthers / onCloseRight / onReloadTab / onCopyLink | 宿主 @State tabs 单通道操作 |
| onNewTab / onNewIncognito / onOpenSettings / onDevTools / onOpenBookmarks… | 宿主路由/面板 |
| onReopenClosed | 关闭存档栈 pop + createTab；栈空 `enabled:false` 置灰（MenuElement.enabled 实证生效） |

## 坑点速查

| 坑 | 结论 |
| --- | --- |
| 整带 MaterialLayer 光感发灰 | 常显截断带用纯色底；只交互件上光感 |
| 无书签时 Web 顶部空洞 | 书签栏常驻占高，求和与渲染判据逐行一致 |
| chips 钻进窗口控制按钮热区 | 标签条右侧 inset 让位（工具行/书签栏在下不用） |
| 地址栏图标与文字重叠 | Stack 两态各包 Row；禁 alignContent(Start)（无视 padding） |
| 点 xmark 无效 | blur 先于 click → suppressBlur 守卫 + blur 延迟退出 |
| 深浅切换按钮不变色 | themeColorsVersion 锚点必须参与求值 |
| 材质挡位切换不生效 | 承载层 ForEach key 编入挡位，整层重建 |
| canGoBack 不刷新 | 派生状态挂 histVersion 锚点驱动，不依赖 Web 事件直刷 |
| 动态拼符号名空白 | 静态映射 + sysResource.js 先核实 |
| 标签提前截断/留大空白 | chip 宽度按视口均分 [96,280]，onAreaChange 回写 viewW |

## 验收清单

- [ ] is2in1 判定分支：手机形态无 DesktopTopBar，走悬浮光感方案
- [ ] pcTopBandVp() 与 DesktopTopBar 实际渲染行逐行同源（水平/垂直两形态、有无书签全测）
- [ ] Web 内容不滚入顶带下方；顶带无渐隐无过渡条
- [ ] 窗口控制按钮三键不与 chips 重叠；点击不穿透
- [ ] 深浅主题切换全部组件变色；材质挡位切换整层重建生效
- [ ] 地址栏：点击进编辑全选、Enter 提交、失焦退出、× 可点、Ctrl+L 聚焦
- [ ] 标签条：chip 自适应、关闭/新建动画、右键菜单全项、关闭钮不误触切签
- [ ] 书签栏：空态引导、chip 点击导航、右键三动作

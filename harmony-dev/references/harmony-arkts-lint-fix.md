> **分册：`harmony-arkts-lint-fix`** ｜ 原独立技能 `harmony-arkts-lint-fix`，2026-10-03 合并进 `harmony-dev`。
> 触发场景见入口 `SKILL.md` 的路由表。

# HarmonyOS ArkTS 严格模式编译错误修复

## 触发场景
- DevEco 构建报大量 ArkTS Compiler Error / hvigor Rollup Error
- 从 Flutter/Web 移植到 HarmonyOS 时报错风暴
- 成片诡异级联错误（UI component cannot be used / Cannot find name xxx）
- **真机运行时崩溃**：`TypeError: undefined is not callable` / `Cannot read property of undefined`，
  尤其"打开某个弹窗/菜单立刻闪退"（多为 `this` 归属问题，见 @Builder 规则）
- **状态/手势/焦点类静默失效**（2026-10-30/31 批）：开关打开了界面没反应、当前行钉死、
  切歌残留上一首内容、手势完全不识别、空格键无反应、启动闪退 `requestFocus`（§13~§16）
- 重启后档位/样式恢复错乱（持久化竞态，§14）

## 核心诊断原则
1. **先找根错误，级联后清**：成片 10505001/10905236（如 "Row cannot be used"、"Cannot find name margin"、"Scroll only one child"）几乎都是某文件/某组件**先发生编译错**的级联。用 `grep -oP "At File: E:[^ ]+" buildlog.txt` 按文件统计，先修每个文件的**第一个非级联错误**（尤其自定义组件自身文件，如 GlassCard.ets 失败会污染所有调用页）。
2. 每次让用户在 DevEco 重跑拿新日志，不要凭旧日志反复猜。

## 已知 API 铁律（本 SDK 已验证，按官方文档）
### 颜色
- `Color($r('app.color.x'))` **非法** → 直接用 `$r('app.color.x')`（Resource 可被 .fontColor/.backgroundColor 接受）。`Color` 只是枚举，无构造调用。
- `blendOpacity` **在 Resource 和 ColorMetrics 上都不存在** → 在 base/dark 的 `resources/{base,dark}/element/color.json` 里定义带 alpha 的资源色（#AARRGGBB，如 92%→#EA+原色、12%→#1F+原色），代码用 `$r('app.color.card_bg_92')`。
- `ColorMetrics`（@kit.ArkUI）只有 `resourceColor/blendColor` 等，无 blendOpacity。

### cryptoFramework（@kit.CryptoArchitectureKit）
- 摘要：`createMd('SHA256')`（**无 createHash**）；`md.update/digest` 均 async 需 `await`。
- HMAC：`createMac('SHA256')`（**无 createHmac**）；`createSymKeyGenerator('HMAC')`；`convertKey` 返回 `Promise<SymKey>` 需 `await`；`mac.init/update` 需 `await`；`mac.doFinal()` **无参**，`await` 返回 `DataBlob`。
- 对称：`createCipher('AES256|GCM|PKCS7')`；`cipher.init/doFinal` async。
- 随机：`createRandom().generateRandomSync(16)` 返回 **`DataBlob`**（`{data: Uint8Array}`）→ `await` 后取 `.data`。
- `GcmParamsSpec`：字段 `iv/authTag/aad` 类型均为 **`DataBlob`**（需 `{ data: xxx }` 包装），且 **`aad` 必填**。
- `util.Base64Helper().decode()` 返回 **`Promise<Uint8Array>`**（需 await）。
- `utf8ToBytes`：`new Uint8Array(buffer.Buffer)` 报 ArrayBufferLike 不兼容 → `new Uint8Array(buf.buffer)`。
- 类型注解：`cryptoFramework.DataBlob/SymKey/SymKeyGenerator/Cipher/GcmParamsSpec/Mac` 可用；**`Hash` 不存在**（应为 Md，建议不写注解靠推断）。

### @Builder 规则（最易踩）
- **@Builder 方法体内禁止声明变量**（const/let）→ 报 10905209 "Only UI component syntax can be written here"。把计算移到**普通 private 方法**，在 UI 表达式里调用（方法调用 OK，如 `Text(this.buttonLabel())`）。
- **@Builder 方法体内禁止裸表达式语句**（连无声明的副作用调用、如埋点 `PerfProbe.bump('x');` 也不行）→ 报 **10905204** `'PerfProbe.bump('x');' does not meet UI component syntax`。⚠️ **错误码与上一条不同**（10905204 vs 10905209），别照错码找错方向。副作用要放**普通方法**或 `.then`/箭头回调里（2026-09-11 加性能埋点时实测）。
- **`@BuilderParam content` 的箭头里只能调 @Builder 方法，不能内联 UI 组件**（如 `content: (): void => { Row() {...} }`）→ 会炸 Rollup "Unexpected token"。正确：`content: (): void => { this.xxxContent(); }`，内容放独立 @Builder。
- **🔴 跨组件传 `@BuilderParam` 必须「箭头包一层」，禁止裸方法引用**（2026-09-15 真机闪退，**运行时**错误不是编译错误）——
  症状：`TypeError: undefined is not callable`，打开弹窗/展开菜单即闪退，栈落在 builder 体内**第一个 `this.方法()`**的位置。
  ```ts
  ✅ content: (): void => { this.formContent(); }   // 箭头 → 词法 this = 本组件
  ❌ content: this.formContent                       // 裸引用 → this 被换成接收方组件
  ```
  **根因**：ArkUI 转译器把**接收方组件**里的调用写成 `this.content.bind(this)()`，`this` 是接收方
  → 裸传的方法体内 `this.previewH` / `this.formTab` 全指向接收方（无此成员）。箭头**忽略 `.bind`**、保留词法 this。
  尾随闭包不受影响（转译后本身就是箭头），所以「多 @BuilderParam 改具名传参」那一轮最易引入。
  唯一豁免：builder 体**零 `this` 引用**时裸传安全（菜单类 onClick 全用模块级/静态调用即可，这也是 Player 「menu 内禁止 `this.方法`」的由来）。
  自查：`grep -n "content: this\.\|topContent: this\.\|cardHeader: this\.\|sheetSlot: this\."`（有命中即 bug）。
- **🔴 `bindMenu` / 其他 `@Builder` 闭包内的 `this` 未绑定 → 真机 `undefined is not callable` 闪退**
  （2026-09-14 CoverShapePicker 实证：`shapeMenu` 的 `MenuItem.onClick` 写死 `this.applyShape(card.value)`，
  `bindMenu` 的 Menu 闭包内 this 未绑定 → `this.applyShape` undefined → 点下拉瞬间闪退；日志：崩溃前一条是 `MenuItem CLK`）。
  判据：**日志出现「打开菜单/下拉瞬间闪退 + `xxx is not callable`」= 先怀疑闭包内 `this.方法`**。
  修复：菜单项 onClick 一律改调**模块级函数或静态方法**（`applyShapeFromMenu(value)`，逻辑与组件内方法一致：
  写设置 + 联动更新 AVSession）；组件树内（网格卡片 onClick 等）this 正常，不动。
  项目先例：AppearanceSettings 的 themeMenu/materialMenu 注释记载同一坑（bindMenu 闭包内 this 未绑定、
  组件方法 `this.applyTheme` 真机 undefined 闪退），其 9 处 withMenu 的 onClick 全走模块级函数/静态方法，
  唯 CoverShapePicker 漏改 —— **新增任何 bindMenu 菜单项，onClick 一律模块级函数/静态方法**。
- **🔴 `@Builder` 的「按值传递参数」是快照 —— 由状态算出来的值绝不能当参数传**（2026-09-16 实测：
  设置项下拉"选了之后内容变了、但下拉标签文本不变"，无任何报错，属**静默 UI 不刷新**类）：
  官方口径：**按值传递时状态变量的改变不会引起 `@Builder` 内部的 UI 刷新**。
  ```ts
  ❌ this.dropValueSmall(this.notebookLabel(), this.notebookItems())   // 值在调用点就算好 → 冻结在首帧
  ✅ @Builder notebookDrop() { Text(this.notebookLabel()) … }           // 值在 builder 体内现读
  ```
  参数只留**静态事实**（字段名、候选数组、下标这类不随状态变的东西）。
  ⚠️ 同族坑：`@Builder` 以值快照收「选中态」（`dirItem(label, selected)` 收 `selected`）→ 选中不切换，
  必须在体内读 `this.selectedXxx`。区分：这是**值快照**问题；下面那条是**宿主组件不重建**问题 ——
  两个症状都是"UI 不动"，但一个靠"值改成体内读"、一个靠"build() 链里内联引用一次"。
- **⚠️ `@BuilderParam` 里的状态，要「宿主组件 build 内联引用」一次才重建**（铁律 #34）：
  builder 经 @BuilderParam 交给子组件渲染时，宿主不重建就不会带上新值（表现为"点 tab 没反应"）。
  做法：`build()` 末尾挂一次内联读，如 `.opacity(this.formTab >= 0 ? 1 : 1)`。
- **调 `this` 归属类问题时，别猜——读本机构建缓存里的转译产物**（保留注释、可读）：
  `<module>/build/default/cache/default/default@CompileArkTS/esmodule/debug/entry/src/main/ets/**/*.ts`。
  它直接给出 ArkUI 生成的真实调用形态（`.bind(this)()` / `previewArea(parent = null)` / 尾随闭包→箭头），
  比翻文档快且确定；栈里的 `文件:行:列` 也能与转译产物逐行对上，用于定位「哪个 `this.方法()` 是第一个炸的」。
- `alignSelf` 只接受 **ItemAlign**（Start/Center/End），**不接受 HorizontalAlign/VerticalAlign**。
- **类体内不能声明 `const`/`let`**（报 10505001 `A class member cannot have the 'const' keyword`）：
  模块级常量一律写在 class **外面**（缩进也要对齐模块级，别留在类的方法之间）。
  ⚠️ 写进类体后不仅这两行报错，**引用它的地方还会连带 `Cannot find name 'XXX'`** ——
  看到「10505001 ×N + Cannot find name ×M」混在一起，先查这几个名字是不是被塞进了某个 class 体内
  （2026-09-16 实测：3 个常量误入 class → 该模块整体编译失败，整个 HAP 出不来）。

### 组件/属性
- **自定义组件的成员名不能与「通用属性方法」重名**（报 10505001 `Property 'x' in type 'Foo' is not assignable to the same property in base type 'CustomComponent'`）→ 改名（如 `size`→`iconSize`、`tabIndex`→`formTab`），同步改所有引用点。
  - 范围比「size/width/height」大得多：基类链带**全部通用属性方法**——`CommonMethod` / `CommonShapeMethod` / `ScrollableCommonMethod`（本 SDK `openharmony/ets/component/common.d.ts` 实测 **255 个**），含 `tabIndex`（焦点顺序，`:18815`）/ `key` / `id` / `opacity` / `animation` / `onClick` / `focusable` / `backgroundColor` / `border` / `margin` / `padding` / `zIndex` … 一律避开。
  - **判定口径（别一刀切改名）**：只查「该名字是不是某个 `*Attribute` / `CommonMethod` 类里声明的**方法**」。
    - 只是某接口的**字段**（`title`、`color`、`x`、`y`）→ **不冲突**，可放心用。
    - 落在**专用 Attribute** 上的名字（如 `tabBar` 只在 `tab_content.d.ts` 的 `TabContentAttribute`）→ **不冲突**，自定义组件里叫 `tabBar()` / `tabItem()` 的 @Builder 合法。
  - 自查脚本（逐行跟踪 `declare class|interface` 归属，只收属性类的 4 空格方法声明，再与 `@State/@Prop/@Link/...` 成员名求交集）：
    能在改名前一次性查出全仓潜在撞名，避免「改完一版 → 用户 Build → 又报一个」的往返。
    注意**第一版容易假阳性**：若把 common.d.ts 里所有 `^\s{4}(\w+)[:?]`**字段**也收进来，会误报出 `title`/`color`/`x`/`y`；务必限定在方法 + 属性类。
- 匿名对象字面量必须对应**声明的 interface/class**（10605038）→ 定义接口；动态字段用点访问（`params.icon=`），禁止 `params['icon']`（10605029）。
- interface 实例**不能传给 `Record<string, X>` 参数**（缺索引签名）→ http helper 的 query/body 参数类型改 `Object`，内部 `as Record<string, Object>`；或函数返回类型用具体接口（如 `Promise<HuaweiParseResult | null>`）。
- 路由页必须有 `@Entry`（main_pages.json 已列但文件缺 → 10905402）。
- **🔴 `@Entry` 页面 `build()` 根节点必须是容器组件**（2026-11-10 实测，报 10905210
  `the 'build' method can have only one root node, which must be a container component`）：
  把**自定义组件**（如封装好的引导/展示组件）直接作 `build()` 根 → 编译失败。
  包一层容器（`Column() { MyShowcase({...}) }.width('100%').height('100%')`）即可。
  静态对照 import/props 全对也拦不住这条——只有真编译能抓（QA 构建探测实证）。
- **🔴 卡片/表单页的模块级变量名会跨文件撞**（2026-09-16 实测，报 10505001
  `Cannot redeclare block-scoped variable 'NUM_OFFSET_Y'`，报错**指向两个不同文件**）：
  `entry/src/main/ets/widget/pages/` 下的卡片页（`form_config.json` 的 src 指向的 `@Entry` 文件）
  **不各自独立作用域** —— A 页与 B 页各写一次 `const NUM_OFFSET_Y = 2` 就撞。同类名：
  `TODAY_RED` / `DATA_BLOCK_W` / `COLS`（同项目里 4x4 卡片也各有一份，只是当次错误列表截断没全报）。
  ⇒ 卡片页模块级常量**一律带卡片后缀**（`NUM_OFFSET_Y_1X2`），或把常量挪进组件内部。
  ⚠️ 这类错误**不在宿主文件里**，改"设置/宿主"需求时极易漏看 —— 收尾必须真跑一次构建。

- **🔴 自定义组件的尾随闭包之后**不能链式挂属性**（10505001 `Declaration or statement expected`
  + `Cannot find name '<方法名>'`，**报错点是该方法的第一个字符**）**
  ```ts
  MaterialCard({ ... }) { ... }.layoutWeight(1)   // ❌ 被解析成「语句」而非「链式表达式」
  MaterialCard({ ... }) { ... }.onCardTap(fn)     // ❌ 同上
  SubPageScaffold({ ... }) { ... }.bindSheet(...) // ❌ 同上（附录 D7）
  ```
  **只有内置容器（`List`/`Scroll`/`Column`/`Row`）才支持**尾随闭包后链式调用。
  **两种正确解法，按属性性质选**：
  1. **通用布局属性**（`layoutWeight`/`width`/`padding`/`margin`…）→ **外层包一个 `Column`/`Row`**
     承接，或把该属性写在内层的**原生组件**上；
  2. **组件自定义的回调/参数**（如 `onCardTap`）→ 走**构造参数**，不要挂属性
     （`MaterialCard({ ..., onCardTap: () => {...} })`）。这也顺带满足
     「跨组件传回调用箭头包一层」那条（避免 `this` 归属错误）。
  - **批量排查手法**（值得复用）：写脚本对全仓的自定义组件名按**花括号配平**找到闭合行，
    检查**下一行是否以 `.` 开头** —— 一次定位全仓同类问题（本项目实测仅 1 处）。
    ⚠️ 脚本一律用 **heredoc `python - <<'EOF'`**（`python -c "..."` 里引号/中文易被 shell 吃掉）。
  - 出处：附录 **D7**（`bindSheet`）、**LSN-025**（插卡片边界时 `}`→`}`→`.width()`）。
    本条是把「解法二（构造参数）」与「批量排查」补齐（2026-10-04 Icey-Reader 实测：
    同一天内在 `GroupManagePage` 与 `SettingsTab` **各踩一次**，第二次即属性回调）。

### ArkTS / 组件杂坑（2026-10-30/31 批，浮名/云阶移植实测）

- **通用属性不能挂在 `if` 块之后**（悬空）：`.padding(...)` 写在 `if {...}` 后面 ⇒
  10505001 `Declaration or statement expected` + `Cannot find name 'padding'`。
  属性必须紧跟组件；`if` 两分支**各自挂齐**。
- **自定义组件实例后不能直接链 `.margin()` 等通用属性**（2026-10-30 实测）⇒
  外包 `Column` 容器承接（与上文「尾随闭包之后不能链式挂属性」同根，解法都是"外层容器承接"）。
- **`Row` 没有 `flexWrap`** ⇒ 逐词流式排版用 `Flex({ wrap: FlexWrap.Wrap })` + `ForEach`。
- **`Line` 的 `startPoint/endPoint` 元组语法坑** ⇒ 画十字/直线装饰改用两个 `Rect` 叠（行为稳定）。
- **`Map` 的 `keys().next()` 需显式类型**（arkts-no-any）。
- **`Length` → `number` 要显式转换**：`onAreaChange` 等回调给的是 `Length`（`string|number|Resource`），
  arkts 禁隐式转换 ⇒ 显式转换后再参与数值计算。
- **下拉选项顺序与枚举值解耦**：`LABELS: string[]` 按下标对应枚举值 ⇒ 调整显示顺序就**选错档**。
  改**选项表 `{ style, label }`**，`ForEach` 绑 `style` 不绑 index；「关」就是关，
  **禁造「标准」档充数**（用户定案 2026-10-30：下拉里不该有"标准"，关闭就是关闭）。

## 静默失效与命中排查（编译通过但运行不对）

> 这类问题**编译零报错、日志无异常**，只能靠"看编译产物 + 按 zIndex/覆盖层列清单"定位。本工程（Icey-Reader）
> 已各栽过一轮，结论固化如下。项目专属内容（双内核/导入管线/数据模型）不在此列，见其 `docs/`。

### 1.5 ⚠️ 同形多分支的属性链必须逐项复制（2026-10-17 实报）
新加渲染分支（如 `iconSymbol` vs `icon`）漏抄既有分支的 `.margin({right:12})` ⇒ 文字缩进提前 12vp。
编译不报、只有真机观感暴露。复核 = 正则提取两分支属性链逐项 diff（详见 friend-apps-page §7.5）。

### 1. 🔴 struct 内禁用 `get` 访问器（命中率最高，2026-10-06 实证）
- **症状**：派生值取到 `undefined`（`fontSize(undefined)` ⇒ 整行/整块不渲染）/ 参与运算变 `NaN`
  （`scrollToIndex(NaN)` ⇒ 动作静默失效，目录不定位、进度上报坏值）。
- **根因**：ArkTS 把 `.ets` 编译成 `.ts` 时，**手写 `get` 访问器被整段丢弃**（@Prop 自动 getter 保留、
  普通方法保留、手写 `get` 一个都不留）。
- **修法**：派生值一律写**私有方法**（`this.xxx()`）或提前算进**普通成员**。
- **历史中招**：`BookCover.cellSize/colCount/titleX/titleY`、`ReaderKitPage.tocIndex`（目录不定位）、
  `ReaderPage.currentChapterIndex`（进度上报坏值）。
- **自查**：`grep -rn "get [a-zA-Z_]" entry/src/main/ets --include=*.ets`（struct 内手写 getter 应无命中）。

### 2. 🔴 自定义组件调用点的通用属性会生成合成节点 `__Common__`（吃命中）
- **症状**：父组件里给组件内部节点设了 `HitTestMode.None`，那块仍吃点击；**只写了 `padding` 的留白带**
  成了命中终点。
- **根因**：`TtsSubtitle({...}).padding({bottom:96})` 编译后生成 `__Common__` 合成节点包住组件，
  **合成节点无 hitTestBehavior 设置（默认 Default = 自身响应 + 阻止兄弟）** ⇒ 它的 padding 区也是命中区，
  组件**内部**的 None 管不到调用点这一层。
- **修法（两条缺一不可）**：① 不需要时**门控渲染**让该层根本不存在（`if (this.ttsOn)`）；
  ② 调 `zIndex` 让该接收命中的层**排在被吃命中的层之上**。
- **实例**：阅读页底栏 7 按钮全灭 —— 字幕层调用点 padding(96) 盖住底栏(88)，且字幕层 `zIndex(3)` > 菜单层 `zIndex(2)`。

### 3. `hitTestBehavior` 语义（不递归）
| 取值 | 自身 | 子节点 | 兄弟 |
|---|---|---|---|
| `Default` | 响应 | 响应 | **阻止** |
| `Block` | 响应 | **阻止**（连同自己按钮） | 阻止（相对父容器） |
| `Transparent` | 响应 | 响应 | 不阻止 |
| `None` | 不响应 | 不响应 | 不阻止 |
- `Block` 的"阻止兄弟"是**相对父容器** ⇒ 必须加在**整层**，只加小块无效。
- `None` **不阻止任何一方** ⇒ 挡不住下层 native surface / 子节点。
- 排查先问"命中停在哪个节点"（列全部整屏覆盖层含 `opacity 0`、按 zIndex 从高到低问）。

### 4. 🔴 `LazyForEach` 列表"整表刷新"只有一条真路（`.key()` 不是重建原语）
- **症状**：数据层全对（`@Watch` 触发、`books` 换了新数组），**屏幕条目数/内容不变**；
  空列表导入第一本会立刻显示、已有书再导入就不显示。
- **根因**：`.key('epoch_'+n)` 是**测试专用标识**（`@test`，编译器 WARN `key' can only be used for testing directories`），
  对渲染**零影响**。能真正销毁子树的原语只有 **`if` 的分支号** 和 **`ForEach` 的 key**。
- **正解**：外层套 `if (this.dataEpoch % 2 === 0) { A } else { A }`（两分支逐字同内容 ⇒ 分支号翻转即销毁重建，
  抽 `@Builder` 就不销毁了）；行内刷新用 `ForEach([\`k_${tick}\`], …)`（但 `Refresh` 只能一个子组件，包不住整个 List）。
- **数据源实例必须稳定**：`LazyForEach(source, …)` 创建时把监听器注册在**当时对象**上；
  `this.source = new Xxx()` 后旧实例仍被攥着 ⇒ 新书永远不出现、`notifyRowOf` 打空。
  ⇒ 实例建一次，用 `setRows()` 就地换数据。
- **别重建太勤**：打开书→`markRead`→阅读次数+1 这类不影响行结构的，无条件重建会**每次返回列表跳回顶部**
  ⇒ 用行签名（每行 key 拼起来）当判据，签名变才重建。

### 5. 带参 `@Builder` 根节点事件归属不确定
- **表现**：给带参 `@Builder` 的根节点挂 `onClick` ⇒ **点不动、无日志**。
- **口径**：**带参 `@Builder` 不挂事件，抽成 `@Component`**（组件边界 = 事件边界）。
  `layoutWeight(1)` 这类布局属性也必须挂在组件自己根节点、写在调用处无效。

### 6. 🔴 离屏截图 `getComponentSnapshot().get(id)` 被父容器 `height('100%')` 截断
- 父容器 `.height('100%')` 会把**自适应高度**的离屏子节点**截断到整屏高** ⇒ 长内容拦腰截断。
  承载容器必须显式给足高度（上界用「字数×行高」证明）。
- `.id()` **不要写在自定义组件调用点**（落到 `__Common__` 合成节点，截到的是容器）；透传进组件、打在**组件自己根节点**上。
- 渐隐/覆盖遮罩用**负 margin 叠**（占位高 0），别用 `height('100%')` 覆盖层（百分比按父级约束解析成"最大高度"把卡片撑爆）。

### 7. ⚠️ `fileIo.accessSync(path)` 返回 **boolean**（不存在返回 `false`，**不抛异常**）
- "不存在就建目录"不能写 `try { accessSync } catch { mkdirSync }`（catch 永不执行）⇒ 随后 `openSync` 报 `13900002`。
  ⇒ 直接 `mkdirSync` + 吞掉"已存在"异常。

### 8. 🔴 `clip(true)` 与 `.shadow()` 写在同一个节点 = 阴影被裁（2026-10-07 结构性发现）
- `clip(true)` 把自己节点的绘制（**含向外扩散的阴影**）一起裁掉 ⇒ 同节点写 `clip+shadow` 等于**没有阴影**。
- **为什么长期没发现**：旧阴影右下偏移被裁掉的是左上、右下仍露大半，读作"有效阴影"。改成无偏移/居中时才暴露。
- **修法**：需裁内容（图/渐变塞进圆角）→ **双层**（外层 Stack 做 size+borderRadius+shadow，内层 Stack 做 clip）；
  只想浮起 → 直接给外层容器加 `.shadow`，别在 clip 节点上加。
- ⚠️ `shadow()` 的 `offsetX` 对整行轨道必须 0（右偏让左端无阴影、右端重，读作整体歪）。
- ⚠️⚠️ **`.shadow` 的轮廓 = 它所在节点自身的形状**（2026-10-08 补）：圆角只写在内层
  「裁图节点」上、`shadow` 挂在外层**没有 `borderRadius`** 的容器上 ⇒ 阴影按**直角矩形**画，
  在卡的圆角外露出四个直角，读作「封面圆角了、但阴影衬托出矩形」（用户原话）。
  ⇒ **两处都要写 `borderRadius`**：内层裁内容 + **外层（挂 shadow 的那层）给形状**。
  排查：`grep -rn "\.shadow({" -B 6 entry/src/main/ets --include=*.ets`，逐处确认**同节点**有 `borderRadius`。
- ⚠️⚠️ **父滚动容器默认 `CONTENT_ONLY` ⇒ 阴影在 padding 区被裁**（2026-10-08 第三处独立成因）：
  官方文档原文：**「Grid、Scroll 的默认值为 `ContentClipMode.BOUNDARY`，List、WaterFlow 的
  默认值为 `ContentClipMode.CONTENT_ONLY`」**，而 `CONTENT_ONLY = 0` 的定义是
  **"Clip to content rect inside margin & padding"**（按**扣掉 padding 的内容区**裁剪）。
  ⇒ `List` 挂了 `.padding({ left:16, right:16 })` 时，子项阴影向左右扩散的部分落在
  **padding 区**⇒ **被裁掉**（症状：**只有左右被切平**，上下正常）。这与"父容器 padding 是
  阴影落脚点"的直觉**相反** —— **空间存在 ≠ 可绘制**。
  修法：`List().clipContent(ContentClipMode.BOUNDARY)`（= 裁到组件外框、**含 padding**、不含 margin）。
  ⚠️ 至此「阴影被裁」共**三处独立成因，别合并记**：① 同节点 `clip(true)+shadow`；
  ② shadow 节点无 `borderRadius`；③ 父滚动容器默认 `CONTENT_ONLY`。

### 10. ⚠️⚠️ `Tabs`/`HdsTabs` 的 `onChange` **在切换动画结束后**才触发（2026-10-08）

**症状**：左右滑动切 tab **不跟手** —— 内容页已跟手到位，**底部 tabBar 高亮才切**
（点击切换则读作"页面先过去、高亮过一会儿再亮"）。

**根因**（SDK 文档明写）：`TabContent` 的高亮若读 `currentIndex`，而 `currentIndex`
只在 `onChange` 更新，就必然滞后**整段动画时长**。

| 回调 | 触发时机 |
|---|---|
| `onChange(index)` | 切换动画**结束后** |
| `onAnimationStart(index, target)` | 动画**起手**（松手过阈值那一刻） |
| `onSelected` / `onUnselected` | 动画起手（Hds **6.1.0(23)** 起，低 compatibility 会闪退） |
| `onGestureSwipe` / `onContentDidScroll` | **逐帧** —— ⚠️ **HdsTabs 未透出**（仅标准 `Tabs` 有） |

**判据**：同页标题栏正常（读的是 `onAnimationStart` 写的 `chromeIndex`）、**只有底部高亮滞后**
⇒ 唯一差异就是读的索引不同。

**修法**：**tabBar 选中态与标题栏同源，都读 `chromeIndex`**（由 `onAnimationStart` 在动画起手
写 targetIndex）；`currentIndex` 只保留给受控 `index` 与 `onChange` 兜底。

- ⚠️ **做不到"拖动中随位移渐变高亮"**：需要逐帧的 `onGestureSwipe`/`onContentDidScroll`，
  HdsTabs 没透出。本修法把滞后收敛到**松手过阈值那一刻**，是 HdsTabs 上限。
- 排查：`grep -rn "currentIndex ===" entry/src/main/ets --include=*.ets`（tabBar 高亮读它即错）。

### 11. ⚠️ **订阅一个"从未被写入"的 `@StorageLink` 键 = 静默死代码**（2026-10-08）

**症状**：`@StorageLink('someKey')` 的组件"看着接好了"，但值**永远是初始值** ——
父页面改了对应状态，本组件毫无反应。**编译不报错、运行不报错、日志也没有**。

**根因**：`@StorageLink` 只订阅**键名**。若全项目从未 `AppStorage.setOrCreate('someKey', …)`，
该键不存在 ⇒ 本组件读到的是自己声明的默认值 ⇒ **永不更新**。

> **实证**：某组件订阅 `'homeCurGroup'` / `'homeCurSegment'` 想跟随父页面的分组切换 ——
> 但父页面的 `curGroup`/`curSegment` 是 **`@State`**（**不广播**到 AppStorage）。
> `grep` 该键**零写入点** ⇒ 分组联动是死代码，且**分段过滤完全没做**（取全库 ⇒ 混着别的类型）。

**口径**：**新增"订阅某键"前先 grep 该键的写入点**：
```bash
grep -rn "setOrCreate.*'<键名>'" entry/src/main/ets --include=*.ets   # 无输出 ⇒ 不能订阅
```
两条正路：① **由父 `@Prop` 透传**（状态本就在父手上；子组件不必理解任何筛选规则 ⇒
口径零漂移）—— **优先**；② 让状态持有者新增广播（适合跨页/跨组件多处消费）。

### 12. ⚠️ 枚举/档位的"钳制"写法会把新档位**静默吞掉**（2026-10-08）

**症状**：新增一档（如 `viewMode` 加"封面墙 = 2"），但**切换按钮点了没反应** ——
不报错、值也没写进去。

**根因**：老代码的白名单式钳制没跟上：
```typescript
// ✗ 旧写法：非 1 一律归 0 ⇒ 传入 2 被静默降级成 0
const mode = v === 1 ? 1 : 0;
```
**口径**：**加档位时同步审计所有钳制点**：
```bash
grep -rn "=== 1 ? 1 : 0\|> 1 ? 1\|<= 1" entry/src/main/ets --include=*.ets
```
更稳的写法是把合法值**显式列出**（`(v === 1 || v === 2) ? v : 0`）。

### 9. ⚠️ `aboutToDisappear` **不只**在"主动退出"时触发（2026-10-07 语义陷阱）
- 三种触发：① 用户主动返回（可预期）；② 进程被杀/崩溃（**不触发**）；③ **应用退到后台后系统回收该页面（照常触发）**。
- **后果**：任何靠"`aboutToDisappear`=用户主动离开"的判据**偶发失效**（用户说"有时候…"）。
- **修法**：读 `AppStorage('appInBackground')` 区分前后台 + 在"主动退出唯一入口"处显式再做一次
  （两道独立防线，任一条失效另一条仍正确；取不到键按保守方向——该做没做是破坏性的，多做一次通常不是）。

### 13. 🔴 组件 build / @Builder 内读设置键 = 死依赖（2026-10-30/31 三案复发，与 `harmony-material-layer` 铁律五同源）

**症状族**：开关打开了界面没反应 / 歌词当前行钉死不切换 / 切歌残留上一首内容 / 重启直进后布局按错误尺寸算 —— 全部编译零报错。

| 亚型 | 场景 | 修法 |
|---|---|---|
| a. **静态 getter 死依赖** | `isImmersiveLyricOn()` 读 `SettingsManager.xxx`（内部 `AppStorage.get`）出现在 build 分派里 —— ArkUI 只对 `this` 状态变量建依赖，键变化**不触发组件重跑** | 页面加 `@StorageLink('settings_xxx')`，分派读 `this.xxx`。**静态 getter 只能用在事件回调 / 非渲染路径** |
| b. **宿主普通方法喂 @Prop** | 宿主私有方法读非响应式数据源（如 `AudioEngine.currentPosition`）算行/字进度传子组件 `@Prop` ⇒ **永不更新**，当前行钉死 | **子组件自治**：内部 `@StorageLink('currentPosition')` + 16ms tick 现算，**值变化才写 `@State`** |
| c. **ForEach key 撞车** | key 只含 `sourceLineIndex+variant`，切歌后行文本变了但 key 仍是 `0_body/1_body…` ⇒ 组件复用旧闭包 = **残留上一首歌词** | `@State layoutEpoch`（文章重建时 +1）注入 key 强制全量重建（同 §4 的重建语义） |
| d. **aboutToAppear 读窗口尺寸** | 早于 App 广播 ⇒ 读到 0 ⇒ 行数公式 `max(1, floor(0/100))=1` ⇒ 重启直进整行缩成一块；切进去时窗口已就绪所以正常 = 「只在重启触发」 | **以窗口尺寸为输入的布局绝不能只在 aboutToAppear 读一次**：`@StorageLink('windowHeight') @Watch` 重建，`viewH<=0` 忽略 |
| e. **@StorageLink 同步是同步的**（口径） | 切换后读 `this.xxx` **已是新值** —— 按「旧值取反」判 toast 方向就反了 | 要「切前」语义：**先**用旧值算文案，再切换，再 toast |

自查：`grep -rn "SettingsManager\." entry/src/main/ets/pages --include=*.ets`，逐个确认不在 build/@Builder 渲染路径上。

### 14. 🔴 新设置键必须「启动预置」——缺了就是重启档位乱（2026-10-31 沉浸歌词实证）

**症状**：重启后档位恢复成旧值（云阶 → 浮名），重选一次才对；写链路 / 读链路纸面推演都无断点。
**根因**（持久化竞态）：新键**没有启动预置** —— `applyRecord` 异步读 preferences 回填**之前**，`@StorageLink` 挂载已用**组件默认值**创建该键 ⇒ 键被默认值占位，时序不定。项目先例：`mediaLayout` 同坑（注释 557 行）。
**修法**：`SettingsManager` 预置区补 `AppStorage.setOrCreate(KEY, 默认档)`。新键**三处齐全**（与入口 SKILL.md 铁律 6 合并口径）：

1. **启动预置** `setOrCreate`（本条，漏了 = 重启档位乱/竞态）；
2. `applyRecord` 回填（漏了 = 重启不恢复）；
3. `flushToPrefs` 落盘（漏了 = 杀进程丢设置）。

**诊断法**：档位丢失纸面推演穷尽无断点 ⇒ **别再推了，在写入 / 回填 / 落盘三处加同 tag 日志埋点**，用户复现一次即实锤丢失环节（本例日志 `applyRecord immersiveLyric ← preferences 值=2` 一条结案）。

### 15. 🔴 焦点与键盘事件家族（2026-10-31 启动闪退实证）

- **`FocusController.requestFocus` 失败是抛异常，不是返回 false**（150002 "unfocusable ancestor"）：首帧祖先链（Swiper/HdsNavigation）尚未完成焦点注册时**必抛** ⇒ 任何时机调用必须 `try/catch`，失败可延迟重试一次，再失败放弃（功能降级但不闪退）。
- **setTimeout 回调里的未捕获异常直接杀进程**（TimerCallback pending exception → HandleUncaughtException → exit）——「启动闪退但同步路径 try/catch 都写了」先查异步回调链。
- **空格键全局监听正解**：`onKeyPreIme` 是 **TextInput 专属事件**，普通 Stack 收不到（实证，挂了没反应）。
  正解 = 根容器 `.focusable(true).id('root')` + `onAppear` 里 `requestFocus`（try/catch）+ `.onKeyEvent`；输入框聚焦时焦点自然让渡，不冲突。
- **API 细节**：`KeyType` 是**全局枚举**（`Down=0/Up=1`，`declarations/enums.d.ts`）无需 import；`@kit.InputKit` 无 `KeyType` 导出；`KeyEvent` 字段是 `type`（非 `keyAction`）、**无 `isRepeat`**；`onKeyPreIme` 签名 `Callback<KeyEvent, boolean>`（返回 `true` 消费）。
- **同一快捷键两处挂载会同帧双触发**（toggle = 状态回弹）⇒ 只挂一处（全局根），删页内挂点。
- **`defaultFocus(true)` 对条件渲染动态节点不生效**（2026-12-25 浏览器地址栏实证）：SDK
  口径「仅在页面首次创建时生效」，适用容器 Page/NavDestination/NavBar/PopUp/Dialog
  ——`if(编辑态) TextInput` 这类页面渲染后才挂树的节点必然错过 ⇒ 改 `.onAppear` 里
  `getUIContext().getFocusController().requestFocus(id)`（组件已挂树后调用有效）。
- **程序性 `requestFocus` 不触发 `.onFocus`**（真机实证：键盘已弹起而 onFocus 从未回调）
  ⇒ 依赖 onFocus 做首次聚焦副作用的逻辑（全选/预填校验等）挂在 onFocus 上永远不跑。
- **TextInputController.setTextSelection 全选要延迟，挂 onAppear 不挂 onFocus**：
  立即全选会被 IME 弹起 bind 过程重置选区（150ms 不够，300ms 真机实证稳定）。正解链：
  `.onAppear` → `requestFocus(id)`（try/catch，见上）→ `setTimeout 300ms` →
  `controller.setTextSelection(0, text.length, { menuPolicy: MenuPolicy.HIDE })`；
  controller 必须经 `TextInput({ controller })` 构造参数绑定，裸 `new` 不传=无效；
  `MenuPolicy.HIDE` 显式压掉系统选区菜单。**TextInput 没有 setSelection**（那是
  TextBaseController 家族的），别找错 API。
- **输入落点=选区起点并替换选区**：地址栏类「点击填入旧值」场景若没全选，输入会**插在
  光标处拼出脏串**（`https://a.cohttps://b.com` 这类含合法 scheme 的脏值还能被 URL
  解析放行）——主流浏览器「点地址栏=全选」即此语义，自动化注入同样受制。

### 16. 🔴 手势静默失效家族（2026-10-21 实证，全部编译零报错）

- **手势对象必须内联在 `.gesture()` / `.parallelGesture()` 括号里**：抽成
  `private xxx(): PanGestureInterface { return ... }` 再传进去 ⇒ **完全不识别**（无 onActionStart、元素不动），
  而同节点 `.onClick()` 正常 ⇒ 极易误判成「坐标/状态问题」。同一份代码内联后立刻正常。
- 类型只能写 `PanGestureInterface` / `GestureGroupInterface`（`GestureGroup` 是值，用作类型报 *refers to a value*）。
- 单指拖动与双指缩放旋转**分两档**：`.gesture` + `.parallelGesture`，不要混进一个 Parallel 组。
- **一个手势基准值只能有一个写入者**：编辑态「双指捏合」与「单指拖角缩放」都写 `baseScale/baseRot` ⇒
  偶发误识别会把元素甩到别处。多手势共享状态要么合并成一个识别器、要么各留各的字段；
  **能用可见手柄就不要赌双指**（双指手势难触发，用户实测）。
- **`onTouch` 是触摸监听、不吃手势优先级**：要在编辑/浮层态禁用某触摸控件，必须在它 `onTouch` 开头
  自己 `if (某状态) return;`，光靠父层手势拦不住。
- **手势容器的命中层**：纯透明容器（无 backgroundColor）可能拿不到手势落点，给 `0.4%` 黑即可（肉眼不可见）；
  「框住元素」的编辑覆盖层**不要** `hitTestBehavior(Transparent)`，否则拖动与下层操作同时触发。

### 17. ⚠️ 图层与坐标四连（2026-10-21 实证）

- **`zIndex` 只在同一父容器的兄弟之间比较**：嵌套子元素 z 再高也出不了父层 ⇒ 要 A 压住 B，A/B 必须是**同一个父级**的兄弟。
  顺带：**子元素必然继承父级的 offset/rotate/scale**（贴纸嵌在机身 wrapper 里，缩放机身贴纸跟着缩）⇒
  桌面自由排布用**同层 Stack + 绝对基准偏移**（`deskBaseX()` 一处算基准）。
- **Stack 里没写 zIndex = 后绘制的盖住先绘制的**（横屏封面流实证：中央那张被 dist 更大的压住一角）⇒
  每张显式 `.zIndex(100 - |dist|)`；**竖屏/横屏两处都要改**。
- **NavDestination 子页外层 Stack 叠层不渲染**：dump 无节点 + 截屏无像素 + hilog 数据链正常 ⇒ 直接断定「未渲染」；
  右上悬浮层（索引条等）必须走 `DetailScaffold.rightOverlay` 插槽（HdsNavDestination 内部 Stack 顶层，与迷你条同层级）。
- **`Scroll` 的 `scrollToIndex` 只数直接子组件**：`Scroll{Row{栏0;栏1}}` 结构下 index 恒 0、越界**静默不滚** ⇒
  多栏横翻页一律 `scrollTo({ xOffset: 栏宽×i })` 像素定位；曲线用高阻尼弹簧 `springMotion(0.8, 1.0)`
  （低阻尼过冲回弹读作「滑块后退」）。

### 18. 渲染口径杂项（2026-10-21 用户定案 + 实证）

- **拟物卡片文字一律墨色分档，不用白字**（用户原话「白色不是人写出来的」）：纯黑会「浮」，
  用偏褐深墨（`#241A12`/`#3A2A1C`），层次只靠透明度分档（已唱 1.0 / 未唱 0.30 / 非当前行 0.40 / 副标题 0.60）；
  **逐字**上色用 `Flex(wrap)+ForEach(词)`，别复用演唱会场 `KaraokeWords` 范式（Bold/float/scale 语义不同）。
- **逐字合成会吃掉空格**（tokenizeText 跳过空白）⇒ 普通 LRC 合成逐字后 `"A - B (C)"` 渲染成 `"A-B(C)"`；
  任何「整行拆词渲染」处都要按原文 `indexOf` 走一遍、把空白贴回前一个 token 尾部。
- **索引条配套口径**：分组键必须拼音首字母（`firstLetterOf`；手写 `toUpperCase` 中文全堆 `#`）；
  索引条显示时全宽元素统一 `rightInset 24`（用户定值：56 太多、16 不够），无索引条 16；
  进度环 `ringColor` 跟页面文字对比色。

### 19. 🔴 `animateTo` 会放大 HDS 标题栏 bottomBuilder 重应用 → 搜索框"阴影闪烁"（2026-11-10 实证）

- **表现**：视图切换（宫格⇄列表等）时挂在 `HdsNavigation` 标题栏 `bottomBuilder` 上的搜索框
  **整胶囊 detach/reattach**，阴影明显消失重现（"闪烁"）。
- **根因链**：HDS **不按 bottomBuilder 参数引用身份判变更**——`titleBar options` 每帧都是新对象
  （menu 数组随状态重建），重应用必然发生；一旦某次状态变更被 `animateTo` 包住，重应用就落入
  **隐式动画上下文**被放大成可见闪烁。打字走同一重应用路径但无 animateTo、无感知——机制自洽。
  把 builder 参数**字段化单次构造**（稳定子对象引用）**不足以修复**：父 options 每帧新建，白改。
- **修复（player 同款先例，layout/Index.ets:995-1005）**：视图切换状态变更**不包 animateTo**（快照式）；
  容器高度 morph 需要平滑时用 **`.height(x).animation({duration,curve})` 属性动画原地承接**
  （属性动画只作用于链上其前声明的属性，注意 `.animation` 与目标属性之间别插其它属性修饰符，
  注释不占位）；单元格错峰过渡用自带 `transition(...)`（动画参数内联），与外层 animateTo 无关。
- **通用化**：所有"HDS/Hds 组件 builder 参数 + 全局 animateTo"组合都有此坑；builder 挂在标题栏的
  页面，切换类状态变更一律快照式。

### 排查 SOP（点不动 / 不生效先看）
1. 列全部整屏覆盖层（含 `opacity 0`）。按 `zIndex` 从高到低问"它吃不吃这一下"。
2. `grep -rn "hitTestBehavior\|\.zIndex(" entry/src/main/ets --include=*.ets`。
3. 看编译产物真实节点：`<module>/build/default/cache/default/default@CompileArkTS/esmodule/debug/entry/src/main/ets/**/*.ts`
   （`__Common__` 合成节点、被丢弃的 getter 都在这里现形）。
4. 改完**真机复验**（命中类"看着对"和"点得动"是两回事，已因此白改过两轮）。

## 编译验证：本机有 CLI，别靠猜（2026-09-16 补齐）

**hvigorw 在 DevEco 安装目录里，项目根通常没有 wrapper**：

```bash
# 纯类型校验（几十秒，最常用）；$DevEco = DevEco Studio 安装根
"$DevEco/tools/hvigor/bin/hvigorw.bat" \
  --mode module -p product=default -p module=entry@default -p buildMode=debug \
  default@CompileArkTS --no-daemon
# 完整打包（含签名，能出 hap）
<同上> assembleHap --no-daemon
```

- 需要 `DEVECO_SDK_HOME`（DevEco 装好即有）+ `oh_modules`（`ohpm install`）。
- **PowerShell 工具不回显 stdout** → `*> $env:TEMP\b.log` 重定向，再 `Read`；日志是 **UTF-16**，
  先用 python 转码（`d.decode('utf-16')`）再读，否则被当二进制拒读。
- **判定"错误是不是我引入的"**：删掉整个 `<module>/build` 全量重编 —— 若错误**一模一样**，
  就是真实的源码错误（不是增量/缓存问题）；再配合 `git status` 看报错文件是否被自己改过。
  别急着改，先分清"自己引入的"和"HEAD 本来就坏的"（后者要么一并修，要么明确报告）。

## 静态预检（CLI 不可用时，用于捕获 Cannot find name / xxx is not exported）

跑不了 hvigor CLI 时，用下面的 Python 扫描替代第一道防线。**注意 report 会误报**：十六进制色串（`#FFFFFF`）、`JSON`、`export class Foo { static readonly NONE }` 的静态成员、`xxx.ENUM` 成员访问都会命中"大写标识符"规则；只把**独立出现且非注释行**的当真。

```python
# 1) 未定义的大写标识符：负向后顾排除成员访问 (?<![.\w])，跳过 // 与 * 注释行
use_pat = re.compile(r'(?<![.\w])([A-Z][A-Z0-9_]{3,})\b')
# 2) import 符号 vs 目标文件 export 一致性
EXPORT = r'export\s+(?:const|let|var|class|enum|interface|type|function)\s+(\w+)'   # ← function 必须带上，否则 export function 被误报
#    还要处理 `export { a, b }` 与 `@Builder @Component export struct X`
#    路径解析：os.path.normpath(join(dirname(file), target)) + '.ets'   ← 漏加 .ets 会全体 TARGET-MISSING
# 3) 括号/引号平衡：count('{')-count('}')、count('(')-count(')')
```

**Edit 工具的隐性风险（真实踩过）**：`old_string` 若覆盖到 `const XXX: number = 4;` 这一行，而 `new_string` 只留注释、忘记重写 const/去掉原本行，符号就凭空消失，报 `Cannot find name 'XXX'`。
判据：**改动涉及抽常量/重命名时，改完必须 grep 该符号的「定义处」与「引用处」同在**，不能只 grep 引用。

## 修复流程
1. 收日志 → 按文件统计错误分布，找根错误文件。
2. 修自定义组件自身 → 清调用页级联。
3. 对照上面 API 铁律逐一核对。
4. 先跑上面静态预检（尤其"抽常量/重命名"类的结构性改动），再交给用户进 DevEco。
5. grep 验证无残留：`Color(`, `blendOpacity`, `createHash/createHmac`, `randomBytes`, `size: N`, `alignSelf(VerticalAlign|HorizontalAlign`, `@Builder` 内 `const`。
6. 让用户在 DevEco 重跑；有新错继续，旧日志别反复用。

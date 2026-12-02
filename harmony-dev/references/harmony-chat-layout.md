# 鸿蒙聊天与多设备会话界面

从 GameBuddy HarmonyOS 的会话首页、消息页和桌面双栏中提炼。具体尺寸随产品界面调整。

## 握姿换边与光感气泡

- 发送和接收侧从同一份握姿状态派生。先确认设备支持感知，再订阅；设置关闭或设备不支持时采用固定侧。会话中对整组位置做动画，发送按钮与工具组也使用同一个目标侧。
- 短消息由内容撑开，在当前消息行内按实测行宽减去实测气泡宽计算横移量。全宽 Markdown 用受约束的布局留边，代码块、表格和图片跟着正文测量。把全宽正文直接横移会越过消息行边界。
- 需要带尾巴的光感气泡时，圆角主体与尾巴用一条闭合路径画在同一个材质承载层上。先让正文撑出尺寸，背板跟随 `LayoutPolicy.matchParent`。预留尾巴宽度计入气泡总宽，左右换边时移动预留空间，保持总宽一致。文字和链接留在可交互的兄弟层，装饰层使用 `HitTestMode.None`。
- `PathShape` 的 SVG 命令直接进入绘图坐标。用 `UIContext.vp2px` 把 `onSizeChange` 提供的布局尺寸转换到路径坐标，在创建路径前限制圆角半径。首轮测量前用普通圆角矩形，镜像时用同一条轮廓的 `x → width - x`。尺寸断言可在 Node 中跑，材质接缝、深浅主题和握姿动画需要在目标设备上观察。[ArkUI 路径裁切](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-sharp-clipping/) · [OpenHarmony 路径绘制实现](https://github.com/openharmony/arkui_ace_engine/blob/master/frameworks/core/components_ng/render/adapter/drawing_decoration_painter.cpp#L884)
- GameBuddy 这版路径的左右镜像和尺寸做本地验证。真机仍需核对短消息、长消息、附件及光感关闭时的四角。若换边后仍有缺口，先分别看背板裁切和正文宽度，再看祖先容器的裁切。

## 手机导航与电脑双栏

- 手机端以导航目的页打开会话。桌面端的侧栏点击只更新当前会话标识，右侧承载独立的会话内容和滚动器。标识同时包含环境和会话 ID，避免会话 ID 在不同环境重复时选错。列表刷新供应数据时保留当前选择、分类和折叠状态。
- 列表内容穿过 HDS 标题栏与浮动底栏时，把顶部净空放进列表行程，把底部避让放进 `contentEndOffset`。这样首行静止时留出空间，滚动时仍给材质留有可采样的内容。出现渐变模糊掉帧时分别验证 HDS 滚动驱动效果与固定效果，并核对快速甩动、回弹和子页返回。GameBuddy 的快速滚动现象仍需真机复查。
- 部分设备失败时按当前环境范围保留已有数据。用户可从标题栏刷新。整个范围失败且没有可用行时，在空状态提供重试。将错误条作为固定列表行会让刷新的结果改变首行位置。首载、后台同步和失败应有各自状态，只有正在进行的请求显示 `LoadingProgress`。

## 主题和语言的实时更新

- HDS 标题栏选项和底栏材质颜色在构建时读取可观察的主题状态。由当前选中的浅色或深色配色生成参数。普通控件还使用系统样式时，同时更新 `ThemeControl.setDefaultTheme`，分别检查 HDS、ArkUI 按钮和系统栏的跟随效果。
- 配色预览把描边半径放进 `border({ radius, width, color })`，再用 `clip(true)` 裁切底色和内层缩略图。选中与未选中共用半径，描边宽度和颜色从选中状态派生。
- 应用自己的语言开关只更新显示文案。路由键、枚举、远端名称、用户消息和草稿数据继续使用原值。跟随系统时在配置变化和回到前台重新解析语言。跨平台对齐时按控件语义查原版对应词，同一个短词在操作按钮、状态和无障碍文案里可能使用不同译法。

## 核对入口

GameBuddy 的实现可按职责查看 `ChatMessage.ets`、`Desktop.ets`、`Workspace.ets`、`ThemePalette.ets` 和 `AppLanguage.ets`。表单底部操作见 [弹窗分册](harmony-sheet-panel.md#十五表单底部操作与二次确认)。

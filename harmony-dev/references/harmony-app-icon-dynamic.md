# 应用换图标 / 动态图标（AppGallery Kit 图标管理服务）

> 源项目：Icey-Browser（aira 上游 adopt，包名 `com.icey.browser`）。
> 「换图标」= 用户在设置里把**桌面图标**从默认图换成运营下发的候选图（夜色/海蓝/缤纷/磨砂等主题变体）。
> 客户端三行 API 很薄，真正的机制大头在**云端（HarmonyOS 开发者中心/AGC）配置与审核流程**，
> 以及「接口能不能返回数据」的可用性判定。本册两条主线：A）图标管理服务路线（已上架应用，Icey 在用）；
> B）本地 alternateIcons 路线（API 26+，未上架/本地预置场景）。全部条目为官方文档 + 工程代码实读沉淀。

## 结论（先读）

1. **两条路线先选对**：
   - **A 图标管理服务（AppGallery Kit / appInfoManager）**：图标在云端（HarmonyOS 开发者中心）创建、审核、下发，
     客户端只查询/切换。**前提：应用已在 AppGallery 正式上架**（in-house 发布不支持）。未上架时接口可用但
     `queryDynamicIcons` 返回**空数组**（`1006800010` 的静默形态）——不是报错，是没数据。
   - **B 本地备用图标（app.json5 alternateIcons）**：候选图标打进包里，运行时 `bundleManager.setAlternateIcon` 切换。
     **API 26 起**才有，低版本无兼容路径。适合未上架应用或纯本地切换。
   - 两路线不互通：A 的候选图在云端配，B 的候选图在包里；选错路线调 API 永远拿不到数据。
2. **A 路线「后台配置」是全流程的咽喉**：发邮件申请开通 → 开发者中心建图标 → 送审 → 审核通过后才会在
   客户端接口里出现。**审核 1-3 个工作日，不单独通知**（状态只在图标信息查看页展示）。
   客户端代码一行不改，云端没过审 = 功能「看起来坏了」。
3. **图标 ID 是三方的匹配键**：云端创建时填的「图标ID」=`queryDynamicIcons()` 返回的 `iconId` =
   客户端元数据表匹配/排序/隐藏的键。**审核通过后图标 ID 与设备类型不可变更**——命名要在建图标前定好
   （Icey 口径：`<主题>[_pad]`，如 `Aira_dark` / `Aira_dark_pad`；`_pad` 变体与主变体同主题，服务端语义相同）。
4. **默认态 = 空选择**：`enabled` 全 false 或列表为空即「默认图标」态；恢复默认 = `disableDynamicIcon()`，
   **不传 iconId**。不要自己记「当前选了哪个」当真源——**服务端 `enabled` 才是真源**（换机/重装后列表照旧，
   选择会被服务端记住吗——实测未覆盖，UI 应每次以查询结果渲染，不要持久化本地选择态）。
5. **切换通常实时生效、无需重启应用**（FAQ 官方口径；曾因包名含下划线导致不即时生效，5.0.0.135 后修复）。
6. **桌面图标是缓存敏感的**：真机偶见桌面残留旧图，重启桌面/等待系统刷新；`DynamicIconInfo.iconUrl`
   是 AGC 下发的 https 图 URL，**可直接 `Image(url)`**，不要自己拼预览图。
7. **系统自定义主题会拦截切换**：用户开了系统级自定义主题图标时 `selectDynamicIcon` 返回
   `1006800013`（**6.0.0(20) 起才有此错误码**）。客户端要把它做成**独立文案**（「系统自定义主题图标冲突」），
   与通用失败区分——用户看到的是可解释的原因，不是「切换失败」。

## 官方 API（@kit.AppGalleryKit / appInfoManager，起始版本 5.0.3(15)）

```ts
import { appInfoManager } from '@kit.AppGalleryKit';
import { BusinessError } from '@kit.BasicServicesKit';

// ① 查询：候选图标列表（云端审核通过的才会出现）
appInfoManager.queryDynamicIcons()
  .then((icons: appInfoManager.DynamicIconInfo[]) => { /* ... */ })
  .catch((e: BusinessError) => { /* 1006800001/1006800009/1006800010 */ });

// ② 切换
appInfoManager.selectDynamicIcon(iconId)
  .then(() => { /* ... */ })
  .catch((e: BusinessError) => { /* 401/1006800009/1006800011/1006800013 */ });

// ③ 恢复默认（无参数）
appInfoManager.disableDynamicIcon()
  .then(() => { /* ... */ })
  .catch((e: BusinessError) => { /* 1006800009/1006800012 */ });
```

- `DynamicIconInfo`：`iconUrl: string`（https 图链，可直接 `Image(url)`）、`iconId: string`、
  `enabled: boolean`（是否当前使用中）。**仅 Stage 模型**；
  系统能力 `SystemCapability.AppGalleryService.AppInfoManager`。
- **必须 try/catch + Promise catch 双层**：同步参数异常走 throw（401），业务失败走 reject——照官方示例双层都写。
- 设备支持：Phone / Tablet / PC·2in1 起步即支持；Wearable 5.1.0(18)+、TV 5.1.1(19)+、Car API 26.0.1+。
  **模拟器不支持**（图标管理服务），必须真机调试。
- 错误码速查（官方 API 参考实录）：

| 错误码 | 含义 | 出现在 |
|---|---|---|
| 401 | 参数错误 | selectDynamicIcon |
| 1006800001 | 服务连接失败 | queryDynamicIcons |
| 1006800009 | 系统内部错误 | 三接口 |
| 1006800010 | 无动态图标数据 | queryDynamicIcons |
| 1006800011 | 切换动态图标失败 | selectDynamicIcon |
| 1006800012 | 恢复默认失败 | disableDynamicIcon |
| 1006800013 | 当前系统自定义主题图标占用，切换失败 | selectDynamicIcon（6.0.0(20)+） |

- FAQ 里出现过的接口名 `queryIconInfo` / `switchIcon` / `restoreDefaultIcon` 与指南/API 参考
  `queryDynamicIcons` / `selectDynamicIcon` / `disableDynamicIcon` **不一致——以 API 参考为准**（工程实装亦然）。

## 路线 A：后台配置全流程（HarmonyOS 开发者中心 / AGC）

### 开通（一次性，按 appId 维度）

1. 应用须**正式上架 AppGallery**（in-house 发布不支持）；**按应用（appId）维度开通，每个应用单独申请**。
2. 发邮件至 **agconnect@huawei.com**：
   - 标题：`HarmonyOS应用图标管理开通申请-应用名称`
   - 正文：开发者账号 ID / 应用名称 / 应用 ID / 应用包名 / 应用状态。
3. 审核 **1-3 个工作日**，通过与否经邮件或互动中心通知。没开通就调接口 = 空列表。

### 入口与图标生命周期

- 配置入口：HarmonyOS 开发者中心 → 所有应用 → 选应用 → 左侧导航 **分发 > 更多服务 > 图标管理**
  （FAQ 另写作「分发 > 服务 > 图标管理」，以实际菜单为准）。仅正式发布的 HarmonyOS 应用可管理。
- **创建**：「新增图标」→ 填**图标ID**、**图标名称**、选**设备类型**、上传图标文件 →
  「保存」= 存草稿、「提交」= 送审。图标文件须满足《应用审核指南》对应用图标的规格要求。
- **审核**：1-3 个工作日；**不单独通知**，状态与审核意见只在图标信息查看页展示。
  审核通过后图标才会出现在客户端 `queryDynamicIcons()` 结果里。
- **编辑**：草稿、审核不通过可编辑；**审核中不可编辑但可撤销回草稿**；审核通过后**只能改图标名称与图标文件**，
  **图标ID 与设备类型锁死**。
- **删除**：免审批、不可恢复；若该图标正被用户桌面使用，**桌面不会自动回退**——需客户端触发切换
  （这正是「恢复默认」入口存在的意义）。
- **配额**：默认 **5 个**，上限 **10 个**；超过走互动中心在线客服或邮件申请
  （标题 `HarmonyOS应用图标数量扩充申请-XXX应用`，正文同开通邮件 + 申请说明）。

### 后台-客户端对齐清单（最容易漏的三件事）

1. **iconId 命名先定后建**（过审后不可改）：与客户端元数据表逐字对齐；大小写敏感照写（`Aira_dark`）。
2. **设备类型勾全**：Phone + Tablet + PC/2in1（不勾的设备上查不到该图标）。
3. **候选图与默认图同主题系**：图标管理里的候选是「默认图的主题变体」，尺寸/圆角规格与默认图一致，
   避免切换后观感跳变；上传前先过《应用审核指南》规格。

## 路线 B：本地 alternateIcons（API 26+，未上架/本地预置）

1. 候选图标放 `resources/base/media`，两种形态：
   - **分层图标 JSON**（与默认图标同格式，推荐）：
     `{"layered-image": {"background": "$media:background1", "foreground": "$media:foreground1"}}`；
   - 或**直接一张图片** `$media:xxx`。
2. `app.json5` 的 `app` 节点加：
   ```json5
   "alternateIcons": [
     { "name": "alternate1", "icon": "$media:layered_icon_json或图片资源" }
   ]
   ```
   - `name` 全局唯一，是 `setAlternateIcon` 的匹配依据；**`name` = bundleName 表示默认图标**。
3. 运行时切换：
   ```ts
   import { bundleManager } from '@kit.AbilityKit';
   bundleManager.setAlternateIcon('alternate1')
     .then(() => { /* 成功 */ })
     .catch((e: BusinessError) => { /* 失败 */ });
   ```
4. **API 26 起才有**，低版本设备无兼容路径——上架前应用、需要兼容旧版本时选路线 A。

## Icey-Browser 客户端实装（路线 A 全链，可移植样板）

> 文件路径以工程为准（`entry/src/main/ets/`）；这里的重点是**分层与判定**，不是逐行抄。

### 服务层（DynamicAppIconService）

```ts
import { appInfoManager } from '@kit.AppGalleryKit';

export type DynamicAppIconAvailability =
  | 'available' | 'empty' | 'service_unavailable' | 'internal_error';

export interface DynamicAppIconOption {
  iconId: string;
  iconUrl: string;
  enabled: boolean;
}

async queryIcons(): Promise<{ availability, options, message }> {
  try {
    const infos = await appInfoManager.queryDynamicIcons();
    // 空 = 未上架/云端没配/没过审 —— 独立 availability，不算错误
    if (!infos || infos.length === 0) return { availability: 'empty', options: [] };
    return { availability: 'available', options: infos.map(i => ({...})) };
  } catch (e) {
    // 1006800001 → service_unavailable；其余 → internal_error
  }
}

async selectIcon(iconId: string): Promise<DynamicAppIconResult> {
  try {
    await appInfoManager.selectDynamicIcon(iconId.trim());
    return { ok: true };
  } catch (e) {
    // 1006800013 → 独立「主题冲突」文案；其余 → 通用失败文案
  }
}

async restoreDefaultIcon(): Promise<DynamicAppIconResult> {
  try {
    await appInfoManager.disableDynamicIcon();
    return { ok: true };
  } catch (e) { /* 通用恢复失败文案 */ }
}
```

### ViewModel 元数据表（云端候选的本地语义）

```ts
export interface KnownDynamicAppIconMeta {
  id: string; title: ResourceStr; sortWeight: number;
}
export const KNOWN_DYNAMIC_APP_ICONS: KnownDynamicAppIconMeta[] = [
  { id: 'Aira_dark',    title: '夜色', sortWeight: 10 },
  { id: 'Aira_blue',    title: '海蓝', sortWeight: 20 },
  { id: 'Aira_color',   title: '缤纷', sortWeight: 30 },
  { id: 'Aira_texture', title: '磨砂', sortWeight: 40 },
  // _pad 变体：同主题的 pad 适配版（Aira_dark_pad 等），服务端语义相同
];
```

- **云端候选 × 本地元数据**：查询结果按 iconId 匹配元数据表拿标题/排序权重；**未知 iconId 原样显示**、
  排序垫底（1000）——云端先上、客户端没来得及跟版的图标不消失。
- **隐藏运维保留项**：`shouldShowDynamicIcon` 过滤 `Aira_light` / `Aira_light_pad`
  （不下架云端图标、仅客户端不展示，留回滚余地）。
- 「默认图标」是 UI 合成的选项（id `'default'`，标题「经典」），**不来自云端**；
  选中判定 = 列表里没有任何 `enabled` 项。

### UI 层（手机页 + PC 内嵌组件 + 两处复用）

- **手机页**：`@Entry` 页（设置 → 外观 → 应用图标）；HDS 标题栏壳 + 「当前图标」下拉行
  （bindMenu，菜单窄卡口径：min 240 / max 208，min>max 时 min 优先——见 browser 菜单宽度定案）。
  默认项预览用包内资源，**动态项预览直接 `Image(iconUrl)`**。
- **PC(2in1)**：同一 ViewModel 驱动的内嵌组件，塞进大屏设置壳（一套逻辑两种壳，勿复制两份逻辑）。
- **两处额外复用**（同一服务，不是 UI 私有）：
  - **启动欢迎页**大图标随选择走；
  - **更新公告 Sheet**（ReleaseNoticeSheet）显示当前选中图标（queryIcons 后按 enabled 找当前项）。
- 操作反馈：toast + 成功后重新 queryIcons 刷新；失败 toast 分「服务不可用 / 暂无数据 / 主题冲突 / 通用失败」
  四类文案（string 资源齐备，zh_CN/base 双份）。
- 路由：子页路由 `'app/pages/AppIconSettingsPage'`；入口由设置导航协调器触发（外观组行）。

### 文案口径（string.json 资源命名参考）

- 页面标题 `settings_appearance_app_icon`（设置外观组入口行）+ `_detail` 副文案；
- 动作与反馈：`settings_app_icon_01~16`（服务不可用/暂无数据/读取失败/更新成功/恢复成功/
  主题冲突/重试…），zh_CN 与 base 同名成对。

## 坑与边界

- **未上架 = 空列表不是报错**：`availability: 'empty'` 独立成态，UI 显「暂无数据」，
  别把它做成红色失败横幅（上架后自动变好）。
- **模拟器永远空**：图标管理服务不支持模拟器，真机验证。
- **审核是异步黑盒**：提交后 1-3 工作日、不单独通知；交付计划里把「图标过审」当外部依赖排期，
  客户端功能先行合入没意义也没害处（没过审就空列表）。
- **图标 ID/设备类型过审后锁死**：改名/换设备类型只能删除重建（删除不可恢复）。
- **删除已选图标桌面不回退**：运营删图后用户桌面停留旧图，客户端要保留「恢复默认」随时可达。
- **包名含下划线的设备级坑**（FAQ）：曾导致切换不即时生效，5.0.0.135 后修复；遇「点了没反应」先查系统版本。
- **卸载重装回默认图**：服务端不保留用户选择（FAQ 口径）——UI 不要持久化本地选择态，
  每次进页以 queryIcons 渲染。
- **FAQ 文档接口名过时**：`queryIconInfo/switchIcon/restoreDefaultIcon` 是旧名，勿照抄。

## 官方文档索引

- 指南《实现应用图标动态切换》：`developer.huawei.com/consumer/cn/doc/harmonyos-guides/appgallery-appinfo-use`
- 指南《通过HarmonyOS 开发者中心动态管理应用图标》：`.../harmonyos-guides/appgallery-appinfo-manage`
- API 参考《appInfoManager》：`.../harmonyos-references/appgallery-appinfomanager`
- FAQ《动态图标及名称配置切换常见问题》：`.../harmonyos-faqs/appgallery-kit-faq-0018`
- 错误码总表：API 参考页「ArkTS API错误码」章节（appgallery-appinfomanager 同页含三接口各自错误码）。

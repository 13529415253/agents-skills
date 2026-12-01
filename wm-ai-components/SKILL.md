---
name: wm-ai-components
description: wm-ai（U课AI monorepo，含 core 教师端与 portal 官网）项目级组件使用规范。凡在 wm-ai 项目建计划、设计页面/组件、实现需求或改 Bug 涉及前端 UI 时必须先读本技能：先查全局复用组件清单与重复组件裁决表，优先复用现有组件，禁止重复造轮子；新增组件前必须确认无现成实现。
---

# wm-ai 项目组件使用规范

> 作者：fang
> 依据：2025-02 对 wm-ai 全仓库组件的实际盘点（apps/core/src/components 54 个组件、apps/portal/components、packages/shared）。
> 维护约定：组件新增、删除、迁移或职责变化时，**在同一批次内同步更新本 skill**（SKILL.md 清单 + references/components.md），保持与代码一致；禁止凭记忆引用组件。

## 一、适用范围与组件分层

仓库根目录：`/Users/gcf/work/U课AI/wm-ai`（pnpm monorepo）。组件分三层，选型时**从上往下找，能复用上层就不新建**：

| 层 | 位置 | 说明 |
| --- | --- | --- |
| L1 共享层 | `packages/shared/src/components/*`（包名 `@wm/shared`） | core（Vite）与 portal（Nuxt）通用；不依赖 Arco、不读 `VITE_*` 环境变量，应用能力靠 props/入口注入 |
| L2 教师端 | `apps/core/src/components/*` | core 专用；基于 Arco Design Vue；经 unplugin-vue-components 自动注册（components.d.ts），模板里可直接用 PascalCase/kebab-case 标签 |
| L3 官网 | `apps/portal/components/*` | portal（Nuxt）专用 |

**core → shared 已完成的迁移（core 内为兼容壳，真实现在 shared）**：`SvgIcon`、`view-file→ViewFile`、`view-img→ViewImg`。壳保留旧 import 路径与 props 名（含历史拼写 `ignorebBucketPrefix`），不得在壳上继续加功能。

## 二、组件选型流程（建计划与实施前必走）

1. 列出本需求涉及的 UI 能力（弹窗、空态、表格、上传、图表、编辑器、预览……）。
2. 对照「三、全局复用组件清单」逐项匹配；有现成组件一律复用，通过 props/slots/events 扩展，不改其内部实现（改内部实现 = 公共组件改动，需走计划讨论点）。
3. 命中重复/易混场景时，对照「四、重复组件裁决表」用指定实现，禁止另起炉灶。
4. 清单与裁决表都没有匹配 → 才允许新建组件，并在计划中写明：为什么现有组件不能覆盖、放哪一层（跨 app 放 L1，core 业务放 L2）。
5. 新组件落地后，同批次更新本 skill 清单（含一句话职责、关键 props）。

**快速裁决（最常用场景）**：

| 场景 | 用 | 不用/注意 |
| --- | --- | --- |
| 全局消息提示 | `UMessage`（`import { UMessage } from '@/components/UMessage'`） | 不用 Arco `Message` |
| 弹窗容器 | `Dialog`（components/dialog） | 直接用 `a-modal` 需说明理由 |
| 确认弹窗（含类型图标） | `ConfirmModal` | 语义是"确认"，不是表单容器 |
| 抽屉容器 | `Drawer`（components/drawer） | — |
| 页面级空态 | `Empty`（components/empty，自带联系客服） | — |
| 行内小空态 | `StdEmpty`（components/std/StdEmpty.vue） | 不与 Empty 混用语义 |
| 整页列表页 | `table` 组件 + `useTable`/`useTableColumn`/`useTableHeight` | — |
| 富文本编辑 | `TipTap`；解析展示用 `TipTapParser` | 新功能禁用 `editor`（wangEditor 遗留） |
| 柱状/饼/折线/词云 | `BarChart` / `PieChart` / `LineChart` / `WordCloud` | 不直接用 `chart/index.vue`（VCharts 裸封装） |
| COS 图片查看 | `ViewImg`（view-img 兼容壳） | 上传场景的编辑前预览用 `ImagePreviewDialog` |
| COS 文件/视频/文档预览 | `ViewFile`（view-file 兼容壳）；整页预览 `FilePreviewPage`（shared） | — |
| 图片上传 | `upload-img`；文件上传 `upload-file`；资源库选文件 `SelectResourceFile` | 三者职责不同，按场景选 |
| 图标 | `SvgIcon`（真实现在 shared） | — |
| 溢出文本气泡 | core `UOverText` / portal `OverText` | 见裁决表 |
| 联系客服 | `CustomerPopover`；联系课程归属人 `ContactCourseOwnerTip` | — |
| 路由链接 | `AppLink`（RouterLink 封装，kebab-case `<app-link>` 使用中） | — |
| 页面容器 / 卡片头 | `DefaultPage` / `PageCardHeader` | — |

## 三、全局复用组件清单（core）

按使用广度分级。**"全局级"= 新需求默认首选**；"低频/场景级"= 仅特定场景使用，勿随手泛化。

### 全局级（多页面广泛使用）

| 组件 | 职责 | 关键用法 |
| --- | --- | --- |
| `Empty`（empty/） | 页面级空态，icon-empty + 可插 HTML 描述 + 联系客服 | props: description/liaisonCustomer/height/imageVisible |
| `Dialog`（dialog/） | a-modal 统一封装：滚动条、footer 居中/圆角、z-index | props: title/width/height/scrollbar/footerCenter/rounded；事件 cancel |
| `ConfirmModal` | 带 success/error/warning/info 图标的确认弹窗 | v-model:visible、ok/cancel/close |
| `Drawer`（drawer/） | a-drawer 统一封装，标准 footer（取消/确定/loading） | props: title/width/loading/hideOk/hideCancel |
| `TipTap` + `TipTapParser` | 富文本编辑（QA 填空、数学公式、图片、字数限制）与解析展示 | 编辑 96 处使用，是唯一指定编辑器 |
| `table`（table/） | 整页列表页骨架（页头+筛选+表格+分页）+ `useTable` 系列 | 24+ 处 import |
| `BarChart` / `PieChart` | 极简 ECharts：直接喂 `[{ name, value }]` 类数据 | 支持多系列堆叠/横向，详细示例见组件头注释 |
| `file-icon` | 文件类型图标 | — |
| `ContactCourseOwnerTip` | 联系课程归属人提示 | 29 处使用 |
| `SvgIcon` | SVG 图标（shared 实现，currentColor） | props: name |
| `AppLink` | RouterLink 封装 | 模板用 `<app-link>`（kebab-case，17 处） |
| `AddButton` | 统一"添加"按钮 | 12 处 |
| `TitleSelect` | 标题态下拉选择（单选项时退化为纯标题） | 10 处 |
| `DefaultPage` | 整页 a-card 容器（可选 flex 布局） | props: flex |
| `ImportDialog` | Excel 导入弹窗（模板下载+上传+进度） | ref + open(params) |
| `ImagePreviewDialog` | 上传图片的预览弹窗（配合图片编辑） | 7 处 |
| `upload-img` / `upload-file` | 头像/图片上传（picture-card）、文件列表上传（可拖拽） | customRequest 走 COS |
| `SelectResourceFile` | 从课程资源库选文件（弹窗表格） | props: courseId |
| `WordCloud` / `LineChart` | 词云 / 折线图 | — |
| `UMessage` | 全局消息提示（按设计稿定制，替代 Arco Message） | `UMessage.success/error/warning/info/loading`，loading 返回 close |

### 低频 / 场景级

| 组件 | 职责 | 注意 |
| --- | --- | --- |
| `MapSelect` | 地图选点 | — |
| `PhoneForm` | 绑定手机号表单 | — |
| `RoleTag` | 角色标签 | 7 处 |
| `relate-knowledge-field` | 关联知识点字段 | — |
| `question-attachments` | 题目附件展示 | — |
| `knowledgeFolder/*` | 知识库文件夹族（面包屑/卡片网格/移动/删除/重命名/树选择） | 6 处，族内组件配套使用 |
| `ZoomTool` | 图片缩放工具条 | 6 处 |
| `UTour` | 新手引导 | — |
| `UOverText` | 溢出文本 hover 气泡（core，Arco tooltip） | 6 处 |
| `Developing` | "开发中"占位页 | — |
| `StdEmpty` / `StdBack` | 小空态 / 返回组件 | 各 1~4 处 |
| `PageCardHeader` | 卡片页头 | 1 处 |
| `ShareTokenLinkModal` | 分享 token 链接弹窗 | 仅 App.vue 全局挂载 |
| `ArrowScrollView` | 左右箭头横向滚动 | 1 处 |
| `chart/index.vue` | VCharts 裸封装 + baseOption/chart-option 工具 | 仅 1 处直用；新图表优先业务封装 |
| `course/CourseEditModal` | 课程编辑弹窗（业务弹窗，非通用） | 仅课程场景 |
| `JSXInTemplate` | 模板里渲染 JSX 片段 | — |
| `CustomerPopover` | 联系客服气泡 | 常与 Empty 配套 |

### L1 共享层（@wm/shared，core/portal 通用）

| 组件 | 职责 | 注意 |
| --- | --- | --- |
| `SvgIcon` | SVG 图标（svgData 内置图标集） | core 内壳只是转发；新图标加在 shared/svgData |
| `ViewFile` | COS 文件/视频/文档预览（TCPlayer、doc SDK 动态 import，SSR 安全） | 应用注入 getPlaySign/markdownTransform/vodAppId |
| `ViewImg` | COS 图片签名显示 + 轻量预览遮罩 | 应用入口需 setCosConfig |
| `FilePreviewPage` | 整页文件预览 | — |
| `LottieAnimation` | Lottie 动画 | — |
| `WmButton` | 跨端示例按钮（UnoCSS u- 前缀） | portal 已用；core 优先 Arco 按钮 |

### L3 官网（portal 专用）

`CountUp`、`PortalToast`、`OverText`、`BarChart`、`PieChart`、`course/*`、`home/*`、`knowledge-graph/*`、`visitor-chat/*`。官网需求先在 portal 内找，再考虑 L1/L2。

## 四、重复组件裁决表

| # | 重复/易混 | 裁决 | 状态 |
| --- | --- | --- | --- |
| 1 | `BarChart`、`PieChart`：core 与 portal 存在**逐字节相同副本** | core 内用 core 版；portal 内用 portal 版；**改任一侧必须同步另一侧**，中期应迁 @wm/shared（迁移需用户确认） | ⚠️ 双份维护 |
| 2 | 溢出文本：core `UOverText` vs portal `OverText`（行为对齐、无依赖差异） | 同上：各端用各端，改行为必须两端同步 | ⚠️ 双份维护 |
| 3 | 编辑器：`TipTap`（96 处）vs `editor`（wangEditor，遗留约 9 处：toolbox-generate-result、course/student/question-answer） | **新功能一律 TipTap**；editor 仅维护遗留页面，不得新增使用点 | ✅ 已裁决 |
| 4 | 空态：`Empty`（143 处）vs `StdEmpty`（4 处） | 页面/区块级空态用 Empty；行内紧凑小空态用 StdEmpty | ✅ 已裁决 |
| 5 | 图表：`chart` 裸封装 vs `BarChart/PieChart/LineChart/WordCloud` | 业务一律用后者；chart 仅保留既有 1 处与工具函数 | ✅ 已裁决 |
| 6 | 图片查看：`view-img`（COS 签名图）vs `UImage`（1 处）vs `ImagePreviewDialog` | COS 图用 view-img；上传编辑预览用 ImagePreviewDialog；UImage 不扩展新使用点 | ✅ 已裁决 |
| 7 | `ImageEditor` 同名两处：TipTap 扩展（components.d.ts 里 `ImageEditor` 指向它）与独立目录 `ImageEditor/`（ImageEditCard/Canvas/Modal 等） | 用前先确认场景；富文本内图片编辑走 TipTap 扩展；独立裁剪/预览走 `ImageEditor/` 目录的 Modal/Card | ⚠️ 注意区分 |
| 8 | 弹窗：`Dialog` vs `ConfirmModal` vs `ImportDialog` | 语义分层：容器/确认/导入，不复用错位 | ✅ 已裁决 |
| 9 | 上传三件套：`upload-img` vs `upload-file` vs `SelectResourceFile` | 图片/文件/资源库选文件，各管一类 | ✅ 已裁决 |

## 五、零引用与 deprecated 黑名单（禁止新使用点）

| 组件 | 状态 | 处理 |
| --- | --- | --- |
| `ZoomSlideTool` | 0 引用 | 禁止使用；删除需用户确认 |
| `icon-selector` | 0 引用 | 同上 |
| `SelectPlus` | 0 引用 | 同上 |
| `editor`（wangEditor） | 遗留 9 处 | 只维护不扩散，方向是迁 TipTap |
| `UImage` | 仅 1 处 | 不新增使用点 |

## 六、新建组件规则

1. 先在 `apps/core/src/components` 检索近义命名（camelCase、kebab-case 都试），再查本 skill。
2. 跨 app 复用 → 放 `packages/shared`，遵守其约束：不依赖 Arco、不读环境变量、动态 import 重依赖、SSR 安全。
3. core 业务组件 → 放 `apps/core/src/components/<组件名>/index.vue`，自动注册即用；命名与已有族保持一致（如 U 前缀定制件、Std 前缀标准件）。
4. 新组件必须写清 props/emits 类型与一句话头注释；落地同批次更新本 skill。
5. 公共组件的 props/emits/内部逻辑变更属于代码结构变化：计划模式下登记进待讨论点后再改。

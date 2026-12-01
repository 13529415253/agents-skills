# wm-ai 组件盘点明细（2025-02）

> 本文件是 SKILL.md 清单的证据底稿：记录每个组件的位置、真实使用量与结论依据。组件代码变化时按此复测并更新。
> 统计口径：`rg` 精确匹配组件标签（PascalCase + kebab-case）与 import 路径，范围 `apps/*/src`、`apps/*/components`、`packages/shared/src`，排除组件自身目录。

## 一、目录结构

```
wm-ai/
├─ packages/shared/src/components/     # L1 @wm/shared（core/portal 通用）
│   ├─ SvgIcon/  ViewFile/  ViewImg/  WmButton/
│   ├─ FilePreviewPage/  LottieAnimation/
│   ├─ composables/useGraphLayoutCache.ts
│   └─ utils/cos.ts · file-preview-query.ts · frontend-graph-layout-cache-hash.ts
├─ apps/core/src/components/           # L2 教师端（Arco Design Vue，自动注册）
│   └─ 54 个组件目录（见下表）
└─ apps/portal/components/             # L3 官网（Nuxt）
    └─ BarChart/ PieChart/ CountUp.vue PortalToast.vue OverText.vue
       course/ home/ knowledge-graph/ visitor-chat/
```

自动注册：core 由 unplugin-vue-components 生成根目录 `components.d.ts`（192 行，含 Arco A* 前缀与全部本地组件）；模板中 PascalCase 与 kebab-case 均可解析。

## 二、core 组件使用量（精确匹配）

| 组件 | 路径（apps/core/src/components/） | 使用量 | 分级 |
| --- | --- | --- | --- |
| Empty | empty/index.vue | `<Empty` 143 | 全局级 |
| Dialog | dialog/index.vue | 88（import/使用） | 全局级 |
| ConfirmModal | ConfirmModal/ | 72 | 全局级 |
| PieChart | PieChart/index.vue | `<PieChart` 30 | 全局级 |
| TipTap | TipTap/index.vue | `<TipTap` 96 | 全局级 |
| ContactCourseOwnerTip | ContactCourseOwnerTip/ | 29 | 全局级 |
| BarChart | BarChart/index.vue | `<BarChart` 22 | 全局级 |
| table + useTable | table/ | 24 处 import | 全局级 |
| file-icon | file-icon/ | 27 | 全局级 |
| AppLink | AppLink/index.vue | `<app-link` 17 | 全局级 |
| view-img（壳→shared ViewImg） | view-img/index.vue | 17 | 全局级 |
| SelectResourceFile | SelectResourceFile/index.vue | 16 | 全局级 |
| UMessage | UMessage/index.ts | 16 | 全局级 |
| upload-img | upload-img/index.vue | 12 | 全局级 |
| AddButton | add-button/index.vue | 12 | 全局级 |
| ImageEditor（TipTap 扩展） | TipTap/extensions/Image/ImageEditor.vue | components.d.ts 注册名 ImageEditor | 场景级 |
| ImageEditor/ 独立族 | ImageEditor/（EditCard/Canvas/Modal/PreviewEditorModal） | 31（族内互引为主） | 场景级 |
| TitleSelect | title-select/index.vue | 10 | 全局级 |
| WordCloud | WordCloud/index.vue | 8 | 场景级 |
| RoleTag | RoleTag/ | 7 | 场景级 |
| ImagePreviewDialog | ImagePreviewDialog/ | 7 | 场景级 |
| upload-file | upload-file/index.vue | 6 | 场景级 |
| ZoomTool | ZoomTool/ | 6 | 场景级 |
| UOverText | UOverText/index.vue | 6 | 场景级 |
| relate-knowledge-field | relate-knowledge-field/ | 6 | 场景级 |
| knowledgeFolder 族 | knowledgeFolder/（7 个子组件） | 6 | 场景级 |
| PhoneForm | phone-form/ | 5 | 场景级 |
| DefaultPage | DefaultPage.vue | 5 | 场景级 |
| StdEmpty | std/StdEmpty.vue | 4 | 场景级 |
| MapSelect | MapSelect/ | 3 | 场景级 |
| UTour | UTour/ | 4 | 场景级 |
| question-attachments | question-attachments/ | 3 | 场景级 |
| LineChart | LineChart/index.vue | 2 | 场景级 |
| Developing | Developing/ | 2 | 场景级 |
| CustomerPopover | CustomerPopover/ | 5 | 场景级 |
| view-file（壳→shared ViewFile） | view-file/index.vue | 4（/file 页、FilePreviewFloat、material-preview） | 场景级 |
| SvgIcon（壳→shared） | SvgIcon/index.vue | 52（大量经模板自动解析） | 全局级 |
| UImage | UImage/index.vue | 1 | 黑名单（不扩散） |
| USpin | USpin/index.vue | 1（default-layout） | 场景级 |
| StdBack | StdBack/ | 1 | 场景级 |
| PageCardHeader | PageCardHeader/ | 1 | 场景级 |
| ShareTokenLinkModal | ShareTokenLinkModal/ | 1（App.vue 全局） | 场景级 |
| ArrowScrollView | ArrowScrollView/ | 1 | 场景级 |
| chart | chart/index.vue（+baseOption/chart-option/echarts.ts） | 1 | 保留既有 |
| editor（wangEditor 遗留） | editor/（+QaFillPlugin/listPlugin/mathLivePlugin/tablePlugin） | `<Editor` 约 9 处：toolbox-generate-result.vue×8、course/student/question-answer.vue×1 | deprecated |
| ImportDialog | import-dialog/index.vue | 1 处直接 import（组件内部被 Dialog 引用推广） | 全局级 |
| CourseEditModal | course/CourseEditModal.vue | 课程业务专用 | 业务专用 |
| JSXInTemplate | JSXInTemplate.vue | 少量 | 工具件 |
| ZoomSlideTool | ZoomSlideTool/ | **0** | 死代码 |
| icon-selector | icon-selector/ | **0** | 死代码 |
| SelectPlus | SelectPlus/ | **0** | 死代码 |
| std/（除 StdEmpty 外） | std/ | 仅 StdEmpty + node-empty.png | — |

## 三、portal / shared 组件

| 组件 | 位置 | 说明 |
| --- | --- | --- |
| BarChart | apps/portal/components/BarChart/index.vue | 与 core 版 **diff 0 行**（逐字节相同） |
| PieChart | apps/portal/components/PieChart/index.vue | 与 core 版 **diff 0 行**（逐字节相同） |
| OverText | apps/portal/components/OverText.vue | 头注释：行为对齐 core UOverText，去 Arco 依赖，core/portal 通用 |
| CountUp / PortalToast | portal | 官网数字滚动 / 轻提示 |
| course/ home/ knowledge-graph/ visitor-chat/ | portal | 官网业务组件族 |
| SvgIcon | packages/shared/src/components/SvgIcon/ | 真实实现（import.meta.glob + ?raw + currentColor） |
| ViewFile | packages/shared/src/components/ViewFile/ | 迁移自 core；去 Arco、能力注入、动态 import、SSR 安全 |
| ViewImg | packages/shared/src/components/ViewImg/ | 迁移自 core；setCosConfig + wasm 签名器由应用注入 |
| WmButton / FilePreviewPage / LottieAnimation | shared | 跨端示例按钮 / 整页预览 / 动画 |

## 四、迁移壳清单（core 内禁止继续加功能）

| 壳 | 真实实现 | 兼容约定 |
| --- | --- | --- |
| `apps/core/src/components/SvgIcon/index.vue` | `@wm/shared` SvgIcon | 保留 `@/components/SvgIcon` import 路径 |
| `apps/core/src/components/view-file/index.vue` | `@wm/shared` ViewFile | 保留组件名 ViewFile、props 名（含历史拼写 `ignorebBucketPrefix`）；core 注入 getPlaySign（/file/vod/play-sign）、markdownTransform（LaTeX→MathML 动态 import）、vodAppId（VITE_VOD_APP_ID） |
| `apps/core/src/components/view-img/index.vue` | `@wm/shared` ViewImg | 保留 `@/components/view-img` 自动导入；COS 配置与 wasm 签名器在 core main.ts 注册 |

## 五、复测命令备忘

```bash
cd /Users/gcf/work/U课AI/wm-ai/apps/core/src
# 某组件精确使用量（示例 Empty）
rg -c -F "<Empty" -g '*.vue' -g '*.ts' . | awk -F: '{s+=$2} END {print s+0}'
rg -c -F "<empty" -g '*.vue' . | awk -F: '{s+=$2} END {print s+0}'
# core vs portal 副本一致性
diff apps/core/src/components/BarChart/index.vue apps/portal/components/BarChart/index.vue
diff apps/core/src/components/PieChart/index.vue apps/portal/components/PieChart/index.vue
# 自动注册名
grep "组件名" components.d.ts   # 在仓库根 apps/core/components.d.ts
```

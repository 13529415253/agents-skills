---
name: arco-vue-usage
description: @arco-design/web-vue（Arco Design Vue）组件使用规范。凡在 U课AI（wm-ai 教师端、wm-ai-stu web学生端）或 U课评（wm-help-admin-web）等使用 Arco 的 Vue 项目中，新增或修改用到 Arco 组件的页面/弹窗/表单/表格，必须先读本技能：直接使用 a-xxx 组件内置 props/事件/slots/校验，禁止另写一套平行逻辑；有具体要求的组件必须先读官方文档 API 章节再写代码。
---

# @arco-design/web-vue 使用规范

> 作者：fang
> 版本基线：wm-ai core 锁定 `2.57.0`；wm-help-admin-web `^2.46.0`；无本地补丁。组件行为以官方文档为准。

## 一、总原则

1. **直接用组件库能力，不造平行轮子**：`a-xxx` 组件已内置的 props、事件、slots、方法一律直接使用，禁止在外面另写一套重复逻辑（手写弹窗显隐体系、手写表单校验函数、手写分页、手写消息提示、手写下拉加载等）。
2. **有具体要求的组件，先读文档 API 再写代码**：官方文档地址规律 `https://arco.design/vue/component/<组件名>#API`，例如 Form：`https://arco.design/vue/component/form#API`。props 命名、事件名、slot 名以文档为准，**禁止凭记忆猜 API**。
3. **读文档方式**：Arco 官网为公开页面，可先 `web_fetch`；SPA 渲染抓不全时用 Orca 浏览器打开读取（遵守先 `tab list --worktree all` 查重再复用标签的规则）。
4. **项目封装组件优先于 Arco 原生**：先查项目级组件 skill（wm-ai → `~/.agents/skills/wm-ai-components/SKILL.md`），如 wm-ai 中 `Dialog/ConfirmModal/Drawer/UMessage/Empty/table` 等已封装，不要绕开它们直接裸用 `a-modal/a-message/a-empty`；无封装时才直接用 Arco 原生组件。
5. **自动导入**：`components.d.ts` / `auto-imports.d.ts` 中已登记的组件（含全部 `A*` Arco 组件）无需手动 import。

## 二、Form 表单（硬性要求）

1. 表单**直接使用 `a-form` + `a-form-item`**，model 绑定、布局、校验全部走组件自身 API，**不用单独写一套校验/布局逻辑**。
2. 校验**使用组件自带的 `rules`**（`a-form` 的 `:rules` 或 `a-form-item` 的 `:rules`），规则字段按 async-validator 语法写在 rules 内；禁止另建一套手写校验函数体系再在 submit 里逐个 if 判断。
3. 提交校验用 ref 方法：`formRef.value.validate()`（ rejects 返回错误项），重置用 `resetFields()`、清除用 `clearValidate()`；不在外层自己维护 `errors` 状态数组。
4. 常用 API 速查（**细节以 [Form 文档 API](https://arco.design/vue/component/form#API) 为准**）：
   - `a-form`：`:model`、`:rules`、`:layout`（horizontal/vertical/inline）、`auto-label-width`、`:label-col-props` / `:wrapper-col-props`
   - `a-form-item`：`field`、`label`、`:rules`、`:validate-status`、`help`
   - ref 方法：`validate()` / `validateField(field)` / `resetFields()` / `clearValidate()`
5. 动态增删表单项、自定义校验器（validator）、联动校验等场景，先读文档对应小节再实现。

## 三、常用组件文档 API 索引

| 组件 | 文档 API 地址 |
| --- | --- |
| Form 表单 | https://arco.design/vue/component/form#API |
| Table 表格 | https://arco.design/vue/component/table#API |
| Modal 对话框 | https://arco.design/vue/component/modal#API |
| Drawer 抽屉 | https://arco.design/vue/component/drawer#API |
| Select 选择器 | https://arco.design/vue/component/select#API |
| DatePicker 日期选择 | https://arco.design/vue/component/date-picker#API |
| TimePicker 时间选择 | https://arco.design/vue/component/time-picker#API |
| Upload 上传 | https://arco.design/vue/component/upload#API |
| Input 输入框 | https://arco.design/vue/component/input#API |
| InputNumber 数字输入 | https://arco.design/vue/component/input-number#API |
| Cascader 级联选择 | https://arco.design/vue/component/cascader#API |
| TreeSelect 树选择 | https://arco.design/vue/component/tree-select#API |
| Checkbox / Radio | https://arco.design/vue/component/checkbox#API · https://arco.design/vue/component/radio#API |
| Image / ImagePreview | https://arco.design/vue/component/image#API |
| Tabs / Pagination / Tree | https://arco.design/vue/component/tabs#API · https://arco.design/vue/component/pagination#API · https://arco.design/vue/component/tree#API |

组件 slug 不确定时，先在官网左侧导航确认再拼 URL；禁止试错猜 slug。

## 四、与项目规范的关系

- **选型顺序**：项目封装组件（wm-ai-components skill 裁决）→ Arco 原生组件 → 自定义组件（需说明 Arco 为何不满足）。
- 已知替代关系（wm-ai 教师端）：`UMessage` 替代 `Message`、`Empty` 替代 `a-empty`、`Dialog/ConfirmModal` 封装 `a-modal`、`table` 组件封装整页列表页（含 `a-table` 的页头/筛选/分页骨架）——这些场景直接用封装组件，不再裸写 Arco。
- U课评整页表格同样优先项目 `components/table`（common-guide 项目技术清单）。
- 其余前端通用约束（样式 bem、不自动加展示兜底、公共代码谨慎修改等）见 common-guide，本 skill 不重复。

## 五、维护

Arco 升级版本（如 core 2.57.0 → 更新）时：确认 changelog 有破坏性变更则在本 skill 登记差异；新增"必须读文档"的组件场景时同步补充第三节索引。

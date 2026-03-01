# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库概览

这是一个遵循 [Agent Skills](https://agentskills.io/) 格式标准的 AI 编程助手技能集合仓库。每个技能是一个包含指令、脚本和文档的独立包，用于扩展 AI 助手的能力，完成常见开发任务。

仓库包含技能定义和 TypeScript 构建工具，用于将基于规则的繁重技能（React、React Native、Composition Patterns）从独立的 markdown 文件编译成完整的 `AGENTS.md` 文档。

**包含的主要技能：**
1. **react-best-practices** - React 和 Next.js 性能优化指南（57 条规则）
2. **react-native-skills** - React Native 和 Expo 最佳实践（38 条规则）
3. **composition-patterns** - React 组合模式（10 条规则）
4. **vercel-deploy-claimable** - 一键部署到 Vercel
5. **web-design-guidelines** - Web 界面合规性审查（100+ 条规则）

## 开发命令

**安装依赖：**
```bash
pnpm install
```

**构建所有技能（从规则文件编译 AGENTS.md）：**
```bash
pnpm build
```

**构建单个技能：**
```bash
pnpm build-react           # 仅构建 react-best-practices
pnpm build-rn              # 仅构建 react-native-skills
pnpm build-composition     # 仅构建 composition-patterns
```

**验证规则文件结构：**
```bash
pnpm validate              # 检查所有规则文件是否符合格式
```

**从规则提取测试用例：**
```bash
pnpm extract-tests         # 生成 test-cases.json
```

**开发工作流（验证 + 构建）：**
```bash
pnpm dev
```

## 架构说明

### 规则文档系统

对于包含大量规则的技能（React、React Native、Composition Patterns）：
- **唯一真实来源：** `rules/` 目录中的独立 markdown 文件
- **命名约定：** `{prefix}-{rule-name}.md`（例如 `async-parallel.md`、`bundle-treeshake.md`）
- **构建流程：** TypeScript 编译器（`packages/react-best-practices-build/src/build.ts`）解析规则文件 → 生成 `AGENTS.md`，包含目录、章节和扩展示例
- **影响级别：** 规则按 CRITICAL → HIGH → MEDIUM-HIGH → MEDIUM → LOW-MEDIUM → LOW 优先级排序

### 规则文件格式

每个规则文件必须包含：
```yaml
---
title: 规则标题
impact: CRITICAL|HIGH|MEDIUM-HIGH|MEDIUM|LOW-MEDIUM|LOW
impactDescription: 2-10× 性能提升（可选）
tags: tag1, tag2（可选）
---

## 规则标题

解释段落。

**错误示例（说明）：**
\`\`\`typescript
// 不好的代码
\`\`\`

**正确示例（说明）：**
\`\`\`typescript
// 好的代码
\`\`\`
```

### 多技能配置系统

**文件：** `packages/react-best-practices-build/src/config.ts`

所有技能的集中配置定义：
- 技能目录和名称
- 规则目录位置
- 输出文件路径
- 章节映射（按类别/前缀组织规则）

### 渐进式加载架构

技能高效加载以最小化上下文使用：
1. **启动时：** 仅加载技能名称 + 描述
2. **匹配检测：** 完整 `SKILL.md` 加载到上下文
3. **执行阶段：** 按需访问脚本/参考文件

**上下文优化策略：**
- 保持 SKILL.md 在 500 行以内
- 使用脚本进行自动化（执行不消耗上下文，仅输出消耗）
- 引用文件仅限一级深度
- 优先使用具体描述以避免误触发

### TypeScript 构建工具

**位置：** `packages/react-best-practices-build/src/`

**核心文件：**
- `build.ts` - 将规则编译成 AGENTS.md 文件
- `validate.ts` - 验证规则文件结构（非空标题/说明，至少一个好/坏示例）
- `parser.ts` - 将 markdown 规则文件转换为 TypeScript 对象
- `config.ts` - 多技能配置系统
- `types.ts` - TypeScript 定义（Rule、ImpactLevel 等）

**技术栈：** TypeScript 5.3.0，ES2022 目标，tsx 执行

## 创建新技能

### 目录结构

```
skills/
  {skill-name}/           # kebab-case 目录名
    SKILL.md              # 必需：技能定义
    scripts/              # 可选：可执行的 bash 脚本
      {script-name}.sh
    references/           # 可选：支持文档
  {skill-name}.zip        # 必需：打包用于分发
```

### SKILL.md 格式

```markdown
---
name: {skill-name}
description: {一句话说明何时使用此技能，包含触发短语如 "部署我的应用"、"检查日志"}
license: MIT
metadata:
  author: {你的名字}
  version: "1.0.0"
---

# {技能标题}

{简要描述}

## 工作原理

{编号的工作流程}

## 使用方法

\`\`\`bash
bash /mnt/skills/user/{skill-name}/scripts/{script}.sh [参数]
\`\`\`

**参数：**
- `arg1` - 参数说明（默认值：X）

**示例：**
{2-3 个常见使用模式}

## 输出

{示例输出}

## 向用户呈现结果

{Claude 格式化结果的模板}

## 故障排除

{常见问题和解决方案}
```

### 命名约定

- **技能目录：** `kebab-case`（例如 `vercel-deploy`、`log-monitor`）
- **SKILL.md：** 始终大写，精确文件名
- **脚本：** `kebab-case.sh`（例如 `deploy.sh`）
- **Zip 文件：** `{skill-name}.zip`

### 脚本要求

- 使用 `#!/bin/bash` shebang
- 使用 `set -e` 实现快速失败
- 状态消息写入 stderr：`echo "消息" >&2`
- 机器可读输出（JSON）写入 stdout
- 包含临时文件的清理 trap
- 引用路径：`/mnt/skills/user/{skill-name}/scripts/{script}.sh`

### 打包技能

```bash
cd skills
zip -r {skill-name}.zip {skill-name}/
```

## CI/CD

**GitHub Actions 工作流：** `.github/workflows/react-best-practices-ci.yml`

**触发条件：** 推送/PR 到 `main` 分支，影响 `skills/react-best-practices/**` 或 `packages/react-best-practices-build/**`

**步骤：**
1. 安装依赖（`pnpm install`）
2. 验证规则文件（`pnpm validate`）
3. 构建 AGENTS.md（`pnpm build`）

## 理解代码库的关键文件

**从这里开始：**
1. `/AGENTS.md` - 仓库级助手指令，技能创建工作流
2. `/README.md` - 项目概览，可用技能，安装说明
3. `/packages/react-best-practices-build/src/config.ts` - 多技能配置
4. `/packages/react-best-practices-build/src/build.ts` - 如何生成 AGENTS.md 文件

**对于规则繁重的技能：**
5. `/skills/react-best-practices/rules/` - 示例规则文件结构
6. `/skills/react-best-practices/AGENTS.md` - 编译后的文档输出

**对于部署自动化：**
7. `/skills/claude.ai/vercel-deploy-claimable/scripts/deploy.sh` - 框架检测（40+ 框架），tarball 打包，Vercel API 上传

## 可用技能详解

### 1. react-best-practices（React 和 Next.js 性能优化）

**用途：**
- 编写新的 React 组件或 Next.js 页面
- 实现数据获取（客户端或服务端）
- 审查代码性能问题
- 优化打包大小或加载时间

**规则分类（按优先级）：**

| 优先级 | 类别 | 影响 | 前缀 |
|--------|------|------|------|
| 1 | 消除瀑布流 | 关键 | `async-` |
| 2 | 打包大小优化 | 关键 | `bundle-` |
| 3 | 服务端性能 | 高 | `server-` |
| 4 | 客户端数据获取 | 中高 | `client-` |
| 5 | 重渲染优化 | 中 | `rerender-` |
| 6 | 渲染性能 | 中 | `rendering-` |
| 7 | JavaScript 性能 | 低中 | `js-` |
| 8 | 高级模式 | 低 | `advanced-` |

**核心规则示例：**

**消除瀑布流（关键）：**
- `async-parallel` - 使用 Promise.all() 并行执行独立操作
- `async-defer-await` - 将 await 移到实际使用的分支
- `async-api-routes` - 在 API 路由中提前启动 promise，延迟 await

**打包优化（关键）：**
- `bundle-barrel-imports` - 直接导入，避免桶文件
- `bundle-dynamic-imports` - 使用 next/dynamic 导入重型组件
- `bundle-preload` - 在 hover/focus 时预加载以提升感知速度

**服务端性能（高）：**
- `server-cache-react` - 使用 React.cache() 进行单请求去重
- `server-parallel-fetching` - 重构组件以并行化获取
- `server-auth-actions` - 像 API 路由一样认证服务端动作

**重渲染优化（中）：**
- `rerender-memo` - 将昂贵的工作提取到记忆化组件
- `rerender-dependencies` - 在 effects 中使用原始依赖
- `rerender-transitions` - 使用 startTransition 处理非紧急更新

### 2. react-native-skills（React Native 和 Expo 最佳实践）

**用途：**
- 构建 React Native 或 Expo 应用
- 优化列表和滚动性能
- 使用 Reanimated 实现动画
- 处理图片和媒体
- 配置原生模块或字体
- 构建包含原生依赖的 monorepo 项目

**规则分类（按优先级）：**

| 优先级 | 类别 | 影响 | 前缀 |
|--------|------|------|------|
| 1 | 列表性能 | 关键 | `list-performance-` |
| 2 | 动画 | 高 | `animation-` |
| 3 | 导航 | 高 | `navigation-` |
| 4 | UI 模式 | 高 | `ui-` |
| 5 | 状态管理 | 中 | `react-state-` |
| 6 | 渲染 | 中 | `rendering-` |
| 7 | Monorepo | 中 | `monorepo-` |
| 8 | 配置 | 低 | `fonts-`、`imports-` |

**核心规则示例：**

**列表性能（关键）：**
- `list-performance-virtualize` - 对大型列表使用 FlashList
- `list-performance-item-memo` - 记忆化列表项组件
- `list-performance-callbacks` - 稳定回调引用
- `list-performance-inline-objects` - 避免内联样式对象

**动画（高）：**
- `animation-gpu-properties` - 仅对 transform 和 opacity 做动画
- `animation-derived-value` - 使用 useDerivedValue 计算动画值
- `animation-gesture-detector-press` - 使用 Gesture.Tap 而非 Pressable

**导航（高）：**
- `navigation-native-navigators` - 使用原生 stack 和原生 tabs 而非 JS 导航器

**UI 模式（高）：**
- `ui-expo-image` - 所有图片使用 expo-image
- `ui-pressable` - 使用 Pressable 而非 TouchableOpacity
- `ui-safe-area-scroll` - 在 ScrollViews 中处理安全区域

### 3. composition-patterns（React 组合模式）

**用途：**
- 重构具有多个布尔 props 的组件
- 构建可复用的组件库
- 设计灵活的组件 API
- 审查组件架构
- 使用复合组件或 context providers

**规则分类（按优先级）：**

| 优先级 | 类别 | 影响 | 前缀 |
|--------|------|------|------|
| 1 | 组件架构 | 高 | `architecture-` |
| 2 | 状态管理 | 中 | `state-` |
| 3 | 实现模式 | 中 | `patterns-` |
| 4 | React 19 API | 中 | `react19-` |

**核心规则示例：**

**组件架构（高）：**
- `architecture-avoid-boolean-props` - 不要添加布尔 props 来自定义行为；使用组合
- `architecture-compound-components` - 使用共享 context 构建复杂组件

**状态管理（中）：**
- `state-lift-state` - 将状态移动到 provider 组件以供兄弟组件访问
- `state-context-interface` - 定义通用接口（state、actions、meta）用于依赖注入

**实现模式（中）：**
- `patterns-explicit-variants` - 创建显式变体组件而非布尔模式
- `patterns-children-over-render-props` - 使用 children 组合而非 renderX props

**React 19 API（中）：**
- `react19-no-forwardref` - 不要使用 `forwardRef`；使用 `use()` 而非 `useContext()`

### 4. vercel-deploy-claimable（一键部署到 Vercel）

**用途：**
- "部署我的应用"
- "部署到生产环境"
- "创建一个预览部署"
- "部署并给我链接"
- "推送上线"

**工作原理：**
1. 将项目打包成 tarball（排除 `node_modules` 和 `.git`）
2. 从 `package.json` 自动检测框架
3. 上传到部署服务
4. 返回**预览 URL**（实时站点）和**声明 URL**（转移到你的 Vercel 账户）

**支持的框架（40+）：**

**React：** Next.js、Gatsby、Create React App、Remix、React Router
**Vue：** Nuxt、Vitepress、Vuepress、Gridsome
**Svelte：** SvelteKit、Svelte、Sapper
**其他前端：** Astro、Solid Start、Angular、Ember、Preact、Docusaurus
**后端：** Express、Hono、Fastify、NestJS、Elysia、h3、Nitro
**构建工具：** Vite、Parcel
**更多：** Blitz、Hydrogen、RedwoodJS、Storybook、Sanity 等

**使用示例：**
```bash
# 部署当前目录
bash /mnt/skills/user/vercel-deploy-claimable/scripts/deploy.sh

# 部署特定项目
bash /mnt/skills/user/vercel-deploy-claimable/scripts/deploy.sh /path/to/project

# 部署现有 tarball
bash /mnt/skills/user/vercel-deploy-claimable/scripts/deploy.sh /path/to/project.tgz
```

**输出：**
```
✓ Deployment successful!

Preview URL: https://skill-deploy-abc123.vercel.app
Claim URL:   https://vercel.com/claim-deployment?code=...

View your site at the Preview URL.
To transfer this deployment to your Vercel account, visit the Claim URL.
```

### 5. web-design-guidelines（Web 界面合规性审查）

**用途：**
- "审查我的 UI"
- "检查可访问性"
- "审计设计"
- "审查 UX"
- "根据最佳实践检查我的网站"

**审查类别（100+ 规则）：**

- **可访问性：** aria-labels、语义 HTML、键盘处理器
- **焦点状态：** 可见焦点、focus-visible 模式
- **表单：** 自动完成、验证、错误处理
- **动画：** prefers-reduced-motion、合成友好的转换
- **排版：** 卷曲引号、省略号、表格数字
- **图片：** 尺寸、懒加载、alt 文本
- **性能：** 虚拟化、布局抖动、预连接
- **导航和状态：** URL 反映状态、深度链接
- **深色模式和主题：** color-scheme、theme-color meta
- **触摸和交互：** touch-action、tap-highlight
- **本地化和 i18n：** Intl.DateTimeFormat、Intl.NumberFormat

**工作原理：**
1. 从源 URL 获取最新指南
2. 读取指定文件（或提示用户输入文件/模式）
3. 根据获取的指南中的所有规则进行检查
4. 以简洁的 `file:line` 格式输出结果

## 重要模式

### 框架检测模式

来自 `deploy.sh` - 基于 grep 的 `package.json` 模式匹配：
- 检查 40+ 框架（Next.js、Gatsby、Remix、Astro 等）
- 顺序很重要（具体优先于通用）
- 静态 HTML 项目返回 `null`
- 处理特殊情况（例如，重命名单个 HTML 文件）

### 规则编辑工作流

1. 编辑 `rules/` 目录中的单个 `.md` 文件
2. 运行 `pnpm build` 重新生成 `AGENTS.md`
3. 提交前运行 `pnpm validate`
4. CI 在推送/PR 时运行 validate → build

### 上下文效率原则

- 技能按需加载，不在启动时
- 脚本执行不消耗上下文（仅输出消耗）
- 文件引用从 SKILL.md 开始仅限一级深度
- 渐进式披露：名称 → SKILL.md → 脚本/参考文件

## 技能使用教学

### 如何在 Claude Code 中使用技能

**安装技能：**
```bash
# 复制技能到本地 Claude Code 目录
cp -r skills/{skill-name} ~/.claude/skills/
```

**触发技能：**

技能在相关任务时会自动激活。例如：

**部署到 Vercel：**
```
部署我的应用到 Vercel
```

**React 性能优化：**
```
审查这个 React 组件的性能问题
帮我优化这个 Next.js 页面
```

**React Native 开发：**
```
帮我优化这个 FlatList 的性能
如何使用 Reanimated 实现这个动画？
```

**组合模式重构：**
```
这个组件有太多布尔 props，帮我重构
```

**Web 界面审查：**
```
审查我的 UI 代码的可访问性
```

### 技能工作原理

1. **启动时：** Claude Code 仅加载技能名称和描述（最小上下文）
2. **匹配时：** 当你说出触发短语时，完整 `SKILL.md` 加载到上下文
3. **执行时：** 脚本和参考文件按需访问

这种渐进式加载确保：
- 启动快速
- 上下文使用高效
- 相关信息即时可用

### 创建自定义技能

**步骤 1：定义触发语句**
```
用户会怎么说？
- "帮我审查这个 PR 的前端性能风险"
- "把这批日志做异常聚类并给出根因建议"
```

**步骤 2：初始化目录**
```bash
mkdir skills/your-skill-name
touch skills/your-skill-name/SKILL.md
mkdir skills/your-skill-name/scripts
```

**步骤 3：编写 SKILL.md**
- 保持简洁（500 行以内）
- 包含触发条件、工作流、参数说明
- 将详细细则放入 `references/`

**步骤 4：脚本化高重复步骤**
```bash
#!/bin/bash
set -e
echo "状态消息" >&2
echo '{"json": "output"}'
```

**步骤 5：打包和测试**
```bash
cd skills
zip -r your-skill-name.zip your-skill-name/
```

**步骤 6：验证**
- 测试正常输入
- 测试参数缺失
- 测试工具失败

### 本地模型 + Skill 库最佳实践

**迭代机制：**
1. 记录失败案例（触发错误、脚本错误、格式错误）
2. 判断归因（模型能力 vs Skill 设计）
3. 优先改 Skill（补充触发短语、流程、异常处理）
4. 再考虑换模型

**实践建议：**
- 把 Skill 当"可维护资产"，不是一次性 Prompt
- 优先沉淀高频流程（部署、巡检、审计、报表）
- 用版本控制管理 Skill 演进
- 小步快跑：每次只优化一个触发或一个脚本路径

## 许可证

MIT

# CLAUDE.md

面向 AI 编码助手的项目速览，减少每次改动前的探索成本。

## 项目是什么

**BAM 商宣商业模式检验系统**（面向商业宣教/爱心服事类小生意，多在海外、弱网、低财务素养环境）：
用户填写商业模式表单 → **确定性评分引擎**（零 AI 参与、规则公开）算出 5 条红线 + 6 项加权得分 →
后端多 Agent（Gemini + 本地规则兜底）负责"整理输入 / 翻译输出 / 随访"，生成体检报告、开业可行性简报
和 AI 答疑。前端 React SPA + Express 后端，部署到 Vercel（Serverless Functions）。

**核心原则：Agent 永远不做裁判。** 分数、红线、盈亏平衡、回本周期全部由 `src/lib/` 的纯函数计算，
Agent 只能通过 `src/agents/tools.ts` 的 Tool Registry 调用它们，不能自己产出数字。

### 产品功能（对应 `ActiveTab`，见 `src/types.ts`）

| Tab | 页面/组件 | 作用 |
| --- | --- | --- |
| `projects` | `pages/ProjectsListPage` | 我的项目列表（新建/删除/切换/重新体检） |
| `form` | `AssessmentForm/` | 快速体检表单：店名推断行业与成本骨架、智能流水录入、实时健康仪表、异常提醒 |
| `report` | `AssessmentReport/AssessmentReportView` | 体检报告：红线、加权得分（含打分公式悬停）、钱流向、雷达图、AI 深度诊断、版本对比、打印/导出 |
| `feasibility` | `pages/FeasibilityBriefPage` | 开业可行性简报（尚未开业的项目）：保本点、回本周期、三档情景、开业前假设验证计划；弱网下本地即可出 |
| `simulator` | `components/ScoringSimulator` | 沙盒试算：自由调参数看分数，可载入已有项目，AI 判定细分业态 |
| `standards` | `components/PublicScoringStandards` | 评分规则公示页（直接导入 `SCORING_METRIC_DEFINITIONS` 渲染，保证与引擎同源） |
| `learning` | `pages/LearningCenterPage` | 商业学习中心（`lib/learningVideos.ts` 视频库，按分类浏览并记录观看进度；AI 答疑会按问题推荐视频，见 `localEngine/videos.ts`） |
| `admin` | `pages/AdminProjectsPage` | 超级账户专属：只读查看全部用户项目、筛选、下载项目报告 |

另有全局 AI 答疑抽屉（`AiRuleConsultationDrawer`，SSE 流式，可把问题升级留存）、中英双语、
大字/高对比度无障碍工具条、手机端底部导航、使用指南与费用透明弹窗。全部功能需登录
（`AuthModal`：Google + 邮箱密码，`LoginRequiredGate`）。

### 评分模型（`src/lib/scoringEngine.ts`）

- **5 条红线（GATE-1~5）**：真实经营收入占比 ≥ 60%、毛利率（按细分业态分档，见 `grossMarginPolicy.ts`）、
  毛利覆盖固定开销、净利润 ≥ 0、无负债或 DSCR ≥ 1.25。任一不过 → 评级 `REJECT`，总分压在 55 以下。
  收入/成本全为 0 时按"数据不足"处理，不给虚假的"健康"。
- **6 项加权得分**（合计 100%）：真实营业额占比 15、毛利率 20、固定开销率 15、净利率 20、现金跑道 15、经营持续性 15。
- 评级 AAA/AA/A/BBB/BB/B/REJECT 仅作次要信息；面向用户展示统一用 `lib/healthStatus.ts`（健康/需关注/有风险）。
- 业务阶段 `BusinessStage`：`not_started` / `has_prototype` / `has_revenue`，决定 Coach 激活哪些 Agent。

## 技术栈

- 前端：React 19 + TypeScript + Vite 6 + Tailwind CSS 4 + antd 6
  - **新写/重写的页面统一用 antd 组件**（Card/Row/Col/Statistic/Table/Tag/Alert 等），主题令牌集中在
    `src/theme/AntdProvider.tsx`，页头/容器用 `src/components/ui/PageHeader.tsx`；不要再手写一套圆角/字号/配色。
    全部页面均已迁移（含快速体检表单与体检报告）。表单里的数字输入统一用 `AssessmentForm/NumberField.tsx`
    （antd InputNumber 包装，0 显示为空、越界钳位提示），大列表下拉用 `SearchableSelect.tsx`（antd Select 搜索）；
    报告里的钱流向条、雷达图是自绘 SVG/div，有意保留。新代码不要再写原生 `<button>`/`<input>`/`<select>`。
  - 面向用户的评级用 `src/lib/healthStatus.ts`（健康/需关注/有风险 + `tierLabel`），不要直接展示 REJECT。
  - 术语统一：固定开销（不说 OPEX/运营开销）、红线（不说 Gate）、体检（不说自测）、项目（不说申报）。
  - antd 样式放在 CSS `@layer antd`（见 `src/index.css` 顶部层级声明），位于 Tailwind preflight 之后、工具类之前。
  - 其他前端依赖：lucide-react（图标）、motion（动效）、react-markdown + remark-gfm/breaks（AI 回答渲染）、
    canvas-confetti、country-state-city（属地选择）。
- 后端：Express（本地用 `tsx` 跑 `server.ts`；Vercel 上由 `api/[...path].ts` 转发到同一套路由）。
  接口统一经 `requireAuth()`（`src/server/auth.ts`）校验 Supabase JWT，并带按用户的内存限流。
- 数据：Supabase（Postgres + Auth，替代早期 Firebase 方案；`firebase-blueprint.json`/`firestore.rules` 是历史遗留，未在用）。
  表：`projects`、`assessment_reports`、`escalated_questions`、`audit_logs`、`agent_runs`、`action_items`、`agent_facts`
  （建表脚本在 `supabase-schema.sql`，与 `supabaseClient.ts` 中 `SUPABASE_DATABASE_SCHEMA_SQL` 同步维护）
- AI：`@google/genai`（Gemini），无 key 或配额耗尽时自动回退到 `src/server/localEngine` 本地规则引擎；
  配额冷却与错误归类在 `src/server/gemini.ts`，前端据此展示"本地规则库/AI 驱动"徽标

## 常用命令

```bash
npm run dev          # tsx server.ts，本地开发（Express + Vite middleware）
npm run build         # vite build + esbuild 打包 server.ts -> dist/server.cjs
npm start             # node dist/server.cjs，运行打包后的服务
npm run lint          # tsc --noEmit（本项目没有单测，lint 即类型检查）
npm run vercel-build   # Vercel 平台构建入口，只跑 vite build
```

没有测试框架/测试命令；验证改动主要靠 `npm run lint` + 手动跑 `npm run dev` 验证行为。

## 目录结构与职责

```
server.ts              进程装配入口（express app、env 加载、错误中间件注册，默认导出 app 供 Vercel 复用）
api/                   Vercel Serverless 入口：[...path].ts 懒加载 server.js 转发全部 /api/*；
                       health.ts、ai-consultation.ts 为单独函数（与 routes.ts 的同名接口需保持一致）
src/server/
  routes.ts             API 路由注册
  auth.ts               requireAuth：Supabase JWT 校验 + 限流
  http.ts               asyncHandler、JSON 错误中间件、/api 404
  gemini.ts             Gemini 客户端/配额冷却/错误归类
  localEngine/          本地确定性兜底（knowledge 知识库、fallback 问答、videos 视频推荐）
src/agents/             多 Agent 契约与实现（见下方"Agent 架构"）
src/lib/                纯逻辑层（确定性引擎，前后端共用，无 DOM 依赖）：
  scoringEngine         红线 + 加权打分，SCORING_METRIC_DEFINITIONS 为权重唯一来源
  grossMarginPolicy     按细分业态（MARGIN_PROFILES）区分的毛利率红线/预警线
  costAggregation / currencies / ledgerCycle / ledgerMapping   成本聚合、多币种折算、流水周期折月、流水→表单映射
  breakEvenCalculator / paybackCalculator / revenueEstimate     盈亏平衡、回本周期、收入估算
  anomalyDetection      填反单位/类目/数量级的本地规则提醒
  industryBenchmarks / inferBusinessStructure / depreciationGuide / simulatorSeed   行业基准、成本骨架推断、折旧指引、沙盒种子
  healthStatus / reportDownload / learningVideos / i18n         评级展示、报告下载、学习视频、中英文切换
  storage.ts            localStorage + Supabase 双写
  supabaseClient.ts     Supabase 客户端、登录、超级账户判断、建表 SQL
src/components/         UI 组件；AssessmentForm/、AssessmentReport/ 是核心大组件目录，ui/ 放页头/容器
src/pages/              路由级页面（项目列表、可行性简报、学习中心、全部项目[超级账户]）
src/theme/              antd 主题令牌（AntdProvider）
src/App.tsx             顶层状态与 Tab/路由编排（Tab 按需懒加载，history 同步）
supabase-schema.sql     数据库初始化脚本（SQL Editor 执行一次）
```

根目录的 `report1.md`、`step02-check.md`、`report-bottom.md`、`agent-browser.json`、`playwright-*.json`
是浏览器自动化调试产物（已在 `.vercelignore`），与业务无关，不要当作文档引用。

## API 一览（`src/server/routes.ts`，除 `/api/health`、`/api/agents` 外均需登录）

| 路径 | Agent | 用途 |
| --- | --- | --- |
| `GET /api/health`、`GET /api/agents` | — | 健康检查（仅返回 `hasGeminiKey`）；已注册 Agent/Tool 自检 |
| `POST /api/ai/chat`、`/api/ai-consultation`（+ `/stream` SSE） | consultation | AI 答疑 |
| `POST /api/ai/infer-business-structure` | businessStructure | 从店名推断行业/币种/成本骨架（云端不可用时如实返回 unavailable） |
| `POST /api/ai/margin-profile` | marginProfile | 判定细分业态并返回毛利率红线（可本地兜底） |
| `POST /api/ai/classify-ledger` | ledgerClassifier | 流水条目 → 标准会计科目 |
| `POST /api/ai/deep-diagnosis` | deepDiagnosis + Guardian | 报告大白话诊断，输出先过合规官复核再下发 |
| `POST /api/ai/ocr-estimate` | revenueGap | 月流水断点线性插值（无 AI、无 OCR，URL 为历史命名） |
| `POST /api/coach/:intent`（`profile`/`assess`/`ask`） | Coach 编排 | 按业务阶段激活角色并汇总 |
| `POST /api/agents/:name` | 角色直调 | 联调用；可行性简报的"假设验证计划"走 `strategist` |

## Agent 架构（`src/agents/`）

`index.ts` 是统一注册表（`AGENTS`）；`types.ts` 定义统一契约（`AgentDefinition`：`claimType`、`tools`、`run`、`fallback`）；
`runtime.ts` 的 `runAgent` 统一处理超时/降级/追踪；`trace.ts` 输出结构化 JSON 日志（可换成写 `agent_runs` 表）。
Phase 0~4 的路线图已**全部落地**，各角色定位：

| 角色 | 文件 | 产出 | 要点 |
| --- | --- | --- | --- |
| Coach 教练 | `coach.ts` | 编排 | 唯一对用户说话；按 `businessStage` 查 `STAGE_PLANS` 分流，只跑必要角色；是后端概念，不替代表单 |
| Registrar 建档员 | `registrar.ts`（并入 businessStructure/revenueGap/anomaly） | 项目事实 | 只产待确认草稿，不直写 confirmed 字段 |
| Scout 属地情报官 | `scout.ts` | 外部世界事实 | 无来源不输出，查不到返回 unknown；优先查团队维护的监管费用表 |
| Interpreter 解读员 | `interpreter.ts` | 解释现状 | 每条结论必须带 `metricRef`，不给建议 |
| Strategist 处方师 | `strategist.ts` + `levers.ts` | 行动建议 | 只能从 `LEVER_CATALOG` 挑杠杆，在表单副本上重跑引擎回验增益，不达标丢弃 |
| Tracker 随访员 | `tracker.ts` | 两版报告差异归因 | 纯确定性，无云端路径 |
| Guardian 合规官 | `guardian.ts` | pass/block | 只校验不改写；查数值一致性、越界承诺、敏感地区脱敏、PII |
| Consultation / ledgerClassifier / marginProfile / deepDiagnosis | 同名文件 | 答疑 / 流水分类 / 业态判定 / 诊断 | deepDiagnosis 的拆分归属见其文件头注释 |

`dossier.ts` 的 `ProjectDossier` = `BusinessFormData` + 字段级溯源表；**只有 confirmed 字段进入评分引擎**
（`confirmedFormOnly`），历史数据无溯源记录时视为 confirmed。`roles.ts` 是"角色→实现 + 输入构造"表。
新增/修改 Agent 前先读对应文件头注释里的角色边界（"禁止事项"），避免与其他角色职责重叠。

## 体量较大的文件（读取/编辑前注意）

以下文件体量很大，直接整文件 Read 会消耗大量 token；除非任务就是重构该文件，
否则优先用 Grep 定位具体函数/组件后再用 `offset`/`limit` 局部读取：

- `src/components/AssessmentForm/AssessmentForm.tsx`（~3900 行，表单主组件）
- `src/components/AssessmentReport/AssessmentReportView.tsx`（~1800 行，报告展示）
- `src/App.tsx`（~1250 行）
- `src/components/AiRuleConsultationDrawer.tsx`（~1150 行）
- `src/lib/supabaseClient.ts`（~1050 行，含建表 SQL 字符串常量 `SUPABASE_DATABASE_SCHEMA_SQL`）
- `src/components/ScoringSimulator.tsx`（~800 行）、`src/lib/inferBusinessStructure.ts`（~640 行）

## 关键背景知识（避免踩坑）

- **`package.json` 必须保留 `"type": "module"`**：Vercel 用根 `tsconfig`(ESNext) 把
  `api/*.ts` 编译为 ESM，若丢失该字段会导致 Serverless 函数启动即 `SyntaxError`（见
  `vite.config.ts` 内注释）。
- **不要在顶层 `import 'dotenv/config'`**：会在 Vercel ESM 打包下触发动态 `require('fs')`
  崩溃；本项目改用 Node 内置 `process.loadEnvFile()`（见 `server.ts`）。
- **环境变量前缀**：前端(Vite)可读 `VITE_*` / `NEXT_PUBLIC_*`；服务端按
  `SUPABASE_*` → `NEXT_PUBLIC_*` → `VITE_*` 依次回退读取，建议 `.env` 里两套都配置
  相同值（见 `.env.example`）。
- **无 `GEMINI_API_KEY` 时不是报错**，AI 问答会自动降级为 `src/server/localEngine`
  的本地规则库模式，属预期行为。
- `firebase-blueprint.json`、`firestore.rules` 为迁移到 Supabase 前的遗留文件，
  当前未接入，不要误以为是生效配置。
- **环境变量补充**：`GEMINI_API_KEY`（也认 `GOOGLE_GEMINI_API_KEY`）；`VITE_SUPER_ADMIN_EMAILS`
  逗号分隔的超级账户邮箱白名单，命中者侧栏出现「全部项目」；启用 Supabase RLS 时需同步执行建表 SQL 末尾的 super admin 策略。
- **改 `/api/health` 或 `/api/ai-consultation` 时**，`api/health.ts`、`api/ai-consultation.ts` 是 Vercel 上实际服务的独立函数，
  需与 `routes.ts` 的同名实现保持一致。
- **`api/*.ts` 与 `server.ts` 内的相对导入必须带 `.js` 扩展名**（ESM 不做补全）；`src/agents`、`src/lib` 里会进服务端图的文件同理。
- **`vercel.json`** 含严格 CSP（`connect-src` 仅 self + `*.supabase.co`，`frame-src` 仅 YouTube）；新增外部请求/嵌入域名需同步修改。
- 生产构建会去掉所有 `console`/`debugger`（`vite.config.ts`），排查线上问题靠 Agent trace 的结构化日志而非前端 console。

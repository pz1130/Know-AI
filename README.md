# Know-Your-AI (KYA)

[![Hugging Face Space](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Know--Your--AI-yellow)](https://huggingface.co/spaces/pz1130/Know-Your-AI)
[![CI](https://github.com/pz1130/agent-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/pz1130/agent-platform/actions/workflows/ci.yml)

给行内 IT 内训和架构师选型用的交互式静态站点。从 LLM 到 Agent 的概念层级、Agent 的 A×B 定义体系、AI 需求分诊、形态选型打分、术语与自测，都放在一个可点击的网页里，背后是一组可以单独阅读的 Markdown 文稿。

## 在线访问

https://huggingface.co/spaces/pz1130/Know-Your-AI

> 本站由 **grokbot 每周更新**。它会跟进 Agent 框架与 SDK 版本、MCP / A2A / OTel GenAI 等协议规范、安全事件和依赖升级，改动以周更 PR 的形式合入本仓库（提交标题形如 `docs: YYYY-MM-DD 周更（…）`）。合入后也由 grokbot 负责构建并部署到 HF Space，线上版本跟仓库 `main` 保持一致。

## 页面一览

| # | 页面 | 路由 | 内容 |
|---|------|------|------|
| 1 | 概念电梯 | `/elevator` | L0 到 L6 可点层级，看每层叠加了什么能力 |
| 2 | 定义网格 | `/grid` | A×B 定义体系 + 五旋钮系统画像 |
| 3 | 选型分诊 | `/triage` | 决策树落到形态 A–F，附该形态的底线清单 |
| 4 | 属性打分 | `/score` | 七维打分 + 本行硬规则 |
| 5 | 场景库 | `/scenarios` | 业务原话与技术形态对照 |
| 6 | 术语馆 | `/glossary` | 速查 / 易混 / 十讲 / 闪卡 |
| 7 | 验收四问 | `/quiz` | 定义的可检验判据 |
| 8 | 自测 | `/selftest` | 十四道题核对关键概念 |
| 9 | 思维导图 | `/mindmap` | 全景节点，点进原文库对应章节 |
| 10 | 原文库 | `/library` | 手册与配套 Markdown 全文 |

界面支持中 / 英切换。公开部署，无需脱敏。

## 目录结构

```
.
├── *.md                 中文源稿（真相源）
├── docs/en/             英文译本
├── web/                 前端站点（Vite + React + TypeScript + Tailwind）
│   ├── src/pages/       各页面
│   ├── src/data/        术语、分诊、场景、自测、导图数据（en/ 为英文）
│   ├── src/i18n/ui.ts   界面文案
│   ├── public/docs/     原文库加载的文稿副本
│   └── README.md        HF Space 元数据（部署时一并上传）
├── scripts/             术语同步与校验、思维导图生成与校验、HF 部署
├── drafts/              草稿
└── .github/workflows/   CI
```

## 文档（源稿）

| 中文 | 英文（`web/public/docs/en/` 与 `docs/en/`） | 用途 |
|------|---------------------------------------------|------|
| `概念层级图谱_从LLM到Agent.md` | `concept-map-llm-to-agent.md` | L0–L6 能力叠加 |
| `协议对照表_MCP_A2A_AGUI_Skills.md` | `protocol-comparison-mcp-a2a-agui-skills.md` | MCP / A2A / AG-UI / Skills 分工（L4–L6） |
| `Agent术语定义_修订提案.md` | `agent-definitions-revision.md` | A×B 定义体系 |
| `AI需求技术选型手册.md` | `ai-requirements-selection-handbook.md` | 分诊 / 六形态 / 打分 / 场景 |
| `成本与容量估算.md` | `cost-capacity-estimation.md` | 形态 A–F 的 token / 延迟 / 成本粗算 |
| `Agent平台落地与AI成本治理_会议要点.md` | `agent-platform-and-ai-finops-notes.md` | 平台分层、护栏、FinOps 与自研/外购（会议整理） |
| `概念讲解手册_给IT团队.md` | `concept-handbook-for-it.md` | 内训讲解与易混点 |
| `企业级Agent平台_概念术语提炼.md` | `enterprise-agent-platform-term-digest.md` | 原书术语十域提炼 |
| `上线与运维清单.md` | `release-and-operations-checklist.md` | 灰度 / 回滚 / 漂移监控 / 复盘模板 |
| `思维导图_全景.md` | `mind-map-overview.md` | 全景导图（由脚本生成，勿手改） |

站点「原文库」随界面中/英切换加载对应文稿。改中文源稿后请同步更新英文译本；根目录中文稿与 `web/public/docs/`、英文 `docs/en/` 与 `web/public/docs/en/` 需保持字节一致。

## 本地开发

需要 Node.js 20.19+ 或 22.12+（Vite 8 的要求）。

```bash
cd web
npm install
npm run dev      # 本地预览
npm run check    # 术语中英校验 + tsc
npm run build    # 含 prebuild 术语校验，再打包到 web/dist
```

## 部署到 Hugging Face

站点以 Static Space 发布在 [`pz1130/Know-Your-AI`](https://huggingface.co/spaces/pz1130/Know-Your-AI)。日常部署由 grokbot 在周更合入后自动完成，一般不用手动操作。

需要手动发布时（比如周更之外的紧急修正），先 `pip install huggingface_hub` 并 `hf auth login`，再运行：

```bash
chmod +x scripts/deploy-hf.sh
./scripts/deploy-hf.sh pz1130/Know-Your-AI --dry-run   # 只构建，列出将上传 / 删除的文件
./scripts/deploy-hf.sh pz1130/Know-Your-AI             # 构建并同步上传
```

上传是同步不是追加：这次构建没产出的旧打包文件会在远端删掉；`web/README.md` 每次一并上传，Space 元数据不会丢。

## CI

每次 push 和 PR 都会跑 [`.github/workflows/ci.yml`](.github/workflows/ci.yml)：

1. 术语中英条数对齐（`check-glossary.mjs`）
2. 手册与站点词条无未登记漂移（`sync-glossary.mjs --strict`）
3. 思维导图节点都能对上原文标题（`check-mindmap.mjs`）
4. `tsc -b`、`oxlint`、`vite build`

---

## 术语馆怎么维护（约定）

### 真相源

| 内容 | 真相源 | 说明 |
|------|--------|------|
| 词条（terms） | 手册 `概念讲解手册_给IT团队.md` §1.1–1.11 | 讲课/改文档只碰 Markdown |
| 站点 terms 镜像 | `web/src/data/glossary.ts` | 可精炼拆条、短定义；与手册允许有意差几条 |
| 易混对照 + 十讲 | **仅** `glossary.ts` | 教学卡片结构，不自动从手册生成 |
| 英文 | `web/src/data/en/glossary.ts` | 不机翻入库；与中文**同 PR**、同条数 |
| UI 壳子文案 | `web/src/i18n/ui.ts` | 与术语内容无关 |

### 维护约定

1. 改词条释义，先改手册，再对照站点。不要只改 TS 忘了讲义。  
2. 改易混 / 十讲，只改 `glossary.ts`（及对应英文）。  
3. 中英必须同 PR、同条数。`terms` / `confusions` / `lectures` 任一不对齐，`check:glossary` 失败。  
4. 日常用 check，大手术才 write。默认不要 `--write` 冲掉精炼词条。  
5. `sync-glossary` 的输出应当是空的。命名差异（手册 `沙箱与爆炸半径` ↔ 站点 `沙箱 / 爆炸半径`）登记在 `TERM_ALIAS`，站点独有卡片登记在 `CURATED_ONLY`。报出东西就是真出事了：手册新增了站点没有的词条，或者有人改名没记。别靠「这些差异是正常的」来消化输出。

### 命令

```bash
# 手册 ↔ 站点词条 diff（不写文件；已登记的命名差异不再刷屏）
node scripts/sync-glossary.mjs

# 同上，有未登记漂移则退出码 1（可挂 CI）
node scripts/sync-glossary.mjs --strict

# 中英条数 / 空字段硬校验（CI / prebuild / pre-commit）
node scripts/check-glossary.mjs
# 或
cd web && npm run check:glossary

# 确认要以手册为准重写 terms 时（保留易混+十讲）
node scripts/sync-glossary.mjs --write
node scripts/sync-glossary.mjs --write --dry-run

# 可选：安装 git pre-commit（仅在暂存了 glossary 相关文件时跑校验）
chmod +x scripts/install-git-hooks.sh
./scripts/install-git-hooks.sh
```

`npm run build` 会先跑 `prebuild`，`check-glossary`；中英条数不一致会直接失败。

### 推荐 PR 节奏

```
改手册 §1.1–1.11
  → node scripts/sync-glossary.mjs   # 贴 diff 进 PR
  → 更新 glossary.ts（手改或 --write 后验收）
  → 同 PR 更新 en/glossary.ts
  → npm run check:glossary
```

## 思维导图怎么维护

导图的唯一来源是 `scripts/mindmap-src.mjs`，节点里写的是原文标题前缀。`思维导图_全景.md`、`docs/en/mind-map-overview.md`、`web/public/docs/` 里的副本和 `web/src/data/mindmap.json` 都是生成物，不要手改。

```bash
node scripts/gen-mindmap.mjs     # 改完 mindmap-src.mjs 后重新生成
node scripts/check-mindmap.mjs   # 校验每个节点都命中原文里唯一一个标题（中英）
```

改了文稿标题，记得跑一次 `check-mindmap`，否则导图跳转会断。

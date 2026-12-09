<div align="center">
  <img src="images/brand/hero-cover.png" alt="PIPIXIA — 本地优先的 AI Agent 系统" width="100%">
</div>

<div align="center">

# PIPIXIA

**本地优先的 AI Agent 系统**

记忆 · 上下文 · 多 Agent 协作

<p>
  <img src="https://img.shields.io/badge/Python-≥3.11-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white" alt="LangGraph">
  <img src="https://img.shields.io/badge/Next.js-000000?logo=next.js&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/SQLite-FTS5%20%2B%20sqlite--vec-003B57?logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/License-MIT-A855F7" alt="License">
</p>

<p>
  <a href="README.en.md">English</a> ·
  <a href="README.zh-CN.md">中文简洁版</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#核心设计">核心设计</a>
</p>

</div>

---

## 为什么是 PIPIXIA

大多数 Agent 框架把「记住你」和「不撑爆上下文」当成两个独立问题。PIPIXIA 把它们当作同一个系统来设计：**对话产生记忆，记忆反哺对话，上下文在预算内自动收敛。**

会话、记忆、工具输出与审计日志默认全部落在本地工作区——数据不出本机，行为可回溯。

| 卖点 | 说明 |
|---|---|
| **记得住** | 写入-索引-召回三阶段记忆，FTS5 全文 + sqlite-vec 向量双索引，Task-first 瀑布式召回 |
| **撑不爆** | 单一 `ContextBudget` 统管全部预算，三级压缩确保永不超出上下文窗口 |
| **管得住** | 路径与执行策略沙箱，危险操作走审批流，工具调用全链路可审计 |
| **不越界** | Skill 进化全程离线，线上只读 active 版本，发布必须过门禁 + 人工确认 |
| **可协作** | 子 Agent 独立会话 + 显式状态机，结果投递失败可重试、可降级、可恢复 |
| **本地优先** | SQLite 单文件存储，无需向量数据库，无需额外基础设施 |

---

## 功能展示

<table>
<tr>
<td width="50%" valign="top">
<img src="images/brand/feature-memory.png" alt="长期记忆系统" width="380">
<h3 align="center">长期记忆</h3>
<p align="center">写入 · 索引 · 召回三阶段架构<br>全文与向量双路检索，跨会话持久化</p>
</td>
<td width="50%" valign="top">
<img src="images/brand/feature-context.png" alt="上下文管理" width="380">
<h3 align="center">上下文管理</h3>
<p align="center">200K 窗口按比率精确切分<br>JIT 裁剪 → 滑动摘要 → 强制压缩</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="images/brand/feature-subagent.png" alt="子 Agent 协作" width="380">
<h3 align="center">子 Agent 协作</h3>
<p align="center">独立会话与工具集<br>显式状态机，结果投递可重试可恢复</p>
</td>
<td width="50%" valign="top">
<img src="images/brand/feature-skill.png" alt="Skill 离线进化" width="380">
<h3 align="center">Skill 离线进化</h3>
<p align="center">线上只读 active 版本<br>三版本对照评估 + 发布门禁 + 人工审核</p>
</td>
</tr>
</table>

---

## 架构总览

<div align="center">
  <img src="images/PIPIXIA_arch.svg" alt="PIPIXIA 架构" width="800">
</div>

| 层 | 技术 |
|---|---|
| 后端 | Python 3.11+ · FastAPI · LangChain / LangGraph |
| 前端 | Next.js · React · TypeScript · Tailwind CSS |
| 存储 | SQLite（FTS5 全文 + sqlite-vec 向量）· 本地文件系统 |
| 观测 | Langfuse 链路追踪（可选，未配置不阻塞运行）· 本地审计日志 |

---

## 核心设计

### 记忆系统

PIPIXIA 的记忆系统采用 **写入-索引-召回** 三阶段架构，实现对话知识的持久化积累和精准检索。

**写入阶段**：每轮对话结束后，`MemWorker` 异步处理消息入库。通过 LLM 对原始对话生成 120 字符以内的结构化摘要，同时进行 SHA-256 哈希去重，避免重复写入。摘要和去重判断使用小模型（如 qwen-plus）执行，保证高频低成本。

**索引阶段**：入库的记忆 chunk 同时建立两套索引 —— SQLite FTS5 全文索引用于关键词精确匹配，sqlite-vec 向量索引用于语义相似度检索。双索引互补，覆盖"用户说过什么"和"用户意图是什么"两种检索场景。

**召回阶段**：`MemRecall` 引擎采用 **Task-first 瀑布展开**：先用 FTS5 + 向量索引定位相关 Task，再展开命中 Task 下的全部候选 Chunk，最后将 Task Chunk 与 orphan Chunk 合并去重、全局排序和预算裁剪。Task 元数据只负责定位，不占用最终 Chunk 召回槽位；在总字符预算内尽可能保留最相关的证据，随后注入当前对话系统提示词。

<div align="center">
  <img src="images/PIPIXIA_memory_mechanism.svg" alt="记忆机制" width="700">
</div>

### Task-first 瀑布展开

Task 瀑布展开把"先找哪段历史任务"和"任务中哪些证据最相关"拆成两个阶段，降低长对话检索噪声，并让最终上下文直接由 Chunk 证据组成。

<div align="center">
  <img src="images/PIPIXIA_task_waterfall.svg" alt="Task-first 瀑布展开" width="900">
</div>


### Skill 离线进化

Skill 不在用户任务完成时直接修改生产文件。线上运行只加载当前 active Skill 并完成任务；Skill 的创建、升级和发布由离线流程完成。每个 candidate 都必须经过静态检查、`without / active / candidate` 三版本对照、业务 verifier、validation / regression 和成本门禁，人工确认后才能成为 active。

<div align="center">
  <img src="images/PIPIXIA_skill_evolution.svg" alt="Skill 离线进化" width="900">
</div>


第一期离线命令示例：

```bash
# 生成离线 candidate
python -m evaluation.skilllearnbench_runner distill \
  --manifest data/evaluation/skilllearnbench/manifest.json \
  --family organize-messy-files \
  --trajectory <successful-trajectory.jsonl> \
  --skill-out data/evaluation/skilllearnbench/skills \
  --json-out data/evaluation/skilllearnbench/distill.json \
  --candidate

# 对 candidate 执行三版本评估，再运行门禁和人工发布
python -m evaluation.skilllearnbench_runner evaluate ...
python -m evaluation.skill_evolution_runner gate ...
python -m evaluation.skill_evolution_runner publish ...
```

线上任务不会触发 Skill 自动生成或升级；`auto_install` 默认关闭，离线 runner 是第一期唯一的 Skill 进化入口。

### 上下文管理

所有上下文控制参数统一由一个 `frozen=True` 的 `ContextBudget` dataclass 管理，系统内所有组件通过 `resolve_budget(agent_id)` 获取参数，零硬编码。

**预算分配**：200K token 上下文窗口中，20% 预留给模型思考（thinking_reserve），80% 为活跃上下文（active_ratio）。活跃部分进一步细分为会话摘要（5%）和对话历史。

**三级压缩机制**：
- **JIT 裁剪**：每轮发送前，对旧的工具输出按阈值截断，防止单次大型 grep/read 占满上下文
- **滑动摘要**：当上下文达到活跃窗口的 80% 时自动触发，LLM 将旧对话压缩为结构化摘要
- **强制压缩**：达到 95% 时强制执行，确保永远不会超出模型上下文窗口

**换模型零改动**：修改配置中的 `contextTokens` 一个值，所有比率自动等比缩放。dataclass 的 `frozen` 属性保证运行时不可变，避免组件间阈值不一致。

### 子 Agent 协作

主 Agent 通过 `sessions_spawn` 工具创建子 Agent，每个子 Agent 拥有独立会话和工具集。子 Agent 运行状态通过 **显式状态机** 管理（`running → succeeded/failed/timed_out/cancelled → archived`），非法状态转换直接报错，防止隐式状态污染。

结果投递采用独立的投递状态机（`pending → queued → delivering → delivered`），支持超时重试和降级写入。所有事件通过 **标准化事件总线** 发送，由 `Events` 工厂类统一构建，消除裸 dict 拼写风险。

<div align="center">
  <img src="images/PIPIXIA_subagent_mechanism.svg" alt="子 Agent 机制" width="700">
</div>

### 中断与排队

<div align="center">
  <img src="images/PIPIXIA_interrupt_queue_mechanism.svg" alt="中断与排队机制" width="700">
</div>

同一会话只允许一个活跃用户 turn；系统类工作项（announce / heartbeat / cron）进入统一 dispatcher 队列，按优先级和 aging 串行执行。用户点击 stop 时调用 abort 取消当前 run，尽量保存 partial 结果并返回终态。

---

## 界面预览

以下截图来自实际运行的 PIPIXIA 实例（真实界面，未做任何修饰）。

<div align="center">
  <img src="images/brand/shot-chat.png" alt="对话主界面" width="100%">
  <p><sub>对话主界面 —— 工具调用轨迹与思考链，回复以结构化表格呈现</sub></p>
</div>

<table>
<tr>
<td width="50%" valign="top">
<div align="center">
  <img src="images/brand/shot-memory.png" alt="记忆看板" width="100%">
  <p><sub>记忆看板 —— 记忆片段、任务与状态分布</sub></p>
</div>
</td>
<td width="50%" valign="top">
<div align="center">
  <img src="images/brand/shot-approval.png" alt="审批流" width="100%">
  <p><sub>审批流 —— 写覆盖等危险操作需人工确认</sub></p>
</div>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<div align="center">
  <img src="images/brand/shot-subagent.png" alt="子 Agent 协作" width="100%">
  <p><sub>子 Agent 协作 —— 独立会话、结果投递与耗时统计</sub></p>
</div>
</td>
<td width="50%" valign="top">
<div align="center">
  <img src="images/brand/shot-timeline.png" alt="运行时事件" width="100%">
  <p><sub>运行时事件 —— SSE 实时事件流与心跳巡检</sub></p>
</div>
</td>
</tr>
</table>

<table>
<tr>
<td width="25%" valign="top">
<div align="center">
  <img src="images/brand/shot-skills.png" alt="技能管理" width="100%">
  <p><sub>技能管理</sub></p>
</div>
</td>
<td width="25%" valign="top">
<div align="center">
  <img src="images/brand/shot-tools.png" alt="工具面板" width="100%">
  <p><sub>工具面板</sub></p>
</div>
</td>
<td width="25%" valign="top">
<div align="center">
  <img src="images/brand/shot-config.png" alt="配置中心" width="100%">
  <p><sub>配置中心</sub></p>
</div>
</td>
<td width="25%" valign="top">
<div align="center">
  <img src="images/brand/hero-cover.png" alt="品牌主视觉" width="100%">
  <p><sub>品牌视觉</sub></p>
</div>
</td>
</tr>
</table>

---

## 快速开始

### 一键启动（推荐）

```bash
python3 scripts/dev.py
```

首次使用通过 Web 配置中心完成，或先运行 `cd backend && python3 cli.py onboard`。

### 单独启动

```bash
# 后端（默认 http://localhost:8002）
cd backend
python3 -m pip install -r requirements.txt
python3 cli.py start

# 前端（默认 http://localhost:3000）
cd frontend
npm install
npm run dev
```

浏览器打开：<http://localhost:3000>

### 其他 CLI 命令

```bash
cd backend
python3 cli.py setup     # 从模板创建数据目录与配置文件
python3 cli.py onboard   # 交互式初始化向导
python3 cli.py doctor    # 诊断当前环境与配置
python3 cli.py config show   # 显示当前配置（脱敏）
```

### 质量检查

```bash
# 后端
python3 -m unittest discover -s backend/tests -p "test_*.py"

# 前端
cd frontend
npm test
npx tsc --noEmit
npm run lint
npm run build
```

---

## 后端目录结构

```
backend/
├── runtime/        # Agent 运行时核心（提示词、工具事件、上下文压缩）
├── turns/          # 用户 turn 生命周期与流式输出
├── sessions/       # 会话存储、队列调度、系统工作项投递
├── subagents/      # 子 Agent 注册表、结果投递、恢复与归档
├── infra/          # 横切关注点（事件总线、状态机、审计、token 计数、上下文预算）
├── llm/            # LLM 调用层（模型配置、选择、failover、重试）
├── mem/            # 记忆系统（存储、索引、召回、技能演化）
├── evaluation/     # 离线评估（SkillLearnBench、LoCoMo、发布门禁）
├── tools/          # 工具定义（文件、命令、网络、记忆、子 Agent）
├── sandbox/        # 安全沙箱（路径策略、执行策略、审批）
├── scheduler/      # 定时任务（Cron 调度、任务存储）
├── tool_results/   # 工具结果落盘与预览
├── api/            # FastAPI 路由
├── config.py       # 配置管理
└── app.py          # 应用入口
```

离线 Skill 评估数据与线上 Skill 文件分离：

```text
backend/data/
├── skills/                  # 线上只读取的 active Skill
└── evaluation/
    ├── skilllearnbench/     # 固定任务、候选评估和 benchmark 清单
    └── locomo/              # 记忆召回评估数据
```

---

## 文档

文档位于本地 `docs/` 目录（该目录未纳入版本控制，需在本地仓库中查看）：

| 路径 | 内容 |
|---|---|
| `docs/start/` | 安装与启动 |
| `docs/configuration/` | 配置结构与 Provider 说明 |
| `docs/agents/` | Agent 架构、Prompt 与记忆机制 |
| `docs/api/` | 后端 API 参考 |
| `docs/help/` | 故障排查 |

---

## 参与贡献

欢迎提交 Issue 与 Pull Request。开始前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，
行为准则见 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)，安全问题请参考 [SECURITY.md](SECURITY.md)。

<div align="center">

**如果 PIPIXIA 对你有帮助，欢迎点一个 Star**

<a href="https://github.com/hcygit1/PIPIXIA">
  <img src="https://img.shields.io/github/stars/hcygit1/PIPIXIA?style=social" alt="GitHub stars">
</a>

<br><br>

<img src="images/brand/logo-lockup.svg" alt="PIPIXIA" width="260">

</div>

---

## License

[MIT](LICENSE)

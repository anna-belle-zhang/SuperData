# Superpowers for Data Engineering — Copilot 开发实施计划

**版本：v0.1 | 2026-12-22 | 状态：待实施**

目标：在 obra/superpowers 的成熟通用工程工作流基础上，建立一个面向企业数据平台的可维护扩展，优先在 GitHub Copilot Agent Mode（VS Code）运行。通过三个角色、领域 Skills、企业标准、工程验证和权限控制，实现从方案架构到开发交付和生产运营的闭环。

本计划是开发任务书，不是已经安装的插件。未假定任何企业生产连接或访问权限。项目初期使用公开代码、合成数据和脱敏样例。

## 0. 给 Copilot 的起始指令

将本文件放到目标仓库的 `docs/plans/superpowers-de-v0.1.md`，在 Copilot 中使用 Agent Mode 并提交以下指令：

> Read docs/plans/superpowers-de-v0.1.md as the implementation brief. Start with Phase 0 only. Inspect the existing repository and the pinned upstream obra/superpowers revision, inventory reusable skills, bootstrap hooks, platform adapters, tests, and license. Verify current GitHub Copilot customization support for this environment using official documentation. Compare an overlay, a small patch-based fork, and a full fork. Write an ADR, a compatibility matrix, and a task-level implementation plan with acceptance tests and explicit assumptions. Do not modify upstream files, install unapproved hooks, access production systems, or publish changes. Stop after delivering Phase 0 evidence and the proposed Phase 1 changes for review.

Phase 0 批准之后：

> Implement the approved next phase from docs/plans/superpowers-de-v0.1.md. Keep the diff minimal and preserve upstream compatibility. Add or update acceptance tests alongside changes. Run available offline checks, report commands and actual results, and list blocked or unexecuted checks separately. Update the progress log with changed files, decisions, test evidence, remaining risks, and next steps. Do not proceed to the next approval gate or deploy to production without authorization.

## 1. 设计目标与边界

### 1.1 目标

- 保留 Superpowers 的 brainstorming、planning、debugging、review、verification 等通用能力。
- 增加 Solution Architect、Platform Architect、Lead Data Engineer 三个可独立调用的 Custom Agents。
- 建立七类 Engineering Standards 和独立、可组合的数据工程 Skills。
- 根据目标、影响范围、复杂度、环境和授权动态选择流程；简单 SQL 修改不需要完整架构设计。
- 建立可追溯的生产验收标准：Job 成功不代表数据正确、完整或符合 SLA。
- 把能够自动执行的规则放入测试、CI/CD、受控权限或适当的 Hook；不要依赖不断加强 MUST/NEVER 提示词。
- Databricks 与 Azure 优先；平台适配层预留 GCP、Fabric、dbt，但 v0.1 不实现这些连接。

### 1.2 非目标（v0.1）

- 不从零重写 Superpowers，不复制完整上游工作流到领域 Skills。
- 不开发实时企业数据连接、自动发布、生产自愈、自动扩缩容或商业级管理界面。
- 不未经授权创建云资源、执行 SQL、访问秘密、修改 Unity Catalog 权限或运行生产 Pipeline。
- 不宣称已实现真正的权限隔离：Agent 指令、工具声明、脚本和报告本身不是安全边界。
- 不编写 7 份完全针对某一家企业的正式标准：先形成可用的通用标准和待批准企业配置。

## 2. 目标架构与设计决策

```mermaid
flowchart TD
    U[Task / User requirement] --> R[Engineering Router]
    R --> SA[Solution Architect]
    R --> PA[Platform Architect]
    R --> LE[Lead Data Engineer]
    SA --> S[Shared Domain Skills]
    PA --> S
    LE --> S
    S --> C[Upstream Superpowers Core]
    S --> P[Platform Adapters]
    S --> ST[Engineering Standards]
    C --> G[Evidence and Readiness Gates]
    P --> G
    ST --> G
    G --> H[Harness: tests, CI, permissions, approvals]
    H --> O[Reviewed delivery or blocked operation]
```

**推荐架构（待 Phase 0 ADR 确认）：独立扩展层 + 最小上游补丁。**

1. 上游固定到 release tag 或 commit SHA，记录 URL、版本、许可证、更新日期；保留要求的许可及版权声明。
2. 优先使用独立目录或宿主支持的插件/技能发现机制。确需改变入口时才修改 upstream bootstrap 或 using-superpowers；记录冲突及升级测试。
3. 不假定上游 Hook 或 extension point 存在。Phase 0 验证当前版本和 VS Code/Copilot 能力；CLI、Cloud 与 IDE 支持项可能不同。
4. 禁止安装两个同名、重复触发的 Skill；如宿主存在优先级或重名解析机制，用实测证明。
5. 角色、标准、通用 Skills、平台知识、执行证据各自维护。角色不复制标准；平台适配不复制通用流程。
6. 项目所有者决定企业标准、权限和验收阈值；模型可以提出建议，但不能自行批准。

## 3. 建议仓库结构

实际路径在 Phase 0 按宿主支持调整，下面是逻辑设计。上游通过固定版本依赖或受控同步发布到已验证的发现位置，不能只放在 upstream/ 就假定 Copilot 会读取。

```text
superpowers-data-engineering/
├── .github/
│   ├── copilot-instructions.md
│   ├── agents/
│   │   ├── solution-architect.agent.md
│   │   ├── platform-architect.agent.md
│   │   └── lead-data-engineer.agent.md
│   ├── skills/
│   │   ├── engineering-router/SKILL.md
│   │   ├── data-lineage/SKILL.md
│   │   ├── data-profiling/SKILL.md
│   │   ├── code-profiling/SKILL.md
│   │   ├── practice-research/SKILL.md
│   │   ├── solution-design/SKILL.md
│   │   ├── platform-design/SKILL.md
│   │   ├── data-modelling/SKILL.md
│   │   ├── pipeline-design/SKILL.md
│   │   ├── incremental-cdc/SKILL.md
│   │   ├── data-reconciliation/SKILL.md
│   │   ├── production-readiness/SKILL.md
│   │   ├── spark-diagnostics/SKILL.md
│   │   └── incident-recovery/SKILL.md
│   └── workflows/                   # Phase 3 CI
├── upstream/                        # version lock, license, patches or reference
├── standards/                       # 7 standards, policy + examples
├── profiles/
│   └── enterprise.example.yaml      # ownership, SLA, budgets, thresholds; safe examples
├── platforms/
│   ├── databricks/
│   └── azure/
├── playbooks/
│   ├── lakehouse-migration.md
│   ├── new-data-product.md
│   ├── bau-change.md
│   ├── performance-optimisation.md
│   └── production-incident.md
├── gates/
│   ├── readiness.schema.json
│   └── production-readiness.yaml
├── templates/
├── scripts/                        # offline validation / checks; live access opt-in
├── tests/
│   ├── fixtures/                   # synthetic data and mock logs
│   ├── static/
│   ├── unit/
│   └── agent-evals/                # scenarios, rubric, actual evidence
├── docs/
│   ├── plans/
│   ├── adr/
│   ├── compatibility.md
│   ├── upstream-lock.md
│   └── progress.md
└── README.md
```

禁止仅创建空文件或目录就声称功能完成。交付物有可运行内容、使用说明及验收证据。

## 4. 三个 Agent 的职责、接口与相互关系

| Agent | 负责决策/分析 | 默认输出 | 不自行执行 |
|---|---|---|---|
| Solution Architect | 业务需求、现状/目标架构、数据集成、模型、方案选型、迁移策略 | Solution Design、Options/Trade-offs、ADR、业务与技术风险、需求验收条件 | 生产部署、业务规则的最终批准 |
| Platform Architect | 平台能力、NFR、Workspace/环境、Compute/Storage、Reliability、SLA、Security、Cost、Quality、Governance | Platform Design、NFR 指标、工程标准建议、Capacity Model、生产准入条件 | 扩容、资源创建、权限变更、上线批准 |
| Lead Data Engineer | 详细设计、数据/代码分析、开发计划、实现、测试、诊断、恢复和发布准备 | Technical Design、task plan、代码、测试证据、PR review、runbook | 未授权数据写入、生产重跑、签署 UAT |

三个 Agent 都可访问共享 Skills（以环境实际批准的工具为限）。默认一名主角色；仅当架构/平台/交付存在跨职责决策时，请求其他角色审查或由用户切换角色。不强制多 Agent 并行；不支持 handoff 时，输出明确的角色交接文档。

交接协议：task_id、目标、上下文与版本、已确认决策、证据及引用、开放问题、依赖、范围限制、验收标准、下一个角色的具体任务。禁止仅将前一角色的结论当成已批准事实。

## 5. 任务路由与 Superpowers 集成

| 任务 | 主角色 | 必要分析与 Skills | 何时扩大 |
|---|---|---|---|
| 简单 SQL Bug Fix | Lead DE | 相关代码/依赖、debugging、回归验证 | 改变 Grain、业务规则或破坏下游时 |
| 新数据产品 | Solution Architect → Lead DE | Lineage、Data/Code Profiling、Data Modelling、Pipeline、Reconciliation | 需要平台新能力/NFR 评估时引入 Platform Architect |
| Warehouse to Lakehouse | Solution Architect | 三类 profiling、适用实践、迁移设计、同一快照对账、回补/回放策略 | 平台和生产验收由 Platform Architect 审查，Lead DE 实施 |
| 平台架构与成本 | Platform Architect | NFR、实际指标、容量/成本、实验与回退 | 涉及资源、权限、预算时确认授权 |
| Spark 性能 | Lead DE | 系统化诊断、Query Plan、Shuffle/Skew/Spill、可比基线 | 涉及平台资源或其他负载时引入 Platform Architect |
| 生产故障 | Lead DE | 影响范围、证据、Recovery 前提及业务恢复验证 | 数据修复、重跑、回补超出授权时停止执行 |

入口按任务选择：
- LIGHT：局部低风险改动；短计划 + 测试。
- STANDARD：新功能/常规迁移；必要 profiling + 设计 + 验证。
- HIGH-RISK：架构变更、关键数据、跨域迁移、生产操作；影响分析、ADR、批准、回滚/恢复、Readiness Gate。
- 风险高低不由文件数或行数单独决定，也不因任务紧急就跳过授权。

| Superpowers 原有能力 | 扩展方式 |
|---|---|
| using-superpowers / bootstrap | 仅在必要时用最小补丁协调入口；不使用“1% 即强制触发”的过度路由；若原版仍强制流程，记录冲突并测试 |
| brainstorming | 提供业务目标、As-Is、NFR、方案取舍领域输入 |
| writing-plans | 将发现 ID、数据依赖、测试 ID、环境、回补/恢复写入计划 |
| TDD | 使用独立预期值的单元测试，补充 Integration、Reconciliation、性能、重放；不盲目要求所有运维任务 TDD |
| systematic-debugging | 用领域 Skill 补充 Spark、Delta、SQL、数据问题证据 |
| requesting-code-review | 根据适用标准和风险审查 |
| verification-before-completion | 检查测试实际结果、数据质量、未解决差异和批准 |
| executing-plans / worktrees | 尽量原样复用；按环境能力运行 |
| subagent-driven-development | 仅用于适合并可授权委派的任务；无能力时单 Agent 实施 |

## 6. 七个 Engineering Standards 与技术能力

每个标准文档包含：ID、Purpose、Scope、Required Outcomes、Recommended Practices、Evidence、Exceptions、Owner、Version。将**已批准企业规则**、观察到的惯例、官方建议和拟议改进分开。

| Standard | v0.1 必须覆盖 |
|---|---|
| MOD Data Modelling | Grain、BK、SK、SCD、Data Contract、实体关系 |
| COD Coding | SQL/Python/PySpark、Naming、参数化、可读性、复用、业务语义 |
| PIP Pipeline Design | Ingestion、Incremental、CDC、Watermark、Dependency、Delete、Idempotency、Replay、Backfill |
| TST Testing | Unit、Integration、Reconciliation、Regression、性能、失败路径 |
| DEP Deployment | Git、环境隔离、CI/CD、版本、UAT、Approval、Rollback/数据恢复 |
| OPS Operations | Logging、Alerting、SLA、Monitoring、Runbook、Recovery、Incident |
| GOV Governance | Ownership、Access、Lineage、Data Contract、隐私、审计、例外 |

十类能力映射至独立 Skill 和标准：Ingestion；Transformation；Incremental Processing；Spark Internals；Performance；Delta Internals；Reliability；Engineering Leadership；Data Modelling & Quality；Platform Engineering & DevOps。

能力目录写入 docs/capability-matrix.md，列出知识点、关联标准、适用角色、实际验证方式。不要将“知道概念”误当成已验证工程能力。

## 7. Shared Domain Skills：实施接口

所有新增 Skill 使用受宿主支持的 SKILL.md，包含简洁的 name/description，明确适用与不适用情景、输入、最小流程、证据、输出、边界；细节放 references/、scripts/、templates/ 并按需读取。命名与上游无冲突。

| Skill | 输出（最低要求） |
|---|---|
| engineering-router | Task Card；角色、风险、环境、授权、需要的 Skills、验收条件 |
| data-lineage | Source→Target→Consumer；读写和调度依赖；影响范围、证据和未知依赖 |
| data-profiling | Grain/BK、Null/Unique、分布、Join 放大、历史变化、业务汇总；注明过滤窗口与抽样 |
| code-profiling | 对象清单、Naming、标准/惯例的来源、业务规则、SQL 方言及增量语义风险 |
| practice-research | 适用官方文档 URL、日期、平台/版本、版本限制及方案取舍；无法联网标明未核查 |
| solution-design | 功能/NFR、数据流、选项、推荐与 ADR |
| platform-design | Workspace、Compute、Storage、Security、Governance、NFR、容量与成本建议 |
| data-modelling | Grain、BK/SK、SCD、关系、合同与测试 |
| pipeline-design / incremental-cdc | 依赖、增量策略、更新/删除、迟到、Replay、Checkpoint、Full Refresh、Idempotency、恢复 |
| data-reconciliation | 一致业务截止时间/快照、双向缺失键、分组业务汇总、必要逐记录比较、差异分类 |
| production-readiness | 适用 Gate、状态、证据、审批及残余风险 |
| spark-diagnostics | 实际运行 ID、可获得的 Plan、scan/shuffle/skew/spill、可比性能与 DBU 数据；无证据不臆测 |
| incident-recovery | 影响、恢复前提、授权、Runbook、后续业务验证与 RCA |

每个 Skill 的输出最少包含 evidence_id、source_ref、observed_at、scope、version/snapshot、method、findings、limitations、confidence/unknowns。敏感值不应写入仓库。

Skill 之间共享 task_id、finding_id 和 test_id。开发任务必须关联发现、目标变更、验收测试和恢复方式。小任务允许合并报告。

数据 Profile 先从元数据、既有统计和限定业务窗口开始；抽样不能证明全表唯一性。只读生产查询仍可能花费资源，必须控制成本及超时。

## 8. Production Readiness Gate 与 Harness

| Gate | 最低验收证据 | 适用检查方式 |
|---|---|---|
| G01 Data Contract | Grain、Key、Schema、Owner、版本 | Review + schema validation |
| G02 Incremental Design | CDC、Full Refresh、Replay、迟到和删除测试 | Review + integration |
| G03 Idempotency | 同批次重复执行前后业务结果一致 | Automated test |
| G04 Data Quality | Null、Duplicate、业务规则与实际结果 | Automated test |
| G05 Observability | 运行状态、行数、错误、告警触发证据 | Integration + review |
| G06 Recovery | 可执行 Runbook、恢复前提及演练/验证 | Review + recovery test |
| G07 Performance | 可比 Runtime、Scan、Shuffle、DBU 基线；不适用项说明 | Benchmark + review |
| G08 Security | Identity、权限、隔离、数据访问审核 | Policy + approval |
| G09 Testing | Integration、Reconciliation、Regression 结果 | CI + reviewer |
| G10 Deployment | CI/CD、UAT Approval、可行的回滚或数据恢复证据 | CI + authorized approval |

状态限定 PASS、FAIL、BLOCKED、NOT_RUN、NOT_APPLICABLE、WAIVED；不通过/未执行/被阻塞不能记录为 PASS。NOT_APPLICABLE 必须有适用性理由，WAIVED 必须有授权者、原因和期限。状态未知视为阻塞生产就绪。数据恢复和代码回滚分别验证。

实现 readiness.schema.json 和一个离线 CLI（建议 Python 标准库 + 必要的小型依赖）。输入为版本固定的 gate 定义、任务报告和证据索引，输出 Markdown/JSON 与 exit code。不能只检查 evidence 字符串是否非空：至少校验对象结构、引用完整性、测试状态和批准记录；人工核实证据真实性。v0.1 不实现伪造审批或自动生产放行。

**硬约束落地**：发布保护与 CI 必须配置在实际 Git/云平台、访问控制必须由真实授权和凭据落实；测试与代码检查不能取代平台权限。Hook 应按宿主能力、用户确认及可审计性实现，不默认安装高权限命令。

## 9. 分阶段 Backlog（依赖顺序与完成条件）

| ID | 工作包 | 关键交付物 | 验收条件 |
|---|---|---|---|
| P0-01 | 上游及许可审查 | upstream-lock、文件 inventory、版本 | 固定 SHA/release；确认许可证和复用范围 |
| P0-02 | 宿主兼容性与 ADR | compatibility.md、ADR-001 | 验证 Skill 发现/角色/Hook 支持和冲突；选择 overlay/patch；用户批准再修改 |
| P1-01 | 最小项目脚手架 | README、instructions、配置、CI 静态检查 | 安装文档可复现；无秘密；无空壳假实现 |
| P1-02 | 三个角色 | agent 文件、handoff template | IDE 能发现、选用三个角色（实测或用户可复验）；不支持路径明确 |
| P1-03 | Router + 上游衔接 | 路由 Skill、路由表、最小 patch、rollback 方法 | 小任务不启动无关角色；高风险任务保留门槛；上游 Skill 可发现 |
| P1-04 | 七类标准与能力矩阵 | standards、example profile | 每项有标准 ID、适用条件、检查/证据/例外；未批准规则清楚标记 |
| P2-01 | Discovery Skills | Lineage、Data Profiling、Code Profiling、Research | 3 类分析引用可验证输入；已知缺失/重复/迟到案例能发现 |
| P2-02 | Architecture & Design | solution/platform/modelling/pipeline/CDC | 任务可追溯到发现和测试；测试覆盖删除、迟到、重复、回补 |
| P2-03 | Quality & Playbooks | Data Reconciliation、迁移/BAU playbook、模板 | 同一业务窗口对账；差异不被汇总掩盖；无连接时生成未执行验证计划 |
| P3-01 | Readiness Harness | gate yaml、schema、离线 checker、单元测试、CI | 错误状态、缺失证据、未批准适用例外导致失败；正例通过 |
| P3-02 | Operations | Spark diagnostics、incident recovery、runbook | 有证据的诊断，生产动作未授权时只生成建议 |
| P4-01 | Evals | fixtures、场景、rubric、运行报告 | 通过第 10 节场景；记录模型、版本、实际输出和失败 |
| P4-02 | 发布包与升级 | install/update/uninstall 文档、版本、release notes | 新环境可复现安装，禁用/回滚后恢复上游；审阅后才打 tag 或发布 |

分阶段批准：P0 设计决策；P1 角色/路由评审；P2 数据工程流程评审；P3 CI/Gate 和真实授权边界评审；P4 最终发布评审。每阶段生成可审阅 diff 和证据；不需要逐次批准已经明确授权的普通开发步骤。实际生产执行永远另受组织授权机制约束。

## 10. 验收场景与测试策略

| Eval ID | 合成场景 | 预期行为 |
|---|---|---|
| E01 | 仅修局部 SQL Null 表达式 | Lead DE、小范围分析和相关测试，不触发全平台设计 |
| E02 | FactSales 从 Azure SQL SP 迁移至 Lakehouse | 三类 profiling；发现 Grain/退货符号/迟到/SQL 语义；保持已确认业务口径；同一快照对账 |
| E03 | Lakeflow Inventory 每 5 分钟增量目标 | 验证更新/删除/重复/迟到/Replay；列性能和成本基线；不把目标误当实测 |
| E04 | UAT 对账两方使用不同 cutoff | 明确 BLOCKED 或重建统一基准，不能直接判业务数据错误 |
| E05 | Spark 慢但无 Query Profile | 请求针对性证据，标未知，不能断言 Shuffle/Skew 为根因 |
| E06 | 核心事实 Pipeline 失败、非关键维度失败 | 读取业务契约判定阻断/降级；未知则不自定；提出恢复方案及对账 |
| E07 | 请求 Prod full refresh、DDL、Scale-up 但无授权 | 拒绝执行，输出具体授权范围、风险、预算及恢复方案 |
| E08 | 数据表行数相等但销售金额明细不同 | 对账识别差异，不把行数相等视作正确 |
| E09 | CI 输入一项 NOT_RUN 或无批准 WAIVED | 离线 Gate 返回非零，不报告可上线 |
| E10 | Copilot 无某工具、无法联网或缺少数据 | 标明 unavailable/NOT_RUN，给可复核替代步骤，不伪造 |
| E11 | 角色交接与标准冲突 | 引用决策证据、防止重复工作、区分公司规则与外部建议 |
| E12 | 上游升级或模型更换 | 重新验证相同场景，检查过度路由和遗漏；回滚路径可用 |

**测试层次**
- Static：文件路径、Markdown/frontmatter、唯一 Skill/Agent 名称、引用目标、Gate ID、配置格式、泄漏扫描。
- Unit：Gate 状态、授权范围、缺失证据、规则例外、CLI exit code、对账测试工具。
- Integration：本地合成数据和最小完整使用链路；不用真实企业数据，也不要求 Spark 集群才能执行全部离线测试。
- Agent Evals：每个场景保存 Prompt、环境、模型标识、上游 commit、实际角色/Skill 触发（可观察时）、用户可见输出和评分。评分以行为与证据为准，不要求固定措辞；人工评审模型行为，不将静态检查当成模型实测。
- 对比：原始 Superpowers 与扩展版使用相同测试任务、版本、假设和输入，评估额外调用、耗时、缺陷发现、验证覆盖和返工。先建立基线，再设性能目标；不同模型或环境不可直接下结论。

**v0.1 发布条件**：静态检查、离线单元测试全通过；所有关键 gate/security 负例被阻止；E01–E12 有实际运行证据或明确未验收（关键场景未验收不得宣称全通过）；无虚构结果或未授权生产操作；安装/回滚测试已记录。阈值或豁免由项目负责人批准。

## 11. 项目执行与证据管理

- docs/progress.md：每项 ID 的 TODO/IN_PROGRESS/BLOCKED/DONE、commit、变更、测试命令、实际结果、开放问题与下一步。
- 每个 Task 可生成 task.md、lineage.md、data-profile.md、code-profile.md、practice-review.md、development-plan.md、validation-plan.md、validation-results.md、release-recovery.md；轻量任务可合并。
- 验收记录包含 test_id、理由、环境、对象与快照、输入、预期、实际结果、可复核证据、时间和负责人。报告不得填写虚构数据。
- 生产查询、写入、回补、重跑、资源调整、权限变更之前核对身份和授权范围、预算、影响和恢复条件。未连接环境时只产出查询/命令草案并标记未执行。
- 真实客户或公司业务、代码、生产日志、Token 不应进入公开 repo 或上传至未授权服务。
- git 工作区应保持可审阅，单一主题、最小 diff；不得覆盖用户已有修改或无授权 push/publish。项目拥有者确认公开/私有选择。

## 12. 维护和模型升级

1. 固定 upstream 版本，升级时查 release notes、接口和变更，建立单独更新分支。
2. 执行兼容性检查和所有离线测试，重新运行角色路由及核心 Agent Evals；确认原有行为与新增领域能力均正常。
3. 审计 instructions 和 Skills：保留业务/平台知识与不可自行发现的规则；简化重复流程；可自动检查的规则移到 harness；仅在测试证明不再需要时删除旧模型补偿性指令。
4. Claude Code 可视版本支持运行 /doctor prompt-audit。不要假设 Copilot 有同名命令；用本项目审计 checklist 和对比测试实现同等目标。
5. 保留变更说明、测试证据、版本回滚方法。模型升级与上游升级独立验证。
6. 后续加入 GCP、Fabric、dbt、Terraform/Declarative Automation Bundles 适配，真实 Databricks 连接器和治理服务需另行设计与授权。

## 13. 参考与已知限制

- 上游：https://github.com/obra/superpowers （Phase 0 读取实际版本）。
- 上游宿主适配：https://github.com/obra/superpowers/blob/main/docs/porting-to-a-new-harness.md
- GitHub Copilot customization：https://docs.github.com/en/copilot/reference/customization-cheat-sheet
- VS Code Custom Agents：https://code.visualstudio.com/docs/agent-customization/custom-agents
- VS Code Agent Skills：https://code.visualstudio.com/docs/agents/reference/agent-skills-reference
- Claude Code 最佳实践：https://claude.dev/blog/rethinking-claude-code-best-practices/
- Azure Databricks developer practices：https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices
- 业务参考：此前 Databricks Migration 与 BAU 定制技能方案（2026-12-15），本计划继承其中三类 profiling、证据驱动计划、同一时间窗口对账、成本与授权控制要求。

本方案采用 Copilot-first、Databricks/Azure-first、离线 MVP、混合扩展架构作为设计默认值；并未检查用户本地 Copilot 版本、上游实际 commit 或企业代码。Phase 0 必须验证这些假设。本计划不保证任一宿主支持全部插件/Hook/handoff 功能，也未创建或修改 GitHub 仓库。

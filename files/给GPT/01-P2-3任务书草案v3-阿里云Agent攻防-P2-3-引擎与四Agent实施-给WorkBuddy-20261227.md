# 阿里云 Agent 攻防 · **P2-3 引擎 + 四 Agent + 输入边界 + quarantine 消费边界** 实施任务书 · **草案 v3（按 GPT建议32 两处必改 + 三条增强修订；提交 GPT 最终定稿核对）** · 2026-12-27

> **状态：草案 v3（仅文档；提交 GPT 最终定稿核对；不是实施授权；P2-3 代码尚未授权）。** 本版按 **GPT建议32**：只做两处必须修订（① quarantine.py 文件边界明确；② report_lang 测试文件列入清单 + H10 键集合一致性）并落实三条增强建议（A4 全 pipeline 写直、H10 英文金标回归基准、实施计划文件清单与授权清单逐项对齐）。
> **M15 启动门槛（独立前置；未解除前不得开工）**：M15（schema 等价）当前 **BLOCKED**。顺序必须是：**WorkBuddy 独立 M15 证据小单（只读分析/测试，不改 P2-3 代码/已签收契约）→ ZCode 独立复核（条件允许时独立重放关键比较；有差异列差异，不得以「无实质影响」放行）→ 差异归零并形成 M15 复核报告 → 用户确认解除 M15 阻塞 → 才进入 P2-3 实施授权流程**。任务书**不得**把「已列入任务书」写成「已满足」。
> **依据**：GPT建议29（P2-2 ACCEPTED + 保留约束）；GPT建议30（A-Q1～A-Q4）；**GPT建议31（D1–D5 裁定 + 补充）**；**GPT建议32（两处必改 + 三条增强 + Q3 顺序确认）**；P2 任务书 v3.1（`阿里云Agent攻防-P2-四Agent流水线Mock闭环-给WorkBuddy-20261226.md`，sha16 `f74114a67b561ade`）§3.1–§3.7 与 §十一/§十二；GPT建议22 Q1。
> **基线**：`agent-arena` 当前未 commit 状态 —— P2-2 终态：**644 OK**（skipped=3，expected failures=6）+ verify-arena **PASS（644/0/0/0）** + 旧 88 OK；终态 12 文件 sha16 见 `给GPT-P2-2最终签收-20261227/给GPT/18-终态sha16清单-R1.md`（contracts `23c12f0d6542e77a` / model_gateway `43561bdc81d88939` / evidence_store `15650ce9e53056c8` 等）。`arcanum-spark` master `a96626a` **只读**；冻结 `docs/架构-v0.2.3e-20261223.md`（`fda791967c080dc9`）不改。
> **授权边界（F6）**：本草案 = 仅文档范围；**P2-3 尚未授权**，P2-4/P3/A6 未授权；不接真实模型/真实赛事；不改 `arcanum-spark` master；不 commit / push。

---

## 一、P2-3 范围（严格清单）

### A. 「四 Agent」的钉死定义（GPT建议30 A-Q1；GPT建议31 D2 确认）

| 组件 | 是否属于四 Agent | 职责 | 本批 |
|---|---|---|---|
| Agent0 / PITAX | **否** | 确定性扫描、基线与编排 | **本批实现并纳入完整 pipeline 验收** |
| **Scout** | **是** | 第一阶段分析 | 四 Agent，完整实现 |
| **Verify** | **是** | 验证分析结果 | 四 Agent，完整实现 |
| **Deepen** | **是** | 深入分析 | 四 Agent，完整实现 |
| **Arbiter** | **是** | 综合裁决 | 四 Agent，完整实现 |
| Report | **否** | 报告生成与呈现 | **本批实现并纳入完整 pipeline 验收** |
| report_lang | — | 双语报告能力（中/英） | **本批必须明确迁移方案并落 P2 侧独立模块**（见 §一 B.10） |

→ **四逻辑 Agent = Scout / Verify / Deepen / Arbiter**。不得把 Agent0、Report 算进去凑成六个 Agent；但 **P2-3 仍须覆盖完整 pipeline 的输入边界、quarantine 消费边界及报告链路**，不能因 Agent0 / Report 不计入四 Agent 就从验收范围删除。

### B. 本批交付内容（P2-3 主体）

1. **引擎与图编排**：`agent/analysis/engine.py`（`CodeRiskGraphEngine` / `AnalysisEngine` 包装层）、`agent/analysis/graph/pipeline.py`、`agent/analysis/redact.py`；流水线：Agent0 PITAX → quarantine → Scout → Verify（**逐条拆分不可合并**）→ Deepen → Arbiter → Report；同步单次、LLM 只经 `ModelGatewayPort`；引擎不碰 TaskRunner/Checkpoint/SubmitGate/ledger。
2. **四 Agent + 全链路模块**：`agents/{scout,verify,deepen,arbiter}.py`（四 Agent，职责/提示词/降级语义照 R3 §8，不得改变）；**`agents/agent0.py` 与 `agents/report.py` 本批实现并纳入完整 pipeline 验收**（不计入四 Agent）。节点降级语义保留（Scout → 规则基线假设；Verify → 规则证实 + `verify_degraded`；Deepen → 占位链 + `deepen_failures`；Arbiter → 确定性兜底；`severity_floor`、`node_errors`、`refuted_on_intended` 保留）。
3. **输入边界**（§3.5 / R3 §4.1.1）：`max_files`、单文件大小、`prompt_text` 上限、路径合法性与重复、值必须为 str 等；超限归 `input_limit`、形态非法归 `contract`；`make_bound_tool` 快照语义（入口把 `TaskInput.files` 固化为不可变快照；绑定后改调用方原始字典不影响工具结果；对快照赋值失败）。
4. **quarantine 消费边界**（§3.5 / RISK-001）：送入模型的 prompt 副本**只能由 `agent/analysis/quarantine.py` 的渲染函数产生**；**不得在数据块之外拼接任何文件内容、路径或标签文本**；prompt 总量受输入上限约束；不得使用主项目 `codeark/graph/quarantine.py`。**文件边界（GPT建议32 必改）**：`agent/analysis/quarantine.py` 是**既有 P1 文件**（RISK-001 修复产物，8,484 B，sha16 `1fb2fd18c736f411`）——**属于既有文件，允许调用（import 其渲染函数）不允许修改**；不列入新增文件；`agent/quarantine.py` 不存在（不要新建同名模块）。
5. **模型调用经端口**：同步调用 `ModelGatewayPort`；三身份 `request_id`/`attempt`/`operation_id`；每 attempt 一条账本；`UNKNOWN` 必带 `billing_state="possibly_billed"`、不记零费用、不自动重发；发出前查 `remaining_budget()`；经 arena limiter/budget。
   - **容量校验（硬验收）**：每条可执行模型调用路径都**实际调用** `ConfigSnapshot.model_call_capacity()` 或等价强制校验；**sentinel 0 不得绕过**（未配置/0 → 拒绝，fail-closed）。
   - **UNKNOWN 费用口径（硬验收）**：`possibly_billed` + `cost=0.0` 只表示「当前没有可核实的费用数值」，**不得**被聚合为免费/确定零成本。
6. **M16 · async→同步改写清单（交付物）**：逐个列原 async 调用点、改写后同步调用点、对应 `attempt` 与账本映射、原有超时/重试/解析失败/降级语义如何保留、并发语义变化；**Verify 逐条拆分不得为了同步化合并成一次调用**；不能只事后补模糊说明。
7. **A4 · 真正常 pipeline 端到端（硬验收；证据见 §二 H1）**：**`MockModel` 必须执行 `Agent0/PITAX → quarantine → Scout → Verify → Deepen → Arbiter → Report` 的完整 pipeline**（正常 prompt 组装 / Quarantine / ToolPort / 报告）；**Agent0 和 Report 均须有真实执行轨迹，不得以静态伪造记录代替**；**禁止 `_dry_scout` / `_dry_verify` 捷径**；证据落 `reports/p2_mock_e2e/{pipeline_execution.json, stage_trace.json, quarantine_trace.json, model_call_ledger.json, test_results.txt}`（内容要求见 H1）。
8. **F3 · 三情形完整映射（硬验收；P2-3 验收前置；断言见 §二 H2）**：发送后超时 / 响应丢失 / 无法确认执行状态 → 统一映射到 `degraded_reason="model_call_unknown"`；**不得**映射为普通 FAILED / `other` / `tool_fail`；**账本、Journal、最终报告使用同一个原因标识**；必须补**实际映射测试**。**字段路径不写死**：WorkBuddy 在实施计划先交「**跨层字段映射表**」（Gateway → Ledger → Journal → Final Report：每层用哪个现有字段、字段值、如何通过 request_id/operation_id 关联）；若现有 Journal 契约无法表达 → **BLOCKED 上报，不得自行扩展已签收协议**。
9. **契约与校验边界（照 GPT建议22 Q1）**：不引入 pydantic / strands / openai；stdlib dataclass + 手写校验（含 lax 语义）；JSON Schema 放可信系统指令层；`response_format` 可用则用、不可假定；不搬 `AgentHandoff` / 上游 `engine/`；`AnalysisResult` / `AnalysisError.kind` / 提交资格等照 R3.1。
10. **report_lang 双语报告迁移（GPT建议31 D2 定稿必补）**：保留中英文报告能力与英文金标（P2 v3.1 Q7）；① 先盘点主项目报告实际调用的**翻译键与语言分支**；② 明确迁移**完整翻译表及必要逻辑**；③ 在 P2 侧建立**不依赖主项目的报告语言模块**（新文件清单必须列出，例如 `agent/analysis/report_lang.py`）；④ **不得**因迁移困难删翻译键、固定单一语言或静默降级；⑤ 测试覆盖中/英文报告输出（至少关键标题/标签/结论段落）与英文金标。
11. **测试**（至少）：`tests/test_analysis_engine_mock.py`、`tests/test_analysis_input_boundary.py`；**P2-2 的 644 项基线测试不得为了 P2-3 放宽或删除断言**（新增 P2-3 测试单独统计；全量总数预计增加，**不再要求全量固定为 644**）；`verify-arena.sh` PASS；旧 88 OK；`test_architecture_imports.py` import 方向。
12. **回执与文档**：`reports/p2-3-实施回执-<日期>.md` + 测试输出（`-v` 原始输出 + verify 原始输出）；`docs/P2-实施说明与依赖闭环-v0.3.0.md`（如 v3.1 要求：来源 @a96626a、源 sha16、改动原因、许可/署名、测试覆盖）。

### C. 本批不做（P2-4 / 以外）

- **不写 `agent/task_runner.py` 的 `engine` 分支**（P2-4：`test_task_runner_engine_mode.py` + 全量回归 + `ARENA_ANALYSIS_MODE` 接线）。
- **contracts/ports 默认零改动 = 硬约束（GPT建议31 D3）**：默认复用 P2-2 终态 `contracts.py` / `ports.py`；**不改字段语义/枚举/默认值/校验行为**；若 P2-3 发现现有契约确实无法表达需求 → **立即 BLOCKED**：ZCode 提交最小差异/原因/影响范围/测试影响 → GPT 审查、用户另行授权后才能修改；**尤其不得为实现 F3/H3/H4 偷偷新增状态字段或修改 UNKNOWN 语义**。
- 不动：`task_runner` / `budget` / `limiter` / `checkpoint` / `gates` / `tool_registry` / **既有 P1 模块 `agent/analysis/quarantine.py`（只允许调用/不允许修改；不是本批新增文件）** / `agent/analysis/tools/**` / `verify-arena.sh` / 全部既有测试 / 主项目 / 冻结 v0.2.3e。
- 不接真实模型/真实网关/真实赛事；不引入第三方依赖；不 commit / push；不做 P2-4 / P3 / A6；不把 `_dry_*` 当 Mock 流水线。

---

## 二、硬验收项（H1–H10；GPT建议30 A-Q3 + GPT建议31 D4/补充）

| # | 硬验收项 | 最低测试/证据 |
|---|---|---|
| H1 | **A4 真正常 pipeline** | MockModel 走 Scout→Verify→Deepen→Arbiter→Report 正常流程（prompt 组装/Quarantine/ToolPort/Report）；禁 `_dry_*`；**五件证据**：`pipeline_execution.json`（一次真 MockModel pipeline 整体输入/输出/状态）｜`stage_trace.json`（**Agent0、Scout、Verify、Deepen、Arbiter、Report 实际执行顺序与阶段结果——不能只列四 Agent，Agent0/Report 必须有真实执行轨迹**）｜`quarantine_trace.json`（不可信数据如何进入 quarantine、哪些内容被渲染、是否块外泄漏）｜`model_call_ledger.json`（每次调用身份、attempt、状态、费用口径）｜`test_results.txt`（原始测试命令/环境/原始输出/退出码，**不能只写 PASS**）。每份 JSON 记 `run_id`、源码版本/commit、配置指纹、schema 版本；敏感数据脱敏。反例：若调用 `_dry_scout`/`_dry_verify` → 测试必红 |
| H2 | **F3 三情形完整映射** | 三情形分别测试：发送后超时 / 响应丢失 / 无法确认执行状态；每种都验证：**Gateway 调用状态 UNKNOWN；账本保留 UNKNOWN；Journal 反映 UNKNOWN；最终报告反映 `model_call_unknown`；不自动重发；不被标普通 FAILED/other/tool_fail；`possibly_billed` 不被聚合为确定零费用**；且实施计划含「跨层字段映射表」Gateway→Ledger→Journal→Final Report（字段/值/ request_id·operation_id 关联） |
| H3 | **容量校验路径** | 每条可执行模型调用路径实际调用 `ConfigSnapshot.model_call_capacity()`（或等价强制校验）；sentinel 0/未配置 → 拒绝；反例：绕过校验 → 测试必红 |
| H4 | **UNKNOWN 费用口径** | `possibly_billed` 保留；UNKNOWN 聚合不进零/免费；不得用 `cost=0.0` 证明无费用；测试/证据 |
| H5 | **M16** async→同步清单 | 逐调用点清单（文件/行/原 async/同步调用/attempt·账本映射/降级语义保留/并发变化）；Verify 逐条拆分不合并 |
| H6 | 输入边界 & quarantine 消费边界 | 超限/非法输入分类；恶意载荷/路径/标签不出现在数据块之外；`make_bound_tool` 快照语义；prompt 总量上限 |
| H7 | **回归 & 分层（口径修正）** | **P2-2 的 644 项基线测试不得为了 P2-3 放宽或删除断言**；新增 P2-3 测试**单独统计**；全量测试总数**可以增加（不再要求固定 644）**；`verify-arena.sh` PASS；旧 88 OK；`test_architecture_imports.py` PASS；`agent/analysis/**` 不 import 被禁模块/无文件网络子进程 |
| H8 | 四 Agent + 完整链路 | Scout/Verify/Deepen/Arbiter 四 Agent 行为；**Agent0/Report 本批实现并纳入完整 pipeline 验收**；降级语义保留 |
| H9 | 负控（自查） | 提交前 WorkBuddy 自做并附前后输出；ZCode 复核会重做：`_dry_*` 替代正常 pipeline → A4 必红；timeout 映射 FAILED → F3 必红；绕过容量校验 → H3 必红；块外拼接文本 → H6 必红；去掉 quarantine 渲染 → H6 必红；UNKNOWN 当 0 计 → H4 必红；report_lang 降级/删键 → H10 必红 |
| H10 | **report_lang 双语迁移** | 主项目翻译键/语言分支盘点清单；完整翻译表迁移；P2 侧独立模块（不依赖主项目）；中/英文报告输出与英文金标测试（`tests/test_analysis_report_lang.py`）；**迁移后翻译键集合必须与主项目实际使用的翻译键集合一致（不允许静默缺键）**；**英文金标作为回归基准：迁移前后逐项比较，不能只验证英文报告「能生成」**；无删键/无固定单一语言/无静默降级 |

---

## 三、允许新增 / 修改的文件（草案 v2；待 GPT 确认）

**新增（仅这些）**
- `agent/analysis/engine.py`
- `agent/analysis/redact.py`
- `agent/analysis/report_lang.py`（**本批新增：双语报告迁移模块，不依赖主项目**）
- `agent/analysis/graph/__init__.py`、`agent/analysis/graph/pipeline.py`
- `agent/analysis/agents/__init__.py`、`agents/{agent0,scout,verify,deepen,arbiter,report}.py`
- `tests/test_analysis_engine_mock.py`、`tests/test_analysis_input_boundary.py`、**`tests/test_analysis_report_lang.py`**
- `reports/p2-3-实施回执-<日期>.md`、`reports/p2-3-测试输出-<日期>.txt`（及 `reports/p2_mock_e2e/` 五件）
- `docs/P2-实施说明与依赖闭环-v0.3.0.md`（如 v3.1 要求）

**明确为既有文件·允许调用·不允许修改（不是新增）**
- `agent/analysis/quarantine.py`（P1 RISK-001 产物，8,484 B sha16 `1fb2fd18c736f411`）：P2-3 仅 import/调用其渲染函数；`agent/quarantine.py` 不存在、不新建；不得修改。
- `agent/analysis/tools/**`（P1 工具）等既有模块同理。

**默认零改动（硬约束，GPT建议31 D3）**
- `contracts.py` / `ports.py`：默认复用 P2-2 终态，不改字段语义/枚举/默认值/校验行为；若现有契约无法表达需求 → **立即 BLOCKED**（ZCode 提交最小差异/原因/影响/测试影响 → GPT 审查 + 用户另行授权后才能改）。
- 其他既有文件一律不动（`adapters/model_gateway.py` / `analysis_journal.py` / `evidence_bridge.py` / `evidence_store.py` 应复用 P2-2 终态；若发现需改动 → 停手上报）。

---

## 四、实施计划前置与启动流程（GPT建议31 D5；严格顺序）

**必须先交实施计划**（真正实施前）：至少包含——
① 文件级新增/修改清单；② 每个 H1–H10 的实现位置与验收方式；③ 四 Agent 与 Agent0/Report 的依赖顺序；④ **report_lang 迁移方案**；⑤ **M16 async→同步映射**；⑥ **F3 跨层字段映射表**（Gateway→Ledger→Journal→Final Report：字段/值/ request_id·operation_id 关联）；⑦ 可能发生的契约分歧（是否需 BLOCKED）；⑧ 负控方案；⑨ 回滚方式；⑩ **实施计划中的文件清单必须与 §三 最终授权清单逐项对齐**：任何新增或修改既有文件都必须明确列出 **路径、理由、对应验收项**；**未列入的文件默认不得改动**；不得借「必要文件」扩大 §三 的文件范围。

**最终流程**：
1. 本任务书完成**定稿审查**（GPT 审 v2）
2. WorkBuddy 提交**独立 M15 证据小单**（见 §五；只读，不改代码/契约）
3. ZCode 独立复核证据（条件允许时独立重放关键比较），差异归零
4. 用户明确确认**解除 M15 阻塞**
5. WorkBuddy 提交 **P2-3 实施计划**（可在 M15 复核期间准备，但不得以计划已写好为理由提前开工）
6. **GPT 审查实施计划**
7. 用户**明确授权 P2-3 代码实施**
8. WorkBuddy 实施 → ZCode 复核（读码/全量/verify/旧 88/探针/负控/无回归/哈希）→ **GPT 终验 P2-3**
9. 通过后另行讨论 **P2-4** 授权（本任务书不构成 P2-4 授权）

---

## 五、M15 前置门槛（GPT建议31 D1）

- **谁产出**：WorkBuddy 交**独立 M15 等价证据小单**（只允许只读分析和测试；**不允许修改 P2-3 代码或已签收契约**）。
- **谁裁定**：ZCode 独立复核证据，并在条件允许时**独立重放关键比较**；有差异列出差异，**不得把差异解释为「无实质影响」后放行**；差异归零后形成 **M15 复核报告**；**用户确认解除 M15 阻塞**后才进入 P2-3 实施授权流程。
- **证据包至少包括**：

| 证据 | 要求 |
|---|---|
| 模型清单 | 对照 P2 任务书 v3.1 中的**全部 9 个 Pydantic 模型** |
| 字段矩阵 | 字段、类型、必填、默认值、Literal、范围、校验器 |
| 黄金样例 | 正常输入、边界输入、非法输入、缺失字段、额外字段 |
| 验证结果 | `model_validate` 实际结果；序列化结果；`model_dump`、序列化和 round-trip |
| 语义边界 | lax 转换、`None → []`、`extra=ignore` 等 |
| 差异矩阵 | 每个模型、每个字段逐项标记 **PASS / DIFF** |

- **特别注意**：**不能只比较 JSON Schema**；P2 v3.1 要求与主项目 Pydantic **实际行为**等价（Schema 看起来一样 ≠ 校验/序列化行为一样）。
- **M15 最终通过条件** = 9 个模型的要求范围内**行为差异归零** + 可复核运行证据 + **用户明确解除阻塞**。

---

## 六、v3 修订对照（GPT建议32）

| GPT建议32 | v3 落点 |
|---|---|
| **必改 1** quarantine.py 文件边界 | §一 B.4（既有 P1 文件 `agent/analysis/quarantine.py`，8,484 B sha16 `1fb2fd18c736f411`；允许调用不允许修改；不列入新增；`agent/quarantine.py` 不存在不新建）；§一 C（写全路径）；§三「明确为既有文件·允许调用·不允许修改」块 |
| **必改 2** report_lang 测试文件清单 + 键集合 | §三 新增 `tests/test_analysis_report_lang.py`；§二 H10 要求迁移后翻译键集合与主项目实际使用集合一致（不允许静默缺键）；英文金标逐项回归比较 |
| 建议 A · A4 全 pipeline 写直 | §一 B.7：`Agent0/PITAX → quarantine → Scout → Verify → Deepen → Arbiter → Report` 完整 pipeline；Agent0/Report 真实执行轨迹不得静态伪造 |
| 建议 B · H10 英文金标回归基准 | §二 H10（逐项比较迁移前后英文金标） |
| 建议 C · 实施计划文件清单对齐 | §四 ⑩（路径/理由/验收项；未列入不得改；不得借必要文件扩范围） |
| Q3 顺序确认 | §四 流程保持（任务书定稿 → M15 小单 → ZCode 复核 → 用户解除 → 实施计划 → GPT 审查 → 用户授权 → 实施 → ZCode 复核 → GPT 终验）；M15 仍 BLOCKED；P2-3 代码实施未授权 |

- 已按 GPT建议32 完成两处必改 + 三条增强；请 GPT 做**最终定稿核对**（定稿仅代表任务书设计冻结，不代表实施启动；M15 仍 BLOCKED；P2-3 代码实施未授权）。

---

*ZCode 主会话，2026-12-27；P2-3 任务书草案 v2（按 GPT建议31 修订；仅文档，待定稿审查；未授权实施；M15 未解除前不得开工）。*

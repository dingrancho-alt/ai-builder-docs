# 别只卷模型了！Agent = LLM + Harness 工程落地

> 图 1 参考自 X `@milan_milanovic` 的 `Agent = LLM + Harness` 架构，一句话点破本质：**LLM 只会吐字，真正干活交付的是外围 5 层脚手架。**
>
> 图 2–4 是我们在真实研发里落地 Harness 的 3 个核心工程取舍。

---

## 一、一图看懂 Agent = LLM + Harness

![Agent = LLM + Harness 架构](./images/01-agent-llm-harness.webp)

LLM 本身只负责生成文本，真正完成交付闭环的是外围 5 层 **Harness 控制面**：
- **① Context（上下文）**：指令、规则文件、相关代码与历史对话
- **② Tool Call（工具调用格式）**：约定格式的文本输出
- **③ Guardrails（护栏与权限）**：放行、禁止或人工确认
- **④ Runtime（运行时）**：真正执行工具调用并对接 MCP 外部工具
- **⑤ Checks（验收门禁）**：单测、哈希回执、评审通过才算交付

---

## 二、Git 三层分离：控制面、业务知识、运行态物理隔离

![Git + 文件三层分离](./images/02-git-three-layer.webp)

- **`harness-repo/`（Git 版本化）**：只管控制面和规则文件（`AGENTS.md`、`domains.json`、`runtime/`、`tests/`）。
- **`external-repos/`（外部挂载）**：业务源码（`biz-repos/`）与 `llm-wiki/` 独立挂载。
- **`data-dir/`（仓库外）**：工作区（`workspaces/`）、`run-manifest.json`、审计回执（`audit.jsonl`、`terminal.jsonl`）全部落仓库外，可回放且不污染 Git。

---

## 三、3 道硬铁闸：不靠 Prompt 祈祷，用代码和协议锁死

![3 道硬铁闸](./images/03-three-guardrails.webp)

1. **独占副本隔离**：源仓库作为只读基线，每轮独立派生独占副本，重启不重放、零脏污染。
2. **两段式写操作**：`prepare` → 人工确认（核对 `epoch`）→ `execute`。
3. **证据优先（堵死“云评审”）**：Checks 强制核对真实读取回执与文件哈希覆盖，拒绝模型口头自报“已通过”。

---

## 四、受控状态机：范围内自动修，超范围强制重对齐

![受控状态机](./images/04-state-machine.webp)

把 Workflow 收进 4 步受控状态机：**`1. 只读分析` → `2. 人工拍板` → `3. 实施` → `4. 验&评`**。
- 范围内失败自动修，**最多 3 轮**；
- 超出范围则强制回到人工重对齐。

---

你在用 Git 管自己的 Harness 吗？欢迎交流你的目录结构与落地实践。

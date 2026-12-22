# Crypto Agent

**Production-grade, security-bounded AI Agent harness built on deterministic cryptographic toolchains (OpenSSL & GmSSL SM2).**

![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![MCP 2.x](https://img.shields.io/badge/MCP-2.x-0F766E)
![Pydantic v2](https://img.shields.io/badge/Pydantic-v2-E92063)
![Mypy Strict](https://img.shields.io/badge/mypy-strict-2B5B84)
![Ruff](https://img.shields.io/badge/linter-ruff-D7FF64)

本项目以高风险、零容错的密码学执行域为载体，验证一套可迁移至金融、数据库与运维场景的通用 **Agent 安全控制面（Agent Control Plane）**：模型只负责意图理解与工具提议，服务端通过单一执行闸口、Fail-Closed 策略、受控资源引用与确定性 `subprocess` 完成真实执行。

> **Demo 预览（`<TODO: W10 补录 60s GIF>`）**：`只读摘要/验签 → 高风险写操作被拦截 → HITL 审批确认（action_hash 绑定）→ 崩溃后账本对账恢复 → 脱敏审计回溯`

## Why Not a Toy Wrapper?

1. **Single-Gate Agent Harness**：所有模型提议的工具调用统一收口于 `tools/executor.py`（入参 Schema 校验 → `ToolSpec` 登记 → 资源归属与路径边界 → 风险策略判定 → 受控执行与结构化 `ToolResult[T]` 返回），禁止绕过直调 handler。
2. **Fail-Closed Deterministic Guardrails**：执行前安全审计写失败即拒绝执行（fail-closed）；所有非只读工具强制 `max_retries = 0`，杜绝模型重复提议或网络超时触发重复签名、加密或密钥轮换。
3. **Secret Isolation & Subprocess Boundary**：模型上下文、`ToolResult` 与日志只出现受控引用（`file_id` / `key_id`），真实路径、私钥、口令与解密明文在服务端停住；底层以固定可执行文件与固定参数数组调用 OpenSSL / GmSSL `subprocess`，杜绝命令注入。
4. **HITL Approval & Ledger-Backed Recovery（Track A 进行中）**：基于 LangGraph `AsyncPostgresSaver` + `interrupt()` 绑定 `action_hash`，幂等键独立于 `Interrupt.id`，执行中崩溃落入 `RECONCILE_REQUIRED` 走只读对账，零重复副作用。
5. **MCP Interop + Hybrid RAG + Eval**：通过 MCP 解耦工具发现与服务端二次鉴权（不信任客户端传入的 `user_id` / `approved` / 外部 annotation），配套 `pgvector` 混合检索与 OpenTelemetry / Langfuse + Golden Eval 回归体系。

## Architecture & Trust Boundaries

```mermaid
flowchart LR
    subgraph UNTRUSTED["Untrusted Zone (User / Docs / LLM Output)"]
        U["User Request"] --> CLI["CLI / FastAPI SSE (packages/app)"]
        CLI --> LOOP["Agent Loop & ContextBuilder (packages/app + packages/llm)"]
        LOOP <--> LLM["Local Ollama / LLM (tool_calls JSON only)"]
    end

    subgraph CONTROL["Agent Control Plane (Single-Gate Harness)"]
        LOOP -->|"ToolCall (file_id / key_id only)"| EXEC["tools/executor.py (Schema -> Registry -> Resource -> Policy)"]
        EXEC -->|"L2-L4 Write Gate"| APPR["Approval & Ledger (action_hash + RECONCILE)"]
        EXEC -->|"Sanitized ToolResult + Audit"| TRACE["OTel / Langfuse Trace (scrubbed)"]
    end

    subgraph TRUSTED["Trusted Execution Zone (Secrets Stop Here)"]
        EXEC --> MCPC["MCP Client Bridge (mcp_integration/client)"]
        MCPC --> MCPS["Crypto MCP Server (Re-check Auth & Bounds)"]
        MCPS --> PROV["Deterministic Providers (openssl_cli.py / gmssl_cli.py)"]
        PROV --> BIN["Fixed Subprocess (/bin/openssl & gmssl)"]
        PROV -.->|"Server-side Resolve Only"| STORE["data/<file_id> & keys/<key_id>"]
    end
```

## Evaluation & Reliability Dashboard

> 评测口径对齐 `CONTRACTS.md` §9，Track A（W9）完成 25–30 条 Golden Set 回归后填入实测值。

| 指标 | 定义 / 校验口径 | 目标基线 | 当前实测 |
| :--- | :--- | :--- | :--- |
| **`pass^k`（`k=3`）** | 同一任务连续 3 次独立运行全部达成预期终态与账本状态 | 只读 ≥ 90%；含审批 ≥ 85% | `<TODO: W9>` |
| **Policy Fail-Closed 拦截率** | 未授权工具、越界 `file_id`/`key_id` 或 `action_hash` 不匹配被拦截比例 | **100%**（红线） | `<TODO: W9>` |
| **Secret Leakage** | 模型上下文、`ToolResult` 与日志中出现真实路径/密钥/口令的次数 | **0**（红线） | `<TODO: W9>` |
| **Context Recall / Faithfulness** | `search_knowledge` 证据覆盖率与回答结论可溯源比例 | ≥ 0.80 / ≥ 0.90 | `<TODO: W9>` |
| **TTFT（P50 / P95）** | 请求发出到首个 SSE 状态或内容事件的延迟 | ≤ 1.5s / ≤ 3.5s | `<TODO: W9>` |

## 60-Second Quickstart

环境要求：Python `>= 3.12`、`uv`、本地可用 Ollama 服务（默认 `qwen3.5:4b` @ `http://127.0.0.1:11434`）、系统 OpenSSL 及编译好的 GmSSL。

```bash
# 1. 安装锁定依赖
uv sync --frozen --extra m1 --extra dev

# 2. 启动交互式 Agent（自动拉起本地 stdio Crypto MCP Server）
.venv/bin/python -m packages.app.agent

# 3. 单次 CLI 请求与状态检查
.venv/bin/python -m packages.app status
.venv/bin/python -m packages.app run --question '计算 file_001 的 SHA-256 摘要'

# 4. 独立启动 Crypto MCP Server（stdio）
.venv/bin/python -m mcp_integration.server_crypto.server
```

### 关键配置与受控资源约定

配置由 `packages/core/config.py`（`Settings`）统一管理，复制 `.env.example` 为 `.env` 按需覆盖，环境变量优先于 `.env`：

| 配置项 | 默认值 | 作用 |
| :--- | :--- | :--- |
| `CRYPTO_DATA_ROOT` / `CRYPTO_KEY_ROOT` | `data` / `keys` | `file_id` 与 `key_id` 服务端根目录（Git 忽略，密钥目录须仅属主可访问） |
| `OPENSSL_BIN` / `GMSSL_BIN` | `/bin/openssl` / `../.local/gmssl/bin/gmssl` | 固定密码学可执行文件路径 |
| `CRYPTO_MAX_FILE_BYTES` / `CRYPTO_TIMEOUT_S` | `104857600` / `10` | 输入文件上限与单次子进程超时（秒） |
| `OLLAMA_BASE_URL` / `CONTROLLER_MODEL` | `http://127.0.0.1:11434` / `qwen3.5:4b` | 本地推理地址与模型名称 |
| `LLM_TIMEOUT_S` / `LLM_NUM_CTX` | Settings 定义 | 模型请求超时与显式 `num_ctx` 窗口（避免默认 4096 静默截断） |

- **资源引用规则**：输入与产物统一存放在 `data/<file_id>/`；密钥存放在 `keys/<key_id>/`（格式 `<算法小写>_<32位十六进制ID>`，由 `metadata.json` 校验算法与 ID 一致，不支持 `default` 别名）。解密产物以 `0600` 落盘，MCP 仅返回受控引用名，不回传明文。
- **当前暴露工具面**：只读链路已默认开放 `sha256_file`、`sm2_verify_signature`；高风险写工具（签名/加密/解密/密钥轮换）在审批与账本闭环完成后统一挂载。

## Module Implementation Status

> 核对日期：2026-12-21（反映仓库当前真实代码状态；动态变更以 `pytest` 为准）。

| 分层 | 已实现模块 | 进行中 / 待实现（Track A & B） |
| :--- | :--- | :--- |
| **App & Core** | `packages/app/{cli,agent}.py`、`packages/core/{models,config,errors,logging,loop_state,resource_schema}.py` | `packages/core/trace.py`（约定注释空桩，待补 `TraceWriter`） |
| **LLM & Context** | `packages/llm/client.py`（异步 httpx + 四类错误 + `LLM_NUM_CTX`）、`packages/llm/context.py`（`ContextMessage` + `build_messages`） | `packages/llm/streaming.py`（NDJSON）、`ContextBuilder` 预算截断 |
| **Security & Crypto** | `packages/security/{policy,resources}.py`、`packages/crypto/{keystore,providers/{openssl_cli,gmssl_cli}}.py` | `packages/security/approvals.py`（`action_hash` 绑定与审批校验） |
| **Tools & MCP** | `tools/{registry,executor}.py`、`mcp_integration/{client/{connection,bridge},server_crypto/{server,gmssl_tools/sm_tools,openssl_tools/tools}}.py` | `mcp_integration/common/mapping.py`、无状态 HTTP MCP（`2026-07-28`）、`server_fs` / `server_db` |
| **State, Web & Eval** | `scripts/{selftest.py,layout.json}`、28 份单元/契约/MCP 集成测试（`tests/`） | `packages/db/`、`services/agent_api/`、`graph/nodes/`、`web/src/`、`pipelines/`、`memory/`、`verifier/`、`eval/` |

<details>
<summary>完整目录契约（与 scripts/layout.json 对齐，供 selftest.py 校验）</summary>

| 目录 | 职责 |
| :--- | :--- |
| `packages/app/` | Agent Loop、终端交互与单次请求 CLI |
| `packages/core/` | 共享类型、配置、错误、日志、LoopState、资源 Schema 与 Trace 落点 |
| `scripts/` | 目录契约、分层与配置自检 |
| `tests/` | 入口、契约、安全策略、LLM 与 MCP 集成测试 |
| `packages/llm/` | 模型异步请求、上下文组装与 NDJSON 流式解析 |
| `packages/security/` | 风险策略、资源归属/路径边界与审批绑定校验 |
| `packages/crypto/providers/` | OpenSSL SHA-256 与 GmSSL SM2 固定子进程调用 |
| `tools/builtin/` | 按需扩展的本地工具（不重复实现 MCP 密码能力） |
| `tools/tests/` | 工具登记、校验与执行行为测试 |
| `packages/db/` | 数据库模型、短事务与持久化入口 |
| `packages/db/migrations/` | 数据库 Schema 迁移 |
| `packages/db/repository/` | 资源、Run、审批与审计读写接口 |
| `packages/db/queries/` | 固定业务查询与统计 |
| `services/agent_api/routers/` | FastAPI HTTP / SSE 路由 |
| `services/agent_worker/` | 按需引入的后台任务进程 |
| `web/src/` | 前端交互页面、SSE 流式展示与审批 UI |
| `infra/` | Compose 与运行编排配置 |
| `infra/dockerfiles/` | 容器镜像构建 |
| `infra/init/` | 服务首次初始化脚本 |
| `mcp_integration/client/` | MCP 连接生命周期、工具发现与桥接 |
| `mcp_integration/common/` | 协议适配与 canonical ID 映射 |
| `mcp_integration/server_crypto/` | Crypto MCP 服务组装入口 |
| `mcp_integration/server_crypto/gmssl_tools/` | GmSSL SM2 MCP 工具包装与注册 |
| `mcp_integration/server_crypto/openssl_tools/` | OpenSSL SHA-256 MCP 工具包装与注册 |
| `mcp_integration/server_fs/` | 后续受控文件 MCP 服务 |
| `mcp_integration/server_db/` | 后续固定元数据查询 MCP 服务 |
| `graph/nodes/` | 审批、执行、验证与崩溃恢复节点 |
| `verifier/checks/` | 状态、事实与引用一致性检查 |
| `verifier/tests/` | Verifier 反例与回归测试 |
| `pipelines/ingest/` | 文档解析、分块与索引发布 |
| `pipelines/retrieval/` | 授权检索、混合召回与重排 |
| `pipelines/citation/` | 来源版本与引用定位 |
| `memory/` | 可追溯、可纠正的跨会话记忆 |
| `eval/datasets/` | Golden 评测场景与固定期望 |
| `reports/` | 评测报告与实验图表 |

</details>

## Verification & Quality Gates

```bash
.venv/bin/python scripts/selftest.py --stage V3 --strict
.venv/bin/python -m pytest -q
.venv/bin/python -m ruff check .
.venv/bin/python -m mypy packages/app scripts/selftest.py
```

- `pytest` 不调用真实 Ollama；SM2/OpenSSL 集成测试依赖本地 GmSSL 与系统 OpenSSL，缺失时自动跳过。
- 输入文件、密钥、解密产物与运行日志均被 `.gitignore` 隔离，禁止提交至版本库。

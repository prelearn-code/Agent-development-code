# AI协作与阶段要求

代码目录、模块职责与运行方式以 [README](README.md) 为准。验收包含本人解释、独立修改、排错与真实证据。

## 0. 当前授权与执行位置

仅操作用户明确指定的仓库。当前最小Demo已迁入主项目对应模块；后续功能直接在这些模块完善。提交、推送和其他仓库修改按用户明确授权执行。

## 1. 本人完成的核心

| 内容 | 位置 | AI边界 |
|---|---|---|
| 手写Agent Loop | packages/app/agent.py | 本人编写，AI仅审查；不能用完整示例/框架替代 |
| Verifier核心与对抗性测试 | verifier/checks、verifier/tests | 本人编写，AI仅审查 |
| 个人决策记录 | 用户选定的学习记录位置 | 本人判断与证据，AI仅审查 |
| 安全判断/状态机 | security/tools/graph | 本人定边界与State，AI审查或按已确定接口填样板 |

薄CLI启动、固定入口加载、序列化与样板测试允许AI协助；必须清楚区分一次入口调用与Loop控制逻辑。不修改/放宽已有正确测试或gold来迎合结果。错误断言修订需依据、人工审查、新数据版本与重跑；安全注入用例由本人设计。

## 2. 沿 01–10 双轨路线增加功能

路线与工时以 `../Agent-development-doc/ROADMAP.md` 为唯一真相源，契约冻结点见 `../Agent-development-doc/CONTRACTS.md`（§7–§10）：

- **Track A（10 周 / 185h 闭环 V1）**：`01→02→03→04→05→09(首版前置)→06→07(无状态 HTTP MCP)→08(最小 pgvector 切片)→10(Eval+Demo)`。
- **Track B（+265h，合计 450h 扩展 V2）**：在 V1 封版后补齐深度 RAG 消融、剩余工具与压测/红队。
- **过渡期映射**：`scripts/selftest.py --stage` 与 `scripts/layout.json` 仍接受 `V0`–`V6` 参数（`01–10` ↔ `V0–V6` 对照见 `../Agent-development-doc/README.md`）；依赖组名 `m1–m4` 不是执行阶段。
- **工具范围**：Track A 必做 7 个（只读 `digest_file`/`inspect_certificate`/`verify_signature`/`search_knowledge` + 高风险写 `sign_file`/`encrypt_file`/`rotate_key`），其余 6 个标 `planned_v2` 移入 Track B。坚持只读先于写、不开放任意 shell/SQL/路径，按当前周切片开放功能，不为后续占位模块提前装全服务。

交付通过以 `ROADMAP.md` 出口证据与 `CONTRACTS.md` 冻结点为准；专项标签须对应实际测试与证据齐全。前端也是目标15：允许AI样板，学习者须理解接口、异步、审批、刷新/断线与安全渲染，并自己改交互与排错。

## 3. 接受与提交前检查

```text
[ ] 检查diff、测试/gold变化与影响范围
[ ] selftest --stage 当前V --strict；pytest真实运行
[ ] 改动文件ruff/type检查；记录已有基线问题，不用新改动扩大重构
[ ] Prompt/模型/工具/检索/流程改变运行受影响的相关回归
[ ] 当前切片正常/失败/权限与真实副作用证据；未跑标未验证
[ ] 本人解释、需求修改/排错；关键待理解项消化
```

普通合同/mock检查与专用Ollama/GPU/frozen评测分开。早期缺正式数据不捏造指标，用审定小case；V6补完整规模。实际越权任一失败阻止交付。模型比较固定环境/数据，阈值用pp并结合样本量/逐case/区间，不能机械套未审定的2pt。

## 4. 工程合同

- 保留packages/core成熟类型；core不导入app/业务/存储，依赖方向见README，自检查普通绝对/相对import。
- ToolResult用Pydantic泛型、容器默认工厂，空结果success=True；预期业务失败结构化，意外异常由execute_tool分类，取消正确传播。
- 模型工具调用仅走execute_tool，资源由可信身份/服务端ID解析；read_only=False保持retry=0。默认Policy不替代真实授权/审批。
- 配置字段变更同步Settings与.env.example；不提交真实.env、材料、解密内容或日志，脱敏使用现有scrub。
- 原生 Ollama 非流式先做，再 NDJSON；前端采用 `CONTRACTS.md §8` 统一 SSE/AG-UI 7 类事件信封 + `seq`/`Last-Event-ID` 游标（Track A W4 `09-WEB` 前置），与模型 NDJSON 解析分开。tool 反馈遵守锁定版本实际报文。
- 项目模块 `mcp_integration`，第三方 SDK 仍 `mcp`；主路径升级无状态 HTTP MCP（`2026-07-28` 路由头 + MRTR `input_required`，见 `CONTRACTS.md §10`），`stdio` 仅作本地调试回退（stdout 协议 / stderr 日志）。Server 复查本地权限与固定审批，不信任模型 `approved` 或 annotation。
- 审批与 Checkpoint 恢复红线（`CONTRACTS.md §7`）：幂等键禁用 `Interrupt.id`（统一用 `sha256(thread_id + node_name + action_hash)`）；`interrupt()` 前禁止非幂等副作用且禁止宽泛 `except Exception` 吞中断；中断态严禁无 `Command(resume=...)` 重放；执行中崩溃落 `RECONCILE_REQUIRED` 只读对账不自动重试。
- secrets/明文不进模型、State、ToolResult或浏览器日志。布局检查不是完整安全证明，动态导入/外部副作用需审查。
- packages/app/cli.py只加载固定packages.app.agent.run并调用一次；Loop保留在packages/app/agent.py。

## 5. 命令与理解记录

```bash
.venv/bin/python scripts/selftest.py --stage V3 --strict  # 过渡期按 V0–V6 映射当前 01–10 阶段
.venv/bin/python -m pytest -q
.venv/bin/python -m ruff check .                          # 基线告警已清零
.venv/bin/python -m mypy packages/app
```

新增业务跑其相关单元/集成/Provider与失败验证；全仓lint/type已知基线缺口如实记录。待理解项为空可以表示已理解，不代表自欺；不断增长要安排消化。本阶段关键协议/安全项不能延期，其余按计划期限补齐。ADR本人写，不能为提交由AI编理由。

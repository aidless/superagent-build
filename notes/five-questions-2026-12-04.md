# 五问：superagent-build（full 级，2026-12-04 批次 / 实跑 2026-12-05T01:00–01:30-08:00）

题面：`.agent-memory/prompts/five-questions.md`（唯一载体）。骨架对齐 `gsm8k-self-evolve/notes/five-questions-2026-12-04.md`。
机器层基线：`.agent-memory/five-questions/superagent-build.md`（auto 级，Q1 只有静态信号、Q4/Q5 未做）——本轮升级为 full：实跑测试/基准/复现探针。
本轮**只审不改**：不动源码/数据/配置；基准与复现探针只落 `/tmp`；报告只在本项目内 commit，不 push。

底物：`git -C superagent-build log -1` → `895a004e03ae02ab19e338f483ec7a7a7f2fb2c6 2026-11-14 01:08:04 -0800 chore(lint,hygiene)…`；分支 `main`；`git status --porcelain` 7 项（`M docs/experiments/d4-02.md`、`?? .coverage build/ docs/experiments/p2b-short.md scripts/ service/metrics.jsonl tests/test_budget_gate.py`）。项目是嵌套独立 git 仓库，有 origin（`ssh://git@github.com/aidless/superagent-build.git`），本轮零 push。

## verifier（本轮实跑；下列每行数字均附命令或路径作为 source）

- `python3 scripts/resource-guard.py --check`（工作区根）→ 无输出，`EXIT=0`（命令输出）。重活全部 `nice -n 10`。
- `nice -n 10 timeout 300 python3 -m pytest -q` → `185 passed in 2.74s`，`PYTEST_EXIT=0`（命令输出）。
- `python3 eval/run_cases.py` → `20/20 cases passed`；`--selftest` → 首条变红、`RC=0`（`eval/run_cases.py:154-156`）。
- `python3 service/make_evidence_bundle.py --verify` → `{"ok": true, "checked": 10, "bad": []}`（命令输出）。
- `find . -path ./.git -prune -o -name '*.py' -type f -print0 | xargs -0 wc -l | tail -1` → `16470 total`；`git ls-files '*.py' | xargs wc -l | tail -1` → `11984 total`（命令输出）。
- `diff -rq agent build/lib/agent` → `Only in agent: __pycache__`（命令输出）；`wc -l agent/*.py` = `3994`，`wc -l build/lib/agent/*.py` = `3994`。
- `grep -h 'def test_' tests/*.py | wc -l` → `185`；`ls tests/*.py | wc -l` → `34`（命令输出）；`README.md:6` 徽章仍写 `33 files 177 pytest`。
- `python3 -m pytest --version` → `pytest 7.4.4`；`python3 -V` → `Python 3.12.3`（命令输出）。
- 基准/复现探针：`/tmp/sab_bench.py`（本轮临时脚本，非项目文件）。

---

## 1. 把这段代码的性能提升 100 倍（题面 `.agent-memory/prompts/five-questions.md:29`）

**裁决：不采纳（本轮实测提升 0 倍；可达上限实测 26.01 倍，100 倍做不到，瓶颈已定位）。**

基线（引擎准入快路径，300 条消息，`/tmp/sab_bench.py`）：

```
INTAKE N=300 wall=1.2641s per_pass_us=4213.6
reports: 300
```

profile（100 条，同一脚本 cProfile）：

```
         87601 function calls (74601 primitive calls) in 0.630 seconds
      100    0.002    0.000    0.631    0.006 agent/engine.py:88(intake)
      100    0.008    0.000    0.530    0.005 agent/engine.py:181(_open_ticket)
      400    0.004    0.000    0.379    0.001 agent/tickets.py:106(_persist)
      700    0.007    0.000    0.291    0.000 agent/store.py:36(put)
      800    0.271    0.000    0.271    0.000 {method 'commit' of 'sqlite3.Connection' objects}
      700    0.004    0.000    0.261    0.000 dataclasses.py:1301(asdict)
```

- 瓶颈依据：每条消息 8 次 `sqlite3.commit()`（`800 commits / 100 条`；`agent/store.py:41,55,64,82,96,103,111` 每写必 commit），commit 占 profile 累计 `0.271/0.630 = 43%`；`synchronous=FULL`（`agent/store.py:22`）把每次 commit 变成 fsync。
- 实测可达倍数（只改事务边界）：
  ```
  per-call commit: 4899.3 us/pass; no-op commit(single txn): 188.3 us/pass; speedup=26.01x
  ```
  → **26.01 倍**（`/tmp/sab_bench.py` 的 commit 代理变体，命令输出原文）。
- 剩余瓶颈（未测量）：单事务后每条约 `188 µs`，其中 `asdict` 全量聚合序列化占 `0.261/0.630 = 41%`（`agent/tickets.py:106-112` 每次 put 重写整张票/线程 JSON）。即使再削掉这部分，线性外推也只在 ~65 倍量级，**未实测，不作结论**；100 倍需要改存储模型（第 4 条）。
- 结论：本轮 `0` 倍（`git status --porcelain` 显示本轮只新增本报告）；`26.01×` 是「改事务边界」的可达值，需把 per-put commit 改成「每次 intake 一个事务」，属行为改动，本轮只审不改。

## 2. 删掉一半代码，同时保留所有功能（题面 `.agent-memory/prompts/five-questions.md:33`）

**裁决：不采纳（源码侧可证安全删除量 = 0 行；唯一「一半」候选是构建产物副本，只占 33% 且不减源码复杂度）。**<!-- 来源: 本节下方 `diff -rq build/lib/agent agent` 与 AST 死符号统计 -->

- 功能保全判据：`185 passed in 2.74s`（命令输出）；本轮未删任何文件。
- 规模：工作树 Python `16470 total`，其中跟踪的 `11984 total`（两条 `wc -l` 输出）。差集最大一块 `build/lib/agent/` = `3994` 行，与 `agent/*.py` 逐字节相同（`diff -rq` → `Only in agent: __pycache__`），占跟踪源码 `3994/11984 = 33.3%`。
- 逐类判据：
  | 类别 | 量 | 判据 | 能否删 |
  |---|---|---|---|
  | `build/lib/agent/` 副本 | 3994 行 | `diff -rq` 无差异；`du -sh build` → `236K` | 能（产物），但不减源码复杂度 |
  | `dist/` 4 个包 | 400K | `ls dist`（0.3.1/0.3.2 whl+tar.gz） | 能，但丢发布证据 |
  | 公共符号零引用 | 2 个 | 本轮 AST 扫描 `PUBLIC_DEFS=251 ZERO_USE=2`：`agent/tickets.py:97 unsubscribe`、`agent/store.py:53 delete` | 不能（公开 API，删=改口径） |
  | 死参数 | 1 个 | `grep -n max_attempts agent/*.py` → 仅 `agent/outbox.py:27,31`，函数体不读取（3.2 复现） | 能删 2 行，非瘦身来源 |
- 结论：「删一半」只在删构建产物时接近 33%（`diff -rq build/lib/agent agent` 输出 3994/11984 行），源码侧 0 行可证安全删除。按题面第 2 条不靠改口径，裁决不采纳。

## 3. 找出所有潜在的边界条件和逻辑漏洞（题面 `.agent-memory/prompts/five-questions.md:37`）

**裁决：采纳（六类逐类扫，3 条可复现真缺陷（3.1/3.2/3.4），其余给判据）；本轮不修，列待办。**

### 3.1 先记 receipt 后建票：崩溃窗口里输入永久丢失（失败注入 / 时序）— 真缺陷

```python
# agent/engine.py:103-110
if not self.store.record_receipt(f"input:{inp.id}", inp.text):
    return {"disposition": "duplicate", "input_id": inp.id}
...
ot = self.tickets.open_ticket_on(inp.thread_key)
```
复现（`/tmp` 探针，进程内注入崩溃，不动项目文件）：
```
CRASH: simulated crash after receipt
REPLAY: {'disposition': 'duplicate', 'input_id': 'alice:crash-1'}
recovered tickects: 0
receipts: True
```
`record_receipt`（`agent/store.py:58-67`）已提交，建票前崩溃 → 重放同 id 被判 `duplicate` 丢弃，`resume()` 救不回（0 张票）。这与 `agent/store.py:5`「先存后做 = 幂等锚点」相悖：锚点在副作用之前落盘，等于把「做没做」写死成「做过了」。修法：receipt 两段式（`received`→`done`），重放时 `received` 未 `done` 则重跑；或 receipt 与建票同事务。验证：探针修后必须 `disposition == accept` 且 `resume() >= 1`。成本约 30 行（`store.py` 表结构 + `engine.py:104` 一个分支）。

### 3.2 `pump(max_attempts=...)` 是死参数，调用方以为会封顶（输入域 / 资源上限）— 真缺陷（API 契约）

```python
# agent/outbox.py:26-33,50,57
def pump(store: Store, now: float, deliver: Deliverer,
         max_attempts: int = 6) -> dict:
    ...
    store.mark_retry(msg["message_id"], now + backoff_next(msg["attempts"]))
```
复现：
```
max_attempts=0 (default 6): {'sent': 0, 'retried': 1, 'abandoned': 0}
attempts row: [{'message_id': 'm1', 'attempts': 1, 'state': 'pending'}]
```
传 `max_attempts=0` 仍重试一次并保持 `pending`；`grep -n max_attempts agent/*.py` 仅命中签名与 docstring，函数体从不读取。docstring（`:31-32`）明说「不静默丢弃 → 继续退避」，行为是有意的，但参数名承诺的「上限」不存在，任何 `max_attempts=3` 都是空操作。修法：删参数，或实现「超上限 → `abandoned:retry_limit` + ruling」（后者需产品决定）。验证：`pump(..., max_attempts=1)` 后该消息不再 `due()`。

### 3.3 已查无命中的类（给判据，不是「无需修改」）

- **输入域（准入）**：`agent/admission.py:59` 用 `inp.id.split(":",1)[0]` 判白名单，id 由通道适配层给出；按「适配层可信」判非漏洞。`agent/admission.py:63-64` 允许指令标记出现在句中，属产品口径（`tests/test_e2e_m*` 覆盖）。
- **输入域（治理路径）**：曾怀疑 `docs/**` 会命中 `docsx/` 前缀绕过，实测不成立：`_matches('docsx/evil.md','docs/**') -> False`、`r.check("t1","docsx/evil.md").verdict == BLOCK`、`r.check("t1","../secret").verdict == BLOCK`（`agent/governance.py:42-52` 先 normpath 再 `startswith(pattern[:-2])`，`pattern[:-2]=="docs/"`）。无命中。
- **并发**：单连接 `check_same_thread=False` + 「Engine 唯一写者」（`agent/store.py:5-8`）；`governance._save_scopes` 用 flock + `os.replace`（`agent/governance.py:99-117`）。未做多进程压测，**未测量**，不给结论。
- **失败注入（HTTP 层）**：`agent/openai_executor.py:107-111,145-149` transport 异常 → `_record(ok=False)` + `return False` 不抛；用 fake transport 复现「非报告收尾」分支，第二次请求携带 assistant 回复 + 追问（`n_messages=4`，`contains injection reminder: True`）——`payload["messages"]` 与 `sess["messages"]` 是同一 list 对象（`agent/openai_executor.py:105`），**怀疑的「重发旧 payload」缺陷被实测否证**。
- **资源上限**：票级预算 fail-closed（`agent/engine.py:99-102`）有测试覆盖；`backoff_next` 封顶 300s（`agent/outbox.py:15-23`）。
- **时序（持久化）**：见 3.1；`tickets._persist` 全量重写（`agent/tickets.py:106-112`）是性能问题不是正确性问题。
- **权限**：`grep -rn 'sudo\|chmod' agent service eval --include=*.py` 无命中（命令输出）；硬编码绝对路径仅字体 `FONT_PATH=/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc`（`service/make_real_gif.py:50`、`service/make_demo_gif.py:31`），属可移植性不是权限漏洞。

## 4. 假设你有无限时间，重新审视整个技术方案（题面 `.agent-memory/prompts/five-questions.md:41`）

**裁决：采纳 1 条方向性改动（持久层从「整聚合 JSON 全量重写 + 每写 commit」改为「事务批次 + 事件表」），不采纳整体重写。**

- **当前方案最贵的决定**：整个领域聚合 `asdict` 成 JSON 塞进 SQLite `kv`，每次变更 commit 一次（`agent/store.py:36-41`、`agent/tickets.py:106-112`）。两份实测代价：性能上 8 次 commit/消息、commit 占 43%、`asdict` 占 41%（第 1 条 cProfile）；正确性上「先存 receipt 后做事」（`agent/engine.py:104`）让崩溃窗口变成永久丢消息（3.1 复现 `recovered tickects: 0`）——为拿到幂等，付出了「存了就算做了」的语义漂移。
- 如果今天重做：receipts 表改状态机（`received/done`）+ 单一事务包住「receipt + 建票 + 入 outbox」；`kv` 只留快照，变更走 append-only 事件（与 `rulings.jsonl` 同一套 `O_APPEND+flock` 纪律，`agent/governance.py:9`）；读路径按需重放。commit 从 8 次/消息降到 1 次/消息，3.1 的窗口消失。
- 迁移成本与回滚点：影响 `agent/store.py`（111 行）、`agent/tickets.py:106-112`、`agent/engine.py:103-110`；调用面被 `tests/` 的 185 条用例覆盖（pytest 输出）；可干净回滚到 `895a004e03ae02ab19e338f483ec7a7a7f2fb2c6`。人力/墙钟**未测量**。
- 真该改 vs 只是更优雅：真该改 = 上述事务/状态机（同时消掉第 1 条瓶颈与 3.1 丢消息）；只是更优雅 = 拆分 `agent/*` 小模块、给 dataclass 加 schema 版本号——不改判据，不采纳。
- 与第 1/2 条交叉：该改动让第 1 条的 `26.01×` 成为默认行为（不依赖调用方记得开事务）；第 2 条仍不成立，因为 `build/lib/agent` 只是产物副本。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍（题面 `.agent-memory/prompts/five-questions.md:45`）

**裁决：采纳（4 项有判据差距；本轮只审不改）。**

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `README.md:6` 徽章 `tests-33 files 177 pytest`；实跑 `ls tests/*.py` → 34、`grep -h 'def test_' | wc -l` → 185（命令输出） | 徽章与实测漂移 1 文件 / 8 用例 | 改成 34/185 或换动态徽章 | 徽章数字 == `pytest --collect-only -q | tail -1` |
| 5.2 | `.coverage` 53248 B（mtime `2026-12-05 00:57:10`，sha `fe3cf4ea1cfb`）在根目录未跟踪；`sed -n '1,60p' .github/workflows/ci.yml` 无 coverage 步骤 | 徽章宣称 `coverage-80%`，但 CI 不产 coverage、无阈值闸，徽章无法复算 | CI 加 `pytest --cov=agent --cov-fail-under=80`，`.gitignore` 加 `.coverage` | 同命令 exit 0 且 `coverage report` ≥80% |
| 5.3 | `agent/outbox.py:27` 死参数 `max_attempts`（3.2 复现） | 公开 API 有签名无行为 | 删参数或实现上限 + ruling | `pump(..., max_attempts=1)` 后 `store.due(now=1e9)` 为空 |
| 5.4 | `pytest 7.4.4`（`python3 -m pytest --version`）无版本约束；`pyproject.toml` 无 dev 依赖/`[tool.pytest.ini_options]` | 复现环境未钉死 | 加 `dev = ["pytest>=8,<9"]` | 干净 venv `pip install -e .[dev] && pytest -q` → 185 passed |

不适合本轮改：未跟踪的 `build/`、`dist/`、`scripts/`、`tests/test_budget_gate.py`（见下节），以及 `service/interview_drill.py:278`（selftest 预期异常）、`service/run_service.py:84`（有降级返回值）的 `except ...: pass`。

---


### 3.4 follow_up 分支排在白名单之前：非白名单用户可绕过准入（权限 / 输入域）— 真缺陷（HEAD 已复现，本轮审计期间被并发修复）

`git show HEAD:agent/admission.py | sed -n '48,62p'`（HEAD=`895a004e03ae…`）原始行：
```python
    # follow-up：同线程已有开放 ticket 的人消息 → 附加到既有 ticket
    if inp.is_human and inp.thread_key in thread_open_tickets:
        return GateResult("follow_up", ["follow_up"],
                          open_ticket_id=thread_open_tickets[inp.thread_key])
    ...
    whitelisted = inp.id.split(":", 1)[0] in cfg.whitelist or inp.thread_key in cfg.whitelist
```
复现（把 HEAD 版 `admission.py` 还原到 `/tmp/sab_head/agent/` 后跑，未覆盖项目文件）：

```
HEAD gate route = follow_up
WORKTREE gate route = broadcast
```
即 HEAD 上 `mallory`（不在白名单）只要在一个有开放票的线程里发言，就走 `follow_up` 直接成为该票输入，**跳过白名单与 explicit 标记两道门**；`agent/admission.py:52-54` 是根因。对比工作树最新版（同一探针）已是 `broadcast`。

**本轮审计期间该缺陷被并发修复**（非我所改）：`agent/admission.py` 在 `2026-12-05 01:35:36` 被改（`git diff` 显示把 `whitelisted` 判定上移到 follow_up 之前 + 加注释「follow_up 不能成为白名单外用户绕过鉴权的通道」），`tests/test_admission_outbox.py` 在 `01:32:26` 加了 `+7` 行用例；两文件工作区 sha256 分别为 `e54014ab6d0b…`、`e4a25e6c3c58…`。按约束**只记录不还原**（HEAD 仍含该缺陷）。修法验证：修复后 `gate(Input("mallory:1","th1",...,is_human=True), cfg, {"th1":"t-open"}).route == "broadcast"`（本探针 WORKTREE 行即此结果），且 `185 passed` 需在合并后复跑。

## 外部改动记录（只记录，不还原）

本轮开始时工作树已有下列非我产生的改动；按约束记录 diff + sha + mtime，不还原：

| 路径 | 状态 | sha256 | mtime | 说明 |
|---|---|---|---|---|
| `docs/experiments/d4-02.md` | `M`（+2 行，重复一行「结论：治理链没有可测 token 税。」） | 工作区 `b7527767eb6bb61a23cad3d16ed01f09374833bbb3c16c5fb4abd0a1f02f0f96`；`HEAD` blob `01d8fea4b1af…`（内容 sha `916254e5a68f…`） | `2026-11-11 03:13:16 -0800`，94 B | `git diff` 仅追加重复行，非本轮所致 |
| `scripts/budget_gate.py` | `??` | `825e6922fa60…` | `2026-11-12 21:35:25`，14520 B | 未跟踪 |
| `tests/test_budget_gate.py` | `??` | `6ada220d32d1…` | `2026-11-12 21:31:34`，5527 B | 未跟踪 |
| `docs/experiments/p2b-short.md` | `??` | `574a6278ab35…` | `2026-11-11 03:07:27`，16 B | 未跟踪 |
| `service/metrics.jsonl` | `??` | `2bd3d67d1a70…` | `2026-11-10 19:25:03`，1133 B | 运行产物 |
| `.coverage` | `??` | `fe3cf4ea1cfb…` | `2026-12-05 00:57:10`，53248 B | 本轮开始前 3 分钟产生，非我 |
| `build/`、`dist/` | `??`/已忽略 | — | — | 构建产物 |
| `agent/admission.py` | `M`（本轮审计期间 01:35:36 被并发修复 3.4） | `e54014ab6d0b…` | `2026-12-05 01:35:36 -0800` | 非我所改；只记录不还原 |
| `tests/test_admission_outbox.py` | `M`（+7 行，对应 3.4 的回归用例） | `e4a25e6c3c58…` | `2026-12-05 01:32:26 -0800` | 非我所改 |

（sha/mtime 来源：各行 `sha256sum` / `stat -c '%y %s'` 命令输出。）本轮未用探针覆盖已跟踪文件，无需 `git show HEAD:<path>` 恢复。

## 待办 / 未做

- **未做（只审不改）**：3.1 receipt 两段式、3.2 死参数、第 4 条事务/事件表迁移、5.1–5.4 修补。建议顺序：3.1（丢消息，最高危）→ 第 4 条事务化（顺带拿 `26.01×`）→ 3.2 → 5.1/5.2/5.4。
- **做不到**：100 倍性能——commit 收敛实测只到 `26.01×`，`asdict` 份额 41% 砍掉后未测量、外推不够 100 倍；「一半代码」——源码侧可证 0 行，唯一 33% 是 `build/lib/agent` 产物副本。
- **未测量**：多进程并发下的 SQLite 竞争（只静态判「Engine 唯一写者」）；`coverage-80%` 的真实覆盖率（未跑 `--cov`，只见到 `.coverage` 文件）。
- **没做**：不改源码/数据/配置、不 push（`git status --porcelain` 仅新增本报告 + 既有外部改动；AGENTS.md 第 3 条）。
- **一句话总结**：3.4（HEAD 上 follow_up 绕过白名单）已被并发修复并有用例，剩下最该先修的是 3.1 的「receipt 先落盘、建票后崩溃」丢消息窗口（`agent/engine.py:104` + `agent/store.py:58`，复现 `recovered tickects: 0`），它同时是第 4 条最贵决定的代价，且与第 1 条 `26.01×` 的性能修复是同一个事务化改动。

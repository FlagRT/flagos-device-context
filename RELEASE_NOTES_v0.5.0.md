# 统一运行时组件 v0.5.0 · 发布说明

> **版本**：v0.5.0（**增量版**）｜ **发布**：2026-12-22 ｜ **维护**：device-context（子方向 1）
> **分发单元**：`flagos-device-context`（本仓）—— 可 `pip install` 的 `runtime` 包
> **版本载体**：**以 GitHub Release 为准**（`runtime-v0.5.0`）；git tag 仅作提交指针，**发布状态不看 tag 列表**
> **双版本轴**：组件版本 **v0.5.0**（`runtime.__component_version__`）· 接口版本 **仍记 v0.1（原型期）**（`runtime.__version__`）
> **接口面**：统一面出口 **46 → 47**（新增 1：`HANDLE_EXT_KEYS`；移除 0）；`allocate()` 新增 2 个仅关键字可选参数（默认值 = 历史行为）

---

## 1. 本版一句话

**相对 v0.4.0 的增量版**：交付第 5 家后端骨架（壁仞 BR_0，离线 + 真机设备上下文判据已过，训推两腿挂起）、
联合冻结接口的句柄扩展键两字段、寒武纪 MLU590 真机复测后的能力声明落地，
并修复安装版冒烟入口因 `sys.path` 前插被同目录旧版 `dataclasses` 遮蔽的问题（平头哥推理验收反馈）。

**四个看点**：

- 第五家后端 `biren`（离线 83/0/1 · 真机 smoke 46/0 · conformance 13+6 · 多流探针 8/8 · 集合通信后端名 `sccl`）；
- 句柄扩展键 `HANDLE_EXT_KEYS = ("usage_label", "owning_stream")`：`allocate()` 扩签名 + 值域校验、统一层纯透传；
- MLU590 三键声明（`memory_alloc` / `memory_alloc_stat` / `record_stream`）+ 两键确认不具备；
- 安装版入口修复：不再把安装目录插到 `sys.path` 最前（另 6 个入口 `insert(0)`→`append`）。

---

## 2. 相对 v0.4.0 的增量

### 2.1 第五家后端：壁仞 BR_0（`biren`）

| 项 | 读数 |
|---|---|
| 路线 | A＝厂商官方插件（`torch_br` + supa；`name=biren` / `device_type=supa`） |
| 离线契约自检（无设备） | **83 通过 / 0 失败 / 1 跳过**（跳过 = stub 能力边界） |
| 真机 smoke | **46 / 0**（2026-11-11） |
| conformance | 设备上下文与多流 **13/13** · 推理 **6/6**（各 `rc=0`） |
| 多流探针 | `STREAM_SEMANTICS_PASS` **8/8**；16 项基线逐项对照：12 通过 / 1 不具备有效优先级 / 1 不适用 / 2 未做 |
| 流优先级 | **三键不声明**（`Stream(priority=N)` 回读恒 0、`priority_range()` 抛内部断言） |
| 集合通信后端名 | **`sccl`**（SCCL 10.8.0；2-rank all_reduce 值精确匹配；错名报错无回落） |
| 未做（挂起） | 训练腿 / 推理腿 / 服务化 / 错误恢复闭环 / 职责响应审计 78 项 |

⚠️ **口径**：2026-12-21 用户口径「壁仞年底不要求接入」⇒ 本实例**挂起、不再排期**；
v0.5.0 按已完成范围交付（`biren` 后端已注册进 registry），未做项**未验证**，不得当作已接入。

### 2.2 句柄扩展键：`HANDLE_EXT_KEYS` 两字段（联合冻结 §八）

```python
HANDLE_EXT_KEYS = ("usage_label", "owning_stream")   # 不并入 MEMORY_HANDLE_KEYS
def allocate(size_bytes: int, ordinal: int = 0, *,
             usage_label: int = 0, owning_stream: int = 0) -> dict: ...
```

- 类型/值域校验：`usage_label ∈ [0, 127]`、`owning_stream ∈ {-1} ∪ [0, +∞)`；越界/类型错报错（负向已验）。
- 统一层**纯透传**（不作标签语义解释）；缺省 0=未声明，不改 `allocate(size, ordinal)` 老调用行为。
- 探针：`HANDLE_EXT_PROBE_PASS 5/5`（910C、P800 12-21 真机读数一致；12-16 起多后端本地离线探针 5/5）。
- 登记文件：`dev/device-context/docs/HANDLE_FIELDS_ENUM_REGISTRY_20261110.yaml` v2（id 0..5 不改）。

### 2.3 寒武纪 MLU590：能力声明落地（真机复测）

| 能力键 | 声明 | 真机依据 |
|---|---|---|
| `memory_alloc` | ✅ 具备 | `torch.mlu.caching_allocator_alloc(size, device=ordinal)` + `caching_allocator_delete`（该栈**无** `caching_allocator_free`） |
| `memory_alloc_stat` | ✅ 具备 | `memory_stats()["allocated_mb"]` 与 `memory_allocated(ordinal)` 一致 |
| `record_stream` | ✅ 具备 | 原生路径；`degradations` 0→0 |
| `context_lifecycle` | ❌ 确认不具备 | `cnrt.h` 无上下文函数、`libcnrt.so` 177 符号零命中、`torch.mlu` 仅 `StreamContext`/`MemPoolContext` |
| `context_query` | ❌ 确认不具备 | 同上；`context_query()` 6 键 `queryable=False` |

- 新增 `known_issues`：`MLU-NO-CONTEXT-API`；`MLU-IPC-FORK-MEMPOOL-LIMITS`（三条使用约束转记：IPC 仅裸驱动分配 / 禁 fork 须 exec / 自建 mempool 静默崩溃；来源 memory 11-10 取证，本层未复测）。
- 真机：离线 **113/0/0** · 12 段 `rc=0` 全 PASS（含审计 68/0/10）。

### 2.4 安装版入口：冒烟 `sys.path` 前插修复（平头哥推理验收反馈）

- 现象：安装目录同放旧版第三方 `dataclasses 0.6`，旧 `runtime/smoke_runtime.py:22` 的 `sys.path.insert(0, parents[1])` 把安装根顶到最前 ⇒ `runtime/api/errors.py:14` 的 `from dataclasses import …` 命中旧包 ⇒ 进入用例前报 `typing._ClassVar`。
- 修复：`smoke_runtime.py` 安装态改**包内相对导入**（不碰 `sys.path`）；仅脚本直跑时 `sys.path.append(父目录)` + `__package__="runtime"`（源码调用兼容）；另 6 入口（`conformance/runner.py` · `demos/demo_unified.py` · `proto/proto_*.py` ×4）包根 `insert(0)` 全改 `append`。
- 保留未动 8 处（5 backend + `base.py:890` 对 `runtime/conformance` 目录的 `insert(0)`）：非入口、目录内无标准库同名模块、扁平导入须共享同一状态机单例。
- A/B（本地模拟含旧 `dataclasses.py` 的安装目录）：v0.4.0 wheel 原样 ❌ `ImportError: cannot import name '_ClassVar' from 'typing'`（rc=1）→ v0.5.0 修复后 ✅ **28 通过 / 0 失败**（rc=0）。
- 源码 4 种调用（两仓 × 脚本 / `-m`）均 28/0；`ROOT_RESOLUTION_PASS`；`model_path_parity_check` 23/0/0。
- ⚠️ 边界：仍不要在**安装目录里**把它当 CWD 跑 `python3 -m runtime.smoke_runtime`（Python 自身把 CWD 放进 `sys.path[0]`，与入口逻辑无关）；用普通目录 `-m`，或 `python3 <安装目录>/runtime/smoke_runtime.py`。

---

## 3. 验证摘要（本版窗口）

> ✅ = 本版窗口实测；— = 未在本版窗口重跑（沿用最近归档，不代表无变化）。

| 判据 | 910C | P800 | MLU590 | PPU | 壁仞 BR_0 |
|---|---|---|---|---|---|
| 离线契约自检（无设备） | ✅ 92/0/2 | ✅ 114/0/1 | ✅ 113/0/0 | ✅ 118/0/1 | ✅ 83/0/1 |
| 真机 smoke | ✅ 52/0 | — | — | — | ✅ 46/0（11-11） |
| conformance 13 + 推理 6 | — | — | — | — | ✅ PASS ×2（11-11） |
| 契约不变式 I1–I4 | ✅ 4/4 rc=0 | ✅ 4/4 rc=0 | ✅ rc=0 | — | — |
| 职责响应审计（78 项） | ✅ 73/0/5 | ✅ 68/0/10 | ✅ 68/0/10 | — | ⛔ 未做 |
| 扩展键探针 | ✅ 5/5 | ✅ 5/5 | — | — | — |
| s09 服务化（一行补丁 A/B） | — | — | — | ✅ A FAIL / B PASS 10/10 | — |

- v0.5.0 制品（本机 py3.11 构建、py3.13 干净 venv 装入）：`import runtime` OK、`__component_version__=0.5.0`、`__all__` **47 出口**；安装版冒烟 **28/0 rc=0**；wheel 解包 + 同目录旧 `dataclasses.py` 场景冒烟 **28/0 rc=0**。
- 证据（协作仓）：`dev/device-context/probes/smoke_entry_import_fix_20261222_out/`、`910C/probes/rerun_20261221_out/`、`P800/probes/rerun_20261221_out/`、`MLU590/probes/capability_recheck_20261216_out/`、`BR0/probes/`。

---

## 4. 已知限制（三态）

| 项 | 本版状态 |
|---|---|
| 壁仞 BR_0 训推两腿 / 服务化 / 错误闭环 / 审计 | **未在该版测过**（挂起；仅离线 + 设备上下文与多流判据） |
| 安装版入口修复未在 PPU 真机复跑 | **未在该版测过**：12-22 A/B 为 macOS + Python 3.13 本地模拟；建议在 PPU 验收机换 v0.5.0 wheel 后复跑一次冒烟 |
| 910C 现行镜像（train v4 / infer v2）固化 0.4.0 wheel | **仍含旧入口逻辑**：需镜像内升到 v0.5.0 才带本修复；本轮未改镜像（归总组基座） |
| 仓库收口 Phase 2（删协作仓 `prototype/runtime/` 副本） | **未做**：待 910C 实例复测（T2/T3/T6，受 v4/v2 镜像分发阻塞）后执行 |
| 平台侧 weakref 退出期 UAF | **仍命中**（PPU）；910C 已由 `torch_npu 2.10.0.post7` 修复；本层已自保，不影响验收 |
| 910C 流优先级 | **仍命中**：插件绑定缺失 ⇒ 如实不声明 |

---

## 5. 升级注意

1. 导入路径不变：`import runtime`；`pip install --upgrade` 到 0.5.0 即可。
2. `allocate(size, ordinal)` 老调用不传新关键字时行为逐字不变；新关键字仅扩展键透传，使用方需自己消费 `HANDLE_EXT_KEYS`。
3. `runtime.__all__` 46 → 47：新增 `HANDLE_EXT_KEYS`（`from runtime import HANDLE_EXT_KEYS` 可用）。
4. 冒烟/源码入口：推荐 `python3 -m runtime.smoke_runtime` 或 `python3 <安装目录>/runtime/smoke_runtime.py`；勿以安装目录为 CWD 跑 `-m`。
5. 证据不在本仓：验收证据在协作仓各实例 `probes/`。

---

## 6. 附件

| 文件 | 说明 |
|---|---|
| `flagos_device_context-0.5.0-py3-none-any.whl` | 可 `pip install` 的 wheel（纯 Python，无编译扩展） |
| `flagos_device_context-0.5.0.tar.gz` | 源码包（与 wheel 同源，便于离线审阅） |

### 6.1 SHA-256（校验锚，2026-12-22）

```text
ef24fd3558bef42a9d1ffd867d28d62d6d557e5193acbd0b8d977e482105a835  flagos_device_context-0.5.0-py3-none-any.whl
490cc70dc2b7e4d6a7ddc280f8e24dddba31cb96c5eb328f748c588667447be9  flagos_device_context-0.5.0.tar.gz
```

- 复算方式：`shasum -a 256 <文件>`；2026-12-22 发布后核对：GitHub 附件 `digest`（服务端 SHA-256）与本地两值逐字一致；wheel 经 Release URL `pip download` 复算一致并可安装（0.5.0 / 47 出口）；sdist 的 Release URL 直连因本机代理 502 / release-assets 出口超时未下载（资产大小 186069 B 与本地一致）。

## 7. 版本载体说明

- 发布状态**只看本 Release**；git tag `runtime-v0.5.0` 仅作提交指针；
- 本仓 `main` 是唯一协作线（kind: direction）；
- 上一版 `runtime-v0.4.0` 的 Release 保留不删。

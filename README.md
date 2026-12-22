# flagos-device-context

> **FlagOS 设备上下文与多流 Stream 的统一运行时原型** —— 上承算子层/编译层与模型转换器，下接多机多卡的分布式训练与推理。
> 一句话价值：**新增一家芯片 = 实现一个 backend + 跑通 conformance**，上层代码只改 `use()` 一行。

| 项 | 值 |
|---|---|
| 分包名 / 导入名 | `flagos-device-context` / **`runtime`**（导入路径与既有用法一致，搬迁不改） |
| 组件版本（发布轴） | 最新发布 **v0.5.0**（`runtime-v0.5.0`，2026-12-22） |
| 接口版本（兼容轴） | **v0.1 · 原型期**（`runtime.__version__`）—— 两轴**有意不对齐** |
| 当前支持实例 | **5 家**：昇腾 910C · 昆仑芯 P800 · 寒武纪 MLU590 · 平头哥 PPU · **壁仞 BR_0**（`biren`：离线 83/0/1 + 真机 conformance 13+6；训推两腿/服务化/审计未做，真机接入已挂起） |
| 状态看板（正文与证据） | 协作仓 `dev/device-context/README.md` · `STATUS.md` |

> 📦 **v0.5.0 增量（2026-12-22 发布，相对 v0.4.0；完整说明见 [`RELEASE_NOTES_v0.5.0.md`](RELEASE_NOTES_v0.5.0.md)）**：① 第 5 家后端 **壁仞 BR_0**（`biren`，`torch_br` + supa，路线 A 官方插件；离线契约自检 **83/0/1**，真机 smoke 46/0、conformance 13+6、多流探针 8/8、集合通信后端名 `sccl`；训推两腿/服务化/错误闭环/审计未做，2026-12-21 起按用户口径挂起、不再排期）；② 句柄扩展键 **`HANDLE_EXT_KEYS = ("usage_label", "owning_stream")`**（**不并入** `MEMORY_HANDLE_KEYS`）：`allocate(size_bytes, ordinal=0, *, usage_label=0, owning_stream=0)` 扩签名 + 类型/值域校验（`usage_label∈[0,127]`、`owning_stream∈{-1}∪[0,+∞)`），统一层**纯透传不解释语义**；③ 注册表接入 `biren`；④ 寒武纪 MLU590 真机复测后声明 `memory_alloc` / `memory_alloc_stat` / `record_stream` 三键（`context_lifecycle` / `context_query` 确认不具备）；⑤ **安装版冒烟入口 `sys.path` 前插修复（2026-12-22，平头哥推理验收反馈）**：`runtime/smoke_runtime.py` 删掉 `sys.path.insert(0, parents[1])`（安装目录被顶到最前后，同目录旧版 `dataclasses 0.6` 遮蔽标准库，冒烟在进入用例前报 `typing._ClassVar`）⇒ 安装态改**包内相对导入**（不碰 `sys.path`），源码树脚本态仅 `append` 父目录 + `__package__="runtime"`；另 6 个入口（`conformance/runner.py` · `demos/demo_unified.py` · `proto/proto_*.py` ×4）的包根 `insert(0)` 同步改 `append`；源码调用兼容（脚本 / `-m` 两仓 4 种调用均 28 通过 / 0 失败）。`pip install` 现装到的即 v0.5.0；**v0.4.0 wheel 仍含旧入口逻辑**（旧版仍可按原 Release URL 安装）。⚠️ 仓库收口（Phase 2：删协作仓 `prototype/runtime/` 副本、README 只推 pip）**未随本版执行**（待 910C 实例复测 T2/T3/T6 后），协作仓副本暂留 —— 在此之前改 runtime 包仍须两处同步提交。

---

## 1. 这是什么 / 不是什么

**是**：一层**很薄的设备执行上下文抽象** —— 设备/上下文生命周期、Stream 与 Event、内存句柄、错误码翻译、状态恢复。
它把「N 家芯片适配成本」从上层收走，同时**保留可移植性**。

**不是**：「让各厂商行为一致」。各家能力本来不同（有的能设流优先级、有的只暴露单档），
本层做的是**让分歧显式且可消费**：能声明的必须能回读、没声明的**如实跳过**、绝不静默降级成某个"看起来能用"的默认值。

> 对外口径请统一说 **cross-vendor（跨厂商）**，不用 heterogeneous。

---

## 2. 安装

### 2.1 从 Release 装 wheel（推荐）

```bash
# 取最新发布页里的 wheel 名（形如 flagos_device_context-0.5.0-py3-none-any.whl）
pip install https://github.com/FlagRT/flagos-device-context/releases/download/runtime-v0.5.0/flagos_device_context-0.5.0-py3-none-any.whl
```

只装核心包时**不需要 torch**（`import runtime` 纯标准库）；要跑设备侧动作再装：

```bash
pip install "flagos-device-context[torch]"
```

### 2.2 从源码（开发者）

```bash
git clone git@github.com:FlagRT/flagos-device-context.git
cd flagos-device-context
pip install -e .
```

### 2.3 过渡期兼容：`sys.path` 老用法仍可用（待收口）

v0.4.0 之前大家的用法是「clone 协作仓 → `sys.path` 指到 `dev/device-context/prototype/`」。
该形态在 v0.5.0 **仍可用**（协作仓里保留同一份包内容）；**v0.5.0 起 README 只推 pip**，
协作仓副本的删除（Phase 2 收口）待 910C 实例复测（T2/T3/T6）后执行；在此之前改 runtime 包须两仓同步提交。

---

## 3. 快速开始

```python
import runtime

runtime.use("ascend")            # 或 "kunlun" / "cambricon" / "ppu" / "biren"
runtime.set_device(0)

s = runtime.create_stream()                    # 统一 Stream
e = runtime.create_event(enable_timing=True)   # 可计时事件（elapsed_time 的前置条件）
print(runtime.stream_priority_range())         # 未声明能力的后端会明确告诉你「不支持」

err = runtime.translate_error(exc, location="op:matmul")   # 厂商错误 → 统一分级
r = runtime.recover_device(0, mode="real")                 # 恢复设备，返回结构化结果
print(r["recovered"], r["detail"])
```

五家的**能力差异**建议这样消费（不要假设一致）：

```python
rng = runtime.stream_priority_range()      # None = 该后端不声明；[n, n] = 声明但单档（无区分）
if rng and rng[0] != rng[1]:
    use_priority_scheduling()
```

---

## 4. 目录结构

```
runtime/
  __init__.py        统一面（47 个出口）· 双版本号
  api/               errors / stream / memory / context 等纯接口层
  backends/          ascend · kunlun · cambricon · ppu · biren（每家一个目录；都用厂商官方 torch 插件）
  conformance/       conformance 用例与 runner（契约不变式 I1–I4 也在这里）
  proto/             两条腿（训练/推理）与模型路径解析（两腿共用同一实现）
  demos/             最小可跑示例
  smoke_runtime.py   真机 smoke（单入口）
```

---

## 5. 版本两层分工（别在错的地方找版本）

| 问题 | 看哪里 |
|---|---|
| 我装的是哪次发布？ | **GitHub Release** + `runtime.__component_version__` |
| 接口能不能兼容？ | `runtime.__version__`（接口版本） |
| 某个运行环境验收用的是哪个提交？ | 协作仓里该环境的 `env.baseline.yaml` 的 `mounted_repos`（**不在 clone_all 里**） |
| 证据与最新结论？ | 协作仓 `dev/device-context/STATUS.md`（本仓只放交付物，不放证据） |

> 本仓**不存**验收证据：各芯片的 `probes/` 证据、看板与状态都在协作仓。
> 这是《组内公告-自建仓规范与双版本机制-20261023》里「交付物正文在独立仓、dev-1.0 只放指针」的落地。

---

## 6. 已知限制（按版本分述，三态必写）

细节见协作仓 `dev/device-context/STATUS.md` 与各芯片报告的「分版表态」节。摘要：

- **平台侧缺陷**（非本层）：PyTorch 2.8+ 的「父类支持 weakref、后端子类 `tp_dealloc` 未链式清理」导致退出期 SIGSEGV，
  在 PPU 与 910C（`torch_npu 2.10.0`）上命中；910C 已由 `torch_npu 2.10.0.post7` 修好，PPU 仍待厂商修。
  **本层已不依赖弱引用语义**，验收不受影响。
- **未声明能力的后端**（如流优先级单档/不声明）：本层如实跳过，**不伪造**，也不据此做调度决策。
- **MLU590 / PPU 的 gmu 与并发上限**已实测；其余后端按分芯片默认值，未实测的会在日志显式告警。

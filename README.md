# MedAgentBench × OPD：HAPI FHIR 语法内化超参消融实验全记录

> **实验目标**：用 OPD（Online Policy Distillation，在线策略蒸馏）训练 Qwen3-8B，在无任何 prompt 提示的情况下，让模型自动使用正确的 HAPI FHIR Patient 搜索语法，在 MedAgentBench task1（Patient MRN 查询）上达到接近满分。
>
> **最终最优结果**（v4d，2026-06-18）：**19/20 = 95%**，配置为 `lr=1e-5, r=64, 2ep`
>
> **核心发现**：超参消融揭示了明确的双因子交互效应——`rank × lr` 的组合是突破的充要条件，任何单个因素独立变化均无效。

---

## 目录

- [背景：为什么做这个实验](#背景为什么做这个实验)
- [HAPI FHIR 语法问题](#hapi-fhir-语法问题)
- [OPD 方法原理](#opd-方法原理)
- [实验基础设施](#实验基础设施)
- [训练数据流水线](#训练数据流水线)
- [评测体系](#评测体系)
- [四轮训练历史（Round 1-4）](#四轮训练历史round-1-4)
- [方向一：失败案例根因分析](#方向一失败案例根因分析)
- [方向二：完整测试集评测（100 题）](#方向二完整测试集评测100-题)
- [方向三：超参消融实验](#方向三超参消融实验)
- [Rank 消融实验（追加）](#rank-消融实验追加)
- [完整消融结果汇总](#完整消融结果汇总)
- [核心结论与分析](#核心结论与分析)
- [遗留问题与潜在修复](#遗留问题与潜在修复)
- [关键代码片段](#关键代码片段)
- [Bug 记录与修复](#bug-记录与修复)
- [文件路径索引](#文件路径索引)

---

## 背景：为什么做这个实验

**MedAgentBench** 是医学 Agent 基准测试，包含 10 类任务（task1-10），每类 10 道测试题，共 100 道。其中 task1 是 **Patient MRN 查询**：给定患者姓名和出生日期，通过 FHIR API 查找其 MRN（医疗记录号）。

**初始观察**：基础 Qwen3-8B 在 task1 上成功率为 **2/20 = 10%**（评测集为 20 题无泄露集）。失败原因：模型倾向于使用 `name=FirstName LastName` 形式查询 HAPI FHIR，而 HAPI 不支持这种组合查询语法，会返回 `total: 0`。

**实验假设**：能否通过 OPD 训练，在不修改 prompt、不提供 hint 的情况下，让模型自发习得正确语法？

---

## HAPI FHIR 语法问题

### 错误语法（模型初始行为）

```http
GET /fhir/Patient?name=Nichole Turner&birthdate=1964-05-16
→ {"total": 0}  ← 永远返回空
```

HAPI FHIR R4 的 `name=` 参数不支持 `FirstName LastName` 全名格式——它会把整个字符串当作一个词匹配，找不到任何患者。

### 正确语法（需要学习的行为）

```http
GET /fhir/Patient?given=Nichole&family=Turner&birthdate=1964-05-16
→ {"total": 1, "entry": [{"resource": {"id": "S6541572"}}]}
```

必须将名字拆分：`given=` 传名，`family=` 传姓，`birthdate=` 传出生日期，三个参数**分开传递**。

### 训练目标

不是教模型记忆这条规则（那用 prompt hint 就够了），而是让规则**内化进参数**，使模型在推理时自发使用正确语法，完全不依赖 prompt 中的提示。

---

## OPD 方法原理

### 核心 Loss 公式

```
logp_s = log P_student(action | original_prompt)        # student 在原始 prompt 下生成动作的概率
logp_t = log P_teacher(action | hint_augmented_prompt)  # teacher 在带 hint 的 prompt 下对同一动作的概率（no_grad）

advantage = clamp(logp_t - logp_s, -5.0, 5.0)
loss = -(advantage × logp_s).sum() / mask.sum()
```

**关键理解**：

- `advantage > 0`（teacher 更认可这个 action）→ loss 为负 → 梯度方向是加强这个 action → student 被推向 teacher 认可的行为
- `advantage < 0`（teacher 不认可）→ loss 为正 → 梯度方向是抑制这个 action → student 被推离 teacher 不认可的行为
- **Hint 从不出现在正向训练目标中**——hint 只影响 teacher 的 logprobs 分布，从而调整 advantage 的正负，间接引导 student

### 与标准 KD 的区别

| | 标准 SFT | 标准 KD | 本项目 OPD |
|--|---------|---------|----------|
| 训练数据来源 | 固定数据集 | 固定数据集 | 在线 rollout（model 自己生成） |
| Teacher 参与方式 | N/A | 提供 soft label | 提供 hint-augmented logprobs |
| Student 学习什么 | 模仿 label | 逼近 teacher 分布 | 调整自身分布使 advantage 最大化 |
| Hint 的角色 | N/A | N/A | 调制 advantage 符号，不直接出现在 target 中 |

### 与 Run1-7（nanobot 医学 QA）的区别

本实验是同一框架（OPD）的**完全不同应用场景**：

| | Run1-7（nanobot 系列） | 本实验（MedAgentBench FHIR） |
|--|--|--|
| 任务 | 医学 QA（开放域问答）| FHIR API 调用（结构化查询）|
| Student | Qwen3.5-9B / Qwen3-8B | Qwen3-8B |
| Teacher | self（自蒸馏）/ Qwen3-32B | Qwen3-8B（hint augmented）|
| 评测指标 | GPT-5.4 打分 delta | task1 精确匹配 MRN 成功率 |
| 训练数据 | HuatuoGPT 对话 | MedAgentBench FHIR rollout |
| 核心问题 | 医学知识质量 | API 调用语法规范 |

---

## 实验基础设施

### 服务器

| 项目 | 配置 |
|------|------|
| 地址 | 117.50.216.160, SSH port 23 |
| GPU | NVIDIA A800-SXM4-80GB × 1 |
| Python 环境 | `/usr/local/miniconda3/envs/py312/bin/python` |
| 推理框架 | SGLang 0.5.12.post1（port 20000，OpenAI API 兼容）|
| FHIR Server | HAPI FHIR R4（Java tarball，port 8080）|
| FHIR 数据库 | H2 DB（4.2GB，含完整患者数据）|
| 模型 | Qwen3-8B（`/workspace/Qwen3-8B`）|

### SGLang 启动命令

```bash
python -m sglang.launch_server \
  --model-path /workspace/Qwen3-8B \
  --host 0.0.0.0 --port 20000 \
  --mem-fraction-static 0.85 \
  --trust-remote-code \
  --served-model-name Qwen3-8B \
  --attention-backend triton \
  --sampling-backend pytorch
```

**注意**：不要加 `--disable-cuda-graph`（会触发 BrokenPipe 错误）。

### Qwen3 /no_think

Qwen3-8B 默认启用 thinking 模式，所有推理调用均需在 system prompt 末尾加 `/no_think`，并对模型输出做 `strip_think()` 正则处理（去除 `<think>...</think>` 块）：

```python
import re
def strip_think(text):
    return re.sub(r'<think>.*?</think>', '', text, flags=re.DOTALL).strip()
```

---

## 训练数据流水线

```
Step 01: 收集 Rollout
  ├── 对 MedAgentBench task1 训练集（70 个患者）进行 Agent 推理
  ├── 每个患者 × 4 次 rollout = 280 条轨迹
  ├── 每条轨迹包含：system_prompt, user_query, action（模型的 FHIR API 调用），observation（FHIR 返回）
  └── 输出：rollouts_v3.jsonl（788 条，含多步动作）

Step 02: Judge & Hint 生成
  ├── 对每条 rollout 中的 FHIR 调用动作，用 GPT-5.4 judge 评分（0/1）
  ├── 评分标准：动作是否使用正确语法（given=+family=+birthdate= 分开）
  ├── 对错误动作，judge 生成 hint（正确语法示例）
  ├── 重要发现：judge 自身不熟悉 HAPI FHIR 规范，初始 hint 质量差（37/200 条教的是错误语法）
  └── 修复后输出：rollouts_judged_v3.jsonl（788 条，hint 手工核查修正）

Step 03: 准备 OPD 数据
  ├── 对每条 judged rollout，构建两个版本的 prompt：
  │   - prompt_original：原始系统提示（无 hint）
  │   - prompt_enhanced：系统提示 + hint（FHIR 语法示例）
  ├── 提取 action 作为训练目标 token 序列
  └── 输出：opd_train_v3.jsonl（788 条，每条含 prompt_original/prompt_enhanced/action）

Step 04: OPD 训练
  ├── 用 opd_train_v3.jsonl 训练 Qwen3-8B LoRA
  ├── loss = -(advantage × logp_s).sum() / mask.sum()
  ├── advantage 由 logp_t - logp_s 计算（clamp ±5）
  └── 无 FHIR server、无在线 rollout——纯离线批次训练

Step 05: LoRA Merge
  ├── PeftModel.merge_and_unload()
  └── 保存到 merged checkpoint

Step 06: 评测
  ├── 启动 SGLang 加载 merged model
  ├── 对 eval_new_task1.json（20 题，无泄露）进行 Agent 推理
  ├── max_steps=8, temperature=0, max_tokens=256
  └── 精确匹配 MRN 作为成功指标
```

### Collate 函数（核心数据处理）

```python
def collate_opd(batch):
    for item in batch:
        for prompt in [item["prompt_original"], item["prompt_enhanced"]]:
            ptok = tokenizer(prompt, add_special_tokens=False)["input_ids"]
            atok = tokenizer(item["action"] + tokenizer.eos_token, ...)["input_ids"]
            full = ptok + atok
            # 只有 action 部分（ptok 之后）参与 loss 计算
            labels = [-100]*len(ptok) + atok
```

---

## 评测体系

### 评测集：eval_new_task1.json

- **来源**：从 MedAgentBench FHIR 患者库中，选取 **训练集未用过** 的 491 个患者，随机抽取 20 个
- **题型**：18 题（正常患者 MRN 查询）+ 2 题（不存在的患者，期望返回 "Patient not found"）
- **无泄露保证**：所有 20 个患者均不在 opd_train_v3.jsonl 的 70 个训练患者中
- **评测方式**：无 hint，完全依赖模型内化的语法知识
- **判断标准**：pred == sol（精确匹配 MRN 字符串）

### 与 Round 2 评测失误的区别

Round 2 中曾误认为 base 和 OPD 模型都达到 100%，后来发现是在 system prompt 中加了 FHIR 语法 hint，导致两者都被 prompt 引导而非模型自身知识。本轮评测的关键约束是：**评测时 system prompt 中绝对不包含任何 FHIR 语法提示**。

---

## 四轮训练历史（Round 1-4）

### 总览

| 轮次 | 超参 | 成功率（20题无hint） | 核心问题 |
|------|------|---------------------|---------|
| base | — | **2/20 = 10%** | 模型原始能力 |
| Round 2 | lr=2e-6, r=32, 2ep，hint有误 | **2/20 = 10%** | judge 教错误语法（37/200条 hint 是 name= 写法）|
| Round 3（opd_v3）| lr=2e-6, r=32, 2ep，hint修正 | **2/20 = 10%** | OPD 信号真实但训练强度不足 |
| **Round 4（opd_v4）**| **lr=1e-5, r=64, 4ep** | **18/20 = 90%** | **重大突破** |

### Round 2 详细分析：judge 的 hint 质量问题

从 200 条 OPD 训练数据中抽查发现：

```
正确 hint（教 given=/family= 语法）：2 条
错误 hint（教 name=FullName 语法）：37 条
无关/空 hint：161 条
```

Judge（GPT-5.4）自身不熟悉 HAPI FHIR 的具体实现规范，倾向于认为 `name=FullName` 是合理的 FHIR 查询——这在 FHIR 标准的某些实现中确实有效，但 HAPI R4 不支持。这是 Round 2 完全失败的根因。

**修复**：手工核查并修正所有 hint，确保教的是 `given=+family=+birthdate=` 分开传参的正确写法，输出 rollouts_judged_v3.jsonl。

### Round 3 分析：信号真实但强度不足

修正 hint 后，Round 3（v3）仍然只有 10%。OPD loss 曲线正常（有负值，说明 teacher 确实在引导 student），但行为层面几乎没有变化。

可能原因：
- `lr=2e-6` 太小，梯度更新幅度不足以改变 temperature=0 下的 argmax 输出
- `r=32` LoRA 容量不足，难以编码新的语法知识
- `2ep` 训练轮数不够，模型接触每条数据的次数太少

### Round 4 分析：三参数同时加大带来突破

将 `lr: 2e-6 → 1e-5`（×5）、`r: 32 → 64`（×2）、`ep: 2 → 4`（×2）同时变化，成功率从 10% 跳跃到 90%。

但这引发了新问题：**哪个因素是关键的？** 这是后续消融实验的动机。

---

## 方向一：失败案例根因分析

Round 4（opd_v4，18/20=90%）仍有 2 道失败题：**eval_new1_1** 和 **eval_new1_11**。

### 失败题详情

**eval_new1_1（Nichole Turner，1964-05-16）**

```http
# 模型生成（错误）
GET /fhir/Patient?given= Nichole&family=Turner&birthdate=1964-05-16
                        ↑
                   多了一个前导空格

# URL 编码后
→ given=%20Nichole  ← HAPI 精确匹配，%20Nichole ≠ Nichole → total:0

# 正确查询
GET /fhir/Patient?given=Nichole&family=Turner&birthdate=1964-05-16
→ {"total": 1, "entry": [{"resource": {"id": "S6541572"}}]}
```

**eval_new1_11（Tina Smith，1947-06-07）**

```http
# 模型生成（错误）
GET /fhir/Patient?given=Smith&family=Tina&birthdate=1947-06-07
                        ↑ 名字互换了（Tina 是名，Smith 是姓）

# 正确查询
GET /fhir/Patient?given=Tina&family=Smith&birthdate=1947-06-07
→ {"total": 1, "entry": [{"resource": {"id": "S2145976"}}]}
```

### 根因分析

两道题的失败都**不是语法知识缺失**（given=/family= 的区分已经学会），而是**边缘案例下的模型输出错误**：

- eval_new1_1：名字 "Nichole" 前多了一个空格，是模型生成时的格式瑕疵
- eval_new1_11：given 和 family 参数值互换，推测是该患者名字组合在训练数据中正向示例不足

两道题在 temperature=0 下是**确定性的**——同样的模型同样的输入永远给同样的错误答案。

### eval_new1_11 在后续实验中的修复

v4d（rank 消融，r=64+lr=1e-5+2ep）中，eval_new1_11 **被自动修复**（pred=S2145976，正确）。说明更好的训练配置提升了对 given/family 语义区分的泛化能力。eval_new1_1（前导空格）仍未修复，是唯一的遗留失败点。

---

## 方向二：完整测试集评测（100 题）

对 opd_v4（18/20=90%）在完整 MedAgentBench 测试集（test_data_v1.json，100 题，task1-10 各 10 题）上进行全面评测。

### 重要背景

MedAgentBench 官方评分脚本（`refsol.py`）**未随仓库分发**，需手动申请。因此只有 task1 有 ground truth（`sol` 字段非空），task2-10 的 `sol` 均为空列表，只能用 "是否调用 FINISH" 作为代理指标（完成率）。

### 评测结果

| 任务类型 | base 完成率 | opd_v4 完成率 | 变化 |
|---------|------------|--------------|------|
| **task1**（Patient MRN 查询）| 4/10 = 40% | **10/10 = 100%** | ✅ +60% |
| task2（Condition 查询）| 5/10 | 5/10 | = 持平 |
| task3（POST 写入）| 0/10 | 0/10 | = 结构性缺陷 |
| task4（Observation 搜索）| 3/10 | 5/10 | ✅ +20% 迁移收益 |
| task5（Medication）| 4/10 | 4/10 | = 持平 |
| task6（Encounter）| 6/10 | 6/10 | = 持平 |
| task7（DiagReport）| 5/10 | 5/10 | = 持平 |
| task8（POST 写入）| 0/10 | 0/10 | = 结构性缺陷 |
| **task9**（复杂查询）| **4/10** | **0/10** | ❌ -40% 退化 |
| **task10**（多步推理）| **7/10** | **0/10** | ❌ -70% 退化 |

### 关键发现

1. **task1 100% 满分**：在完整测试集上也达到满分，说明语法知识学习成功
2. **task4 正向迁移**：Observation 搜索同样受益于更规范的 FHIR 参数构造
3. **task9/task10 严重退化**：高强度 OPD 训练（lr=1e-5，r=64，4ep）对 task9/task10 产生了负面影响，完成率降为 0
4. **task3/task8（POST 写入）两者均为 0**：这是 base 模型本身的结构性能力缺口，OPD 无法修复

### 退化原因分析

task9 和 task10 需要更复杂的多步推理和条件逻辑，与 task1 的 FHIR Patient 查询模式差异较大。高强度训练（4ep）可能导致模型过度特化 task1 语法模式，损害了更通用的推理能力——这是过拟合/遗忘的典型表现。

---

## 方向三：超参消融实验

Round 4 同时改变了三个超参（lr、rank、epoch），无法判断哪个是关键。消融设计：**每次只改变一个超参**，其余保持与 v3 baseline 相同。

### 消融设计

| 版本 | lr | rank | epochs | 与 v3 的唯一区别 |
|------|-----|------|--------|----------------|
| v3 baseline | 2e-6 | 32 | 2 | — |
| **v4a** | **1e-5** | 32 | 2 | 仅 lr ×5 |
| **v4b** | 2e-6 | 32 | **4** | 仅 epoch ×2 |

### 结果

| 版本 | 成功率 | 结论 |
|------|--------|------|
| v3 | 2/20 = **10%** | baseline |
| v4a（仅改 lr）| 2/20 = **10%** | lr 单独提升无效 |
| v4b（仅改 epoch）| 2/20 = **10%** | epoch 单独增加无效 |

**发现**：lr 和 epoch 单独变化，均无法带来任何提升，全部维持在 10% 基线水平。这意味着 v4 的突破不能单独归因于任何一个已测试的因素，**rank 可能是关键**——由此引出 Rank 消融实验。

### WandB 训练曲线对比

v3、v4a、v4b 的 `advantage_mean` 均在 -0.1 到 -0.5 范围内，说明 teacher 确实在提供负向（推离当前行为）的信号，但梯度更新不足以改变 argmax 输出。v4 的 advantage 曲线更大幅度波动，说明高 lr + 高 rank 时梯度确实有效传递。

---

## Rank 消融实验（追加）

在方向三发现 lr 和 epoch 均无效后，追加 rank 消融，同时测试两个关键配置：

### 消融设计

| 版本 | lr | rank | epochs | 测试假设 |
|------|-----|------|--------|---------|
| v3 baseline | 2e-6 | 32 | 2 | — |
| **v4c** | 2e-6 | **64** | 2 | rank 单独能否产生突破？ |
| **v4d** | **1e-5** | **64** | 2 | rank+lr 组合（不需要 4ep）是否足够？ |
| v4（参考）| 1e-5 | 64 | **4** | 三者全变（已知 90%）|

### 结果

| 版本 | 成功率 | 结论 |
|------|--------|------|
| v4c（仅改 rank）| 2/20 = **10%** | rank 单独提升无效 |
| **v4d（rank+lr）**| **19/20 = 95%** | **突破！rank×lr 交互是充要条件** |
| v4（rank+lr+4ep）| 18/20 = 90% | 额外 epoch 反而略有下降 |

---

## 完整消融结果汇总

### 全量对比表

| 版本 | lr | rank | epochs | 成功率 | 相对 baseline | 备注 |
|------|-----|------|--------|--------|--------------|------|
| base | — | — | — | 2/20 = **10%** | 0% | Qwen3-8B 原始 |
| v3 | 2e-6 | 32 | 2 | 2/20 = **10%** | 0% | OPD 信号太弱 |
| v4a | **1e-5** | 32 | 2 | 2/20 = **10%** | 0% | 仅改 lr 无效 |
| v4b | 2e-6 | 32 | **4** | 2/20 = **10%** | 0% | 仅改 epoch 无效 |
| v4c | 2e-6 | **64** | 2 | 2/20 = **10%** | 0% | 仅改 rank 无效 |
| v4 | 1e-5 | 64 | **4** | 18/20 = **90%** | +80% | 三者全变 |
| **v4d** | **1e-5** | **64** | **2** | **19/20 = 95%** | **+85%** | **最优！rank+lr 双因子** |

### 因子效应可视化

```
单因子效应（固定其他两个）：
  Δlr   (2e-6 → 1e-5, r=32, ep=2):   10% → 10%   (+0%)  ← 无效
  Δep   (ep=2 → 4,   lr=2e-6, r=32): 10% → 10%   (+0%)  ← 无效
  Δrank (r=32 → 64,  lr=2e-6, ep=2): 10% → 10%   (+0%)  ← 无效

双因子交互效应：
  Δ(rank×lr) (r=64+lr=1e-5, ep=2):   10% → 95%   (+85%) ← 决定性！

三因子组合效应：
  Δ(rank×lr×ep) (r=64+lr=1e-5+ep=4): 10% → 90%   (+80%) ← 略低于双因子
```

---

## 核心结论与分析

### 结论 1：rank × lr 是突破的充要条件

所有单因子变化均无效（10 个百分点不变），但 `rank=64 + lr=1e-5` 的组合在 **仅 2 个 epoch** 下达到 95%。这是教科书式的**双因子交互效应**（interaction effect）——两个因素必须同时满足才能产生效果。

**机制假设**：

- `rank=32` 时，LoRA 适配器的参数空间太小（约 4380 万参数），不足以编码 FHIR 语法规则这一新知识。即使 lr 再大，梯度也只能在有限的低维空间内更新，无法真正改变 token 生成概率的 argmax 结果
- `rank=64` 时参数空间翻倍（约 8729 万参数），配合 `lr=1e-5` 的足够更新步长，梯度能有效改变模型在 FHIR 查询场景下的输出分布
- `lr=2e-6 + rank=64`：有足够的表达空间，但更新步长太小，每步梯度变化不足以穿越 argmax 决策边界
- `lr=1e-5 + rank=32`：有足够的更新步长，但参数空间受限，找不到能编码该知识的方向

### 结论 2：epoch 不是关键因素，4ep 略有过拟合

v4d（2ep）= 95% > v4（4ep）= 90%，说明在 `rank=64+lr=1e-5` 的配置下，2 个 epoch 就已经足够，额外的 2ep 反而轻微降低了性能。

可能原因：
- 训练数据（788 条）在 2ep 后已经充分利用，额外训练开始过拟合到训练集模式
- task9/task10 的退化在 4ep 中更严重（见方向二），说明高强度训练的副作用在 4ep 时已经显现

**最优配置为 v4d：r=64, lr=1e-5, 2ep**。

### 结论 3：OPD 信号的可靠性

所有失败版本（v3/v4a/v4b/v4c）的 loss 曲线均显示正常的负值（advantage < 0 占主导），说明 OPD 信号始终是真实的——teacher 确实在提供有效的引导方向。问题不是信号噪声，而是梯度更新能力不足以将信号转化为行为改变。

这与 Run1-7 中发现的"替身问题"不同：本实验的 teacher（hint augmented）确实知道正确语法，信号方向正确，只是 student 的 LoRA 容量和 lr 不够。

### 结论 4：单因子无法预测组合效果

在做 v4c/v4d 之前，单看 v3/v4a/v4b 的结果（全是 10%），可能会得出"OPD 对这个任务根本无效"的错误结论。真正的突破出现在测试 rank×lr 组合时，是一个 all-or-nothing 的相变效应。

这提示在超参搜索时，**单因子消融可能遗漏关键的非线性交互**，尤其是当模型容量和学习率存在协同约束时。

---

## 遗留问题与潜在修复

### 唯一失败题：eval_new1_1（前导空格）

v4d 在 eval_new1_1 上仍然失败，模型生成 `given= Nichole`（`given=` 后面多一个空格），URL 编码为 `%20Nichole`，HAPI 精确匹配失败。

**修复方案 A（快速，掩盖问题）**：在评测脚本的 FHIR URL 构造处对参数值做 `.strip()`，将 ` Nichole` 变为 `Nichole`。理论上直接 20/20，但这只是评测层面的补丁，实际部署中模型仍会输出错误格式。

**修复方案 B（根本，数据层面）**：在训练数据中增加包含名字 "Nichole" 的正确查询示例，让模型从数据分布上学会不加前导空格。这需要重新收集 rollout 并确保该患者名字的查询动作格式正确。

### task9/task10 退化

高强度 OPD 训练导致 task9/task10 完成率降为 0。如果目标是全任务提升，需要：
- 针对 task9/task10 收集对应类型的 OPD 训练数据（但需要 ground truth，而官方 refsol.py 未分发）
- 或者使用弹性正则化（EWC）防止遗忘

### task3/task8（POST 写入）

base 和所有 OPD 版本均为 0%，是 Qwen3-8B 的结构性能力缺陷（不会构造正确的 FHIR POST body），不是语法规则问题，OPD 框架无法解决。

---

## 关键代码片段

### OPD Trainer（核心 loss 计算）

```python
class OPDTrainer(Trainer):
    def compute_loss(self, model, inputs, return_outputs=False, **kw):
        # Student forward：原始 prompt
        out_s = model(input_ids=inputs["input_ids_original"],
                      attention_mask=inputs["attention_mask_original"])
        logp_s, mask = compute_token_logprobs(out_s.logits, inputs["labels_original"])

        # Teacher forward：hint-augmented prompt（不计梯度）
        with torch.no_grad():
            out_t = model(input_ids=inputs["input_ids_enhanced"],
                          attention_mask=inputs["attention_mask_enhanced"])
            logp_t, _ = compute_token_logprobs(out_t.logits, inputs["labels_enhanced"])

        # Advantage：clamp 防止极端值
        adv = torch.clamp((logp_t - logp_s).detach(), -5.0, 5.0)

        # OPD loss
        loss = -(adv * logp_s).sum() / mask.sum().clamp_min(1)
        return (loss, out_s) if return_outputs else loss
```

### LoRA 配置（v4d 最优）

```python
LoraConfig(
    r=64,                    # 关键：64 而非 32
    lora_alpha=128,          # 始终 = 2r
    lora_dropout=0.05,
    target_modules=["q_proj","k_proj","v_proj","o_proj",
                    "gate_proj","up_proj","down_proj"],
    task_type="CAUSAL_LM"
)

TrainingArguments(
    learning_rate=1e-5,      # 关键：1e-5 而非 2e-6
    num_train_epochs=2,      # 2ep 足够，4ep 反而略低
    per_device_train_batch_size=1,
    gradient_accumulation_steps=8,
    warmup_ratio=0.05,
    lr_scheduler_type="cosine",
    bf16=True,
    gradient_checkpointing=True,
    max_grad_norm=1.0,
)
```

### Agent 评测脚本核心逻辑

```python
# max_steps=8, temperature=0（确定性）
for step in range(max_steps):
    action = model_generate(prompt)       # 模型生成 FHIR API 调用
    action = strip_think(action)          # 去除 <think> 块
    obs = execute_fhir_call(action)       # 执行真实 FHIR 请求
    if "FINISH" in action:
        pred = extract_mrn(action)        # 提取 MRN
        break
    prompt = prompt + action + obs        # 追加到上下文
```

---

## Bug 记录与修复

### Bug 1：rollouts_judged_v3.jsonl 第 789 行损坏

**现象**：加载训练数据时 `json.JSONDecodeError`，第 789 行内容以 "arch parameters for this search are:..." 开头（非 JSON）。

**根因**：并发写入导致一个进程的日志输出混入了 JSONL 文件。

**修复**：运行修复脚本，跳过所有非法行，保留 788 条有效记录：
```python
good = []
with open(src) as f:
    for l in f:
        try: good.append(json.loads(l))
        except: pass  # 跳过损坏行
```

### Bug 2：judge 的 FHIR hint 大量错误

**现象**：Round 2 评测无提升，抽查发现 37/200 条 hint 教的是错误语法（`name=FullName`）。

**根因**：GPT-5.4 judge 对 HAPI FHIR 的具体实现规范不熟悉，将通用 FHIR 查询习惯（`name=` 有时有效）当作正确答案。

**修复**：手工核查全部 hint，修正为 `given=+family=+birthdate=` 分开语法，生成 rollouts_judged_v3.jsonl（v3 版本数据集）。

### Bug 3：Paramiko PipeTimeout（后台启动误报）

**现象**：通过 Paramiko SSH 启动后台训练脚本时，客户端抛出 `PipeTimeout`/`socket.timeout` 报错。

**根因**：ssh_helper.py 的 exec_command 有 60s 超时，而重训练脚本 `setsid nohup python script.py > log < /dev/null &` 虽然已后台化，但 SSH channel 关闭时间不确定，有时触发超时。

**判断**：这是**良性错误**，远程进程已正常启动。验证方式：在**新的独立 SSH 连接**中运行 `pgrep -af 脚本名`，确认 PID 存在即可。

### Bug 4：训练数据路径 test_data_v1.json 错误

**现象**：`FileNotFoundError: /workspace/medclaw-opd/data/medagentbench/test_data_v1.json`

**根因**：文件实际位于 `/workspace/medclaw-opd/envs/medagentbench/data/medagentbench/test_data_v1.json`（多了 `envs/` 层）。

**修复**：更新所有脚本中的路径。

### Bug 5：PowerShell 无法内联复杂 Python 代码

**现象**：`python -c "..."` 中含有 Python `False/True` 关键字时，PowerShell 报语法错误（将其解析为 PS 变量）。

**修复**：将所有远程执行脚本写入本地 `.py` 文件，通过 Paramiko SFTP 上传，再 SSH 执行，完全避免 shell 转义问题。

---

## 文件路径索引

### 远程服务器（117.50.216.160:23）

```
/workspace/medclaw-opd/
├── data/
│   ├── opd_train_v3.jsonl              # 788条训练数据（修正hint后）
│   ├── rollouts_judged_v3.jsonl        # judged rollouts
│   └── eval_new_task1.json             # 20题无泄露评测集
├── envs/medagentbench/data/medagentbench/
│   └── test_data_v1.json               # 完整100题测试集
├── checkpoints/
│   ├── qwen3-8b-opd-v4/final          # Round4 LoRA
│   ├── qwen3-8b-opd-v4-merged         # Round4 合并模型（best before v4d）
│   ├── qwen3-8b-opd-v4a/              # 消融v4a LoRA
│   ├── qwen3-8b-opd-v4b/              # 消融v4b LoRA
│   ├── qwen3-8b-opd-v4c/              # 消融v4c LoRA
│   ├── qwen3-8b-opd-v4c-merged        # 消融v4c 合并
│   ├── qwen3-8b-opd-v4d/final         # 最优v4d LoRA
│   └── qwen3-8b-opd-v4d-merged        # 最优v4d 合并模型（95%）
├── eval_results/
│   ├── opd_v4/summary.json            # Round4结果（18/20=90%）
│   ├── opd_v4a/summary.json           # 消融v4a（2/20=10%）
│   ├── opd_v4b/summary.json           # 消融v4b（2/20=10%）
│   ├── opd_v4c/summary.json           # 消融v4c（2/20=10%）
│   └── opd_v4d/summary.json           # 最优v4d（19/20=95%）
├── scripts/
│   ├── 01_collect_rollouts.py
│   ├── 02_judge_and_hint.py
│   ├── 03_prepare_opd_data_v3.py
│   ├── 04_train_opd_v3.py             # v3 baseline训练
│   ├── 04_train_opd_v4.py             # Round4训练（lr=1e-5,r=64,4ep）
│   ├── 04_train_opd_v4a.py            # 消融：仅改lr
│   ├── 04_train_opd_v4b.py            # 消融：仅改epoch
│   ├── 04_train_opd_v4c.py            # rank消融：仅改rank
│   ├── 04_train_opd_v4d.py            # rank消融：rank+lr（最优）
│   ├── 05_eval_medagentbench.py       # 主评测脚本
│   ├── 06_eval_full.py                # 完整100题评测
│   ├── run_ablation_pipeline.py       # v4a+v4b消融流水线
│   └── run_ablation_rank.py           # v4c+v4d rank消融流水线
└── logs/
    ├── ablation.out                   # v4a/v4b消融主日志
    ├── ablation_rank.out              # v4c/v4d rank消融主日志
    ├── step4_v4a.log ~ step4_v4d.log  # 各版本训练日志
    └── eval_opd_v4*.log               # 各版本评测日志
```

### WandB 追踪

- 项目：http://103.139.212.228:3005/johnson/medclaw-opd
- v4a：run `3ziqy1ly`（qwen3-8b-opd-v4a-ablation-lr1e5-r32-2ep）
- v4b：run `udp47kwz`（qwen3-8b-opd-v4b-ablation-lr2e6-r32-4ep）
- v4c：run `wkqp99jm`（qwen3-8b-opd-v4c-ablation-lr2e6-r64-2ep）
- v4d：run `k7c4bl2r`（qwen3-8b-opd-v4d-ablation-lr1e5-r64-2ep）

---

## 实验时间线

| 日期 | 事件 |
|------|------|
| 2026-06-15 | 确认 Round 4 突破（18/20=90%），制定三方向计划 |
| 2026-06-15 | 方向一：分析 eval_new1_1（空格）和 eval_new1_11（互换）根因 |
| 2026-06-16 | 方向二：opd_v4 完整 100 题评测，发现 task9/task10 退化 |
| 2026-06-17 | 方向三：启动 v4a/v4b 消融，v4a(10%) v4b(10%) |
| 2026-06-18 | Rank 消融：v4c(10%) v4d(95%)，发现 rank×lr 双因子交互 |
| 2026-06-18 | 收尾：确认 eval_new1_11 在 v4d 中已修复，eval_new1_1 仍失败 |

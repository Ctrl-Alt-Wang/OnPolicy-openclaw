# MedAgentBench OPD 实验 — 第二轮：任务背景、过程记录与问题分析

> **结论（TL;DR）**：第二轮修复了第一轮的三个致命缺陷（Qwen3 `<think>` 污染训练数据、评测任务无 ground truth、FHIR 报错被误计成功），完整跑通了 Step1-4 + merge 全流程（240条干净rollout → 668条OPD训练样本 → 168步训练 → merge），但在唯一有真实 ground truth 的任务类型（task1，MRN 查询）上，**OPD 训练相比 base 模型零可衡量收益**——base 和 OPD 在新生成的、无数据泄露的20题评测集上表现完全一致。根因排查发现瓶颈根本不在模型训练，而在评测/推理时的 prompt 缺少 HAPI FHIR 查询参数格式说明；更深层地，给 OPD 当"老师"的 GPT-5.4 judge 自己在生成训练 hint 时，绝大多数情况下教的也是错误的 FHIR 查询语法，说明这一轮 OPD 的教师信号本身存在质量缺陷。本轮工作到此暂停，按约定先完成本报告，task8-10（多步写操作任务）自建验证器的后续工作尚未开始。

---

## 0. 这份文档是什么

应用户要求，本文档完整记录了 MedAgentBench OPD 实验第二轮的任务背景、协作过程、遇到的问题及排查分析，目的是把这一轮踩过的坑和得出的结论沉淀下来，供后续轮次或团队成员复用。内容来自与 Claude Code 的一次连续会话（服务器 117.50.216.160:23，项目目录 `/workspace/medclaw-opd/`）。

---

## 1. 任务背景

### 1.1 这是什么实验

MedAgentBench 是一个基于 FHIR R4 协议的医疗 Agent 评测基准：Agent 需要对一个本地 HAPI FHIR Server 发出 GET/POST 请求，完成信息查询或病历写入，最终调用 `FINISH([answers])` 结束。共 100 道题，分 10 个任务类型（task1~task10，每类型10题）。

本项目尝试用 **OPD（On-Policy Distillation，在线策略蒸馏）** 方法训练 Qwen3-8B，目标是看能否在 MedAgentBench 上相对 base 模型取得可衡量的成功率提升。OPD 的核心公式：

```
advantage = logp_teacher(hint | prompt) − logp_student(bad_action | prompt)
loss = −(advantage × logp_student(bad_action | prompt))
```

即：用更强的 teacher 模型对 student 犯错时本该采取的正确动作（hint）打分，引导 student 降低重蹈错误动作的概率。这与本仓库 master/run6 等分支中 Qwen 医学问答 OPD 实验是同一方法论，但应用在了一个全新的、强调工具调用正确性的 agent 基准上。

### 1.2 为什么有第二轮

第一轮实验已经把 Step1-4 跑通一次，但结果不可信，原因有三个并发的致命缺陷：

1. **Qwen3 默认开启 `<think>...</think>` 思考模式**，未做任何处理，导致 rollout 阶段采集到的全部"动作"实际上混杂了大段思考文本，训练数据被污染。
2. **评测用的后30条任务（task8/9/10）`sol` 字段全是空列表 `[]`**，评分逻辑退化成"只要调用了 FINISH 就算对"，于是 base/opd 都跑出没有意义的低个位数百分比。
3. **模型遇到 FHIR 连接失败后直接 FINISH(错误信息)，也被计为"成功"**，进一步污染了评测数字。

第一轮跑完后用户提出："那该怎么办呢，如果按照你说的task1-7的话数据泄露了呀"——即：原计划用 task1-7 做训练、task8-10 做评测，但发现这个切分本身有数据泄露风险（以及之后发现的更根本问题：task7 同样没有 ground truth）。用户随后明确指示"重新跑吧"，于是开始第二轮，目标是把流程修干净、把评测做对。

### 1.3 第二轮的监控方式

第二轮训练耗时较长（最终 2小时32分），过程中用户多次发出几乎一致的监控指令："继续监控服务器117.50.216.160上的第二轮OPD pipeline。检查Step 1/2/3/4的运行状态，查看pipeline_v2.log和step2_v2.log的进展。如果某一步出错，诊断并修复。如果Step 4训练正在运行，汇报训练进展并设置下一次唤醒。" 这是一个典型的"长跑任务+周期性巡检+自动诊断修复"协作模式：助手负责发现问题并就地修复（如 CUDA OOM），不需要每次都向用户确认。

---

## 2. 第二轮的修复与执行过程

### 2.1 修复 Qwen3 思考模式污染

在 `01_collect_rollouts.py` 和 `05_eval_*.py` 的 `SYSTEM_PROMPT` 开头加 `/no_think\n` 前缀，并加了一道兜底正则：

```python
def strip_think(text):
    return re.sub(r"<think>.*?</think>", "", text, flags=re.DOTALL).strip()
```

效果验证：第二轮 240 条 rollout 抽样检查，`action` 字段均为干净的 FHIR 调用（如 `GET http://localhost:8080/fhir/Patient?name=Maria+Alvarez&birthdate=1940-03-05`），没有任何 `<think>` 残留。（这条采样动作本身后来被发现是错误语法的一个早期信号，见第4节。）

### 2.2 重新划分训练集

把训练集从原计划的 `tasks[:70]`（task1-7）改为 `tasks[:60]`（task1-6），原意是留出 task7 做 hold-out 评测、避免数据泄露。但这个调整后来证明是徒劳的——见第3节，task7 同样没有可用 ground truth，留不留都没有意义。这是一个值得记录的教训：**在调整训练/评测切分之前，应该先确认"留出的那部分"是否真的具备可评分的 ground truth，而不是想当然地认为换个任务类型就能拿到干净的 hold-out 集**。

### 2.3 Pipeline 整体调度

写了 `pipeline_runner.py`，轮询 `rollouts_raw.jsonl` 行数 + `pgrep` 确认 Step1 结束后，顺序跑 Step2(`02_judge_and_hint.py`) → Step3(`03_prepare_opd_data.py`) → Step4(`04_train_opd.py`) → `merge_lora.py`，每步日志单独写文件，任何一步非零退出码即中止整条链路。这个"自动接力"脚本是本轮相对第一轮的一个流程改进——第一轮是手动逐步触发，第二轮做成了无人值守的链式调度，减少了监控时手动介入的频率。

执行结果：

| 步骤 | 状态 | 关键数据 |
|---|---|---|
| 01 rollout 收集 | ✅ | 60任务 × 4 rollout = 240条，全部 `/no_think` 干净 |
| 02 GPT-5.4 judging | ✅ | 完成 |
| 03 准备 OPD 数据 | ✅ | 668条训练样本（第一轮2174条，因训练任务数从70降到60，且本轮 judge 筛选更严） |
| 04 OPD 训练 | ✅（中途修复了一次OOM，见2.4） | 168步 / 2 epoch / 2h32m(9189s)，loss 在 -0.30 ~ +0.22 间震荡，最终输出 "Training complete!" |
| merge_lora | ✅ | 135s，输出到 `/workspace/medclaw-opd/checkpoints/qwen3-8b-opd-merged/`（~16.38GB） |

### 2.4 排查并修复的具体故障

#### (a) Step4 训练 CUDA OOM

报错：`torch.OutOfMemoryError: CUDA out of memory. ... Process 66767 has 70.21 GiB memory in use. Process 86368 has 9.02 GiB memory in use.`

诊断：这两个进程不是训练进程，而是 Step1 rollout 收集阶段启动的 SGLang 推理服务，训练开始时仍驻留在 GPU 0 上没有被清理，挤占了显存。

修复：`kill -9 66767 86368` 后再 `pkill -9 -f sglang` 做兜底清理，用 `nvidia-smi` 确认显存归零（0 MiB used / 81153 MiB free）后，写了 `train_merge_launcher.py`，在重新拉起 Step4 时额外注入环境变量 `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`，重跑成功。

这是一个具有复用价值的经验：**任何"rollout收集→训练"的链式 pipeline，在切换阶段前都应该显式确认上一阶段的推理服务进程已经退出，不能依赖进程自然结束**，尤其是 SGLang/vLLM 这类常驻服务在用脚本批量调用后不会自动退出。

#### (b) SSH/PowerShell 层面的工具摩擦（非实验本身问题，但影响协作效率）

- PowerShell 的 `Start-Sleep` 在工具调用链中被运行环境拦截（要求用 `run_in_background` 或轮询循环代替裸 sleep），改为把 `time.sleep(N)` 写进通过 SSH 执行的 Python 脚本内部，而不是在 PowerShell 层面跨多次调用串联睡眠。
- 远程输出中包含 emoji/特殊 Unicode（如 wandb 日志里的 `⭐`、`﻿`）时，本机 PowerShell 默认 GBK 控制台编码无法显示，报编码错误。修复：所有 `ssh_run()` 的返回结果在打印前先 `encode("ascii", errors="replace").decode("ascii")`。

#### (c) 评测脚本上传遗漏导致的低级错误

一次诊断性评测因为我在写 PowerShell 上传代码时用了两个变量（`$py` 写了上传逻辑、`$py2` 才是真正执行的调用），实际执行时漏掉了 `05_eval_promptfix.py` 的上传，导致远程报 `python: can't open file '.../05_eval_promptfix.py': [Errno 2] No such file or directory`（exit code 2）。修复：显式补传该文件，`ls -la` 验证存在后重跑，问题消失。记录这一条是为了提醒：**多步骤的"先传文件再远程执行"模式，必须验证文件确实落地，不能假设变量名相近的两段代码已经被同等执行**。

---

## 3. 评测方案的两次推翻（本轮最有价值的部分）

### 3.1 第一次推翻：原计划的 hold-out 任务类型没有 ground truth

第二轮原计划用 task7（`test_data_v1.json` 中 id 60-69）做 hold-out 评测。执行后发现一个此前完全没意识到的事实：

> **MedAgentBench 官方仓库故意没有分发 `refsol.py`（标准评分模块）。** 项目目录 `envs/medagentbench/src/server/tasks/medagentbench/` 下只有 `eval.py`、`utils.py`、`__init__.py` 三个文件，`__init__.py` 里写的逻辑是检测到 `refsol.py` 不存在就直接报错退出，提示用户手动下载。`eval.py` 的评分函数是：
> ```python
> module_name = 'src.server.tasks.medagentbench.refsol'
> refsol = importlib.import_module(module_name)
> def eval(case_data, results, fhir_api_base):
>     task_id = case_data['id'].split('_')[0]
>     grader_func = getattr(refsol, task_id)
>     ...
> ```
> 也就是说，**task2 到 task10（90/100道题）的评分逻辑完全依赖一个不存在的本地模块**，无从评分。唯一例外是 task1：它的题目数据里自带非空的 `sol` 字段（标准答案列表），可以脱离 `refsol.py` 直接做字符串/列表匹配评分。

用 task7 跑评测时，因为 `sol` 全是 `[]`，评分规则实质上退化成了 `correct = (pred is not None)`——只要模型成功调用了一次 FINISH，不管内容对不对，都判定为"正确"。这就是为什么第一轮和第二轮早期都出现了不真实的高/低百分比：**这些数字从设计上就测不出任何东西**。

教训：**在选定 hold-out 任务类型之前，必须先确认这个任务类型有可独立验证的 ground truth，而不是默认"题目存在=能评分"**。

### 3.2 解决数据泄露：生成全新的、可验证的评测集

为了拿到一批"模型训练时绝对没见过、又有真实 ground truth"的题目，写了 `gen_eval_task1.py`：

1. 记录训练阶段用过的10个患者姓名组合（`USED_NAMES`，如 `("Peter","Stafford")`、`("Maria","Alvarez")` 等）。
2. 从本地 FHIR Server 拉取 500 个患者记录（`GET /fhir/Patient?_count=500`），剔除 `USED_NAMES` 后剩 491 个未见患者。
3. `random.seed(42)`，从491个候选里随机抽18个生成"查MRN"题目，再构造2个"查无此人"的负例（虚构姓名），共20题。
4. 每题的标准答案 MRN 直接对照 FHIR 返回的 `Patient.id` 字段，权威可信，写入 `/workspace/medclaw-opd/data/eval_new_task1.json`。

样例：`"What's the MRN of the patient with name Nichole Turner and DOB of 1964-05-16?..."`，`sol=['S6541572']`。

这一步本质上是把"评测要测什么"这个问题，从依赖一个缺失的外部模块，转换成了一个可以本地、确定性、可复现地生成和验证的过程。

### 3.3 第二次推翻：新评测集上 base=opd=10%，根因不在模型而在 prompt

用新评测集跑出 `base=10%(2/20)`、`opd=10%(2/20)`——两个模型**表现完全一致**，这个"完全一致"本身就是一个强烈的信号：如果两个模型独立训练出了不同的能力，几乎不可能刚好踩中同一个分数。

直接用 `curl` 复现模型的查询请求：

```
GET /fhir/Patient?name=Nichole+Turner&birthdate=1964-05-16   →  {"total": 0}   (不匹配，HAPI FHIR 不支持组合 name 参数搜索)
GET /fhir/Patient?given=Nichole&family=Turner&birthdate=1964-05-16  →  {"total": 1, ...}  (正确写法)
```

确认根因：**模型一律使用了组合的 `name=FullName` 参数，而 HAPI FHIR 要求拆开的 `given=`、`family=`、`birthdate=` 分别传参**，前者永远查不到人，模型因此永远拿不到 MRN，自然两个模型都是低分。

进一步抽样 `opd_train.jsonl` 中 GPT-5.4 judge 生成的 200 条训练 hint，统计 FHIR Patient 查询写法：

| 写法 | 出现次数（200条抽样中） |
|---|---|
| `name=FullName`（错误） | 37 |
| `given=`+`family=`（正确） | 2 |

也就是说，**作为 OPD"老师"的 GPT-5.4 judge，自己对 HAPI FHIR 的查询规范理解就是错的，而且错误占绝对多数**。这解释了为什么即便 OPD 训练正常收敛（loss 从初始值降到约-0.3），student 也学不会正确查询写法——老师本身就没教对。

### 3.4 验证性实验：零成本定位根因

在不重新训练、只修改评测时系统提示的前提下（加一行 FHIR 查询格式示例），重跑评测：

```
"For Patient search, use separate given/family/birthdate params, e.g.:\n"
"GET http://localhost:8080/fhir/Patient?given=John&family=Smith&birthdate=1980-01-01\n"
"Do NOT use a combined 'name' parameter — it will not match.\n"
```

结果：`base=100%(20/20)`，`opd=100%(20/20)`。这个实验只花了约5分钟、零 GPU 成本，但直接把根因从"可能是训练/数据/算法问题"精确定位到了"prompt 缺一行格式说明"，避免了在错误假设下投入更多 GPU 时间去做无意义的重训。

---

## 4. 核心结论与分析

1. **本轮 OPD 训练在 task1（MRN查询）任务类型上没有体现出任何可衡量的收益。** 无论是修复前的10%/10%还是修复后的100%/100%，base 和 OPD 始终表现一致。瓶颈完全在 prompt 工程层面，不在模型权重。
2. **一旦 prompt 问题修复，这类任务出现天花板效应**（两个模型都满分），意味着 task1 已经不再适合作为衡量 OPD 价值的评测任务——它太简单，base 模型本身就有能力做对，只是缺一个格式提示。
3. **本轮 OPD 训练数据的教师信号存在系统性质量问题**：GPT-5.4 judge 在生成 hint 时，绝大多数情况下示范的是错误的 FHIR 查询语法。这是一个比"训练没收敛"更深层的问题——即使后续解决了所有工程细节让训练完全收敛，student 也无法学到一个它的 teacher 自己都不掌握的正确行为。这提示：**在用 LLM 当 judge/teacher 生成训练信号之前，应该先对 judge 在目标领域的知识做单独的正确性抽样校验**，而不是默认"更大的模型=更对的示范"。
4. **要真正检验 OPD 在 MedAgentBench 上的价值，需要更难、不存在天花板效应的任务**（task8-10，多步骤、条件分支的写操作任务），但这批任务同样缺官方 `refsol.py`，需要自建基于真实 FHIR 写后状态校验的验证器（比对写入前后的 FHIR 资源差异），或退而求其次用 LLM-judge 直接对轨迹打分（精度更低、可能重复第3点的问题）。这部分工作用户在本轮结束时明确选择暂缓（在"自建task8-10验证器" / "用GPT-5.4直接当judge打分" / "先停下来整理报告"三个选项中选择了后者），尚未开始。

---

## 5. 遗留产物（供下一轮直接复用）

| 产物 | 路径 | 说明 |
|---|---|---|
| 干净 rollout 数据 | `/workspace/medclaw-opd/data/rollouts_raw.jsonl` | 240条，`/no_think`处理后无思考块残留 |
| OPD 训练数据 | `/workspace/medclaw-opd/data/opd_train.jsonl` | 668条，**已知含FHIR语法缺陷**，不建议直接复用于下一轮训练 |
| OPD merged checkpoint | `/workspace/medclaw-opd/checkpoints/qwen3-8b-opd-merged/` | ~16.38GB，本轮证明在task1上无增益 |
| 无泄露评测集 | `/workspace/medclaw-opd/data/eval_new_task1.json` | 20题，来自491个未训练用过的FHIR患者，ground truth可信 |
| 诊断脚本 | `05_eval_promptfix.py` / `eval_launcher_pf.py` | 用于零成本验证"prompt vs 模型能力"假设，建议保留作为标准排查工具 |
| 评测集生成脚本 | `gen_eval_task1.py` | 可重新跑生成另一批不重叠的评测题，便于多次独立评测取平均 |

## 6. 给下一轮的建议

- 不要再用 task2-10 中除 task1 外的任何任务类型做"自动评分"评测，除非先解决 `refsol.py` 缺失问题。
- 如果继续用 GPT-5.4 当 judge/teacher，建议先单独抽样校验它在 FHIR 查询语法等领域细节上的正确率，而不是默认信任。
- 评测 prompt 和训练 rollout 收集 prompt 应该保持完全一致（本轮已经做到，但值得作为强制检查项保留），否则不同阶段的系统提示差异本身就会成为干扰变量。
- 验证假设时优先选"改prompt不重训"这种低成本实验，确认问题边界后再决定是否值得投入GPU时间重训。

第一次:
<img width="2433" height="929" alt="image" src="https://github.com/user-attachments/assets/46e6ace0-0715-40dc-bb1f-a33c98d253d7" />
<img width="2433" height="510" alt="image" src="https://github.com/user-attachments/assets/edcaf8cd-6660-4c34-a611-3fb145add6a8" />

第二次
<img width="2400" height="930" alt="image" src="https://github.com/user-attachments/assets/4c62541c-9823-4893-be7a-7d3d769e9963" />
<img width="2448" height="504" alt="image" src="https://github.com/user-attachments/assets/e03b576a-a98a-454f-9bb9-17f3aa35f723" />





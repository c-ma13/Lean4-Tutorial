# Lean 4 学习路线 · 16 课

**目标**　独立完成一条从数学定义、辅助引理到主定理的证明链。第 4 课证明奇数和公式，第 8 课把递归和接到 Mathlib 的有限求和，第 12 课掌握像与原像，实分析专题第 13～15 课从定义证明极限唯一，第 16 课选用滤子重述并证明同一结论。

## 如何使用这份路线

具备基本的数学和编程知识即可开始。第 01～12 课组成基础区，之后可按数学背景选择专题。课号用于导航，具体依赖见[逐课审查与专题安排](docs/curriculum.md)。可以连学几课，也可以把一道证明拆开做。想暂停时，记下当前目标、可用假设和下一步想尝试的引理。熟悉的内容可以直接挑战验收题。

从 [第 1 课练习单](notes/01-odd-squares.md#第-1-课) 开始。没有 Lean 环境也可以先读题、推演和预测输出。文中代码是尚未编译的练习题面，机器检查通过后再勾选对应课程。

**如何使用提示**　先写出自己的证明，再展示局部上下文和报错。先问“当前目标和假设的类型有哪些差异”，需要时再问引理名。看过完整解答的题，可以合上答案重新证明。

## 阅读索引

- **T**　[Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) 负责语言与证明机制，按下表选读。遇到函数、模式匹配语法困难时补读 [Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/) 第 1 章。
- **M**　[Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) 负责数学实践。按需打开 [第 2 章 计算与改写](https://leanprover-community.github.io/mathematics_in_lean/C02_Basics.html)、[第 3 章 逻辑与序列](https://leanprover-community.github.io/mathematics_in_lean/C03_Logic.html)、[第 4 章 集合与函数](https://leanprover-community.github.io/mathematics_in_lean/C04_Sets_and_Functions.html)、[第 5 章 归纳与递归](https://leanprover-community.github.io/mathematics_in_lean/C05_Elementary_Number_Theory.html)、[第 6 章 有限集合](https://leanprover-community.github.io/mathematics_in_lean/C06_Discrete_Mathematics.html)、[第 11 章 滤子](https://leanprover-community.github.io/mathematics_in_lean/C11_Topology.html)。
- **查询**　[Lean 策略手册](https://lean-lang.org/doc/reference/latest/Tactic-Proofs/Tactic-Reference/) 查核心策略语义，[Mathlib API](https://leanprover-community.github.io/mathlib4_docs/) 查数学定义和引理。先写出希望引理具有的类型，再搜索，最后在本地用 `#check` 确认。在线文档可能与未来锁定的版本不同。

## 第 1～4 课 · 从计算到归纳证明

| 课号 | 选读与技能 | 必做代码练习 | 验收与本课笔记 |
|---|---|---|---|
| 01 | T 2、6、8 中的类型、命令与递归 | 定义 `oddSum : Nat → Nat`，用 `#check`、`#eval` 观察定义，写零与后继两条等式 | 验算 0、1、4，解释为什么计算几个值无法证明全称命题 |
| 02 | T 3、5；M 3.1、3.4 | 对任意命题 P、Q、R，证明蕴含的传递性和合取交换律。传递性各写一次函数项与策略证明 | 合上书用 `intro`、`apply`、`exact` 重写，记录每一步剩余目标 |
| 03 | T 4；M 2.1–2.4 | 用 `calc` 写出平方展开引理，尝试 `rw` 和 `ring`。给定 `oddSum n = n^2`，单独证明后继步 | 指出递归展开、归纳假设、代数恒等式各负责哪一行 |
| 04 | T 7–8；M 5.2 | 用 `induction n` 组合基例和后继步，得到 `oddSum_sq`。变式为前 n 个正偶数之和 | 主定理不依赖额外假设，能解释为什么归纳假设只出现在后继分支 |

练习题面。前四课的文件建议放在 `LeanNotebook/Basics/`。短例子用 `example`，后面需要引用的结论才命名。以下代码块是相互独立的练习片段，省略导入与前置定义。

```lean
example {P Q R : Prop} (h : P → Q) (g : Q → R) : P → R := by
  -- 分别尝试函数项与策略证明
  sorry

theorem square_step (n : ℕ) : n^2 + (2*n + 1) = (n+1)^2 := by
  sorry

theorem oddSum_sq (n : ℕ) : oddSum n = n^2 := by
  sorry
```

## 第 5～8 课 · 把自定义递归接到 Mathlib

| 课号 | 选读与技能 | 必做代码练习 | 验收与本课笔记 |
|---|---|---|---|
| 05 | M 3.2–3.5；T 4 | 定义 `IsOddN n := ∃ k : ℕ, n = 2*k+1`，证明两个奇数之和可写成 2 乘某个自然数 | 用 `obtain` 拆见证，手写新见证。解释换成自然数减法可能遇到的问题 |
| 06 | M 5.2；T 10 选读实例推断 | 递归定义三角数 T，证明 `2 * T n = n * (n+1)`。用 `#check` 比较自然数与整数上的运算 | 复用第 4 课的归纳结构，写清为何选择无除法的陈述 |
| 07 | M 6.1 | 探索 `Finset.range`、`Finset.sum_range_succ`，分别写出空和与增加末项的引理 | 验算 n = 0、3，明确上界是否计入。记录求和范围与递归变量如何对应 |
| 08 | M 6.1–6.2 选读求和例子 | 归纳证明有限奇数和等于 `oddSum n`，再调用第 4 课主定理。选做三角数版本 | 最终公式只需改写已有引理。画出定义、桥接引理、结论的依赖关系 |

```lean
open scoped BigOperators

theorem oddSum_eq_sum (n : ℕ) :
    oddSum n = ∑ i ∈ Finset.range n, (2*i + 1) := by
  sorry

theorem sum_odds (n : ℕ) :
    (∑ i ∈ Finset.range n, (2*i + 1)) = n^2 := by
  sorry
```

## 第 9～12 课 · 集合、函数与假设

| 课号 | 选读与技能 | 必做代码练习 | 验收与本课笔记 |
|---|---|---|---|
| 09 | M 4.1 | 用 `ext` 与双向蕴含证明交对并的分配律，再用现有引理重写 | 手写版可解释每一次分类讨论，比较两版所需的假设 |
| 10 | M 4.2 | 证明两个单射的复合仍为单射，再证明两个满射的复合仍为满射 | 在任意类型上成立。画出满射证明中两个见证的取得顺序 |
| 11 | M 4.1–4.2 | 证明原像保持交集，像对交集只有一个方向的包含。用布尔类型上的常值函数构造反例 | 取两个不相交的非空单点集，验证像的交非空，交的像为空 |
| 12 | M 4.2；复习 T 4 | 加入单射假设补齐第 11 课的等式，选做逆命题，即对所有集合保持交能推出单射 | 在证明中标出唯一需要单射的步骤，反例和正面定理一起保留 |

```lean
variable {α β : Type} (f : α → β) (s t : Set α)

example : f '' (s ∩ t) ⊆ (f '' s) ∩ (f '' t) := by
  sorry

example (hf : Function.Injective f) :
    f '' (s ∩ t) = (f '' s) ∩ (f '' t) := by
  sorry
```

## 实分析专题 · 第 13～15 课与选修第 16 课

建议熟悉实数、数列、绝对值与极限的直观含义。第 15 课完成从定义出发的证明，选修课再引入滤子和邻域。

| 课号 | 选读与技能 | 必做代码练习 | 验收与本课笔记 |
|---|---|---|---|
| 13 | M 3.6 | 定义下方的 `SeqLimit`，证明常值序列收敛。给出一个可行的 N | 闭卷写出量词顺序，解释 N 可以依赖哪些变量 |
| 14 | M 3.6；M 2 的不等式例子 | 从两个收敛假设中提取阈值，用 `max` 构造同时满足两个误差界的下标。另证距离三角不等式的绝对值版本 | 先分别验收两个辅助引理。选做：证明两列之和收敛 |
| 15 | M 3.3、3.6 | 反设 a ≠ b，取 ε = abs(a − b)/2，调用第 14 课引理得到矛盾 | 主证明不调用现成极限唯一性定理。标出严格不等号与正性条件 |
| 16（选修） | M 11.1；Mathlib 查询 `Metric.tendsto_nhds`、`Filter.eventually_atTop`、`tendsto_nhds_unique` | 用 `Filter.Tendsto` 重述并调用库定理证明唯一性。选做证明两种收敛定义等价 | 对照两版定理，列出 ε、N、最终成立和目标邻域的对应关系。等价性若未证明，单列为后续任务 |

```lean
def SeqLimit (u : ℕ → ℝ) (a : ℝ) : Prop :=
  ∀ ε : ℝ, 0 < ε → ∃ N : ℕ, ∀ n : ℕ, N ≤ n → |u n - a| < ε

theorem seqLimit_unique {u : ℕ → ℝ} {a b : ℝ}
    (ha : SeqLimit u a) (hb : SeqLimit u b) : a = b := by
  sorry

open Filter Topology

example {u : ℕ → ℝ} {a b : ℝ}
    (ha : Tendsto u atTop (𝓝 a)) (hb : Tendsto u atTop (𝓝 b)) :
    a = b := by
  sorry
```

## 仓库如何持续更新

源码按主题组织，课号用于导航。每个单元写一篇可持续修订的笔记，同一篇保留最有教学价值的报错与修复。避免每道小题新开一个文件。

| 课号 | 计划源码位置 | 配套内容与建议里程碑 |
|---|---|---|
| 01–04 | `LeanNotebook/Basics/Logic.lean`、`LeanNotebook/Basics/OddSquares.lean` | 更新现有奇数和笔记，解释归纳步骤。v0.1.0 |
| 05–08 | `LeanNotebook/Discrete/FiniteSums.lean` | 递归与有限和的对应表。v0.2.0 |
| 09–12 | `LeanNotebook/Sets/Images.lean` | 一个失败命题、一个反例、一条修正定理。v0.3.0 |
| 13–16 | `LeanNotebook/Analysis/SeqLimit.lean` | 两版极限唯一性证明对读。v0.4.0 |

### 课程练习与提交

1. **开题**　在本课笔记写明问题、预期类型和纸笔思路。记下尚未解决的子目标。
2. **编码**　练习时允许局部占位。完成的模块由根文件 `LeanNotebook.lean` 导入，确保构建覆盖。通用引理先在同一文件验证复用价值。
3. **验收**　配置项目后，使用 `lake env lean 路径/文件.lean` 检查本课文件，再用 `lake build` 检查整仓。检查警告与源码中的 `sorry`、`admit` 和自行添加的公理。对单元主定理运行 `#print axioms 定理名`，解释依赖并排除 `sorryAx`。不要仅凭构建成功勾选。
4. **提交**　按完成的内容提交，如 `feat: prove oddSum_sq by induction` 与 `docs: explain the successor case`。小改动可以合并。笔记注明已检查的文件、命令与结果。没有代码进展时可记录一个可复现的失败和下一步。
5. **复习**　从空白证明体重写关键引理。能复现、无占位、文档与代码一致后再考虑打标签。

### 未来启用 GitHub 后

- 计划在个人账号下公开教程，仓库名待定。发布前核对历史、作者邮箱和资料来源。当前只在本地维护。
- 按专题设置 GitHub Milestone，为需要跟踪的练习开 Issue，列出题面、验收条件和笔记链接。已完成的证明用提交关联并关闭，未解题转入后续清单。
- 首次配置时记录并提交 `lean-toolchain`、Lake 配置与依赖清单，忽略 `.lake/`。启用远程后再配置 CI，检查主分支和 PR 的完整构建及占位符。工具链升级单独提交，避免与证明修改混在一起。
- 有新成果时更新 README 的成果索引，链接到主定理和中文讲解。以能独立复现的专题为单位发布，保留未完成项。拓展练习可从第 16 课留下的等价性问题或连续映射保持序列极限开始。

### 进度表

**通用基础**

- [ ] 第 01 课 · 递归定义
- [ ] 第 02 课 · 命题
- [ ] 第 03 课 · 改写
- [ ] 第 04 课 · 奇数和
- [ ] 第 05 课 · 存在见证
- [ ] 第 06 课 · 三角数
- [ ] 第 07 课 · 有限求和
- [ ] 第 08 课 · 桥接引理
- [ ] 第 09 课 · 集合
- [ ] 第 10 课 · 函数
- [ ] 第 11 课 · 反例
- [ ] 第 12 课 · 单射

**实分析专题**

- [ ] 第 13 课 · 序列
- [ ] 第 14 课 · 共同阈值
- [ ] 第 15 课 · 唯一性
- [ ] 第 16 课 · 滤子（选修）

## 未来构想

[闯关地图与分支解锁](docs/level-map.md)仅作设计备忘，现有课程均可自由学习。

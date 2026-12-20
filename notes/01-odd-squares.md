# 01 · 前 n 个奇数之和

设 S(0) = 0，S(n + 1) = S(n) + (2n + 1)。目标是对任意自然数 n 证明 S(n) = n²。

## 纸笔证明

空和等于 0，结论对 n = 0 成立。假设 S(n) = n²，则

$$
S(n+1) = S(n) + (2n+1) = n^2 + 2n + 1 = (n+1)^2.
$$

由数学归纳法即得结论。

## 形式化练习

1. 给出递归定义，先算 S(0)、S(1)、S(4)，预期值为 0、1、16。
2. 写出归纳证明。展开一次递归后，找出可以用归纳假设改写的子项。
3. 将最后一步平方展开单独写成引理。记录哪些等式靠定义就能成立，哪些需要算术引理。

思考题：把递归增量换成 2n + 2，和式的闭式如何变化？

当前只完成纸笔证明，尚未用 Lean 检查。

## Week 1

**任务**　用 90 分钟理解递归定义怎样参与证明。先读 [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) 第 2 章函数与类型、第 6 章交互命令、第 8 章自然数递归。暂时跳过复杂递归。

### 先在纸上做

1. 写出从 `oddSum 4` 到 `oddSum 0` 的展开过程。在每一步旁边写出模式中 n 的实际值。
2. 判断下面两个断言能否仅靠展开定义得到。一个是 `oddSum (n+1) = oddSum n + (2*n+1)`，另一个是 `oddSum n = n^2`。解释变量 n 未知时，递归能展开到哪一步。
3. 把增量错写成 `2*(n+1)+1`，找出使结果与预期不符的最小输入。说明为什么只测 0 不够。

### 待验证的 Lean 草稿

```lean
namespace LeanNotebook

def oddSum : Nat → Nat
  | 0 => 0
  | n + 1 => oddSum n + (2 * n + 1)

#check oddSum
#eval oddSum 0
#eval oddSum 1
#eval oddSum 4

example : oddSum 0 = 0 := by rfl
example : oddSum 4 = 16 := by rfl

theorem oddSum_succ (n : Nat) :
    oddSum (n + 1) = oddSum n + (2 * n + 1) := by
  rfl

end LeanNotebook
```

先遮住代码，从记忆写一遍。将来在 `LeanNotebook/Basics/OddSquares.lean` 中检查。尝试删掉最后的 `rfl`，观察局部变量与待证目标，然后恢复证明。

| 项目 | 预测 | 实际检查 |
|---|---|---|
| 函数类型 | Nat → Nat | 待检查 |
| 三次求值 | 0、1、16 | 待检查 |
| 两个具体等式与后继公式 | 可由 rfl 验证 | 待检查 |

**复盘**　用自己的话解释一次求值、一条具体等式的证明和一个全称命题的证明有什么区别。下一周把命题写成函数类型，观察假设如何变成函数参数。

[返回学习路线](../ROADMAP.md)

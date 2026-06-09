![License](https://img.shields.io/badge/license-MIT-green)
![Codex Skill](https://img.shields.io/badge/Codex-Skill-blue)
![Version](https://img.shields.io/badge/version-v1.0-orange)
# Sun Tzu Strategy Advisor

## 孙子兵法战略决策顾问

> "夫未战而庙算胜者，得算多也；未战而庙算不胜者，得算少也。"
>
> ——《孙子兵法·计篇》

A Codex Skill for structured strategic decision-making based on Sun Tzu's Five Factors (五事), Seven Comparisons (七计), Temple Calculation (庙算), modern risk analysis, game theory, and scenario planning.

基于《孙子兵法》五事七计思想构建的 AI 战略决策辅助 Skill。

帮助个人、团队和企业在高不确定性环境下做出更高质量的决策。

---

# Why This Skill?

大多数 AI 决策建议存在三个问题：

* 直接给结论
* 缺少推理过程
* 无法量化风险

而《孙子兵法》两千多年前已经给出了经典答案：

> 胜兵先胜而后求战。

本 Skill 的目标不是替用户做决定，而是：

**提升决策质量。**

---

# Core Framework

## 五事（Five Factors）

| 维度      | 含义            |
| ------- | ------------- |
| 道 Dao   | 愿景、利益、信任是否一致  |
| 天 Tian  | 时机、政策、周期是否有利  |
| 地 Di    | 市场位置、竞争环境是否占优 |
| 将 Jiang | 核心领导者是否具备能力   |
| 法 Fa    | 组织系统是否支撑执行    |

---

## 七计（Seven Comparisons）

| 七计   |
| ---- |
| 主孰有道 |
| 将孰有能 |
| 天地孰得 |
| 法令孰行 |
| 兵众孰强 |
| 士卒孰练 |
| 赏罚孰明 |

用于评估双方相对优势。

---

## 庙算引擎（Temple Calculation Engine）

对多个方案进行量化比较：

* 胜率
* 风险
* 可逆性
* 时间成本
* 资源成本
* 后悔值（Regret）

最终输出：

* 最优方案
* 最稳方案
* 最激进方案

---

# Analysis Pipeline

```text
问题定义
    ↓
五事分析
    ↓
七计评估
    ↓
SWOT分析
    ↓
博弈论分析
    ↓
红队挑战
    ↓
情景推演
    ↓
风险矩阵
    ↓
决策建议
    ↓
执行计划
```

---

# Features

## Strategic Assessment

系统评估：

* 创业
* 跳槽
* 投资
* 合伙
* 产品立项
* 战略转型

---

## Risk Analysis

自动生成：

* 风险登记册
* 风险等级
* 风险缓释方案

---

## Red Team Review

主动寻找：

为什么这个决策会失败？

输出：

* 失败路径
* 被忽视的假设
* 关键预警信号

---

## Scenario Planning

自动生成：

* 乐观场景
* 基准场景
* 悲观场景
* 黑天鹅场景

---

## Cognitive Bias Detection

识别：

* 确认偏误
* 权威偏误
* 沉没成本谬误
* 幸存者偏差
* 近因偏差

---

# Example Use Cases

## 职业决策

```text
我是否应该离开当前公司，
加入一家 AI 创业公司？
```

---

## 创业决策

```text
我是否应该辞职创业？
```

---

## 投资决策

```text
我是否应该投资这个项目？
```

---

## 产品决策

```text
这个产品是否值得立项？
```

---

# Example Output

```text
Victory Score: 76%

Recommendation:
ACT

Top Risks:

1. Founder execution risk
2. Regulatory uncertainty
3. Customer acquisition cost

Top Actions:

1. Validate market demand
2. Build pilot program
3. Define stop-loss criteria
```

---

# Installation

Clone into Codex Skills directory:

```bash
mkdir -p ~/.codex/skills

git clone \
https://github.com/YOUR_USERNAME/sun-tzu-strategy-advisor.git \
~/.codex/skills/sun-tzu-strategy-advisor
```

Enable Skills:

```toml
[features]
skills = true
```

---

# Usage

Example:

```text
Use Sun Tzu Strategy Advisor.

Scenario:
Join an AI startup.

Goal:
Become department head within 3 years.

Constraint:
No salary reduction.

Risk tolerance:
Medium.
```

---

# Repository Structure

```text
sun-tzu-strategy-advisor/
├── SKILL.md
├── README.md
├── LICENSE
├── references/
├── templates/
└── examples/
```

---

# Roadmap

## v1.0

* Five Factors
* Seven Comparisons
* SWOT
* Risk Matrix

## v1.1

* Temple Calculation Engine
* Sensitivity Analysis

## v1.2

* Historical Case Matching

## v2.0

* Multi-Agent Strategic Debate
* Automatic Market Research
* Competitive Intelligence

---

# Disclaimer

This project is a decision-support tool.

It is not legal, financial, medical, or investment advice.

Users remain responsible for final decisions.

---

# License

MIT License

Free for personal and commercial use.

---

# Contributing

Issues, pull requests, and strategic framework improvements are welcome.

欢迎提交：

* Bug
* 新框架
* 历史案例库
* 风险模型
* Prompt 优化建议

共同打造最强战略决策 Skill。

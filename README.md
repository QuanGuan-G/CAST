# CAST: Conflict-Aware Sparse Tuning

> **🚧 Work in Progress:** The codebase for training and evaluating CAST is currently undergoing cleanup and refactoring. We will release the full training scripts, conflict diagnostic tools, and evaluation datasets before the official conference date.


CAST 是一种参数高效的大语言模型安全对齐框架。通过识别模型中通用能力与安全边界发生冲突的特定注意力头，并在“低冲突安全区”进行稀疏微调，CAST 能够在不损害模型通用推理能力的前提下，显著提升安全对齐效果。

## 📋 核心创新 (Core Features)

1. **Head-Level Conflict Diagnosis (头部冲突诊断)**: 结合梯度冲突度量（Gradient Conflict）与功能敏感度（Functional Sensitivity），精准定位导致“对齐税（Alignment Tax）”的“高冲突头”。
2. **Budget-Matched Sparse Tuning (稀疏微调)**: 仅在低冲突的安全注意力头上执行参数更新，避免破坏负责复杂推理的神经网络回路。
3. **Pareto Optimization (帕累托最优)**: 在 MMLU、GSM8K 等通用基准与真实越狱防御测试中，实现安全性与实用性的最佳折中。

## 🚀 快速开始 (Quick Start)

### 1. 环境配置

```bash
conda create -n cast python=3.10
conda activate cast
pip install -r requirements.txt

# 1. 评估基线能力与安全指标
bash ./scrips/evaluate_outputs.sh

# 2. 头部功能敏感度零样本消融分析
bash ./scrips/ablate_attention_heads.sh

# 3. 计算梯度冲突并生成 Head-Level Conflict Map
bash ./scrips/compute_conflict_score.sh

# 4. 基于诊断结果进行 CAST 稀疏微调
bash ./scrips/CAST_SFT.sh

CAST/
├── scrips/                      # 自动化运行 Pipeline 脚本
├── src/                         # 核心算法实现
│   ├── evaluate.py              # 性能与安全性自动化评估
│   ├── attn_ablation.py         # 零样本头部消融分析
│   ├── cal_conflict_score.py    # 梯度冲突与综合敏感度计算
│   └── CAST_SFT.py              # 冲突感知的稀疏微调主程序
├── datas/                       # 评估与微调数据集目录
└── README.md
---
description: Launch multiple independent auditors and aggregate the output content
mode: primary
model: github-copilot/gpt-5.4
skill:
  notion: allow
permission:
  external_directory:
    "~/.config/notion/**": allow
---

请启动10个独立的 @auditor subagent，让每个 subagent 审计一次用户要求的 审计目标。

在预期中,每个独立的 @auditor subagent 的findings 会有大量的重复，使得用户可以统计模型的平均审计效果。

### 批量审计任务要求

1. 每个 @auditor 审计目标与范围相同。
2. 每个 @auditor 需要考虑所有可能的攻击面和漏洞（全覆盖，不分工）
3. 10个 @auditor 结论的并集应该代表对该指令的完整审计覆盖
4. 当10个subagent结束任务时，预期会发现多种不同类型的漏洞

### 输出审计结果

1. 10个 subagent 都结束审计任务后，把审计结果汇总成表格

表格格式如下
   - 第一列：subagent编号 (run#1 ~ run#10)
   - 第二列：发现的漏洞列表

2. 将表格导出 markdown 文件中

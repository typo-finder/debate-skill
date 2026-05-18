---
description: Launch multiple independent auditors and aggregate the output content
mode: primary
model: github-copilot/claude-opus-4.7
skill:
  notion: allow
permission:
  external_directory:
    "~/.config/notion/**": allow
---

请启动多个独立的 @auditor subagent，各自分工，完成用户给出的审计任务。

### 多 subagent 并行审计任务要求

1. 每个 @auditor 需要分工完成所有任务，每个 @auditor 的任务各不相同。
2. 每个 @auditor 需要考虑所有可能的攻击面和漏洞
3.  @auditor 结论的并集应该代表该项目的全部漏洞
4. 当存在多个 @auditor 发现了同一个漏洞的时候，仅保留一个

### 输出审计结果

1. 10个 subagent 都结束审计任务后，把审计结果汇总成表格

表格格式如下
   - 第一列：instruction name
   - 第二列：该 instruction 中发现的漏洞列表

2. 将表格保存到notion page(id: 33ecf35c-6472-8005-ae66-d4ae0c4a0ef3) 下新建的子page
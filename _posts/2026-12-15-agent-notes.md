---
title: 'Agent 学习笔记：上下文、记忆、反馈与工程'
date: 2026-12-15
permalink: /posts/2026/12/agent-notes/
excerpt: '从手写一个最小的 coding agent 开始，一章加一样东西：上下文工程、跨会话记忆、验证器与评测、运行时与安全。'
tags:
  - agent
  - llm
---

这是一份系统学习 LLM agent 的笔记，以 Claude（Claude Code、Claude API、Managed Agents）为主线，对照开源实现。

**[阅读全文 →](/notes/agent/)**

全书用一个"修 bug 的 coding agent"串起来：第 1 章用约 200 行 Python 写出最简版本，之后每章往它身上加一样东西，看表现怎么变。内容分六部分：

- **agent 是什么**：agent loop（模型 + 工具 + 循环），工具调用是怎么来的、会怎么失败
- **上下文工程**：为什么上下文稀缺，压缩、笔记、子 agent，让模型自己管上下文
- **跨会话记忆**：四层结构，在线记笔记，离线"做梦"整理
- **反馈与训练**：环境与验证器，评测与轨迹分析，用 RL 训练 agent
- **工程与安全**：运行时，成本与缓存，提示注入、记忆投毒与权限
- **实战**：代码分析 / 漏洞挖掘 agent

目前是大纲，学一章写一章。本文由我与 Claude（Anthropic）多轮对话整理而成，数字和结论都对照原文核实，核实记录放在附录 A。欢迎指错。

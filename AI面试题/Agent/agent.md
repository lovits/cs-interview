# 01｜ Agent面试题

[公众号@小林面试笔记](https://xiaolinnote.com)agent小于 1 分钟约 28 字2026/4/24

---

## 目录

- [Agent 面试题介绍](agent__agent_info.md)
- [1. 什么是 Agent？与大模型有什么本质不同？](agent__1_whatisagent.md)
- [2. Agent 的基本架构由哪些核心组件构成？](agent__2_components.md)
- [3. Workflow，Agent，Tools 这三个的概念和区别介绍一下？](agent__3_workflow_tools.md)
- [4. 了解哪些其他的 Agent 设计范式？Agent 和 Workflow的区别是什么？](agent__4_patterns.md)
- [5. Agent 推理模式有哪些？ReAct 是啥？具体是怎么实现的？](agent__5_react.md)
- [6. ReAct、Plan-and-Execute、Reflection 三种范式有什么核心区别？实际项目中该如何选型？](agent__6_three_patterns.md)
- [7. 复杂任务怎么做的任务拆分？为什么要拆分？效果如何提升？](agent__7_tasksplit.md)
- [8. 请你介绍一下 AI Agent 的记忆机制，并说明在实际开发中应该如何设计记忆模块？](agent__8_memory.md)
- [9. Agent 的长短期记忆系统怎么做的？记忆是怎么存的？粒度是多少？怎么用的？](agent__9_memory_storage.md)
- [10. 什么是 Multi-Agent？](agent__10_multiagent.md)
- [11. 说说 Single-Agent 和 Multi-Agent 的设计方案？](agent__11_single_multi.md)
- [12. Agent 记忆压缩通常有哪些方法？](agent__12_memcompress.md)
- [13. 在工程实践中，为什么有时候选择「手搓」Agent，而不是直接用成熟框架？](agent__13_handcode.md)
- [14. 如何赋予 LLM 规划能力？](agent__14_planning.md)
- [15. 讲讲 Agent 的反思机制？为什么要用反思？具体怎么实现？](agent__15_reflection.md)
- [16. 如何设计多 Agent 的协作与动态切换机制？](agent__16_collab.md)
- [17. Agent 的上下文工程怎么设计？](agent__17_context_engineering.md)
- [18. Agent 的多轮对话状态如何管理？如何防止跑偏并支持中断恢复？](agent__18_session_state.md)
- [19. 如何评估一个 Agent 的效果？评测集和指标怎么设计？](agent__19_evaluation.md)
- [20. Agent 为什么会出现路径震荡、重复调用和死循环？怎么检测和治理？](agent__20_loop_stability.md)
- [21. 线上 Agent 延迟明显升高时，如何通过 Trace 定位和优化？](agent__21_agent_latency_trace.md)
- [22. Multi-Agent 系统如何处理子 Agent 超时、失联和并发修改冲突？](agent__22_multi_agent_resilience.md)
- [23. Agent 的「任务幻觉」是什么？如何避免没有执行工具却声称任务已经完成？](agent__23_task_hallucination.md)
- [24. 大模型或 Agent 连接数据库时，如何防止越权、敏感数据泄漏和查询幻觉？](agent__24_database_security.md)
- [25. Agent Harness 是什么？](agent__25_harness.md)
- [26. 如何设计一个完整的 Agent Harness？](agent__26_harness_design.md)
- [27. Agent 的自进化机制如何实现？](agent__27_self_evolution.md)
- [28. Agent 应该在什么情况下请求人工确认？](agent__28_human_confirmation.md)
- [29. Agent 的上下文压缩阈值应该如何确定？](agent__29_context_compression_threshold.md)
- [30. 相同输入为什么会得到不同的 Agent 执行结果？](agent__30_execution_variance.md)
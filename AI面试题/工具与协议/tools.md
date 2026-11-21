# 03｜ LLM工具调用面试题

[公众号@小林面试笔记](https://xiaolinnote.com)Tools小于 1 分钟约 36 字2026/5/11

---

## 目录

- [LLM工具调用面试题介绍](tools__tools_info.md)
- [1. 什么是 Function Calling ？原理是什么？](tools__1_function_calling.md)
- [2. LLM 是如何学会调用外部工具的？](tools__2_llm_tool_learning.md)
- [3. 大模型的 Function Call 能力是怎么训练出来的？](tools__3_fc_training.md)
- [4. 什么是 MCP（模型上下文协议）？讲讲它的核心内容？](tools__4_what_is_mcp.md)
- [5. MCP 由哪几部分组成？](tools__5_mcp_components.md)
- [6. MCP 和 Function Calling 有什么区别？有没有实际跑过 MCP？](tools__6_mcp_vs_fc.md)
- [7. Function Calling 也属于工具调用，请问什么场景下使用 Function Calling，什么场景下使用 MCP？](tools__7_fc_vs_mcp_usage.md)
- [8. 为什么有些特定的推理模型不支持 MCP 协议？](tools__8_reasoning_no_mcp.md)
- [9. Skill 是什么？](tools__9_skill.md)
- [10. MCP 和 Agent Skill 的区别是什么？](tools__10_mcp_vs_skill.md)
- [11. Function Calling、Skill、MCP 这三个有什么区别？](tools__11_fc_skill_mcp.md)
- [12. 什么是 A2A 协议？它和 MCP 协议的区别是什么？](tools__12_a2a_protocol.md)
- [13. MCP 协议通常采用什么通信方式？](tools__13_mcp_transport.md)
- [14. 说说 WebSocket 和 SSE 通信的区别及局限性？](tools__14_sse_vs_websocket.md)
- [15. 为什么要用 WebRTC 协议？它和 WebSocket（WS）在 AI 对话流中的核心差异是什么？](tools__15_webrtc_vs_ws.md)
- [16. 有没有用过大模型的网关框架？网关层解决了什么问题？](tools__16_llm_gateway.md)
- [17. 工具很多时，Agent 如何做 Tool Routing，减少 Token 并避免选错工具？](tools__17_tool_routing.md)
- [18. 工具调用格式非法、参数错误、超时或失败时，Agent 如何容错？](tools__18_tool_reliability.md)
- [19. 为什么要把 Agent 的工具执行流程封装成 CLI？](tools__19_cli_packaging.md)
- [20. Agent 接入工具时应该如何选择 CLI 或 MCP？](tools__20_cli_vs_mcp.md)
- [21. Agent 的代码执行沙箱应该如何设计？](tools__21_execution_sandbox.md)
- [22. Agent 的 Skill 加载机制是如何实现的？](tools__22_skill_loading.md)
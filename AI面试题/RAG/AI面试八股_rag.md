# 02｜ RAG面试题

[公众号@小林面试笔记](https://xiaolinnote.com)RAG小于 1 分钟约 30 字2026/5/11

---

## 目录

- [RAG 面试题介绍](rag__rag_info.md)
- [1. 什么是 RAG？详细描述一个完整 RAG 系统的详细工作流程？](rag__1_whatisrag.md)
- [2. 大模型的 RAG 主要用来解决什么问题？](rag__2_rag_problems.md)
- [3. 相比直接微调 LLM，RAG 解决了什么问题？微调和 RAG 各自的优劣势是什么？](rag__3_rag_vs_finetune.md)
- [4. RAG 中的文档是怎么存的？粒度是多大？详细说说文档切割（Chunking）策略？](rag__4_chunking.md)
- [5. 怎么规避语义被切割掉的问题？](rag__5_semantic_cuts.md)
- [6. 在 RAG 中 Embedding 究竟是什么？如何选择和评估一个 Embedding 模型？](rag__6_embedding.md)
- [7. Embedding 有哪几种算法你了解过吗？](rag__7_embedding_algos.md)
- [8. 什么是向量数据库？有没有做过向量数据库的对比选型？](rag__8_vectordb.md)
- [9. 讲讲你用的向量数据库？数据量级是多大？性能如何？遇到过性能瓶颈吗？](rag__9_vectordb_practice.md)
- [10. 你使用 RAG 给大模型一个输入，系统是怎样的工作流程？](rag__10_online_workflow.md)
- [11. 请你介绍一下向量检索和关键词检索的区别？](rag__11_retrieval_types.md)
- [12. 如何润色用户的 Query（Query Rewrite）？目的是什么？](rag__12_query_rewrite.md)
- [13. 什么是多路召回？具体怎么做？](rag__13_multi_retrieval.md)
- [14. RAG 检索优化策略有哪些？](rag__14_retrieval_opt.md)
- [15. 了解哪些更复杂的 RAG 范式？](rag__15_advanced_paradigms.md)
- [16. 在什么场景下，你会选择使用图数据库来增强传统的向量检索？](rag__16_graph_db.md)
- [17. 如何规避 RAG 系统中大模型的幻觉？](rag__17_hallucination.md)
- [18. 怎么量化你的 RAG 效果？](rag__18_evaluation.md)
- [19. RAG 知识库如何实现动态与持续更新？](rag__19_dynamic_update.md)
- [20. 在实际落地中，你觉得 RAG 最难的地方是哪里？](rag__20_hardest_parts.md)
- [21. 不同来源的文档发生知识冲突时，RAG 应该信谁？](rag__21_knowledge_conflict.md)
- [22. 上下文窗口很大时为什么还需要 RAG？](rag__22_rag_long_context.md)
- [23. RAG 与 Agent 自主文件检索应该如何选型？](rag__23_rag_vs_file_search.md)
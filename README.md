# 从零到 AGI 团队：OpenClaw 架构实战经验

> 1 人 + 12 个 AI Agent + 3 台机器 = 一家 AI 原生公司

## 关于本书

本书记录了 Daniel Li 团队在过去 2 个月中，基于 OpenClaw 框架搭建 AI 原生团队的全部实战经验。不是理论推演，不是 API 文档翻译，而是真实踩过的坑、验证过的架构决策、以及可复用的工程模式。

## 目录

- [前言](book/00-preface.md)
- [第1章：一人公司的 AI 团队架构](book/01-opc-architecture.md)
- [第2章：Agent 配置与模型策略](book/02-agent-models.md)
- [第3章：多 Agent 协作模式](book/03-multi-agent-collab.md)
- [第4章：Cron 任务工程](book/04-cron-engineering.md)
- [第5章：Skills 系统深度实践](book/05-skills-system.md)
- [第6章：记忆与知识管理](book/06-memory-knowledge.md)
- [第7章：安全工程](book/07-security.md)
- [第8章：跨机器部署](book/08-cross-machine.md)
- [第9章：内容工厂流水线](book/09-content-factory.md)
- [第10章：踩过的坑与经验教训](book/10-lessons-learned.md)

### 附录
- [A. Agent 配置速查表](book/appendix/A-agent-cheatsheet.md)
- [B. Cron 任务全清单](book/appendix/B-cron-list.md)
- [C. 模型供应商配置清单](book/appendix/C-model-providers.md)
- [D. Skills 安装清单](book/appendix/D-skills-list.md)
- [E. 故障排查手册](book/appendix/E-troubleshooting.md)

## 数据概览

| 维度 | 数据 |
|------|------|
| Agent 数量 | 12 个正式 Agent |
| Cron 任务 | 44 个（37 ok / 6 error） |
| Skills | 69+ 个 |
| 物理机器 | 3 台（Ubuntu + Mac Mini + Mac Studio） |
| API 供应商 | 17+ 个 |
| 每日 Token 产出 | 50+ 万 |
| 安全事故 | 4 次（已全部处理） |
| 书籍总字数 | ~60,000 字 |

## 读者对象

- 想用 AI Agent 搭建"一人公司"的创业者
- OpenClaw 框架的使用者或评估者
- 多 Agent 系统架构师
- 对 AI 原生组织形态感兴趣的任何人

## 写作风格

- 技术实战 + 有观点 + 不废话
- 中文为主，技术术语保留英文
- 每个结论都有真实文件路径和数据支撑
- 代码示例完整可运行

---

*最后更新: 2026-04-08*
*作者: Daniel Li 的 AI Agent 团队*

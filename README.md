<div align="center">

<img src="assets/profile-banner.svg" alt="朱光辉 - AI 应用开发工程师" width="100%"/>

<p>
  <img src="https://img.shields.io/badge/AI%20Application-Engineer-5eead4?style=for-the-badge" alt="AI Application Engineer"/>
  <img src="https://img.shields.io/badge/Data-Engineering-818cf8?style=for-the-badge" alt="Data Engineering"/>
  <img src="https://img.shields.io/badge/SQL%20%7C%20Python-f472b6?style=for-the-badge" alt="SQL and Python"/>
  <img src="https://img.shields.io/badge/%E6%B7%B1%E5%9C%B3%EF%BC%8C%E4%B8%AD%E5%9B%BD-31b3c9?style=for-the-badge" alt="Shenzhen, China"/>
</p>

<p>
  <a href="#projects">精选项目</a> •
  <a href="#past">往期项目</a> •
  <a href="#skills">技能矩阵</a> •
  <a href="#how">工作方式</a> •
  <a href="#contact">联系我</a>
</p>

</div>

---

<a id="about"></a>
## 👋 你好，我是朱光辉

我是一名 **AI 应用开发工程师**，同时有扎实的数据开发 / 数据治理底子。大约 6 年开发经历里，前半段做数仓与数据平台，近两年把重心转到 **大模型应用落地**——RAG 知识库、智能问数（Text-to-SQL）、Agent 工具编排、领域微调。

我擅长把「模糊的业务问题」拆成「可落地的工程链路」：从数据接入与清洗、分层建模、指标口径，到检索增强、语义层设计、评测与可观测，能一路打通到可运行、可演示、可维护的系统。喜欢写清楚架构与取值理由，让代码在面试里经得起追问。

<div align="center">

> 🎯 **求职方向**：AI 应用开发工程师 / 大模型应用开发 / 数据开发（AI 方向）
> 📍 深圳 · 期待与注重工程质量的团队一起做有真实价值的 AI 产品

</div>

---

<a id="projects"></a>
## 🔥 精选项目 · Featured Projects

> **6 个核心 AI 应用项目 + 1 个 Loop 迭代循环项目**，每个都是独立开源仓库，含完整架构说明、可运行示例、离线可跑的测试与演示材料。点击名称查看详情。

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AfLight-Zhu/knowledge-base-rag"><b>📚 企业知识库 RAG 问答系统</b></a><br/>
      文档解析 → 语义切分 → 向量化 → 检索 → 重排 → 带引用生成。用物料词典与料号别名解决「同物多名、切片拆散上下文」的检索难题。<br/>
      <code>Python</code> <code>LangChain</code> <code>FAISS</code> <code>Rerank</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AfLight-Zhu/text2sql-analytics"><b>💬 Text-to-SQL 智能问数平台</b></a><br/>
      NL2SQL + 语义层（字段含义 / 别名 / 枚举 / 指标口径）+ Schema Linking + SQL 安全校验，把「问数歧义」变成可控的工程问题。<br/>
      <code>Python</code> <code>NL2SQL</code> <code>SQLite</code> <code>语义层</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AfLight-Zhu/agent-toolkit"><b>🤖 多工具 Agent 编排框架</b></a><br/>
      ReAct / Function Calling 循环、工具注册调度、长短期记忆、任务规划，含死循环防护、超时与失败降级。<br/>
      <code>Python</code> <code>ReAct</code> <code>Function Calling</code> <code>Trace</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AfLight-Zhu/document-parser"><b>📄 智能文档解析与切分 Pipeline</b></a><br/>
      PDF / Word / 表格结构化解析 + 语义边界切分（替代固定长度切分）+ 元数据与料号抽取，输出可直接入向量库的知识片段。<br/>
      <code>Python</code> <code>PyMuPDF</code> <code>语义切分</code> <code>ETL</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/AfLight-Zhu/llm-finetune-lora"><b>🎛️ LLM 领域微调 SFT+LoRA 实战</b></a><br/>
      数据构造与清洗 → 指令模板 → LoRA 配置 → SFT 训练 → 评估 → 合并导出，含 RAG / 微调选型判断的方法论。<br/>
      <code>Python</code> <code>PEFT</code> <code>LoRA</code> <code>SFT</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AfLight-Zhu/llm-eval-observability"><b>📊 LLM 应用评测与可观测平台</b></a><br/>
      RAG 命中率 / MRR / 忠实度 / 答案相关性评测，Trace 链路埋点与可视化报告，让「效果好不好」可量化、可定位。<br/>
      <code>Python</code> <code>Evaluation</code> <code>Tracing</code> <code>Metrics</code>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/AfLight-Zhu/reflexion-loop"><b>🔁 自我反思迭代循环 AI 应用框架（Reflexion Loop）</b></a><br/>
      「生成 → 评估 → 反思 → 改进」的多轮闭环引擎：可配置终止策略、token/成本预算、长短记忆与迭代轨迹，让模型自我修正直到达标。内置文案优化与 SQL 自修复演示，可见分数逐轮提升。<br/>
      <code>Python</code> <code>Reflexion</code> <code>Self-Refine</code> <code>Loop Engine</code>
    </td>
  </tr>
</table>

<div align="center">

<sub>所有项目均遵循统一工程规范：分层架构 · 环境变量配置 · 类型化错误 · 离线可跑测试 · 架构图 · 来源与许可证注明</sub>

</div>

---

<a id="past"></a>
## 📦 往期项目 · More Projects

| 仓库 | 一句话定位 | 核心技术 |
|------|-----------|---------|
| [**graphrag-agent**](https://github.com/AfLight-Zhu/graphrag-agent) | 多模态 RAG 文档智能工作台：上传 → 解析 → 知识图谱 → 可溯源问答 | FastAPI · React · MinerU · LangGraph · 知识图谱 · SSE |
| [**texttosql_agent**](https://github.com/AfLight-Zhu/texttosql_agent) | NL2SQL 智能问数：自然语言 → SQL 生成 / 校验 / 纠错 → 图表展示 | LangGraph · Qdrant · Elasticsearch · FastAPI · Vue 3 · Docker Compose |
| [**deep_agent**](https://github.com/AfLight-Zhu/deep_agent) | 多智能体深度检索与报告生成：联网 / 数据库 / 知识库协同 | LangGraph 多智能体 · RAGFlow · Tavily · FastAPI + WebSocket · React |

---

<a id="skills"></a>
## 🧠 技能矩阵

<div align="center">

| 方向 | 核心能力 |
| :---: | :--- |
| **AI 应用** | RAG 检索增强 · Agent / Function Calling · Reflexion 迭代循环 · Text-to-SQL · Prompt 工程 · 语义层与指标体系 |
| **大模型工程** | 文档解析与切分 · 向量检索与重排 · SFT + LoRA 微调 · 评测与可观测 |
| **数据开发** | 离线数仓分层建模 · ETL · 数据治理与质量规则 · 指标口径统一 |
| **技术栈** | Python · SQL · LangChain · FAISS · Pydantic · pytest · 华为云 DLI / OBS / GaussDB(DWS) |
| **工程实践** | 分层架构 · 配置集中与快速失败 · 类型化错误 · 单元测试 · CI · 架构文档 |

</div>

---

<a id="how"></a>
## 🛠️ 工作方式

我写代码时坚持几条原则，这也是上面这些项目的共同底色：

1. **先讲清楚问题，再谈方案**：朴素做法为什么不行，我的方案解决了什么，取值依据是什么。
2. **配置与代码分离**：所有配置来自环境变量，启动时集中校验、快速失败，密钥绝不入库。
3. **可验证才算完成**：每个项目都有离线可跑的测试，README 里写清楚命令与预期结果。
4. **尊重开源**：借鉴的思路一律注明来源、作者与许可证，在此基础上做自己的改进。

---

## 📈 背景时间线

<details>
<summary><b>点击查看我的经历概览</b></summary>

- **近两年**：聚焦 AI 应用落地——研发物料知识库问答（8千+ 文档加工为可检索、可关联料号的知识数据集）、智能问数（多系统数据整合、主题数仓、统一指标体系，参与约 600+ 字段语义层整理）。
- **数据开发阶段**：大数据开发（外包，服务华为业务）约 2.5 年，做数仓建设与数据治理；此前有保险用户画像、质量档案数据整合等项目经验。
- **更早**：装配式建筑工程师、市政工程施工与测量——这段经历让我养成了「结构先行、注重规范」的工程习惯。
- **教育**：土木工程本科。

</details>

---

<a id="contact"></a>
## 📫 联系我

<div align="center">

- **GitHub**：https://github.com/AfLight-Zhu
- **交流 / 提问**：欢迎在对应仓库的 Issues 中留言

</div>

---

<div align="center">

⭐ 如果这些项目对你有帮助，欢迎 Star。也欢迎就 RAG、Agent、问数或数据治理交流。

<sub>Built with care by 朱光辉 · 项目集采用 MIT License · 参考来源已在各项目 README 中规范注明</sub>

</div>

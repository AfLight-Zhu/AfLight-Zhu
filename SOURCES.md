# 调研来源与设计借鉴（SOURCES）

本文件记录打造本 GitHub 主页与三仓库展示体系时参考的公开来源。
**说明**：以下均为对信息层级、组织结构、设计思路的中文归纳，**未复制任何原文句子**。
README 文案为本仓库独立撰写。

---

## 1. LangChain — langchain-ai/langchain

- **URL**：https://github.com/langchain-ai/langchain
- **许可证**：MIT License（见仓库 LICENSE；README 徽章链接至 https://opensource.org/licenses/MIT）
- **借鉴点**：
  - 顶部用一组状态徽章（许可证、下载量、版本）快速建立可信度；本主页改用静态定位/经验徽章，不展示任何伪造指标。
  - “一句话定位 → Quickstart 最小示例 → 生态矩阵 → 为什么选择 → 文档/贡献入口”的递进式信息层级，被用于本项目三个 README 的章节排序参考。
  - 以“生态/相关项目”列表引导读者跳转，本主页据此设计了「精选项目」表格作为三仓库的统一入口。

## 2. LangGraph — langchain-ai/langgraph

- **URL**：https://github.com/langchain-ai/langgraph
- **许可证**：MIT License（README 徽章链接至 https://opensource.org/licenses/MIT）
- **借鉴点**：
  - 用一句精炼定位说明技术层次（低层编排 / 有状态 Agent），启发本主页用“4 年经验 + 专注方向”的一句话定位。
  - “特性列表 + 文档入口 + 致谢（Acknowledgements）”的收尾方式，被三个项目的致谢/ATTRIBUTIONS 结构借鉴。
  - 强调“可恢复执行、人在回路、记忆、可调试”等工程属性，启发本主页「工程实践」小节突出可追溯与可验证。

## 3. FastAPI — fastapi/fastapi

- **URL**：https://github.com/fastapi/fastapi
- **许可证**：MIT License（README 末尾明确标注）
- **借鉴点**：
  - 经典“首页式 README”结构：徽章 → 定位 → 特性 → 安装 → 最小示例 → 运行验证 → 进阶 → 许可证。三个参考仓库的 README 均遵循这一层级。
  - “从安装到能跑起来”的低门槛路径，启发本项目 README 提供无需外部密钥即可执行的离线测试命令。
  - 结尾以许可证收束的规范，被用于三个项目 README 的收尾。

## 4. vLLM — vllm-project/vllm

- **URL**：https://github.com/vllm-project/vllm
- **许可证**：Apache License 2.0（项目 LICENSE 文件）
- **借鉴点**：
  - 居中 Logo + 居中标语 + 一排资源链接（文档/博客/论文/论坛）的顶部布局，启发本主页采用居中标题区与克制的表情符号使用。
  - 将“联系方式”按用途分流（技术问题用 Issue、社区讨论用论坛、安全披露用专用通道），启发本主页只保留 GitHub 主页 + Issue 两类联系入口。
  - “About / Getting Started / Contributing / Citation / Contact”的清晰分节，作为长 README 可读性的参考。

## 5. RAGFlow — infiniflow/ragflow

- **URL**：https://github.com/infiniflow/ragflow
- **许可证**：Apache License 2.0（项目 LICENSE 文件）
- **借鉴点**：
  - 以“产品定位一句话”统领全篇，并维护多语言 README（README_zh 等），启发本项目 README 采用中英双语标题与定位。
  - 用特性清单组织 RAG 引擎能力的做法，启发 graphrag-agent README 按“上传→索引→图谱→问答”能力链分层叙述。
  - 顶部状态与版本信息集中展示，启发本主页统一使用徽章而非散落文字。

## 6. GitHub 官方文档 — Managing your profile README

- **URL**：https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme
- **许可证/版权**：GitHub 官方文档，内容版权归 GitHub, Inc.（非开源许可证）；本文件仅归纳其规范要点，未复制原文句子。
- **借鉴点**：
  - 显示条件：仓库名须与用户名一致、仓库公开、根目录含非空 `README.md`。这正是本仓库 `AfLight-Zhu/AfLight-Zhu` 的用途。
  - 官方建议可包含“关于我”、引以为豪的贡献及其背景、社区帮助指引；可使用 GFM 排版与表情符号。本主页据此设置定位、精选项目与联系方式三段。
  - 通过 GitHub Flavored Markdown 进行排版，表情符号与图片可用于美化但应服务于可读性——本主页遵循“少量、克制”的原则。

---

## 许可证与署名规范小结

- 三个项目源码均采用 **MIT License**，并在 README 末尾标注；依赖与框架的来源统一记录在各自仓库的 `ATTRIBUTIONS.md`。
- 本主页所有徽章为 shields.io 静态生成的文案徽章，不包含任何自动拉取的 star 数、下载量或提交活跃度等动态指标。
- 参考来源在此统一署名，正文不复制原文句子，遵守“参考结构而非照抄文案”的约束。

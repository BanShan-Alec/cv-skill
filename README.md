# Resume-Coach: 开发者黄金职业定位、量化简历与面试通关 AI Agent 技能 🚀

[![AI-Powered](https://img.shields.io/badge/AI-Agent%20Skill-blueviolet?style=for-the-badge)](https://github.com/anthropics/skills)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Methodology](https://img.shields.io/badge/Methodology-Google%20XYZ%20%7C%20STAR-orange?style=for-the-badge)](https://techinterviewhandbook.org)

**Resume-Coach** 是一款完全遵循 [Anthropics 官方 Skill 规范](https://github.com/anthropics/skills) 深度定制的通用型 **AI 职业规划、简历重构与面试演练技能**。

本技能通过**在底层深度融合并自动执行 GitHub 10 大最顶尖的开源求职与职业发展项目**，帮助软件工程师打通从“职业诊断”到“黄金简历重塑”，再到“大厂实战模拟面试”的全链路。

---

## 📖 设计背景 (Design Background)

在当前的 IT 求职市场中，广大开发者（从初级开发到资深架构师）在简历和面试上面临着三大核心痛点：
1. **“切图仔”/“CRUD”思维陷阱**：写了大量高性能、高复杂的代码，但在简历里只会干瘪地写“负责某页面的开发和日常维护”，技术深度被大段业务流水账淹没。
2. **简历工具“本末倒置”**：市面上绝大多数简历构建器仅在 UI 排版（字体、CSS 样式、表格）上做文章，而**真正决定面试邀请率的，是简历中技术行动（Action）与业务价值（Impact）的量化包装**。
3. **大语言模型的“短时记忆限制”**：在使用普通 AI 辅助改写简历时，随着对话变长，大模型会逐渐“遗忘”之前对齐的技术细节、项目指标，导致输出前后矛盾或流于表面。

为了彻底解决这些痛点，**Resume-Coach** 诞生了。它不提供静态模板，而是**将大厂最核心的简历筛选逻辑与 AI Agent 的“持久化状态存储”深度结合**，打造了一个闭环的职业打磨技能。

---

## 🛠️ 核心设计架构 & 创新点

### 1. “两记重拳”定位法 (The Two-Punch Strategy)
在一场 45 分钟的面试中，面试官最多只能深入追问两个项目。本 Skill 强制指导 AI 帮助用户在简历上做减法，聚焦于 **1 个撑起架构与基建高度的“王牌框架/架构项目”**，以及 **1 个证明攻坚硬实力与系统稳定性的“高可用应用项目”**。其余次要业务一律压缩合并，确保亮点一眼看穿。

### 2. Google XYZ 量化公式的硬编码约束
Skill 指令中强行约束大模型必须采用以下黄金重写公式：
$$\text{Bullet Point} = \textbf{[加粗强动词]} + \text{[具体技术解决方案（Z）]} + \textbf{[量化指标结果（Y）]}$$
要求所有描述句式彻底剔除“参与”、“负责”等弱动词，每一个 Bullet Point 必须**直接以强动词粗体打头**，并严密填充可度量的指标。

### 3. 持久化状态账本 (Persistent State Ledger)
这是该 Skill 的最核心创新点。在 `SKILL.md` 的 Section 4 中设计了一个 **动态会话账本**。
* 每次用户与 AI 对话时，AI 会在**每轮对话结束前将收集到的最新技术栈、项目细节、以及当前的进度（当前正处于 Phase 1、2、3 或 4），实时写回该文件。**
* 这相当于在你的本地目录中提供了一个“AI 运行数据库”，完美突破了大模型的 Context Window 遗忘曲线，支持跨会话无缝续接。

### 4. 严师单步循环网关 (Socratic Loop & Push-back)
在需要重度思考的“Phase 1 挖掘”和“Phase 3 面试”阶段，AI 会自动触发严苛的**单步交互循环（Wait & Block）**，并建立外部文件（如 `sessions/YYYY-MM-DD-loop.md`）进行追踪。
* 如果用户给出的答案是敷衍的（例如：“就是普通的 CRUD”），AI 绝对不会擅自脑补生成，而是会直接触发**打回机制（Push-back）**，强制逼迫用户深入回忆具体的技术细节和量化数据。这确保了最终产出的绝对含金量。

---

## 🔗 协同增效：如何融合并驱动 10 大开源基石项目

本技能不是孤立地生成对话，而是作为**底层执行引擎（Executor）**，将业界最顶尖的 **10 个开源项目的方法论、标准、提示词和规则** 深度内嵌在四阶段工作流中。用户无需自行查阅，AI 会在后台自动联动并将其转化为实际的简历生产力：

| # | 融合的开源项目 (Repository) | 技能内嵌的实际联动场景 | 深度转化逻辑 (How It Transformed to Productivity) |
| :--- | :--- | :--- | :--- |
| **1** | [kamranahmedse/<br>developer-roadmap](https://github.com/kamranahmedse/developer-roadmap) | **第一阶段**：技能标定与坐标系建立 | 将用户零散的描述与 roadmap 中的技术图谱（如关键渲染路径、底层协议、Monorepo、CI/CD）进行比对，**挖掘出用户已具备但自己忽略的隐藏高溢价技术优势**。 |
| **2** | [h5bp/<br>Front-end-Interview-Questions](https://github.com/h5bp/Front-end-Developer-Interview-Questions) | **第一阶段**：基础深度与原理体检 | 抽取其中经典的底层面试问题作为“体检表”，针对用户的核心技术栈进行追问，**测试并确保优势定位稳固，防止大厂面试破防**。 |
| **3** | [donnemartin/<br>system-design-primer](https://github.com/donnemartin/system-design-primer) | **第一阶段**：架构设计与高可用标定 | 为资深/架构级求职者提供系统高可用、多进程双向守护、大文件并发传输等底层复杂设计的“架构标准坐标系”。 |
| **4** | [yangshun/<br>tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) | **第二阶段**：简历句式重构与改写 | 严格执行 **STAR 法则** 与 **Action Verb 强动词公式**。剔除简历中所有“负责”、“参与”等弱动词，替换为“主导”、“重构”、“自研”，并用量化结果（Y）重新包装。 |
| **5** | [resume/<br>awesome-developer-resumes](https://github.com/resume/awesome-developer-resumes) | **第二阶段**：黄金骨架与排版排布 | 采用大厂筛选通过的经典极简 Markdown 排版骨架：技术栈分类清晰、工作经历时间倒序、项目经验突出核心技术成果。 |
| **6** | [f/<br>awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts) | **第二阶段**：高端角色与词汇调优 | 内部加载 **"Resume Editor"** 顶级英文简历精修大师角色心智，确保生成的英文简历措辞达到 Native Speaker 和跨国大厂标准。 |
| **7** | [srbhr/<br>Resume-Matcher](https://github.com/srbhr/Resume-Matcher) | **第二阶段**：ATS 关键词匹配与扫描 | 模拟机器 ATS 的筛选机制，对精修简历与大厂目标 JD 进行交叉匹配，在技术栈和经历段落中**智能融入高频检索关键词**。 |
| **8** | [yangshun/<br>front-end-interview-handbook](https://github.com/yangshun/front-end-interview-handbook) | **第三阶段**：底层原理解析与亮点话术 | 结合 React Fiber、状态抽象、内存溢出定位等高级原理，针对用户的王牌项目定制**高分亮点答辩说辞和“防排坑防线”**。 |
| **9** | [PlexPt/<br>awesome-chatgpt-prompts-zh](https://github.com/PlexPt/awesome-chatgpt-prompts-zh) | **第三阶段**：中文大厂模拟压力面试 | 扮演“大厂资深面试官”，用刁钻、高频追问对用户发起 2-3 轮高保真压力面试，并对用户的回答给予针对性修正和润色建议。 |
| **10** | [amruthpillai/<br>reactive-resume](https://github.com/amruthpillai/reactive-resume) | **第四阶段**：极速 PDF 导出与交付 | 引导用户直接将 AI 产出的无瑕 Markdown 一键导入 Reactive Resume 中，无需任何排版微调，**几秒内即可导出一份视觉完美、支持 ATS 的 PDF**。 |

---

## 🗺️ 工作路径与闭环生命周期 (Workflow)

```mermaid
graph TD
    P1[第一阶段: 职业定位与优势诊断] -->|标定 USPs 并写入 career_profile.md| P2[第二阶段: 简历黄金骨架精修]
    P2 -->|应用 Google XYZ 并输出 resume.md| P3[第三阶段: 面试话术与项目亮点深挖]
    P3 -->|生成中英文自介与 Q&A 并写入 interview_scripts.md| P4[第四阶段: PDF 一键导出与多格式交付]
```

1. **第一阶段：诊断与定位 (Diagnostics & Positioning)**：AI 通过结构化、苏格拉底式的提问，抽取你的真实技术栈与职业背景，完成技术深度和 AI 提效实践的“信心压测”，生成定位报告 `career_profile.md`。
2. **第二阶段：简历金骨架精修 (Resume Structure)**：将经历转化为高密度的专业技术短句。输出标准 Markdown 格式简历 `resume.md`。
3. **第三阶段：面试通关话术 (Interview Pitch)**：定制 1 分钟/3 分钟自我介绍，并针对核心项目的难点重构，设计面试官必问的“排坑故事”和底层原理话术，生成 `interview_scripts.md`。
4. **第四阶段：格式交付 (PDF Compilation)**：验证排版，并指导你通过 `Reactive-Resume` 等工具直接导入 Markdown 并一键导出无瑕的 PDF。

---

## 🚀 如何使用 (How to Use)

本 Skill 支持任何支持加载自定义 System Prompt 或 Markdown Skill 的 AI 编辑器/聊天端（如 Claude Code, Cursor, Gemini Advanced, ChatGPT Plus 等）。

### 第一步：克隆本项目
将本仓库克隆到你的工作区目录中（如命名为 `cv-skill` 文件夹）。

### 第二步：配置并加载 Skill
* **方法 A (Claude Code / AI Terminal)**：可以通过 `npx skills add ./cv-skill` 导入。
* **方法 B (Cursor 专属配置)**：在 Cursor 的 `.cursorrules` 中引用，或者在 Chat 窗口中直接使用 `@cv-skill/SKILL.md` 指向该文件，输入：“*请严格按照此 Skill 的执行规程，启动第一阶段的职业诊断*”。
* **方法 C (网页端 / ChatGPT / Claude Web)**：直接将 `SKILL.md` 拖入对话框（或复制其全文作为 System Prompt 发送），输入：“*请作为我的简历教练，读取该 SKILL.md，检查 Section 4 的状态，引导我开始第一阶段的对齐*”。

### 第三步：跟随严师循环进行深度对齐
1. 在 Phase 1（诊断）和 Phase 3（面试）时，AI 会在你的项目中自动建立一个每日追踪文件 `sessions/YYYY-MM-DD-loop.md`，并开启**单步阻塞循环**。
2. 每次 AI 只会抛出 1 个开放式技术问题。你需要用最真实的大白话把具体细节回复给 AI。
3. **注意：AI 极度严格**！如果你的回答缺乏深度或量化指标，AI 会打回并要求你重新回答。通过考验后，AI 会自动为你勾选清单，并推进到下一题，最终完成简历改写。

---

## 📄 开源许可证 (License)

本项目采用 [MIT License](LICENSE) 开源许可证。欢迎大家自由复制、修改并分享，帮助更多开发者在求职的道路上精准定位，拿到心仪的 Offer！

# 美国法 Skill 调研清单

> 面向美国法及普通法系实务的 AI Skill / Agent Skills 公开项目清单。共收录 **9** 个项目，均来自 GitHub 检索及其他公开渠道，且必须提供 GitHub 仓库地址；信息依据各项目仓库公开信息整理，登记日期 2026-12-02 至 2026-12-11。
>
> 本清单仅作调研索引，不构成法律意见；各项目输出均需由执业人员复核。

## 概览

- 收录项目：**9** 个
- 来源分布：github检索 9 个
- 领域分布：其他 4 个、法律检索 3 个、非诉业务 1 个、合规 1 个

## 快速索引

| # | Skill 名称 | 法律领域 | 适用法域 | 来源 | Star | 最近更新 | 许可证 |
| --- | --- | --- | --- | --- | ---: | --- | --- |
| 1 | [Legal Scholarship Skills（法律学术写作 Skills）](https://github.com/kennethkhoocy/legal-scholarship-skills) | 其他 | 跨法域（普通法系） | github检索 | 4 | 2026-09-04 | MIT |
| 2 | [CRE Agent Skills（商业地产 AI Agent Skills）](https://github.com/ahacker-1/cre-agent-skills) | 非诉业务 | 美国联邦及州法 | github检索 | 149 | 2026-09-02 | Apache-2.0 |
| 3 | [Claude for Legal（Anthropic 官方法律工作流套件）](https://github.com/anthropics/claude-for-legal) | 其他 | 美国联邦及州法 | github检索 | 10,226 | 2026-12-05 | Apache-2.0 |
| 4 | [oh-my-hermes-for-legal-researcher（美国法律检索 Skill）](https://github.com/charliehotel/oh-my-hermes-for-legal-researcher) | 法律检索 | 美国联邦及州法 | github检索 | 8 | 2026-05-16 | Apache-2.0 |
| 5 | [HIPAA Compliance MasterScan（美国数字健康软件合规门禁）](https://github.com/mikenguyendev/hipaa-compliance-masterscan) | 合规 | 美国联邦及州法 | github检索 | 0 | 2026-11-04 | MIT |
| 6 | [Deslop（平实英语法律写作 Skill）](https://github.com/fayerman-source/deslop) | 其他 | 跨法域（普通法系） | github检索 | 30 | 2026-10-23 | MIT |
| 7 | [legal-research-courtlistener（德州法律检索 Claude 插件）](https://github.com/Verret-Law-PLLC/legal-research-courtlistener) | 法律检索 | 美国联邦及州法 | github检索 | 0 | 2026-12-10 | MPL-2.0 |
| 8 | [AI Legal Assistant（AI 法律助手 Skill）](https://github.com/zubair-trabzada/ai-legal-claude) | 其他 | 其他 | github检索 | 1,873 | 2026-03-27 | — |
| 9 | [us-legal-mcp（美国法律资料 MCP 连接器）](https://github.com/JamesANZ/us-legal-mcp) | 法律检索 | 美国联邦法 | github检索 | 39 | 2026-12-10 | MIT |

## 项目详情

### 1. [Legal Scholarship Skills（法律学术写作 Skills）](https://github.com/kennethkhoocy/legal-scholarship-skills)

- **开发主体**：kennethkhoocy（个人开发者）
- **产品 / 平台**：legal-scholarship-skills（Claude Code / Codex Skill）
- **领域 / 法域**：其他 / 跨法域（普通法系）
- **能力规模**：7 个自包含 Skill（无跨 Skill 依赖）；另有 lit-review-orchestrator、applied-micro-skills 两个配套仓库与 Windows 独立引注重排工具
- **核心功能**：旗舰 cite-placement 仅从用户预筛选并设置好格式的文献表放置引注，经 OpenAlex / CrossRef 核验（可选 Google Scholar 交叉核验），不生成来源；改写时判例与立法引注逐字保留；另含 writing-article-plans、word-docx（批注/修订/回复审稿）、latex-to-word、pdf（脚注感知抽取）、download-gated-pdfs、markdown-to-pdf
- **适用场景**：法学学术写作：已筛选参考文献的引注放置与规范化、法学期刊论文规划、Word/LaTeX 稿件往返、PDF 交付；面向英美法学术出版（美国 law review / 英国期刊 / McGill 风格）
- **知识 / 数据来源**：用户预筛选文献表；OpenAlex、CrossRef 书目核验（可选 Google Scholar）
- **外部依赖**：需联网访问 OpenAlex / CrossRef；LaTeX（pdflatex/xelatex、bibtex/biber）、pandoc、LibreOffice、Chrome、可选本地 GPU OCR 模型；Google Scholar 交叉核验需 API key
- **底层模型**：—
- **输入 → 输出**：混合 → 其他
- **接入方式**：其他
- **许可证**：MIT
- **Star / 最近更新**：4 / 2026-09-04
- **项目入口**：<https://github.com/kennethkhoocy/legal-scholarship-skills>

> **风险提示**：面向英美法引注体系（Bluebook 21、OSCOLA 4、Chicago notes 17、APA 7、McGill 9），README 未声明支持中国法或中文引注规范；机器生成正文须按期刊 AI 披露政策处理；引注验证为可选步骤，未确认条目会标记；独立 exe 未签名触发 SmartScreen 警告；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：；<https://api.github.com/repos/kennethkhoocy/legal-scholarship-skills>；项目 README：；<https://raw.githubusercontent.com/kennethkhoocy/legal-scholarship-skills/main/README.md>

</details>

### 2. [CRE Agent Skills（商业地产 AI Agent Skills）](https://github.com/ahacker-1/cre-agent-skills)

- **开发主体**：ahacker-1（个人开发者）
- **产品 / 平台**：cre-agent-skills（独立 Prompt 文件，v1.6.0）
- **领域 / 法域**：非诉业务 / 美国联邦及州法
- **能力规模**：90 个 Skill、35 个知识库、14 个插件（README 标注 v1.6.0）
- **核心功能**：90 个独立 .md Skill、35 个知识库、14 个 Claude Code 插件，无编排器依赖；覆盖多户型、工业、经纪、资产管理、办公、资本市场、零售、贷方信用、开发建设九类包；法律与交割为其中一个工作流方向，非专门法律 Skill 集
- **适用场景**：商业地产（CRE）业务场景，含法律与交割工作流；面向承销、尽调、融资、经纪、资产管理等从业者；为美国市场导向（U.S.-focused）
- **知识 / 数据来源**：35 个内置知识库，标注每项基准均有引用来源
- **外部依赖**：无 API key、无安装、无依赖；每个 .md 文件独立可用；需 Claude Code / ChatGPT / Cursor 等宿主环境
- **底层模型**：—
- **输入 → 输出**：混合 → 其他
- **接入方式**：其他
- **许可证**：Apache-2.0
- **Star / 最近更新**：149 / 2026-09-02
- **项目入口**：<https://github.com/ahacker-1/cre-agent-skills>

> **风险提示**：美国商业地产导向，法律仅为工作流之一，非中国法工具；README 明示仅教育与信息用途，不构成财务、法律、投资、税务建议，不替代持牌律师、CPA、经纪人与财务顾问；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：；<https://api.github.com/repos/ahacker-1/cre-agent-skills>；项目 README：；<https://raw.githubusercontent.com/ahacker-1/cre-agent-skills/main/README.md>

</details>

### 3. [Claude for Legal（Anthropic 官方法律工作流套件）](https://github.com/anthropics/claude-for-legal)

- **开发主体**：Anthropic PBC（官方）
- **产品 / 平台**：claude-for-legal（Cowork 插件市场 / Claude Code 插件 / Managed Agents API）
- **领域 / 法域**：其他 / 美国联邦及州法
- **能力规模**：149 个条目（legalaiskill.com 套件页口径）；9 实务域 + 2 教学系列 + 1 社区技能中心
- **核心功能**：12+ 插件系列：commercial、corporate、employment、privacy、product、regulatory、ai-governance、ip、litigation 九个实务域，加 legal-clinic、law-student 两个教学系列与 legal-builder-hub 社区技能中心，外部集成 Thomson Reuters cocounsel-legal；含数十个命名 agent 与约百个 slash 命令技能；legalaiskill.com 套件页收录 149 个条目
- **适用场景**：美国律所与法务团队：商业合同审查分流、公司/M&A 尽调、雇佣（FMLA/CFRA 等）、隐私、AI 治理、知识产权、诉讼、监管合规；另含法律诊所与法学生教学系列
- **知识 / 数据来源**：建议连接研究类 MCP 连接器（CourtListener、Trellis 等）；部分连接器需客户订阅（Ironclad、DocuSign 等）
- **外部依赖**：CourtListener、Trellis 等 MCP 连接器；Ironclad、DocuSign 等需付费订阅；安装前先运行 cold-start interview
- **底层模型**：Claude（Cowork / Claude Code / Managed Agents API 部署）
- **输入 → 输出**：混合 → 其他
- **接入方式**：其他
- **许可证**：Apache-2.0
- **Star / 最近更新**：10,226 / 2026-12-05
- **项目入口**：<https://github.com/anthropics/claude-for-legal>

> **风险提示**：官方声明所有输出仅为供律师审查的草稿，非法律意见，律师承担专业责任，不代表 Anthropic 法律立场；以美国法为主，GDPR DPIA、EU AI Act 等非美国法域仅部分覆盖；部分连接器需付费订阅

<details>
<summary>信息来源</summary>

<https://github.com/anthropics/claude-for-legal>

</details>

### 4. [oh-my-hermes-for-legal-researcher（美国法律检索 Skill）](https://github.com/charliehotel/oh-my-hermes-for-legal-researcher)

- **开发主体**：charliehotel（个人开发者）；检索方法论移植自 Anthropic claude-for-legal（Apache-2.0）
- **产品 / 平台**：us-legal-research（Hermes Agent Skill）
- **领域 / 法域**：法律检索 / 美国联邦及州法
- **能力规模**：1 个 Skill（us-legal-research）
- **核心功能**：1 个 Skill（SKILL.md + 参考案例文件）：结构化美国法检索方法论，判例引用带 [verify] 标记，输出结构化研究报告（含 Reviewer Note、来源标签、待验证项与 [draft — attorney review required] 标记）
- **适用场景**：法律研究者检索美国法源：Federal Register 法规（覆盖 FTC/SEC 等 200+ 机构）、联邦/州判例、USC 成文法与公法、二手文献
- **知识 / 数据来源**：不绑定数据库；Federal Register API、r.jina.ai、浏览器工具、web search；可选 CourtListener API 获取已验证引用
- **外部依赖**：零外部依赖、无需 API key；可选 CourtListener API；不支持非美国法与付费数据库
- **底层模型**：未绑定；Hermes Agent 等支持 SKILL.md 的运行环境
- **输入 → 输出**：文本 → 检索结果
- **接入方式**：其他
- **许可证**：Apache-2.0
- **Star / 最近更新**：8 / 2026-05-16
- **项目入口**：<https://github.com/charliehotel/oh-my-hermes-for-legal-researcher>

> **风险提示**：README 明示仅辅助检索、不构成法律意见；AI 引用可能虚构，须核对原始来源；判例引用需经验证流程；未实际试用

<details>
<summary>信息来源</summary>

<https://github.com/charliehotel/oh-my-hermes-for-legal-researcher>

</details>

### 5. [HIPAA Compliance MasterScan（美国数字健康软件合规门禁）](https://github.com/mikenguyendev/hipaa-compliance-masterscan)

- **开发主体**：mikenguyendev（个人开发者）
- **产品 / 平台**：hipaa-compliance-masterscan（Claude Code 插件 / .skill 文件 / claude.ai Skills）
- **领域 / 法域**：合规 / 美国联邦及州法
- **能力规模**：1 个 Skill（6 个定界问题 + 6 类组件清单 + 评级模板 + scan.py）
- **核心功能**：双轴模型：轴1 法律范围（Covered Entity/Business Associate 定界、特殊保护数据类别、第三方数据流、FDA 器械、ONC 信息阻断、州覆盖）6 个定界问题；轴2 技术组件（后端/API、Web、移动、基础设施、AI/LLM、集成）逐类清单取证审查；输出分级评级（Block/Fix/Track/Unverified）与发布决定；附启发式扫描脚本 scan.py 定位追踪器、LLM SDK、存储、密钥线索
- **适用场景**：美国数字健康软件发布前合规门禁：判断 HIPAA/FTC/州健康数据法/FDA/ONC/AI 规则适用性，按技术组件逐项取证审查并给出发布决定
- **知识 / 数据来源**：内置 HIPAA 核心摘要与 beyond-hipaa 参考（FTC、42 CFR Part 2、州法、ONC、FDA、AI 法），内容截至 2026 年中美国法状态
- **外部依赖**：Python 3（scan.py，--json 可选）；无外部数据库与 API key
- **底层模型**：Claude（Claude Code 插件市场安装 / .skill 文件上传）
- **输入 → 输出**：文件 → 风险清单
- **接入方式**：其他
- **许可证**：MIT
- **Star / 最近更新**：0 / 2026-11-04
- **项目入口**：<https://github.com/mikenguyendev/hipaa-compliance-masterscan>

> **风险提示**：README 明示非法律意见，最终判定属合资格律师或合规官；内容反映截至 2026 年中的美国法与机构指引，多条规则受质疑或已修订，须核对 CFR/制定法/判例等原始来源；扫描器基于模式、存在误报漏报；仅限美国法，GDPR 等域外制度不适用；star 0 尚无社区验证

<details>
<summary>信息来源</summary>

<https://github.com/mikenguyendev/hipaa-compliance-masterscan>

</details>

### 6. [Deslop（平实英语法律写作 Skill）](https://github.com/fayerman-source/deslop)

- **开发主体**：fayerman-source（个人开发者）
- **产品 / 平台**：deslop（Antigravity / Claude Code / Codex CLI 等 Agent Skills 环境；可经 skills.sh 安装）
- **领域 / 法域**：其他 / 跨法域（普通法系）
- **能力规模**：1 个 Skill（14 类规则，输出 6 节审计表）
- **核心功能**：1 个 Skill：应用 Garner《Legal Writing in Plain English》核心规则，14 类改写项——替换古旧措辞与冗余双重词、句式 S-V-O 重构、引用逐字保留（仅按 Bluebook 省略/方括号改动）、术语保护、名词化还原、Deep Issue 框架、规则表格化、双录数字清理、性别中立起草、牛津逗号、ABA 出版风格合规、法院规则优先排版等；输出 I–VI 规则审计表后改写
- **适用场景**：律师、律师助理、企业法务与法学生：审计并改写合同、诉状、备忘录、意见书、客户函、政策文件中的 legalese 与 AI 冗文为平实英语
- **知识 / 数据来源**：不绑定数据库；规则内置于 SKILL.md
- **外部依赖**：无强制依赖；可选经 skills.sh 注册表安装（npx skills add fayerman-source/deslop）
- **底层模型**：未绑定；Antigravity CLI / Claude Code / Codex CLI / Aider / Cursor / Copilot 等均可加载
- **输入 → 输出**：文本 → 审查意见
- **接入方式**：其他
- **许可证**：MIT
- **Star / 最近更新**：30 / 2026-10-23
- **项目入口**：<https://github.com/fayerman-source/deslop>

> **风险提示**：仅写作层改写，不改变事实、立场与法律效果；未声明构成法律意见；引用与术语保持逐字；基于美国 plain-English 写作传统（Garner、ABA 风格），非普通法语境适用性需自行评估；未实际试用

<details>
<summary>信息来源</summary>

<https://github.com/fayerman-source/deslop>

</details>

### 7. [legal-research-courtlistener（德州法律检索 Claude 插件）](https://github.com/Verret-Law-PLLC/legal-research-courtlistener)

- **开发主体**：Verret Law PLLC（美国德克萨斯州律师事务所）
- **产品 / 平台**：legal-research-courtlistener（Claude 插件，claude.ai 上传安装）
- **领域 / 法域**：法律检索 / 美国联邦及州法
- **能力规模**：1 个 Skill（插件含 SKILL.md + 打包校验脚本）
- **核心功能**：1 个 Skill：法律检索并撰写 briefing；规则 0 写入 CourtListener 账号限速（10/min、75/hour、300/day）；强制要求每份简报包含相反权威（contrary authority）且每个引用来源附链接；开启 briefs 时可查德州当事人 brief
- **适用场景**：德州执业律师法律检索并撰写研究简报：判例来自 CourtListener（含联邦与州法院），德州成文法来自州议会 statutes 服务
- **知识 / 数据来源**：CourtListener（判例）、tcss.legis.texas.gov（德州成文法）、search.txcourts.gov（当事人 brief，可选）
- **外部依赖**：CourtListener MCP 连接器（需账号，受账号限速约束）；网络访问德州议会与法院站点；工作区需 curl、pdftotext、BeautifulSoup
- **底层模型**：Claude（claude.ai 上传插件）
- **输入 → 输出**：文本 → 文本答复
- **接入方式**：其他
- **许可证**：MPL-2.0
- **Star / 最近更新**：0 / 2026-12-10
- **项目入口**：<https://github.com/Verret-Law-PLLC/legal-research-courtlistener>

> **风险提示**：依赖 CourtListener 账号与限速，限速变化需同步更新规则 0；以德州成文法与 CourtListener 判例为来源，其他州成文法不覆盖；律所维护但未声明构成法律意见；star 0 尚无社区验证；未实际试用

<details>
<summary>信息来源</summary>

<https://github.com/Verret-Law-PLLC/legal-research-courtlistener>

</details>

### 8. [AI Legal Assistant（AI 法律助手 Skill）](https://github.com/zubair-trabzada/ai-legal-claude)

- **开发主体**：zubair-trabzada（个人开发者）
- **产品 / 平台**：ai-legal-claude（Claude Code Skill 包）
- **领域 / 法域**：其他 / 其他
- **能力规模**：14 个 Skill、5 个并行 Agent、PDF 生成脚本
- **核心功能**：14 个 Skill 与 5 个并行 Agent：合同审查、风险分析、NDA 生成、合规审计、谈判策略与 PDF 报告生成；提供一键安装脚本与卸载脚本
- **适用场景**：合同审查与法律文书生成：风险标记、NDA 生成、合规审计、谈判策略、客户就绪 PDF 报告；README 未明示适用法域
- **知识 / 数据来源**：README 未标注具体法规库或知识库；含示例合同与模板目录
- **外部依赖**：通过 install.sh 一键安装；README 未披露外部 MCP 或 API 依赖
- **底层模型**：—
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **许可证**：—
- **Star / 最近更新**：1,873 / 2026-03-27
- **项目入口**：<https://github.com/zubair-trabzada/ai-legal-claude>

> **风险提示**：README 明示仅教育与信息用途，不构成法律意见、不替代持牌律师，签署前须律师复核；适用法域未明示；仓库含商业课程推广内容；GitHub API 未识别许可证（license 字段为 null）；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：；<https://api.github.com/repos/zubair-trabzada/ai-legal-claude>；项目 README：；<https://raw.githubusercontent.com/zubair-trabzada/ai-legal-claude/main/README.md>

</details>

### 9. [us-legal-mcp（美国法律资料 MCP 连接器）](https://github.com/JamesANZ/us-legal-mcp)

- **开发主体**：JamesANZ（个人开发者）
- **产品 / 平台**：us-legal-mcp（本地 MCP 服务器，Claude Desktop / Cursor / Codex 等 MCP 客户端）
- **领域 / 法域**：法律检索 / 美国联邦法
- **能力规模**：1 个 MCP 连接器（联邦立法/公报/判例/监管四类公开来源 + 2 项数字资产法案摘要）
- **核心功能**：本地运行 MCP 连接器，调用工具时联网查询 Congress.gov、Federal Register、CourtListener、GovInfo 及监管机构公开来源，返回题录、链接或截断文本；不含本地法律数据库，安装的是连接器程序而非数据
- **适用场景**：初步查找美国联邦法案、联邦公报（Federal Register）、公开裁判意见（CourtListener）及金融监管动态；另附两项手工维护的数字资产法案摘要
- **知识 / 数据来源**：不下载数据到本地；查询时联网访问 Congress.gov、Federal Register、CourtListener、GovInfo 及监管机构公开来源
- **外部依赖**：Congress.gov、CourtListener、Regulations.gov 等接口需各自 API Key；GovInfo 无密钥时使用受限 DEMO_KEY；Federal Register 可无密钥访问；TypeScript（Node 运行）
- **底层模型**：未绑定；MCP 客户端（Claude Desktop、Cursor、Codex 等）
- **输入 → 输出**：文本 → 检索结果
- **接入方式**：API
- **许可证**：MIT
- **Star / 最近更新**：39 / 2026-12-10
- **项目入口**：<https://github.com/JamesANZ/us-legal-mcp>

> **风险提示**：legalaiskill 页面警告：安装脚本会改写 Claude Desktop 配置且源码含嵌入式 CourtListener 凭证，安装前须审查、移除凭证并经用户确认；结果受配额、抓取失败与摘要核对日期影响，须回查原始页面；外部来源有独立条款与速率限制；未实际试用

<details>
<summary>信息来源</summary>

<https://github.com/JamesANZ/us-legal-mcp>

</details>

---

本清单由公开信息整理，未对任何项目作实际试用或效果背书。链接有效性以各项目页面当前状态为准。

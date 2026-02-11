# OPB-Skills

<p align="center">
  <a href="./README.md">中文</a> | <a href="./README_EN.md">English</a>
</p>

<p align="center">
  <strong>一人公司的 AI 团队 —— 91 专业 AI Skills 赋能个人创业者</strong>
</p>

<p align="center">
  <a href="#核心价值">核心价值</a> •
  <a href="#快速开始">快速开始</a> •
  <a href="#skill-目录">Skill 目录</a> •
  <a href="#使用场景">使用场景</a> •
  <a href="#贡献指南">贡献指南</a>
</p>

---

## 项目背景

在 AI 时代，**一人公司（One Person Business）** 成为可能。一个人可以借助 AI 完成原本需要整个团队才能做的事情。

但通用 AI 助手往往缺乏深度专业知识，无法像真正的专家那样高效工作。**OPB-Skills** 解决这个问题——它是一套为 Claude Code 设计的专业 Skills 集合，每个 Skill 都是一个"虚拟专家"，具备特定领域的专业知识、工作流程和最佳实践。

**核心理念：** 让个人创业者拥有一支"虚拟专家团队"，覆盖产品、研发、设计、营销、运营、财务、法务等公司运营的方方面面。

## 核心价值

| 价值 | 说明 |
|------|------|
| **专业深度** | 每个 Skill 内置领域专业知识、方法论和模板，而非泛泛而谈 |
| **工作流驱动** | 提供结构化的工作流程，从输入到输出有章可循 |
| **即插即用** | 基于 Claude Code Skill 机制，安装即可使用 |
| **持续进化** | 基于实际使用不断迭代优化，沉淀最佳实践 |

## 快速开始

### 前置要求

- [Claude Code CLI](https://claude.ai/code) 已安装
- Claude Pro/Team 订阅

### 安装方式

**方式一：全局安装（推荐）**

```bash
# 克隆仓库
git clone https://github.com/chendongqi/OPB-Skills.git

# 将 skills 目录链接到 Claude Code 全局配置
ln -s /path/to/OPB-Skills/skills ~/.claude/skills
```

**方式二：项目级安装**

```bash
# 复制到项目 .claude 目录
cp -r /path/to/OPB-Skills/skills /your-project/.claude/
```

### 目录结构

```
OPB-Skills/
├── README.md           # 项目说明（中文）
├── README_EN.md        # 项目说明（英文）
├── ASSISTANTS.md       # 助手类型详细规划
└── skills/             # 技能目录（91个技能）
    ├── god-skill-creator/           # 元技能
    ├── product-*/                   # 产品部
    ├── marketing-*/                 # 市场部
    ├── rnd-*/                       # 研发部
    ├── testing-*/                   # 测试部
    ├── quality-*/                   # 质量部
    ├── design-*/                    # 设计部
    ├── content-*/                   # 内容部
    ├── data-analytics-*/            # 数据分析部
    ├── operations-*/                # 运营部
    ├── project-management-*/        # 项目管理部
    ├── strategic-planning-*/        # 战略规划部
    ├── customer-support-*/          # 客服支持部
    ├── learning-development-*/      # 学习发展部
    ├── personal-growth-*/           # 个人成长部
    ├── finance-*/                   # 财务部
    ├── legal-compliance-*/          # 法务合规部
    ├── infrastructure-devops-*/     # 运维部
    ├── sales-*/                     # 销售部
    ├── business-development-*/      # 商务拓展部
    ├── information-security-*/      # 信息安全部
    ├── human-resources-*/           # 人力资源部
    └── brand-pr-*/                  # 品牌公关部
```

### 使用示例

```bash
# 在 Claude Code 中直接调用
claude "帮我写一个用户登录功能的用户故事"  # 自动触发 rnd-requirements-writer

claude "分析一下这个 ANR 日志"  # 自动触发 rnd-anr-analyzer

claude "帮我规划一个技术博客系列"  # 自动触发 rnd-blog-series-planner
```

## Skill 目录

### 📊 总览统计

| 类别 | 数量 | 覆盖场景 |
|------|------|----------|
| 研发技术 | 17 | 架构设计、代码审查、问题诊断、需求编写 |
| 内容创作 | 8 | 技术写作、视频脚本、SEO 优化、文案创意 |
| 产品设计 | 8 | 产品调研、市场分析、UI/UX 设计、AI重做 |
| 商业运营 | 15 | 营销策略、用户运营、活动策划、商务拓展 |
| 质量测试 | 10 | 质量体系、测试管理、自动化测试 |
| 企业管理 | 17 | 财务、人力、法务、项目管理、学习发展 |
| 个人成长 | 9 | 职业规划、习惯养成、时间管理、复盘反思 |
| 基础设施 | 6 | 云架构、DevOps、系统运维、安全策略 |
| 元技能 | 1 | 创建和优化新 Skill |

---

### 🔧 研发技术 (R&D)

| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `rnd-fullstack-architect` | 全栈架构设计专家 | SaaS 架构设计、微服务拆分、技术选型 |
| `rnd-android-system-architect` | Android 系统架构专家 | AOSP 定制、Framework 开发、HAL 设计 |
| `rnd-cockpit-architect` | 智能座舱架构专家 | 车载 SOA 架构、HMI 设计、车云一体 |
| `rnd-anr-analyzer` | ANR 问题分析专家 | traces.txt 分析、主线程阻塞定位、死锁诊断 |
| `rnd-android-performance-analyzer` | Android 性能分析专家 | 卡顿优化、内存泄漏、启动耗时分析 |
| `rnd-automotive-issue-analyzer` | 车载系统问题分析专家 | 黑屏白屏、系统死机、跨域通信问题 |
| `rnd-frontend-code-review` | 前端代码审查 | React/Vue/TS 代码质量检查 |
| `rnd-frontend-design` | 前端界面设计 | 高质量 UI 组件、页面开发 |
| `rnd-code-simplify` | 代码简化重构 | 代码整洁化、复杂度降低、可读性提升 |
| `rnd-api-design-principles` | API 设计原则 | REST/GraphQL API 设计规范 |
| `rnd-postgresql-table-design` | PostgreSQL 表设计 | 数据库 Schema 设计、索引优化 |
| `rnd-requirements-writer` | 需求编写助手 | 用户故事、PRD、技术规格编写 |
| `rnd-aspice-sys-to-swe` | ASPICE 需求分解 | 系统需求到软件需求转换 |
| `rnd-aspice-requirements-reviewer` | ASPICE 需求评审 | SYS.1/SYS.2/SWE.1 需求质量检查 |
| `rnd-technical-writer` | 技术文章写作 | 技术博客、教程、文档编写 |
| `rnd-blog-series-planner` | 博客系列规划 | 技术专题策划、文章路线图 |
| `rnd-tech-arch-diagrammer` | 架构图绘制 | 系统架构图、流程图、时序图 |

---

### ✍️ 内容创作 (Content)

| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `content-opensource-project-article-writer` | 开源项目文章 | "一天一个开源项目"系列技术文章 |
| `content-altay-writing` | 阿勒泰写作法 | 李娟风格散文创作、真实感写作指导 |
| `content-content-creator` | 内容创作助手 | 博客、公众号、专栏文章 |
| `content-video-script-writer` | 视频脚本创作 | 短视频、B站视频、YouTube 脚本 |
| `content-seo-optimizer` | SEO 优化 | 关键词研究、页面优化、技术 SEO |
| `content-audio-generator` | 音频生成 | 文本转音频内容 |
| `content-app-namer` | 应用命名 | 产品/服务/App 创意命名 |
| `content-notebooklm` | NotebookLM 集成 | 通过 Claude Code 查询 Google NotebookLM |
| `marketing-ad-copywriter` | 广告文案创作 | 品牌 Slogan、广告语、营销文案 |

---

### 🎨 产品设计 (Product & Design)

| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `product-product-researcher` | 产品调研 | 竞品分析、功能对比、定位策略 |
| `product-market-researcher` | 市场调研 | 用户画像、市场规模、机会分析 |
| `product-ideation-pm` | 产品创意 | 功能 brainstorm、需求定义 |
| `product-industry-analyst` | 行业分析 | 行业认知建立、市场趋势研判 |
| `product-ai-remake` | AI 产品重做 | 已验证产品的 AI 重做方法论 |
| `design-ui-ux-pro-max` | UI/UX 设计 | 50种风格、97配色、9种技术栈 |
| `design-visual-designer` | 视觉设计 | VI 设计、配色方案、排版设计 |
| `design-remotion-generator` | Remotion 视频 | React 驱动的程序化视频创作 |

---

### 📈 商业运营 (Business Operations)

#### 营销与增长
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `marketing-marketing-strategist` | 营销策略 | 渠道分析、推广策略、ROI 优化 |
| `operations-user-operations` | 用户运营 | 增长策略、留存优化、私域运营 |
| `operations-event-planner` | 活动策划 | 发布会、沙龙、线上活动策划 |

#### 品牌公关
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `brand-pr-brand-manager` | 品牌管理 | 品牌定位、品牌架构、品牌资产 |
| `brand-pr-pr-strategist` | 公关策略 | PR 传播、媒体关系、危机公关 |
| `brand-pr-reputation-monitor` | 舆情监控 | 舆情分析、危机预警、声誉管理 |

#### 商务拓展
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `business-development-channel-developer` | 渠道拓展 | 渠道策略、伙伴筛选、政策设计 |
| `business-development-partnership-manager` | 合作伙伴管理 | 战略合作、生态伙伴管理 |
| `business-development-business-negotiator` | 商务谈判 | 谈判策略、合同谈判、价格议价 |

#### 销售
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `sales-sales-strategist` | 销售策略 | 销售规划、客户画像、渠道策略 |
| `sales-sales-forecaster` | 销售预测 | 业绩预测、目标分解、复盘分析 |
| `sales-crm-manager` | CRM 管理 | 客户分层、价值最大化、流失预警 |

#### 客户支持
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `customer-support-customer-service` | 客户服务 | 客服话术、FAQ 知识库、投诉处理 |
| `customer-support-technical-support` | 技术支持 | 故障排查、技术文档、解决方案 |

---

### ✅ 质量测试 (Quality & Testing)

#### 质量管理
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `quality-quality-system-builder` | 质量体系建设 | ISO 9001 搭建、流程设计、文件编写 |
| `quality-quality-auditor` | 质量审计 | 审计计划、合规检查、不符合项整改 |
| `quality-quality-monitor` | 质量监控 | KPI 设计、SPC 分析、质量看板 |
| `quality-quality-improvement` | 质量改进 | 根因分析、PDCA 改进、效果验证 |
| `quality-quality-risk-manager` | 质量风险管理 | FMEA、风险评估、应急预案 |

#### 测试
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `testing-test-manager` | 测试管理 | 测试计划、进度跟踪、状态报告 |
| `testing-test-case-writer` | 测试用例编写 | 用例设计、场景分析、边界测试 |
| `testing-test-automation-engineer` | 自动化测试 | 框架搭建、脚本编写、CI 集成 |
| `testing-performance-tester` | 性能测试 | 负载测试、压力测试、性能调优 |
| `testing-security-tester` | 安全测试 | OWASP、渗透测试、漏洞检测 |

---

### 🏢 企业管理 (Enterprise Management)

#### 数据分析
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `data-analytics-data-analyst` | 数据分析 | 可视化、指标体系、趋势分析 |
| `data-analytics-user-behavior-analyst` | 用户行为分析 | 路径分析、漏斗分析、留存分析 |
| `data-analytics-business-intelligence` | 商业智能 | BI 报表、仪表板、KPI 监控 |

#### 财务
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `finance-financial-planner` | 财务规划 | 预算编制、现金流预测、财务目标 |
| `finance-cost-analyst` | 成本分析 | 成本结构、成本优化、预算控制 |
| `finance-investment-analyst` | 投资分析 | 投资评估、财务建模、ROI 分析 |

#### 人力资源
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `human-resources-recruiter` | 招聘 | JD 编写、简历筛选、面试设计 |
| `human-resources-performance-manager` | 绩效管理 | OKR/KPI 设计、绩效评估、激励方案 |
| `human-resources-compensation-designer` | 薪酬设计 | 薪酬体系、市场对标、激励设计 |

#### 法务合规
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `legal-compliance-contract-reviewer` | 合同审查 | 条款分析、风险识别、模板生成 |
| `legal-compliance-compliance-checker` | 合规检查 | GDPR、个保法、合规报告 |
| `legal-compliance-ip-manager` | 知识产权 | 专利检索、商标注册、开源协议 |

#### 项目管理
| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `project-management-project-planner` | 项目规划 | WBS 分解、排期、风险管理 |
| `project-management-agile-coach` | 敏捷教练 | Sprint 规划、站会、回顾会 |

---

### 🛡️ 基础设施与安全 (Infrastructure & Security)

| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `infrastructure-devops-cloud-architect` | 云架构 | 架构设计、资源规划、成本优化 |
| `infrastructure-devops-devops-engineer` | DevOps 工程 | CI/CD、IaC、部署策略 |
| `infrastructure-devops-system-operations` | 系统运维 | 监控告警、故障诊断、容量规划 |
| `information-security-security-strategist` | 安全策略 | 安全架构、政策制度、合规体系 |
| `information-security-data-security` | 数据安全 | 分类分级、加密脱敏、DLP |
| `information-security-security-incident-response` | 安全事件响应 | 事件处置、调查取证、应急响应 |

---

### 🌱 个人成长 (Personal Growth)

| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `personal-growth-career-planner` | 职业规划 | 职业路径、转型策略、简历优化 |
| `personal-growth-talent-discovery` | 天赋发现 | 特长挖掘、优势分析、变现建议 |
| `personal-growth-goal-manager` | 目标管理 | SMART 目标、进度追踪、差距分析 |
| `personal-growth-planning-assistant` | 规划助手 | 年度规划、OKR 设计、里程碑设定 |
| `personal-growth-habit-builder` | 习惯养成 | 习惯设计、打卡方案、动机维持 |
| `personal-growth-time-manager` | 时间管理 | 时间日志、优先级排序、效率提升 |
| `personal-growth-review-assistant` | 复盘助手 | 日/周/月复盘、经验提炼、改进计划 |
| `personal-growth-health-manager` | 健康管理 | 运动计划、饮食方案、精力管理 |
| `learning-development-learning-planner` | 学习规划 | 学习路径、知识梳理、备考规划 |
| `learning-development-knowledge-manager` | 知识管理 | 知识库搭建、笔记系统、第二大脑 |
| `personal-growth-human3.0` | HUMAN 3.0 | 意识发展评估、生活方式整合 |

---

### 🚀 战略规划 (Strategic Planning)

| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `strategic-planning-startup-mentor` | 创业导师 | 商业模式、融资指导、一人企业方法论 |
| `strategic-planning-startup-simulator` | 创业模拟器 | 创业场景演练、商业决策练习、可行性分析 |

---

### ⚙️ 元技能 (Meta Skills)

| Skill | 说明 | 典型触发场景 |
|-------|------|-------------|
| `god-skill-creator` | Skill 创建器 | 创建新 Skill、优化现有 Skill |

## 使用场景

### 场景一：独立开发者

```
用户: "帮我设计一个 SaaS 产品的技术架构"
→ 触发 rnd-fullstack-architect
→ 输出：完整的架构设计方案（前后端、数据库、部署）

用户: "写一个用户注册功能的 PRD"
→ 触发 rnd-requirements-writer
→ 输出：结构化的 PRD 文档（用户故事 + 验收标准）

用户: "这个 ANR 日志帮我分析一下"
→ 触发 rnd-anr-analyzer
→ 输出：根因分析报告 + 修复建议
```

### 场景二：内容创作者

```
用户: "帮我规划一个 LLM 应用开发的博客系列"
→ 触发 rnd-blog-series-planner
→ 输出：10篇文章的主题规划 + 逻辑递进关系

用户: "写一篇关于 Cursor 的开源项目介绍"
→ 触发 content-opensource-project-article-writer
→ 输出：完整的技术文章（项目背景 + 功能分析 + 使用示例）

用户: "帮我想几个 AI 写作工具的品牌 Slogan"
→ 触发 marketing-ad-copywriter
→ 输出：多个创意 Slogan + 适用场景分析
```

### 场景三：创业者

```
用户: "我想做一个 AI 辅助编程工具，帮我分析可行性"
→ 触发 strategic-planning-startup-simulator
→ 输出：市场分析 + 竞品对比 + MVP 建议

用户: "帮我做一下这个市场的 TAM/SAM/SOM 分析"
→ 触发 product-market-researcher
→ 输出：市场规模测算 + 增长预测

用户: "帮我设计一个用户增长方案"
→ 触发 operations-user-operations
→ 输出：增长策略 + 裂变方案 + 留存优化
```

## 效果对比

| 维度 | 普通 AI 对话 | OPB-Skills |
|------|-------------|------------|
| 专业深度 | 泛泛而谈 | 领域专家级输出 |
| 输出结构 | 自由格式 | 标准化模板 |
| 工作流程 | 无 | 内置最佳实践流程 |
| 可复用性 | 每次重新描述 | 一次配置，持续复用 |
| 上下文理解 | 需要大量提示 | 自动理解场景需求 |

## 贡献指南

### 如何贡献新 Skill

1. 使用 `god-skill-creator` 创建 Skill 骨架
2. 填充专业知识、工作流程、模板
3. 测试验证后提交 PR

### Skill 设计原则

- **简洁优先**：只包含 Claude 不具备的专业知识
- **工作流驱动**：提供结构化的执行步骤
- **渐进式加载**：核心内容在 SKILL.md，详细参考放 references/

详细指南参见 [god-skill-creator](./skills/god-skill-creator/SKILL.md)

## 路线图

- [x] 91 核心 Skills 覆盖公司运营全场景
- [x] 完整的 ASSISTANTS.md 助手类型文档
- [x] 双语 README 支持
- [ ] Web 管理界面
- [ ] Skill 效果数据统计
- [ ] 社区贡献 Skill 市场

## 许可证

MIT License

---

<p align="center">
  <strong>让每个人都能拥有一支 AI 专家团队</strong><br>
  Made with AI by chendongqi for One Person Business
</p>

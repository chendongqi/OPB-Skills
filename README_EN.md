# OPB-Skills

<p align="center">
  <a href="./README.md">中文</a> | <a href="./README_EN.md">English</a>
</p>

<p align="center">
  <strong>Your AI Team for One Person Business — 91 Professional AI Skills Empowering Solo Entrepreneurs</strong>
</p>

<p align="center">
  <a href="#core-value">Core Value</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#skill-catalog">Skill Catalog</a> •
  <a href="#use-cases">Use Cases</a> •
  <a href="#contributing">Contributing</a>
</p>

---

## Background

In the AI era, **One Person Business (OPB)** becomes possible. A single person can accomplish tasks that previously required an entire team with the help of AI.

However, general-purpose AI assistants often lack deep professional knowledge and cannot work as efficiently as real experts. **OPB-Skills** solves this problem — it's a collection of professional Skills designed for Claude Code, where each Skill is a "virtual expert" equipped with domain-specific knowledge, workflows, and best practices.

**Core Philosophy:** Enable solo entrepreneurs to have their own "virtual expert team" covering all aspects of business operations including product, R&D, design, marketing, operations, finance, and legal.

## Core Value

| Value | Description |
|-------|-------------|
| **Professional Depth** | Each Skill comes with built-in domain expertise, methodologies, and templates — not generic responses |
| **Workflow-Driven** | Provides structured processes from input to output |
| **Plug and Play** | Based on Claude Code Skill mechanism, ready to use after installation |
| **Continuous Evolution** | Iteratively improved based on actual usage, accumulating best practices |

## Quick Start

### Prerequisites

- [Claude Code CLI](https://claude.ai/code) installed
- Claude Pro/Team subscription

### Installation

**Method 1: Global Installation (Recommended)**

```bash
# Clone the repository
git clone https://github.com/chendongqi/OPB-Skills.git

# Link skills directory to Claude Code global config
ln -s /path/to/OPB-Skills/skills ~/.claude/skills
```

**Method 2: Project-Level Installation**

```bash
# Copy to project .claude directory
cp -r /path/to/OPB-Skills/skills /your-project/.claude/
```

### Directory Structure

```
OPB-Skills/
├── README.md           # Project documentation (Chinese)
├── README_EN.md        # Project documentation (English)
├── ASSISTANTS.md       # Detailed assistant types planning
└── skills/             # Skills directory (91 skills)
    ├── god-skill-creator/           # Meta skill
    ├── product-*/                   # Product Department
    ├── marketing-*/                 # Marketing Department
    ├── rnd-*/                       # R&D Department
    ├── testing-*/                   # Testing Department
    ├── quality-*/                   # Quality Department
    ├── design-*/                    # Design Department
    ├── content-*/                   # Content Department
    ├── data-analytics-*/            # Data Analytics Department
    ├── operations-*/                # Operations Department
    ├── project-management-*/        # Project Management Department
    ├── strategic-planning-*/        # Strategic Planning Department
    ├── customer-support-*/          # Customer Support Department
    ├── learning-development-*/      # Learning & Development Department
    ├── personal-growth-*/           # Personal Growth Department
    ├── finance-*/                   # Finance Department
    ├── legal-compliance-*/          # Legal & Compliance Department
    ├── infrastructure-devops-*/     # Infrastructure & DevOps Department
    ├── sales-*/                     # Sales Department
    ├── business-development-*/      # Business Development Department
    ├── information-security-*/      # Information Security Department
    ├── human-resources-*/           # Human Resources Department
    └── brand-pr-*/                  # Brand & PR Department
```

### Usage Examples

```bash
# Call directly in Claude Code
claude "Help me write a user story for a login feature"  # Triggers rnd-requirements-writer

claude "Analyze this ANR log"  # Triggers rnd-anr-analyzer

claude "Help me plan a technical blog series"  # Triggers rnd-blog-series-planner
```

## Skill Catalog

### 📊 Overview Statistics

| Category | Count | Coverage |
|----------|-------|----------|
| R&D Technology | 17 | Architecture design, code review, problem diagnosis, requirements writing |
| Content Creation | 8 | Technical writing, video scripts, SEO optimization, copywriting |
| Product Design | 8 | Product research, market analysis, UI/UX design, AI remake |
| Business Operations | 15 | Marketing strategy, user operations, event planning, business development |
| Quality & Testing | 10 | Quality systems, test management, automation testing |
| Enterprise Management | 17 | Finance, HR, legal, project management, learning & development |
| Personal Growth | 9 | Career planning, habit building, time management, reflection |
| Infrastructure | 6 | Cloud architecture, DevOps, system operations, security strategy |
| Meta Skills | 1 | Creating and optimizing new Skills |

---

### 🔧 R&D Technology

| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `rnd-fullstack-architect` | Full-stack architecture expert | SaaS architecture, microservices design, tech stack selection |
| `rnd-android-system-architect` | Android system architecture expert | AOSP customization, Framework development, HAL design |
| `rnd-cockpit-architect` | Intelligent cockpit architecture expert | In-vehicle SOA architecture, HMI design, vehicle-cloud integration |
| `rnd-anr-analyzer` | ANR problem analysis expert | traces.txt analysis, main thread blocking, deadlock diagnosis |
| `rnd-android-performance-analyzer` | Android performance analysis expert | Jank optimization, memory leaks, startup time analysis |
| `rnd-automotive-issue-analyzer` | Automotive system issue analysis expert | Black/white screen, system freeze, cross-domain communication issues |
| `rnd-frontend-code-review` | Frontend code review | React/Vue/TS code quality inspection |
| `rnd-frontend-design` | Frontend UI design | High-quality UI components, page development |
| `rnd-code-simplify` | Code simplification and refactoring | Code cleanup, complexity reduction, readability improvement |
| `rnd-api-design-principles` | API design principles | REST/GraphQL API design standards |
| `rnd-postgresql-table-design` | PostgreSQL table design | Database schema design, index optimization |
| `rnd-requirements-writer` | Requirements writing assistant | User stories, PRD, technical specifications |
| `rnd-aspice-sys-to-swe` | ASPICE requirements decomposition | System to software requirements transformation |
| `rnd-aspice-requirements-reviewer` | ASPICE requirements review | SYS.1/SYS.2/SWE.1 requirements quality check |
| `rnd-technical-writer` | Technical article writing | Tech blogs, tutorials, documentation |
| `rnd-blog-series-planner` | Blog series planning | Technical topic planning, article roadmap |
| `rnd-tech-arch-diagrammer` | Architecture diagram creation | System architecture diagrams, flowcharts, sequence diagrams |

---

### ✍️ Content Creation

| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `content-opensource-project-article-writer` | Open source project articles | "One Open Source Project a Day" technical articles |
| `content-altay-writing` | Altay writing style | Li Juan-style prose, authentic writing guidance |
| `content-content-creator` | Content creation assistant | Blogs, WeChat articles, columns |
| `content-video-script-writer` | Video script creation | Short videos, Bilibili videos, YouTube scripts |
| `content-seo-optimizer` | SEO optimization | Keyword research, page optimization, technical SEO |
| `content-audio-generator` | Audio generation | Text-to-audio content |
| `content-app-namer` | Application naming | Creative naming for products/services/apps |
| `content-notebooklm` | NotebookLM integration | Query Google NotebookLM via Claude Code |
| `marketing-ad-copywriter` | Ad copywriting | Brand slogans, ad copy, marketing content |

---

### 🎨 Product & Design

| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `product-product-researcher` | Product research | Competitive analysis, feature comparison, positioning strategy |
| `product-market-researcher` | Market research | User personas, market size, opportunity analysis |
| `product-ideation-pm` | Product ideation | Feature brainstorming, requirements definition |
| `product-industry-analyst` | Industry analysis | Industry insights, market trend analysis |
| `product-ai-remake` | AI product remake | AI remake methodology for validated products |
| `design-ui-ux-pro-max` | UI/UX design | 50 styles, 97 color schemes, 9 tech stacks |
| `design-visual-designer` | Visual design | VI design, color schemes, typography |
| `design-remotion-generator` | Remotion video | React-powered programmatic video creation |

---

### 📈 Business Operations

#### Marketing & Growth
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `marketing-marketing-strategist` | Marketing strategy | Channel analysis, promotion strategy, ROI optimization |
| `operations-user-operations` | User operations | Growth strategy, retention optimization, private domain operations |
| `operations-event-planner` | Event planning | Launch events, meetups, online events |

#### Brand & PR
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `brand-pr-brand-manager` | Brand management | Brand positioning, brand architecture, brand assets |
| `brand-pr-pr-strategist` | PR strategy | PR campaigns, media relations, crisis management |
| `brand-pr-reputation-monitor` | Reputation monitoring | Sentiment analysis, crisis warning, reputation management |

#### Business Development
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `business-development-channel-developer` | Channel development | Channel strategy, partner selection, policy design |
| `business-development-partnership-manager` | Partnership management | Strategic partnerships, ecosystem partner management |
| `business-development-business-negotiator` | Business negotiation | Negotiation strategy, contract negotiation, pricing |

#### Sales
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `sales-sales-strategist` | Sales strategy | Sales planning, customer profiling, channel strategy |
| `sales-sales-forecaster` | Sales forecasting | Performance prediction, target breakdown, analysis |
| `sales-crm-manager` | CRM management | Customer segmentation, value maximization, churn prevention |

#### Customer Support
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `customer-support-customer-service` | Customer service | Service scripts, FAQ knowledge base, complaint handling |
| `customer-support-technical-support` | Technical support | Troubleshooting, technical docs, solutions |

---

### ✅ Quality & Testing

#### Quality Management
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `quality-quality-system-builder` | Quality system building | ISO 9001 setup, process design, documentation |
| `quality-quality-auditor` | Quality audit | Audit planning, compliance checking, non-conformance correction |
| `quality-quality-monitor` | Quality monitoring | KPI design, SPC analysis, quality dashboards |
| `quality-quality-improvement` | Quality improvement | Root cause analysis, PDCA improvement, effectiveness verification |
| `quality-quality-risk-manager` | Quality risk management | FMEA, risk assessment, contingency plans |

#### Testing
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `testing-test-manager` | Test management | Test planning, progress tracking, status reporting |
| `testing-test-case-writer` | Test case writing | Case design, scenario analysis, boundary testing |
| `testing-test-automation-engineer` | Test automation | Framework setup, script writing, CI integration |
| `testing-performance-tester` | Performance testing | Load testing, stress testing, performance tuning |
| `testing-security-tester` | Security testing | OWASP, penetration testing, vulnerability detection |

---

### 🏢 Enterprise Management

#### Data Analytics
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `data-analytics-data-analyst` | Data analysis | Visualization, metrics system, trend analysis |
| `data-analytics-user-behavior-analyst` | User behavior analysis | Path analysis, funnel analysis, retention analysis |
| `data-analytics-business-intelligence` | Business intelligence | BI reports, dashboards, KPI monitoring |

#### Finance
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `finance-financial-planner` | Financial planning | Budget preparation, cash flow forecasting, financial goals |
| `finance-cost-analyst` | Cost analysis | Cost structure, cost optimization, budget control |
| `finance-investment-analyst` | Investment analysis | Investment evaluation, financial modeling, ROI analysis |

#### Human Resources
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `human-resources-recruiter` | Recruiting | JD writing, resume screening, interview design |
| `human-resources-performance-manager` | Performance management | OKR/KPI design, performance evaluation, incentive plans |
| `human-resources-compensation-designer` | Compensation design | Compensation systems, market benchmarking, incentive design |

#### Legal & Compliance
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `legal-compliance-contract-reviewer` | Contract review | Clause analysis, risk identification, template generation |
| `legal-compliance-compliance-checker` | Compliance checking | GDPR, privacy laws, compliance reporting |
| `legal-compliance-ip-manager` | Intellectual property | Patent search, trademark registration, open source licenses |

#### Project Management
| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `project-management-project-planner` | Project planning | WBS breakdown, scheduling, risk management |
| `project-management-agile-coach` | Agile coaching | Sprint planning, standups, retrospectives |

---

### 🛡️ Infrastructure & Security

| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `infrastructure-devops-cloud-architect` | Cloud architecture | Architecture design, resource planning, cost optimization |
| `infrastructure-devops-devops-engineer` | DevOps engineering | CI/CD, IaC, deployment strategies |
| `infrastructure-devops-system-operations` | System operations | Monitoring & alerting, troubleshooting, capacity planning |
| `information-security-security-strategist` | Security strategy | Security architecture, policies, compliance systems |
| `information-security-data-security` | Data security | Classification, encryption/masking, DLP |
| `information-security-security-incident-response` | Security incident response | Incident handling, forensics, emergency response |

---

### 🌱 Personal Growth

| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `personal-growth-career-planner` | Career planning | Career path, transition strategy, resume optimization |
| `personal-growth-talent-discovery` | Talent discovery | Strength identification, advantage analysis, monetization advice |
| `personal-growth-goal-manager` | Goal management | SMART goals, progress tracking, gap analysis |
| `personal-growth-planning-assistant` | Planning assistant | Annual planning, OKR design, milestone setting |
| `personal-growth-habit-builder` | Habit building | Habit design, tracking plans, motivation maintenance |
| `personal-growth-time-manager` | Time management | Time logging, prioritization, efficiency improvement |
| `personal-growth-review-assistant` | Review assistant | Daily/weekly/monthly reviews, experience extraction, improvement plans |
| `personal-growth-health-manager` | Health management | Exercise plans, diet plans, energy management |
| `learning-development-learning-planner` | Learning planning | Learning paths, knowledge organization, exam preparation |
| `learning-development-knowledge-manager` | Knowledge management | Knowledge base setup, note systems, second brain |
| `personal-growth-human3.0` | HUMAN 3.0 | Consciousness development assessment, lifestyle integration |

---

### 🚀 Strategic Planning

| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `strategic-planning-startup-mentor` | Startup mentor | Business models, fundraising guidance, solo entrepreneur methodology |
| `strategic-planning-startup-simulator` | Startup simulator | Startup scenario simulation, business decision practice, feasibility analysis |

---

### ⚙️ Meta Skills

| Skill | Description | Typical Trigger Scenarios |
|-------|-------------|---------------------------|
| `god-skill-creator` | Skill creator | Creating new Skills, optimizing existing Skills |

## Use Cases

### Scenario 1: Independent Developer

```
User: "Help me design a technical architecture for a SaaS product"
→ Triggers rnd-fullstack-architect
→ Output: Complete architecture design (frontend, backend, database, deployment)

User: "Write a PRD for a user registration feature"
→ Triggers rnd-requirements-writer
→ Output: Structured PRD document (user stories + acceptance criteria)

User: "Help me analyze this ANR log"
→ Triggers rnd-anr-analyzer
→ Output: Root cause analysis report + fix recommendations
```

### Scenario 2: Content Creator

```
User: "Help me plan a blog series about LLM application development"
→ Triggers rnd-blog-series-planner
→ Output: 10-article topic plan + logical progression

User: "Write an article introducing Cursor as an open source project"
→ Triggers content-opensource-project-article-writer
→ Output: Complete technical article (background + feature analysis + usage examples)

User: "Help me come up with brand slogans for an AI writing tool"
→ Triggers marketing-ad-copywriter
→ Output: Multiple creative slogans + applicable scenario analysis
```

### Scenario 3: Entrepreneur

```
User: "I want to build an AI-assisted coding tool, help me analyze feasibility"
→ Triggers strategic-planning-startup-simulator
→ Output: Market analysis + competitive comparison + MVP recommendations

User: "Help me do a TAM/SAM/SOM analysis for this market"
→ Triggers product-market-researcher
→ Output: Market size estimation + growth forecast

User: "Help me design a user growth plan"
→ Triggers operations-user-operations
→ Output: Growth strategy + viral plan + retention optimization
```

## Comparison

| Dimension | Regular AI Chat | OPB-Skills |
|-----------|----------------|------------|
| Professional Depth | Generic responses | Expert-level output |
| Output Structure | Free format | Standardized templates |
| Workflow | None | Built-in best practice processes |
| Reusability | Need to describe each time | Configure once, reuse continuously |
| Context Understanding | Requires extensive prompting | Automatically understands scenario requirements |

## Contributing

### How to Contribute New Skills

1. Use `god-skill-creator` to create Skill skeleton
2. Fill in professional knowledge, workflows, templates
3. Test and validate, then submit PR

### Skill Design Principles

- **Simplicity First**: Only include professional knowledge that Claude doesn't inherently have
- **Workflow-Driven**: Provide structured execution steps
- **Progressive Loading**: Core content in SKILL.md, detailed references in references/

See detailed guide at [god-skill-creator](./skills/god-skill-creator/SKILL.md)

## Roadmap

- [x] 91 core Skills covering all business operation scenarios
- [x] Complete ASSISTANTS.md assistant types documentation
- [x] Bilingual README support
- [ ] Web management interface
- [ ] Skill effectiveness statistics
- [ ] Community-contributed Skill marketplace

## License

MIT License

---

<p align="center">
  <strong>Let everyone have their own AI expert team</strong><br>
  Made with AI by chendongqi for One Person Business
</p>

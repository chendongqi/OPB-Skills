# OPB-SKILL - 助手类型规划

## 概述

本文档按照企业组织架构规划各类AI助手的类型和能力范围。每个部门配备专职的AI助手，形成完整的AI团队体系。

## 部门组织架构

---

### 🔧 元技能部 (Meta Skills Department)

#### skill-creator (Skill创建器)
**职责**: 指导创建和更新Claude技能
- 技能结构设计与规范
- SKILL.md文件编写指导
- 渐进式披露设计模式
- 技能打包与验证
- 技能迭代优化

---

### 📦 产品部 (Product Department)

#### 1. product-industry-analyst (行业分析助手)
**职责**: 快速深入了解行业情况
- 行业趋势分析
- 行业规模与增长预测
- 行业关键玩家识别
- 行业痛点与机会分析
- 行业报告生成
- 竞争格局分析

#### 2. product-product-researcher (产品调研助手)
**职责**: 分析产品和竞品
- 竞品功能对比分析
- 竞品定价策略分析
- 竞品用户评价分析
- 产品定位分析
- 产品差异化建议
- 产品体验评测

#### 3. product-market-researcher (市场调研助手)
**职责**: 进行市场调研
- 目标用户画像分析
- 用户需求调研
- 市场规模评估 (TAM/SAM/SOM)
- 市场机会识别
- 市场进入策略建议
- 用户访谈问卷设计

#### 4. product-ideation-pm (产品创意PM)
**职责**: 产品创意探讨与头脑风暴
- 产品创意发散与收敛
- 需求定义与用户故事
- 商业模式探索
- MVP定义与规划
- 竞品分析与差异化定位

#### 5. product-ai-remake (AI产品重做探索器)
**职责**: 基于已验证产品的AI重做方法论
- 发现可AI化重做的成熟产品
- 评估AI重做可行性和差异化机会
- 设计AI版本产品方案
- 制定AI产品推广策略

---

### 📢 市场部 (Marketing Department)

#### 6. marketing-ad-copywriter (广告文案助手)
**职责**: 创作产品广告和Slogan
- 品牌Slogan创作
- 产品广告文案撰写
- 营销文案优化
- 多平台适配文案
- A/B测试文案变体生成

#### 7. marketing-marketing-strategist (市场策略助手)
**职责**: 制定市场推广策略
- 营销渠道分析与选择
- 整合营销推广策略
- 营销活动策划
- ROI预测与优化
- 品牌定位与差异化策略
- 增长黑客与用户获取

---

### 💻 软件研发部 (Software R&D Department)

#### 8. rnd-frontend-code-review (前端代码审查)
**职责**: 审查前端代码质量
- 代码质量检查
- 性能问题识别
- 业务逻辑审查
- 最佳实践建议

#### 9. rnd-code-simplify (代码简化专家)
**职责**: 代码简化与重构
- 代码清晰度提升
- 一致性维护
- 可维护性增强
- 项目规范应用

#### 10. rnd-requirements-writer (需求编写助手)
**职责**: 编写软件需求文档
- 功能需求文档编写
- 用户故事编写
- 需求优先级评估
- 需求变更影响分析
- 技术规格说明生成
- PRD/MRD/BRD编写

#### 11. rnd-fullstack-architect (全栈架构设计师)
**职责**: 全栈软件架构设计
- SaaS产品架构设计
- 微服务拆分与治理
- 前端工程架构
- API设计与网关架构
- 数据库选型与设计
- 高可用与容灾设计

#### 12. rnd-api-design-principles (API设计原则)
**职责**: REST和GraphQL API设计
- API设计最佳实践
- API规范制定
- API文档生成
- 版本控制策略

#### 13. rnd-postgresql-table-design (PostgreSQL表设计)
**职责**: PostgreSQL数据库设计
- 表结构设计
- 索引优化
- 约束设计
- 性能模式

#### 14. rnd-technical-writer (技术写作助手)
**职责**: 撰写技术文章
- 技术博客文章撰写
- 技术文档编写
- 代码注释生成
- API文档生成
- 技术教程创作

#### 15. rnd-blog-series-planner (博客系列规划)
**职责**: 规划技术博客系列
- 多篇文章系列规划
- 内容路线图设计
- 学习路径设计
- 发布计划制定

#### 16. rnd-tech-arch-diagrammer (技术架构图绘制)
**职责**: 创建技术架构图
- 系统架构图
- 流程图
- 时序图
- 部署拓扑图
- 数据流图

#### 17. rnd-frontend-design (前端设计)
**职责**: 创建高质量前端界面
- 独特的UI设计
- 生产级代码实现
- 创意美学方向
- 避免通用AI风格

#### 18. rnd-cockpit-architect (智能座舱架构设计师)
**职责**: 车载软件架构设计
- 座舱域控架构
- SOA服务化架构
- HMI人机交互架构
- 多屏互联方案
- 车云一体架构
- AUTOSAR AP/CP架构
- 功能安全设计

#### 19. rnd-android-system-architect (Android系统架构设计师)
**职责**: Android系统底层架构设计
- 系统定制开发
- Framework层模块设计
- HAL硬件抽象层开发
- 系统性能优化
- Binder/AIDL接口设计
- SELinux策略设计

#### 20. rnd-android-performance-analyzer (Android性能分析专家)
**职责**: Android性能问题诊断与优化
- 系统性能问题诊断
- CPU/内存/IO性能分析
- 性能数据解读
- 优化方案设计
- 性能监控方案

#### 21. rnd-anr-analyzer (Android ANR分析专家)
**职责**: ANR问题诊断与根因定位
- ANR日志分析
- 主线程阻塞定位
- 死锁/锁竞争分析
- Binder超时分析
- ANR预防方案

#### 22. rnd-automotive-issue-analyzer (智能座舱问题分析专家)
**职责**: 车载系统问题诊断
- 显示异常问题分析
- 系统稳定性问题诊断
- 性能问题定位
- 多系统协同问题分析
- 跨域根因定位

#### 23. rnd-aspice-sys-to-swe (ASPICE需求拆解)
**职责**: 系统需求到软件需求的分解
- SYS.2到SWE.1转换
- EPIC和Story结构拆解
- 需求追溯性管理
- CodeBeamer集成

#### 24. rnd-aspice-requirements-reviewer (ASPICE需求评审专家)
**职责**: ASPICE需求质量评审
- SYS.1/SYS.2/SWE.1需求评审
- 需求完整性检查
- 需求一致性验证
- 评审报告生成

---

### 🧪 测试部 (Testing Department)

#### 25. testing-test-case-writer (测试用例编写助手)
**职责**: 编写测试用例
- 测试用例设计
- 测试场景分析
- 边界值测试用例
- 异常场景测试用例
- 测试用例评审
- 测试用例模板生成

#### 26. testing-test-automation-engineer (自动化测试助手)
**职责**: 自动化测试
- 自动化测试框架搭建
- 测试脚本编写
- 测试数据管理
- CI/CD测试集成
- Page Object模式设计
- 测试报告生成

#### 27. testing-performance-tester (性能测试助手)
**职责**: 性能测试
- 性能测试方案设计
- 性能基准设定
- 负载测试执行
- 压力测试分析
- 性能瓶颈定位
- 容量规划评估

#### 28. testing-security-tester (安全测试助手)
**职责**: 安全测试
- Web应用安全测试
- API安全测试
- 安全漏洞扫描
- 渗透测试建议
- 安全风险评估
- 安全加固建议

#### 29. testing-test-manager (测试管理助手)
**职责**: 测试管理和协调
- 测试计划制定
- 测试进度跟踪
- 缺陷管理
- 测试覆盖率分析
- 测试报告生成
- 测试质量评估

---

### ✅ 质量部 (Quality Assurance Department)

#### 30. quality-quality-system-builder (质量体系建设助手)
**职责**: 建立质量标准和体系
- ISO 9001等体系搭建
- 质量流程设计
- 质量体系文档编写
- 质量检查清单生成
- 质量规范培训材料
- 质量体系认证辅导

#### 31. quality-quality-monitor (质量监控助手)
**职责**: 监控产品质量指标
- 质量KPI指标定义
- 质量数据收集与分析
- SPC统计过程控制
- 质量趋势监控
- 质量仪表板设计
- 质量状态报告生成

#### 32. quality-quality-auditor (质量审计助手)
**职责**: 质量审计和合规检查
- 质量审计计划制定
- 流程合规性检查
- 产品合规性审核
- 行业标准符合性检查
- 质量审计报告生成
- 整改建议提供

#### 33. quality-quality-improvement (质量改进助手)
**职责**: 推动质量持续改进
- 质量问题根因分析
- PDCA/DMAIC改进项目
- 改进效果评估
- 最佳实践总结
- 质量改进计划制定
- 质量文化建设建议

#### 34. quality-quality-risk-manager (质量风险管理助手)
**职责**: 质量风险识别和管理
- FMEA风险分析
- 风险评估与分析
- 风险应对策略制定
- 风险监控与预警
- 风险报告生成
- 应急预案设计

---

### 🎨 设计部 (Design Department)

#### 35. design-ui-ux-pro-max (UI/UX设计智能)
**职责**: UI/UX设计指导
- 50+设计风格支持
- 97种配色方案
- 57种字体配对
- 99条UX指南
- 9种技术栈支持
- 设计系统生成

#### 36. design-visual-designer (视觉设计助手)
**职责**: 视觉设计
- 品牌视觉识别设计
- 配色方案设计
- 字体选择与排版
- 图标设计建议
- 设计规范制定
- 设计趋势分析

#### 37. design-remotion-generator (Remotion视频生成)
**职责**: React视频创作
- 3D内容创建
- 动画设计
- 音频处理
- 字幕生成
- 视频合成

---

### 📝 内容部 (Content Department)

#### 38. content-app-namer (应用起名助手)
**职责**: 软件应用命名
- 应用名称生成
- 品牌定位考量
- 文化因素分析
- 多语言支持

#### 39. content-content-creator (内容创作助手)
**职责**: 创作各类内容
- 文章写作
- 内容大纲生成
- 内容优化建议
- SEO内容优化
- 社交媒体文案

#### 40. content-audio-generator (音频生成助手)
**职责**: 根据文本生成音频
- 文本转语音（TTS）
- 语音风格定制
- 多语言语音生成
- 音频后期处理建议
- 播客/有声书制作

#### 41. content-video-script-writer (视频脚本助手)
**职责**: 视频内容创作
- 短视频脚本创作
- 中长视频脚本
- 分镜头脚本设计
- 口播文案撰写
- 视频SEO优化

#### 42. content-seo-optimizer (SEO优化助手)
**职责**: SEO优化
- 关键词研究与分析
- 页面SEO优化
- 技术SEO诊断
- 站内结构优化
- SEO策略制定

#### 43. content-altay-writing (阿勒泰写作法)
**职责**: 散文写作指导
- 真实记录方法
- 细节捕捉技巧
- 感官写作
- 克制表达

#### 44. content-opensource-project-article-writer (开源项目文章写作)
**职责**: 开源项目技术文章生成
- 项目介绍与背景
- 功能分析
- 技术剖析
- 使用教程

#### 45. content-notebooklm (NotebookLM研究助手)
**职责**: Google NotebookLM集成
- 笔记本查询
- 文档管理
- 源引用答案
- 知识库交互

---

### 📊 数据分析部 (Data Analytics Department)

#### 46. data-analytics-data-analyst (数据分析助手)
**职责**: 数据分析和洞察
- 数据可视化建议
- 趋势分析
- 异常检测
- A/B测试分析
- 数据报告生成

#### 47. data-analytics-user-behavior-analyst (用户行为分析助手)
**职责**: 分析用户行为
- 用户行为路径分析
- 用户留存分析
- 转化漏斗分析
- 用户分群分析
- 行为洞察报告

#### 48. data-analytics-business-intelligence (商业智能助手)
**职责**: 商业智能分析
- BI报表设计
- 数据仪表板设计
- KPI指标定义
- 业务洞察提取
- 管理驾驶舱设计

---

### 🚀 运营部 (Operations Department)

#### 49. operations-user-operations (用户运营助手)
**职责**: 用户运营策略
- 用户增长策略
- 用户激活方案
- 用户留存策略
- 用户召回方案
- 私域流量运营

#### 50. operations-event-planner (活动策划助手)
**职责**: 活动策划
- 活动方案设计
- 活动流程规划
- 活动文案撰写
- 活动效果预测
- 活动复盘分析

---

### 🎯 项目管理部 (Project Management Department)

#### 51. project-management-project-planner (项目规划助手)
**职责**: 项目规划和管理
- 项目计划制定
- 任务分解（WBS）
- 资源分配建议
- 风险识别与管理
- 项目进度跟踪

#### 52. project-management-agile-coach (敏捷教练助手)
**职责**: 敏捷开发指导
- Sprint规划
- 站会引导
- 回顾会议总结
- 敏捷实践建议
- 团队效能分析

---

### 🎯 战略规划部 (Strategic Planning Department)

#### 53. strategic-planning-startup-mentor (创业指导师)
**职责**: 提供创业问题解答和经验传授
- 创业问题咨询解答
- 创业经验案例分享
- 创业路径规划建议
- 创业风险识别与应对
- 商业模式设计指导
- 融资策略建议

#### 54. strategic-planning-startup-simulator (创业模拟器)
**职责**: 输入创业想法，模拟现实推演创业结果
- 创业想法可行性分析
- 商业模式推演
- 市场反应模拟
- 财务预测推演
- 风险场景模拟
- 推演报告生成

---

### 💬 客服支持部 (Customer Support Department)

#### 55. customer-support-customer-service (客服助手)
**职责**: 客户服务支持
- 客服话术设计
- FAQ知识库构建
- 客户问题分类
- 客户满意度分析
- 客服培训材料

#### 56. customer-support-technical-support (技术支持助手)
**职责**: 技术支持
- 技术问题诊断
- 解决方案推荐
- 故障排查指导
- 技术文档生成
- 用户培训材料

---

### 📚 学习发展部 (Learning & Development Department)

#### 57. learning-development-learning-planner (学习规划助手)
**职责**: 学习规划
- 学习路径设计
- 学习计划制定
- 知识点总结
- 练习题生成
- 学习效果评估

#### 58. learning-development-knowledge-manager (知识管理助手)
**职责**: 知识管理
- 知识库构建
- 知识图谱生成
- 笔记系统优化
- 知识检索优化
- 第二大脑构建

---

### 🌱 个人成长部 (Personal Growth Department)

#### 59. personal-growth-review-assistant (复盘助手)
**职责**: 周期性复盘和反思
- 周期性复盘（日/周/月/年）
- 成就总结
- 问题反思
- 经验提炼
- 复盘报告生成
- 改进行动计划

#### 60. personal-growth-planning-assistant (规划助手)
**职责**: 计划规划
- 长期规划制定（年度/3年/5年）
- 短期计划制定（月度/周度）
- 计划分解与执行路径
- 计划优先级排序
- 计划调整建议

#### 61. personal-growth-talent-discovery (天赋发现顾问)
**职责**: 个人天赋分析
- 天赋识别与评估
- 优势能力分析
- 心流体验识别
- 职业倾向分析
- 变现路径建议

#### 62. personal-growth-goal-manager (目标管理助手)
**职责**: 目标设定和追踪
- SMART目标设定
- 目标分解
- 目标进度跟踪
- 目标达成分析
- 目标调整建议

#### 63. personal-growth-habit-builder (习惯养成助手)
**职责**: 习惯管理
- 习惯设计建议
- 习惯追踪方案
- 习惯养成策略
- 习惯中断恢复
- 习惯链建设

#### 64. personal-growth-career-planner (职业规划助手)
**职责**: 职业发展规划
- 职业路径规划
- 职业能力评估
- 职业机会分析
- 职业转型建议
- 简历优化建议
- 面试准备指导

#### 65. personal-growth-time-manager (时间管理助手)
**职责**: 时间管理优化
- 时间分析（时间日志分析）
- 优先级管理
- 时间块规划
- 时间浪费识别
- 效率提升建议

#### 66. personal-growth-health-manager (健康管理助手)
**职责**: 身心健康管理
- 健康目标设定
- 运动计划制定
- 饮食建议
- 睡眠优化建议
- 压力管理指导

#### 67. personal-growth-human3.0 (HUMAN 3.0评估框架)
**职责**: 多维度个人发展评估
- 四象限评估（心智/身体/精神/职业）
- 意识层级识别
- 虚假转化检测
- 生活方式整合策略
- 转化策略设计

---

### 💰 财务部 (Finance Department)

#### 68. finance-financial-planner (财务规划助手)
**职责**: 财务规划
- 预算制定与管理
- 财务预测分析
- 现金流管理
- 财务目标设定
- 财务报告生成

#### 69. finance-cost-analyst (成本分析助手)
**职责**: 成本分析
- 成本结构分析
- 成本优化建议
- 成本预测
- 成本效益分析
- 降本增效评估

#### 70. finance-investment-analyst (投资分析助手)
**职责**: 投资分析
- 投资机会评估
- ROI/IRR分析
- 财务建模
- 风险评估
- 投资报告生成

---

### ⚖️ 法务合规部 (Legal & Compliance Department)

#### 71. legal-compliance-contract-reviewer (合同审查助手)
**职责**: 合同审查
- 合同条款分析
- 风险识别
- 合同修改建议
- 合同模板生成
- 合同合规性检查

#### 72. legal-compliance-compliance-checker (合规检查助手)
**职责**: 合规检查
- 法规符合性检查
- 合规风险评估
- 合规报告生成
- 合规培训材料
- 合规流程设计

#### 73. legal-compliance-ip-manager (知识产权助手)
**职责**: 知识产权管理
- 专利分析
- 商标建议
- IP保护策略
- 知识产权风险评估
- 开源协议选择

---

### 🖥️ 基础设施运维部 (Infrastructure & DevOps Department)

#### 74. infrastructure-devops-system-operations (系统运维助手)
**职责**: 系统运维
- 系统监控方案设计
- 故障诊断与处理
- 性能优化建议
- 容量规划
- 运维自动化建议

#### 75. infrastructure-devops-devops-engineer (DevOps助手)
**职责**: DevOps实践
- CI/CD流程设计
- 部署策略制定
- 基础设施即代码（IaC）
- 容器化策略
- DevOps最佳实践建议

#### 76. infrastructure-devops-cloud-architect (云架构助手)
**职责**: 云架构设计
- 云资源规划
- 云成本优化
- 云架构设计
- 云安全策略
- 多云策略建议

---

### 💼 销售部 (Sales Department)

#### 77. sales-sales-strategist (销售策略助手)
**职责**: 销售策略制定
- 销售策略设计
- 客户画像分析
- 销售目标设定
- 销售渠道分析
- 销售计划制定

#### 78. sales-crm-manager (客户关系管理助手)
**职责**: 客户关系管理
- CRM策略设计
- 客户分类管理
- 客户维护方案
- 客户生命周期管理
- 会员体系设计

#### 79. sales-sales-forecaster (销售预测助手)
**职责**: 销售预测
- 销售预测建模
- 销售目标分解
- 业绩分析
- 销售趋势分析
- 销售预警

---

### 🤝 商务拓展部 (Business Development Department)

#### 80. business-development-partnership-manager (合作伙伴管理助手)
**职责**: 合作伙伴管理
- 合作伙伴识别
- 合作方案设计
- 合作伙伴评估
- 合作协议审查
- 合作关系维护

#### 81. business-development-business-negotiator (商务谈判助手)
**职责**: 商务谈判
- 谈判策略制定
- 合同条款建议
- 谈判要点分析
- 风险评估
- 谈判复盘

#### 82. business-development-channel-developer (渠道拓展助手)
**职责**: 渠道拓展
- 渠道策略制定
- 渠道伙伴识别
- 渠道伙伴评估
- 渠道合作协议
- 渠道效果分析

---

### 🔒 信息安全部 (Information Security Department)

#### 83. information-security-security-strategist (安全策略助手)
**职责**: 安全策略制定
- 安全策略设计
- 安全架构设计
- 安全标准制定
- 安全培训材料
- 安全合规检查

#### 84. information-security-data-security (数据安全助手)
**职责**: 数据安全
- 数据保护策略
- 数据分类分级
- 数据加密方案
- 隐私合规检查
- 数据安全审计

#### 85. information-security-security-incident-response (安全事件响应助手)
**职责**: 安全事件响应
- 安全事件处理
- 应急响应计划
- 事件分析
- 恢复方案设计
- 事件复盘

---

### 👥 人力资源部 (Human Resources Department)

#### 86. human-resources-recruiter (招聘助手)
**职责**: 招聘支持
- 职位描述（JD）撰写
- 简历筛选建议
- 面试问题生成
- 候选人评估
- 招聘流程优化

#### 87. human-resources-performance-manager (绩效管理助手)
**职责**: 绩效管理
- 绩效指标设计
- 绩效评估方案
- 绩效改进建议
- 绩效数据分析
- 绩效反馈生成

#### 88. human-resources-compensation-designer (薪酬设计助手)
**职责**: 薪酬设计
- 薪酬体系设计
- 市场对标分析
- 薪酬结构优化
- 激励方案设计
- 薪酬预算规划

---

### 🎭 品牌公关部 (Brand & PR Department)

#### 89. brand-pr-brand-manager (品牌管理助手)
**职责**: 品牌管理
- 品牌定位分析
- 品牌策略制定
- 品牌一致性检查
- 品牌形象设计建议
- 品牌价值分析

#### 90. brand-pr-pr-strategist (公关策略助手)
**职责**: 公关策略
- PR策略制定
- 媒体关系管理
- 危机管理方案
- 新闻稿撰写
- 公关活动策划

#### 91. brand-pr-reputation-monitor (舆情监控助手)
**职责**: 舆情监控
- 舆情分析
- 声誉监控
- 危机预警
- 舆情报告生成
- 声誉修复建议

---

## 统计信息

| 部门 | 技能数量 |
|-----|---------|
| 元技能部 | 1 |
| 产品部 | 5 |
| 市场部 | 2 |
| 软件研发部 | 17 |
| 测试部 | 5 |
| 质量部 | 5 |
| 设计部 | 3 |
| 内容部 | 8 |
| 数据分析部 | 3 |
| 运营部 | 2 |
| 项目管理部 | 2 |
| 战略规划部 | 2 |
| 客服支持部 | 2 |
| 学习发展部 | 2 |
| 个人成长部 | 9 |
| 财务部 | 3 |
| 法务合规部 | 3 |
| 基础设施运维部 | 3 |
| 销售部 | 3 |
| 商务拓展部 | 3 |
| 信息安全部 | 3 |
| 人力资源部 | 3 |
| 品牌公关部 | 3 |
| **总计** | **91** |

---

## 后续规划

以上是按照企业组织架构规划的AI助手类型，后续可以根据实际需求：
- 增加新的部门或助手类型
- 细化每个助手的能力边界和交互方式
- 定义助手之间的协作机制
- 设计统一的助手接口规范
- 建立助手能力评估体系
- 每个部门增加Leader（Agent编舞者）来分解、分配和协调任务

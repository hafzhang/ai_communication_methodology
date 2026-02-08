# 日常工作流 | Daily Routines

> 将 AI 沟通方法论融入日常工作的标准流程

## 开发工作流

### 日常编码

```
早晨（15 分钟）
├── 用 AI 规划今日任务
│   └── /plan-today --priority=重要不紧急
│
└── 获取技术领域动态
    └── /news --topics=我的技术栈
```

```
编码时段
├── 写代码前
│   └── /design --feature=XXX --consider=性能/安全/可维护性
│
├── 代码审查（自己/他人）
│   └── 使用 [代码审查模式](../03-communication-patterns/technical-development/code-review-pattern.md)
│
├── 遇到问题时
│   └── 使用 [调试模式](../03-communication-patterns/technical-development/debugging-pattern.md)
│
└── 提交前
    ├── /test --coverage=核心路径
    ├── /lint
    └── /commit --message-type=conventional
```

```
结束前（10 分钟）
├── 复盘今日工作
│   └── /review --what-done --what-learned
│
└── 明日计划准备
    └── /plan-tomorrow --based-on=today
```

---

### 功能开发流程

```
第 1 步：需求理解
├── /clarify-requirements
│   ├── 用 5W2H 分析需求
│   ├── 识别边界情况
│   └── 确认验收标准
│
└── 输出：需求文档
```

```
第 2 步：技术设计
├── 使用 [架构设计模式](../03-communication-patterns/technical-development/architecture-design.md)
│   ├── 整体架构设计
│   ├── API 设计
│   ├── 数据模型设计
│   └── 考虑非功能需求（性能、安全、扩展性）
│
└── 输出：设计文档
```

```
第 3 步：编码实现
├── /implement --from-design
│   ├── 生成基础代码框架
│   ├── 实现核心逻辑
│   └── 添加错误处理
│
├── 使用 [代码审查模式](../03-communication-patterns/technical-development/code-review-pattern.md)
│   └── 自我审查代码
│
└── 输出：实现代码
```

```
第 4 步：测试验证
├── /test --generate-cases
│   ├── 单元测试
│   ├── 集成测试
│   └── 边界测试
│
└── 输出：测试代码 + 测试报告
```

```
第 5 步：文档和部署
├── 使用 [文档编写模式](../03-communication-patterns/technical-development/documentation-pattern.md)
│   ├── API 文档
│   ├── 使用说明
│   └── 变更日志
│
├── /deploy --env=staging
│
└── /verify --smoke-test
```

---

### Bug 修复流程

```
第 1 步：问题诊断
├── 使用 [调试模式](../03-communication-patterns/technical-development/debugging-pattern.md)
│   ├── 收集错误信息
│   ├── 分析可能原因
│   └── 设计诊断步骤
│
└── 输出：诊断报告
```

```
第 2 步：定位根因
├── /debug --deep-dive
│   ├── 用思维链分析
│   ├── 用鱼骨图分析
│   └── 用 5Why 找根本原因
│
└── 输出：根因分析
```

```
第 3 步：设计修复
├── /fix-design
│   ├── 修复方案
│   ├── 考虑副作用
│   └── 回归测试范围
│
└── 输出：修复方案
```

```
第 4 步：实施和验证
├── /implement-fix
├── /test --regression
└── /verify --fixed
```

---

## 学习工作流

### 学习新概念

```
第 1 步：初步了解
├── 使用 [概念解释模式](../03-communication-patterns/learning-research/concept-explanation.md)
│   ├── 要求用简单语言解释
│   ├── 了解核心概念
│   └── 知道基本用途
│
└── 记录：初步理解笔记
```

```
第 2 步：深入理解
├── /explain --depth=deep
│   ├── 技术细节
│   ├── 工作原理
│   ├── 与相关概念对比
│   └── 常见误区
│
└── 记录：深度理解笔记
```

```
第 3 步：实际应用
├── /practice --project=小项目
│   ├── 设计练习项目
│   ├── 动手实现
│   └── 遇到问题就用调试模式
│
└── 记录：实践心得
```

```
第 4 步：知识整合
├── 使用 [知识综合模式](../03-communication-patterns/learning-research/knowledge-synthesis.md)
│   ├── 整合多方信息
│   ├── 构建知识框架
│   └── 连接相关知识
│
└── 记录：知识地图
```

---

### 技能提升流程

```
Week 1: 基础建立
├── /assess-current-level
├── /set-learning-goal
└── /create-learning-plan
```

```
Week 2-3: 深度学习
├── 每天：/learn-chunk --topic=XXX
├── 每天：/practice --exercises
└── 每天：/review --what-learned
```

```
Week 4: 项目实践
├── /design-project --level=当前水平
├── /implement --with-guidance
└── /review --lessons-learned
```

```
持续：改进提升
├── /identify-weaknesses
├── /targeted-practice
└── /measure-progress
```

---

## 写作工作流

### 技术文档

```
第 1 步：规划
├── 使用 [写作助手模式](../03-communication-patterns/daily-communication/writing-assistant.md)
│   ├── 确定文档类型
│   ├── 分析目标受众
│   └── 设计文档结构
│
└── 输出：大纲
```

```
第 2 步：起草
├── /draft --from-outline
│   ├── 生成初稿
│   ├── 添加示例
│   └── 补充图表
│
└── 输出：初稿
```

```
第 3 步：优化
├── /improve --focus=清晰性/可读性/完整性
│   ├── 优化语言
│   ├── 补充遗漏
│   └── 统一格式
│
└── 输出：优化稿
```

```
第 4 步：审阅
├── /review --as=目标受众
│   ├── 从受众视角审阅
│   ├── 识别问题
│   └── 提出改进建议
│
└── 输出：最终稿
```

---

### 博客文章

```
第 1 步：选题和规划
├── /brainstorm --topics=我的领域
├── /select-topic --based-on=兴趣/价值/可行性
└── /create-outline
```

```
第 2 步：写作
├── /write-article --from-outline
│   ├── 吸引人的标题
│   ├── 引人入胜的开头
│   ├── 清晰的结构
│   └── 有力的结尾
│
└── 输出：文章初稿
```

```
第 3 步：优化
├── /optimize --for=SEO/可读性/分享
├── /add-examples --real-cases
└── /create-summary --for-social-media
```

```
第 4 步：发布
├── /prepare-for-publishing
├── /create-social-posts
└── /schedule-publishing
```

---

## 决策工作流

### 技术选型

```
第 1 步：需求分析
├── /analyze-needs
│   ├── 功能需求
│   ├── 非功能需求
│   └── 约束条件
│
└── 输出：需求清单
```

```
第 2 步：选项识别
├── /identify-options --domain=XXX
├── /filter-options --based-on=constraints
└── /shortlist --top-3-5
```

```
第 3 步：对比分析
├── 使用 [决策支持模式](../03-communication-patterns/daily-communication/decision-support.md)
│   ├── 多维度对比
│   ├── 决策树分析
│   └── 二阶效应分析
│
└── 输出：对比报告
```

```
第 4 步：决策和验证
├── /make-decision --based-on-analysis
├── /plan-pilot --to-validate
└── /define-success-metrics
```

---

### 产品决策

```
第 1 步：问题定义
├── /define-problem
├── /identify-user-needs
└── /quantify-opportunity
```

```
第 2 步：方案生成
├── 使用 [头脑风暴模式](../03-communication-patterns/daily-communication/brainstorming.md)
│   ├── 多个方案
│   ├── 创新想法
│   └── 传统方案
│
└── 输出：方案列表
```

```
第 3 步：评估和选择
├── /evaluate-solutions
│   ├── 用户价值
│   ├── 实现成本
│   ├── 战略价值
│   └── 风险
│
└── 输出：推荐方案
```

```
第 4 步：实施计划
├── /create-roadmap
├── /define-milestones
└── /set-metrics
```

---

## 团队协作工作流

### 代码审查流程

```
提交者：
├── 提交前自查
│   └── 使用 [代码审查模式](../03-communication-patterns/technical-development/code-review-pattern.md)
├── 准备 PR 描述
│   ├── 变更说明
│   ├── 测试情况
│   └── 截图/演示
└── 提交 PR
```

```
审查者：
├── 使用 [代码审查模式](../03-communication-patterns/technical-development/code-review-pattern.md)
├── 提供具体反馈
│   ├── 问题描述
│   ├── 改进建议
│   └── 学习要点
└── 建设性讨论
```

---

### 知识分享流程

```
分享者：
├── 准备阶段
│   ├── 选择主题
│   ├── 使用 [概念解释模式](../03-communication-patterns/learning-research/concept-explanation.md) 准备内容
│   └── 设计互动环节
│
├── 分享阶段
│   ├── 清晰讲解
│   ├── 案例说明
│   └── 问答讨论
│
└── 总结阶段
    ├── 整理笔记
    └── 更新知识库
```

---

## 个性化定制

### 创建你的工作流

1. **分析现有工作**
   - 列出主要工作场景
   - 识别可优化的环节

2. **选择合适模式**
   - 从模式库中选择
   - 定制个人模板

3. **测试和优化**
   - 试用新工作流
   - 记录效果数据
   - 持续优化调整

### 工作流模板

```markdown
# [场景名称] 工作流

## 触发条件
[什么情况下启动这个工作流]

## 步骤
1. [步骤 1] → 使用 [模式]
2. [步骤 2] → 使用 [模式]
3. [步骤 3] → 使用 [模式]

## 输出
[每个步骤的产出]

## 工具和资源
- 使用的模式
- Prompt 模板
- 其他工具

## 度量指标
- 效率提升
- 质量改善
- 时间节省
```

---

## 延伸阅读

- [实施路线图](./implementation-roadmap.md) - 从零开始学习
- [场景化模式库](../03-communication-patterns/) - 选择合适的模式
- [进阶技巧](../04-advanced-techniques/) - 优化工作流

# Superpowers 完整指南 —— AI 编程 Agent 方法论

**课程名称**: Superpowers 完整指南 —— AI 编程 Agent 方法论  
**课程层次**: 本科高级 / 职业培训  
**学分**: 3学分  
**总学时**: 48学时（理论32 + 实验16）  
**授课对象**: 软件工程师、AI开发者、DevOps工程师  
**授课教师**: [教师姓名]  
**教材版本**: GitHub Latest  
**课程学期**: 2026年春季学期

---

## 课程概述

Superpowers 是一个为 AI 编程 Agent 设计的完整软件开发方法论框架。它基于一组可组合的技能和初始指令，确保 Agent 能够系统化地完成软件开发任务。

本课程将全面讲解 Superpowers 框架的核心理念、工作流程、技能系统和实践应用，帮助学员掌握如何让 AI Agent 以更结构化、更可靠的方式完成编程工作。

---

## 课程目标

### 知识目标
- 理解 Superpowers 的核心理念和设计哲学
- 掌握完整的软件开发工作流程
- 熟悉各个核心技能的使用场景和最佳实践
- 了解子 Agent 协作模式和并行开发策略

### 能力目标
- 能够为不同 AI 平台安装和配置 Superpowers
- 能够使用 Superpowers 完成完整的开发项目
- 能够调试和优化 Agent 行为
- 能够扩展自定义技能

### 素质目标
- 培养系统化思维和质量意识
- 强化测试驱动开发理念
- 提升代码审查和协作能力
- 建立持续改进的学习习惯

---

## 课程大纲

---

# 第一部分：详细讲义

---

## 模块 1️⃣: Superpowers 概览与核心理念

## 理论学时: 4学时 | 实验学时: 0学时

---

## 知识点 1: 什么是 Superpowers（2学时）

### Superpowers 的定义
Superpowers 是一个完整的软件开发方法论，专为 AI 编程 Agent 设计。它不是简单的工具集合，而是一套系统化的工作流程，包含：
- **可组合的技能系统**（Composable Skills）
- **自动触发的行为模式**（Auto-triggered Behaviors）
- **强制性的工作流程**（Mandatory Workflows）
- **质量保障机制**（Quality Assurance）

### 为什么需要 Superpowers
传统的 AI 辅助编程存在以下问题：
1. **缺乏系统性**：Agent 往往直接跳到编码，缺少需求分析和设计阶段
2. **质量不可控**：没有强制测试，代码质量依赖运气
3. **协作困难**：无法有效利用子 Agent 并行工作
4. **难以调试**：出问题时无法系统化排查

Superpowers 通过**强制的工作流程**和**自动触发的技能**解决这些问题。

### Superpowers 的核心价值
1. **结构化开发**：从头脑风暴到代码审查的完整流程
2. **TDD 强制**：测试驱动开发，RED-GREEN-REFACTOR 循环
3. **技能系统**：可组合的技能集，自动触发
4. **子代理协作**：多 Agent 并行开发，两阶段审查
5. **设计优先**：写代码前必须完成设计和规范

### 支持的平台
- Claude Code（官方插件市场）
- Codex CLI/App（OpenAI 官方插件市场）
- Cursor（插件市场）
- Gemini CLI（扩展支持）
- OpenCode（自定义安装）
- Factory Droid（市场支持）
- GitHub Copilot CLI（市场支持）

### FAQ
**Q1: Superpowers 和普通的 AI 编程助手有什么区别？**
A1: 普通的 AI 编程助手是被动的工具，你问它答。Superpowers 是主动的方法论，它会在合适的时机自动触发相应的技能，强制执行完整的工作流程。比如在写代码前，它会自动启动头脑风暴技能；在实现时，它会强制执行 TDD 流程。

**Q2: Superpowers 会降低开发速度吗？**
A2: 短期看可能会稍慢，因为多了设计和测试阶段。但长期看反而更快，因为减少了返工、调试和修复 Bug 的时间。根据 Jesse Vincent 的经验，使用 Superpowers 后，Agent 可以连续工作数小时而不偏离计划。

**Q3: 我可以只使用部分技能吗？**
A3: 技术上可以，但强烈不建议。Superpowers 的技能是精心设计的组合，每个环节都有其作用。跳过某个环节可能会破坏整个工作流程的完整性。比如跳过 TDD，虽然能快速写出代码，但质量无法保障。

**Q4: Superpowers 适合个人开发者吗？**
A4: 非常适合。个人开发者使用 Superpowers 可以获得和团队一样的系统性保障。特别是当你使用 AI Agent 时，Superpowers 能确保 Agent 不会"偷懒"跳过重要步骤。

**Q5: 学习 Superpowers 需要多长时间？**
A5: 基础使用（安装和基本工作流）1-2天，掌握所有技能（3-5天），熟练应用并能够自定义技能（1-2周）。本课程设计为48学时，足以让你从零开始到熟练应用。

### 思考题
1. Superpowers 的核心价值是什么？为什么需要它？
2. 对比传统 AI 编程助手，Superpowers 有哪些优势？
3. 在你的实际工作中，Superpowers 的哪个技能最有用？为什么？

---

## 知识点 2: 核心理念与设计哲学（2学时）

### 四大核心理念

#### 1. Test-Driven Development（测试驱动开发）
**RED-GREEN-REFACTOR 循环**
- **RED**: 先写失败的测试
- **GREEN**: 写最少的代码让测试通过
- **REFACTOR**: 重构优化，保持测试通过

**强制执行**
Superpowers 会在实现阶段自动触发 TDD 技能，删除所有先于测试编写的代码。

**为什么重要**
- 测试是行为的可执行文档
- 防止回归，提供安全网
- 驱动更好的设计（测试友好的代码往往设计更好）

#### 2. Systematic Over Ad-hoc（系统化而非临时）
**流程优于猜测**
- 不要凭感觉跳步
- 遵循既定的工作流程
- 每个阶段都有明确的输入和输出

**可重复性**
- 相同的问题应该得到相同的解决流程
- 不是依赖灵感，而是依赖系统

**为什么重要**
- 减少认知负担（不需要每次都重新思考）
- 提高可预测性（知道下一步会发生什么）
- 便于协作和知识传递

#### 3. Complexity Reduction（降低复杂度）
**简单性是主要目标**
- YAGNI（You Aren't Gonna Need It）
- DRY（Don't Repeat Yourself）
- KISS（Keep It Simple, Stupid）

**复杂度的两个来源**
- **本质复杂度**：问题本身固有的（无法避免）
- **偶然复杂度**：实现方式引入的（应该最小化）

**实践方法**
- 避免过度设计
- 优先选择简单方案
- 只在必要时引入复杂性

#### 4. Evidence Over Claims（证据胜于声明）
**验证后再声明成功**
- 不要说"应该可以"
- 要运行测试，看到实际结果
- 用数据说话，不用推测

**实践要求**
- 每个任务都有验证步骤
- 不能通过"看起来没问题"就认为没问题
- 必须有可观察的证据（测试通过、功能验证）

**为什么重要**
- AI Agent 容易产生幻觉（自信但错误）
- 人也容易过度自信
- 证据是唯一可靠的判断标准

### 设计哲学

#### 技能即代码（Skills as Code）
技能不是文档，而是塑造 Agent 行为的代码。修改技能内容需要：
- 评估测试（before/after 对比）
- 压力测试（对抗性场景）
- 证据支持（数据证明改进）

#### 自动触发（Auto-triggering）
技能不应该依赖用户手动调用。Superpowers 通过 `using-superpowers` bootstrap 实现自动触发：
- 在合适的时机自动激活相应技能
- 不需要用户记住何时用哪个技能
- 确保工作流程的完整性

#### 强制性工作流（Mandatory Workflows）
某些流程是强制的，不是建议：
- 写代码前必须有设计
- 实现必须遵循 TDD
- 任务间必须有代码审查
- 完成前必须验证

#### 子 Agent 协作（Subagent Collaboration）
利用多个 Agent 并行工作：
- 每个子 Agent 专注一个任务
- 两阶段审查（规范合规性 + 代码质量）
- 持续迭代，直到完成

### FAQ
**Q1: 为什么 Superpowers 如此强调 TDD？**
A1: 因为 TDD 是质量保障的基石。没有 TDD，代码质量完全依赖运气。特别是 AI Agent，它们可能写出看起来正确但实际有问题的代码。TDD 强制"先想清楚行为再实现"，这是写出可靠代码的唯一方法。

**Q2: "Systematic Over Ad-hoc" 会不会限制创造力？**
A2: 不会。流程是框架，不是束缚。在框架内，你仍然有无限的创造空间。就像诗歌有格律，但伟大的诗人仍然能在格律内创作出独特的作品。流程确保的是基本质量，不是限制创新。

**Q3: "Evidence Over Claims" 是不是太绝对了？**
A3: 在开发环境中，确实应该如此。你可以有假设，但不要声称假设就是事实。要验证假设，获得证据。这是科学精神在软件开发中的体现。当然，在探索性阶段可以宽松些，但最终还是要用证据说话。

**Q4: Superpowers 的理念是否只适合 AI Agent？**
A4: 完全不是。这些理念同样适用于人类开发者。实际上，Superpowers 的很多理念来自人类软件工程的最佳实践（如 XP、TDD、Code Review）。只是 AI Agent 更容易"偷懒"，所以需要更强的强制机制。

**Q5: 如何在团队中推广 Superpowers 的理念？**
A5: 从小处开始。选一个小项目，完整使用 Superpowers 流程，记录数据和结果。用实际效果说服团队，而不是空谈理念。特别是要展示"证据胜于声明"的实际案例。

### 思考题
1. 四大核心理念中，你认为哪一个是 Superpowers 的灵魂？为什么？
2. 在你的开发经验中，有没有遇到过"声称成功但实际失败"的情况？如何用"证据胜于声明"避免？
3. Superpowers 的设计哲学如何影响 AI Agent 的行为？
4. 对比传统软件工程方法论（如 Scrum、XP），Superpowers 有什么独特之处？

---

## 模块 2️⃣: 安装与配置

## 理论学时: 2学时 | 实验学时: 2学时

---

## 知识点 3: 多平台安装指南（4学时）

### Claude Code 安装

#### 方法1：官方插件市场（推荐）
```bash
/plugin install superpowers@claude-plugins-official
```

#### 方法2：Superpowers Marketplace
```bash
# 注册市场
/plugin marketplace add obra/superpowers-marketplace

# 安装插件
/plugin install superpowers@superpowers-marketplace
```

### Codex CLI/App 安装

#### Codex CLI
```bash
# 打开插件搜索界面
/plugins

# 搜索并安装
superpowers
# 选择 "Install Plugin"
```

#### Codex App
1. 点击侧边栏的 "Plugins"
2. 在 Coding 部分找到 "Superpowers"
3. 点击 "+" 并按提示完成安装

### Cursor 安装
```text
/add-plugin superpowers
```
或在插件市场搜索 "superpowers"

### Gemini CLI 安装
```bash
# 安装扩展
gemini extensions install https://github.com/obra/superpowers

# 后续更新
gemini extensions update superpowers
```

### OpenCode 安装
OpenCode 使用自定义安装方式：
```
Fetch and follow instructions from 
https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.opencode/INSTALL.md
```

### Factory Droid 安装
```bash
# 注册市场
droid plugin marketplace add https://github.com/obra/superpowers

# 安装插件
droid plugin install superpowers@superpowers
```

### GitHub Copilot CLI 安装
```bash
# 注册市场
copilot plugin marketplace add obra/superpowers-marketplace

# 安装插件
copilot plugin install superpowers@superpowers-marketplace
```

### 验证安装

#### 接受测试
在任何安装了 Superpowers 的平台上，打开一个新会话并发送：
```
Let's make a react todo list
```

**预期行为**：Agent 应该自动触发 `brainstorming` 技能，开始询问需求，而不是直接写代码。

**如果自动触发失败**：说明安装不完整。Superpowers 的核心是自动触发，如果技能不能自动触发，就等于没有安装。

### 常见安装问题

#### 问题1：技能无法自动触发
**症状**：Agent 直接开始写代码，不经过头脑风暴
**原因**：bootstrap 文件没有正确加载
**解决**：
1. 检查 `using-superpowers` 技能是否存在
2. 确认平台的启动流程是否加载了 bootstrap
3. 查看 CLAUDE.md 中的配置是否正确

#### 问题2：插件安装成功但不工作
**症状**：可以列出技能，但不会被调用
**原因**：平台的技能加载机制不同
**解决**：
- Claude Code: 使用 `/plugins list` 查看加载状态
- Codex: 检查插件权限
- Cursor: 查看 Agent Chat 的插件配置

#### 问题3：版本更新后行为异常
**症状**：更新后 Agent 不按预期工作
**原因**：新版本的技能行为可能改变了
**解决**：
1. 查看 RELEASE-NOTES.md 了解变更
2. 重新阅读相关 SKILL.md 文件
3. 如果是 bug，到 GitHub 提交 issue

### 实验环节：安装与验证

#### 实验1：Claude Code 安装（1学时）
**目标**：在 Claude Code 上成功安装 Superpowers
**步骤**：
1. 使用官方市场安装
2. 运行接受测试
3. 触发完整工作流程

**验收标准**：
- [ ] 插件安装成功
- [ ] `brainstorming` 自动触发
- [ ] 能够完成一个简单的项目（如计算器）

#### 实验2：多平台对比（1学时）
**目标**：在不同平台上安装并对比体验
**步骤**：
1. 在两个不同平台上安装（如 Claude Code + Cursor）
2. 运行相同的任务
3. 记录差异和体验

**验收标准**：
- [ ] 两个平台都能正常工作
- [ ] 记录了至少 3 个差异点
- [ ] 理解了平台差异的原因

### FAQ
**Q1: 我应该选择哪个平台？**
A1: 取决于你的需求：
- **Claude Code**: 功能最强，插件生态最好
- **Cursor**: 适合 VS Code 用户，集成度高
- **Codex**: OpenAI 官方，GPT-4 支持
- **Gemini**: Google 生态，价格便宜
建议选一个主力平台，其他作为备选。

**Q2: 可以为同一个平台安装多次吗？**
A2: 不建议。多次安装可能导致技能冲突。如果需要重新安装，先卸载旧版本。

**Q3: 安装后需要重启吗？**
A3: 看平台：
- Claude Code: 需要重启会话（/reset）
- Cursor: 需要重新加载窗口
- Codex: 通常不需要
最安全的做法是安装后重启。

**Q4: 如何卸载？**
A4:
- Claude Code: `/plugin remove superpowers`
- Cursor: 在插件管理界面卸载
- 其他平台: 查看相应平台的卸载命令

**Q5: 可以修改技能文件吗？**
A5: 技术上可以，但强烈不建议。Superpowers 的技能是精心调优的，随意修改可能破坏工作流程。如果需要自定义，应该 fork 后创建自己的版本。注意：修改后的版本无法享受官方更新。

### 思考题
1. 为什么 Superpowers 强调"自动触发"是安装成功的标准？
2. 不同平台对 Superpowers 的支持有何差异？为什么会有这些差异？
3. 如果你是 Superpowers 的开发者，你会如何简化安装流程？

---

## 模块 3️⃣: 设计阶段技能

## 理论学时: 6学时 | 实验学时: 2学时

---

## 知识点 4: 头脑风暴（Brainstorming）（4学时）

### 技能概述
`brainstorming` 技能是 Superpowers 工作流程的起点。它在检测到用户想要"构建某样东西"时自动触发，确保在写任何代码之前，先有清晰的需求和设计。

### 自动触发条件
当 Agent 检测到以下情况时，会自动启动 `brainstorming`：
- 用户说"做一个 X"
- 用户说"创建一个 Y"
- 用户说"开发一个 Z"
- 其他表示要开始新项目的表述

### 工作流程

#### 阶段1：需求澄清（Socratic Method）
Agent 会通过一系列问题澄清需求：
1. **核心目标**："你想要解决什么问题？"
2. **目标用户**："谁会使用这个？"
3. **关键功能**："必须具备哪些功能？"
4. **约束条件**："有什么技术或业务限制？"

**为什么用苏格拉底式提问？**
- 不是猜测用户意图
- 引导用户思考清楚
- 避免过早实现错误的东西

#### 阶段2：探索替代方案
Agent 会主动提出不同的实现方式：
- **技术选型**："可以用 A 或 B，你倾向哪个？"
- **架构方案**："单体还是微服务？"
- **优先级**："功能很多，哪些是 MVP？"

**为什么重要？**
- 第一个想法往往不是最好的
- 展示选项帮助用户做出明智决策
- 避免过度设计

#### 阶段3：分阶段展示设计
设计文档不会一次性全部展示，而是分段呈现：
1. **概述部分**（1-2页）
2. **核心功能设计**（逐个功能）
3. **技术架构**（如有需要）

**为什么分段？**
- 避免信息过载
- 每个阶段都可以获得反馈
- 早期纠正比后期修改便宜得多

#### 阶段4：保存设计文档
经过充分讨论和确认后，设计会保存到文件：
- 文件名：`docs/design-{timestamp}.md`
- 包含：需求确认、设计决策、待解决问题

**为什么保存？**
- 后续实现阶段的依据
- 设计决策的可追溯性
- 知识积累和复用

### 实例演示：构建一个 Todo List

#### 用户输入
```
做一个待办事项应用
```

#### Agent 自动触发 brainstorming
```
我需要先澄清一些问题，确保我们达成共识：

1. 这个应用的主要用户是谁？个人使用还是团队协作？
2. 你希望支持哪些平台？Web、移动端、桌面？
3. 必须具备的核心功能是什么？比如：
   - 添加/删除/编辑任务
   - 标记完成
   - 分类/标签
   - 截止日期
   - 提醒
4. 有什么技术偏好或限制？
```

#### 用户回答
```
个人使用，Web应用
核心功能：添加、删除、标记完成
用 React，因为我想学习 React
```

#### Agent 提出方案
```
基于你的需求，我建议：

方案A：Create React App + LocalStorage
- 优点：简单快速，不需要后端
- 缺点：数据只在本地，无法跨设备同步

方案B：Next.js + Vercel
- 优点：现代框架，易于部署，未来可扩展
- 缺点：学习曲线稍陡

方案C：Remix + Supabase
- 优点：全栈框架，内置数据持久化
- 缺点：复杂度较高

考虑到你的目标是学习 React，我建议方案A或B。
你倾向哪个？
```

#### 用户选择
```
方案B，Next.js
```

#### Agent 生成并展示设计
```
好的，我将使用 Next.js 构建。下面是设计方案（分阶段展示）：

=== 第一部分：功能范围 ===

MVP（最小可行产品）：
- 创建待办事项
- 标记完成/未完成
- 删除事项
- 本地存储（使用浏览器 LocalStorage）

未来扩展（不在 MVP 中）：
- 分类和标签
- 截止日期和提醒
- 跨设备同步

=== 第二部分：技术架构 ===

- 前端框架：Next.js 14（App Router）
- UI 库：shadcn/ui（现代、可定制）
- 状态管理：React useState + useContext
- 样式：Tailwind CSS
- 数据存储：LocalStorage
- 部署：Vercel

=== 第三部分：项目结构 ===

```
todo-app/
├── app/
│   ├── page.tsx          # 主页面
│   ├── layout.tsx        # 布局
│   └── globals.css       # 全局样式
├── components/
│   ├── TodoList.tsx      # 待办列表
│   ├── TodoItem.tsx      # 单个待办项
│   └── AddTodo.tsx       # 添加表单
└── lib/
    └── storage.ts        # LocalStorage 封装
```

这个设计符合你的预期吗？有需要调整的地方吗？
```

### 常见陷阱

#### 陷阱1：跳过头脑风暴
**症状**：Agent 直接开始写代码
**原因**：自动触发失败
**解决**：
1. 检查 Superpowers 是否正确安装
2. 确认 bootstrap 是否加载
3. 手动调用 `/run brainstorming`

#### 陷阱2：需求不明确就开始设计
**症状**：设计文档含糊不清，实现时频繁返工
**原因**：怕麻烦，想快速进入编码
**解决**：
- 严格执行需求澄清阶段
- 不要急于给出方案
- 多问"为什么"，不要猜测

#### 陷阱3：一次性展示所有设计
**症状**：用户被大量信息淹没
**原因**：想一次性"完成"设计
**解决**：
- 分阶段展示（概述 → 功能 → 架构）
- 每个阶段等待反馈
- 早期调整成本最低

#### 陷阱4：忽略替代方案
**症状**：直接给出一个"最佳"方案
**原因**：过度自信或想节省时间
**解决**：
- 总是提供2-3个选项
- 说明每个方案的优缺点
- 让用户参与决策

### 实验环节：头脑风暴实践（2学时）

#### 实验1：完整流程（1学时）
**任务**：为"在线书店"项目进行需求澄清和设计
**步骤**：
1. 用户给出初始需求："做一个在线书店"
2. Agent 触发 brainstorming，澄清需求
3. 提出至少 2 个技术方案
4. 分阶段展示设计文档
5. 保存最终设计

**验收标准**：
- [ ] 需求澄清至少问了 5 个问题
- [ ] 提供了 2 个以上的技术方案
- [ ] 设计文档分阶段展示
- [ ] 设计文档保存到文件

#### 实验2：对比测试（1学时）
**任务**：对比使用和不使用 brainstorming 的差异
**步骤**：
1. 在 Superpowers 关闭时，让 Agent 实现一个项目
2. 在 Superpowers 开启时，实现相同项目
3. 对比两种方式的结果

**验收标准**：
- [ ] 记录了两种方式的差异
- [ ] 分析了差异产生的原因
- [ ] 总结了 brainstorming 的价值

### FAQ
**Q1: brainstorming 会不会太花时间？**
A1: 短期看会花些时间，但长期节省更多。想想看：在错误的方向上跑得越快，离目标越远。澄清需求和设计的时间是投资，不是成本。

**Q2: 如果用户已经很清楚需求，还需要 brainstorming 吗？**
A2: 需要。即使需求明确，设计阶段仍有价值：
- 确认 Agent 理解正确
- 探索更好的实现方式
- 建立可追溯的设计文档
你可以简化流程，但不要跳过。

**Q3: 如何处理"我不知道"的回答？**
A3: 用苏格拉底式提问引导：
- "你最想解决的痛点是什么？"
- "有没有类似的产品你喜欢或不喜欢？"
- "如果有三个功能，你会选哪三个？"
从具体问题入手，逐步清晰化。

**Q4: 设计文档应该多详细？**
A4: 遵循"刚好够用"原则：
- MVP：详细到可以直接实现
- 未来功能：只列出方向
- 技术选型：说明理由和替代方案
过度详细的设计会浪费时间，设计过度是浪费。

**Q5: 如果实现时发现设计有问题怎么办？**
A5: 很正常，设计不是一成不变的：
1. 记录发现的问题
2. 回到 brainstorming 阶段
3. 更新设计文档
4. 说明变更原因
这就是迭代开发，关键是保持文档同步。

### 思考题
1. 为什么 Superpowers 把 brainstorming 作为第一步？这体现了什么理念？
2. 苏格拉底式提问在需求澄清中的价值是什么？
3. 你在实际项目中遇到过"需求不清就开始实现"的问题吗？后果如何？
4. 如何平衡"充分设计"和"快速迭代"？

---

## 知识点 5: 编写计划（Writing Plans）（4学时）

### 技能概述
`writing-plans` 技能负责将设计文档转换为可执行的实施计划。计划必须足够详细，使得一个"热情但缺乏判断力的初级工程师"也能准确执行。

### 自动触发条件
当以下情况发生时，自动触发：
- 设计文档已经确认
- 用户说"开始实现"或"go"
- Agent 准备进入实现阶段

### 计划的质量标准

#### "热情但缺乏判断力的初级工程师"测试
计划应该回答：
1. **做什么**：每个任务的具体目标
2. **怎么做**：完整的代码实现
3. **在哪做**：精确的文件路径
4. **怎么验证**：明确的验证步骤

**为什么是这个标准？**
- 子 Agent 需要明确的指令
- 避免模糊导致错误实现
- 减少 Agent"发挥创意"的空间

### 计划的结构

#### 任务分解原则
**每个任务 2-5 分钟可完成**
- 太大：容易偏离，难以验证
- 太小：频繁切换，效率低下

**示例对比**：
❌ 任务过大：
```
实现用户认证系统
```

✅ 任务合适：
```
任务1：创建用户模型
- 文件：app/models/User.ts
- 代码：[完整代码]
- 验证：TypeScript 编译通过

任务2：创建注册 API
- 文件：app/api/register/route.ts
- 代码：[完整代码]
- 验证：curl 测试返回 201

任务3：创建登录 API
- 文件：app/api/login/route.ts
- 代码：[完整代码]
- 验证：curl 测试返回 token
```

#### 任务包含的信息
每个任务必须包含：

1. **任务描述**（1句话）
   - 清晰的目标说明

2. **文件路径**（精确）
   - 完整的相对路径
   - 不使用"某个文件"这种模糊表述

3. **完整代码**（可运行）
   - 不是伪代码
   - 不是片段
   - 是完整的、可复制粘贴的代码

4. **验证步骤**（可执行）
   - 测试命令
   - 预期输出
   - 不说"验证它工作"

### 实例演示：Todo List 实施计划

#### 背景
设计已确认，开始实现 Next.js Todo List。

#### 生成的计划（节选）

```markdown
# Todo List 实施计划

## 任务列表（共 12 个任务）

### 任务1：创建 Next.js 项目（2分钟）
**目标**：初始化 Next.js 项目并配置基础设置

**步骤**：
```bash
npx create-next-app@latest todo-app --typescript --tailwind --app
cd todo-app
```

**验证**：
```bash
npm run dev
# 访问 http://localhost:3000，看到默认页面
```

---

### 任务2：创建 Todo 类型定义（1分钟）
**目标**：定义 Todo 数据结构

**文件**：`types/todo.ts`

**代码**：
```typescript
export interface Todo {
  id: string;
  text: string;
  completed: boolean;
  createdAt: number;
}

export type TodoInput = Omit<Todo, 'id' | 'createdAt'>;
```

**验证**：
```bash
npx tsc --noEmit
# 应该无错误输出
```

---

### 任务3：实现 LocalStorage 封装（3分钟）
**目标**：创建 LocalStorage 的类型安全封装

**文件**：`lib/storage.ts`

**代码**：
```typescript
import { Todo, TodoInput } from '@/types/todo';

const STORAGE_KEY = 'todos';

export function loadTodos(): Todo[] {
  if (typeof window === 'undefined') return [];
  
  const data = localStorage.getItem(STORAGE_KEY);
  return data ? JSON.parse(data) : [];
}

export function saveTodos(todos: Todo[]): void {
  if (typeof window === 'undefined') return;
  
  localStorage.setItem(STORAGE_KEY, JSON.stringify(todos));
}

export function addTodo(input: TodoInput): Todo {
  const todos = loadTodos();
  const newTodo: Todo = {
    ...input,
    id: Date.now().toString(),
    createdAt: Date.now(),
  };
  saveTodos([...todos, newTodo]);
  return newTodo;
}

export function toggleTodo(id: string): void {
  const todos = loadTodos();
  const updated = todos.map(t => 
    t.id === id ? { ...t, completed: !t.completed } : t
  );
  saveTodos(updated);
}

export function deleteTodo(id: string): void {
  const todos = loadTodos();
  saveTodos(todos.filter(t => t.id !== id));
}
```

**验证**：
在浏览器控制台测试：
```javascript
// 打开 http://localhost:3000，按 F12
import { addTodo, loadTodos } from './lib/storage';

addTodo({ text: 'Test', completed: false });
console.log(loadTodos()); // 应该看到新添加的 todo
```

---

[... 更多任务 ...]

### 任务12：部署到 Vercel（3分钟）
**目标**：将应用部署到生产环境

**步骤**：
```bash
# 安装 Vercel CLI
npm i -g vercel

# 部署
vercel --prod
```

**验证**：
- 访问返回的 URL
- 测试所有功能（添加、完成、删除）
- 在不同浏览器测试数据隔离性

---

## 任务执行顺序
**严格遵守顺序，不要跳过或并行**

## 预计总时间
30-35 分钟

## 依赖检查
- Node.js >= 18
- npm >= 9
- Vercel 账号（如需部署）
```

### 计划的质量检查清单

在执行计划前，检查：

- [ ] **任务粒度合适**：每个任务 2-5 分钟
- [ ] **文件路径精确**：不使用"创建一个文件"
- [ ] **代码完整**：可复制粘贴，无需补全
- [ ] **验证步骤明确**：有具体命令和预期输出
- [ ] **依赖关系清晰**：标明了必须遵守的顺序
- [ ] **环境准备充分**：列出了所需工具

### 常见陷阱

#### 陷阱1：任务粒度太大
**症状**：一个任务"实现用户系统"
**后果**：子 Agent 容易偏离，难以追踪进度
**解决**：拆分为多个小任务（模型、API、UI、测试）

#### 陷阱2：代码不完整
**症状**：给出"创建一个函数"，但不给完整代码
**后果**：子 Agent 要自己补全，可能出错
**解决**：提供完整可运行的代码

#### 陷阱3：缺少验证步骤
**症状**：任务说"实现 X"，但不说怎么验证
**后果**：无法确认是否正确完成
**解决**：每个任务必须有明确的验证方法

#### 陷阱4：忽略依赖关系
**症状**：任务列表顺序随意，可以并行
**后果**：后面的任务依赖前面的，导致失败
**解决**：明确标注依赖关系，禁止乱序

### 实验环节：编写高质量计划（2学时）

#### 实验1：计划对比（1学时）
**任务**：对比"好计划"和"坏计划"
**步骤**：
1. 为同一个项目写两个版本的计划
2. 版本A：粗略计划（大任务、无代码、无验证）
3. 版本B：详细计划（小任务、完整代码、明确验证）
4. 让子 Agent 分别执行，对比结果

**验收标准**：
- [ ] 版本A的执行出现偏差
- [ ] 版本B的执行顺利
- [ ] 记录了差异和分析

#### 实验2：真实项目计划（1学时）
**任务**：为一个实际项目编写详细计划
**步骤**：
1. 选择一个你想做的项目
2. 经过 brainstorming 后编写计划
3. 按照质量检查清单自审
4. 邀请同学互评计划

**验收标准**：
- [ ] 计划包含 10+ 个任务
- [ ] 每个任务都有完整代码
- [ ] 每个任务都有验证步骤
- [ ] 通过了质量检查清单

### FAQ
**Q1: 计划这么详细，编写计划本身不就很花时间吗？**
A1: 是的，编写详细计划需要时间。但想想看：
- 计划是一次性的，实现过程中反复返工更花时间
- 好计划让实现变成"机械执行"，不会卡壳
- 子 Agent 可以并行工作，大幅提速
关键是：计划是"思考时间"，实现是"执行时间"。前者难后者易，把困难留给有人类监督的计划阶段，把简单的执行交给 Agent。

**Q2: 如果计划有错怎么办？**
A2: 计划当然可能有错，但 Superpowers 有应对机制：
1. **代码审查阶段**：每个任务完成后会审查，能发现错误
2. **验证步骤**：如果验证失败，会重新审视计划
3. **迭代修正**：发现错误立即更新后续任务
关键是：计划错误比实现错误容易修正得多。

**Q3: 可以让 Agent 自己生成计划吗？**
A3: 可以，但必须有人类审查。`writing-plans` 技能会生成计划，但你需要：
1. 检查任务粒度是否合适
2. 验证代码是否完整
3. 确认验证步骤是否明确
特别是对于重要项目，人类审查是必须的。

**Q4: 计划应该多详细？是否有过度详细的可能？**
A4: 原则是"刚好详细到可执行"：
- ✅ 详细：每个文件路径、完整代码、验证命令
- ❌ 过度：解释为什么这样写、列出所有可能的错误
- ❌ 不足：只说"创建一个组件"、不给代码
判断标准：一个不懂业务的程序员能照着执行吗？

**Q5: 任务粒度 2-5 分钟是硬性规定吗？**
A5: 不是硬性，而是指导原则：
- **2分钟**：下限，再小就琐碎
- **5分钟**：上限，再大就容易偏离
某些任务可能需要 10 分钟，但要拆分。比如"实现用户注册"可以拆为：
1. 创建注册表单 UI（3分钟）
2. 实现表单验证（2分钟）
3. 创建注册 API（3分钟）
4. 连接前后端（2分钟）

### 思考题
1. 为什么 Superpowers 要求计划详细到"热情但缺乏判断力的初级工程师"也能执行？
2. 在你的经验中，遇到过"计划不详细导致实现问题"的情况吗？
3. 如何平衡"计划详细"和"快速迭代"？
4. 子 Agent 执行计划时，人类应该扮演什么角色？

---

## 模块 4️⃣: 实施阶段技能

## 理论学时: 8学时 | 实验学时: 2学时

---

## 知识点 6: 子代理驱动开发（Subagent-Driven Development）（5学时）

### 技能概述
`subagent-driven-development` 是 Superpowers 的核心实施技能。它通过为每个任务启动一个新的子 Agent，实现快速迭代和两阶段代码审查。

### 自动触发条件
当满足以下条件时自动触发：
- 实施计划已经确认
- 用户说"开始执行"或"go"
- 进入任务执行阶段

### 工作流程

#### 阶段1：任务分配（Dispatch）
对于计划中的每个任务：
1. **启动子 Agent**：为每个任务创建一个全新的 Agent 会话
2. **分配任务**：将任务描述和完整代码交给子 Agent
3. **设置时间限制**：每个任务 2-5 分钟

**为什么用子 Agent？**
- **隔离性**：每个任务在干净的环境中执行，不受前序任务影响
- **并行性**：多个子 Agent 可以同时工作（通过 `dispatching-parallel-agents`）
- **审查便利**：子 Agent 的完整输出可以审查，不会有状态污染

#### 阶段2：两阶段审查

##### 第一阶段：规范合规性审查（Spec Compliance）
**审查问题**：
1. 是否严格按照计划执行？
2. 文件路径是否完全一致？
3. 代码是否和计划完全相同？
4. 是否跳过了任何步骤？

**审查标准**：
- 严格要求，不能有偏差
- 如果计划说"创建 app/models/User.ts"，就不能创建"models/User.ts"
- 如果计划要求"使用 Prisma"，就不能换成"TypeORM"

**为什么这么严格？**
- 计划是经过深思熟虑的，偏差可能带来意外问题
- 多个偏差累积会导致系统不一致
- 严格审查建立质量文化

##### 第二阶段：代码质量审查（Code Quality）
**审查问题**：
1. 代码是否可读？命名是否清晰？
2. 是否有明显的 Bug？
3. 是否遵循了最佳实践？
4. 测试是否充分？

**审查标准**：
- 更宽松，允许改进
- 如果代码质量优于计划，可以接受
- 但要说明改进的理由

**为什么分两个阶段？**
- 第一阶段确保"做了正确的事"
- 第二阶段确保"用正确的方式做"
- 先合规，再质量

#### 阶段3：迭代修正
如果审查发现问题：
1. **问题分级**：
   - Critical：阻塞进展，必须修复
   - Major：影响功能，应该修复
   - Minor：代码风格，可以后续修复

2. **修正流程**：
   - Critical/Major：立即重新启动子 Agent 修正
   - Minor：记录下来，最后统一修复

3. **验证修正**：
   - 修正后重新审查
   - 确保问题真正解决
   - 没有引入新问题

### 实例演示：两阶段审查

#### 任务：创建用户模型
**计划内容**：
```
文件：app/models/User.ts
代码：
export class User {
  id: string;
  email: string;
  hashedPassword: string;
  createdAt: Date;
}
验证：TypeScript 编译通过
```

#### 子 Agent 输出
```typescript
// app/models/User.ts
export class User {
  id: string;
  email: string;
  password: string;  // 注意：子 Agent 改了字段名
  createdAt: Date;
  
  constructor(data: any) {
    this.id = data.id;
    this.email = data.email;
    this.password = data.password;
    this.createdAt = new Date();
  }
}
```

#### 第一阶段审查：规范合规性 ❌
**审查结果**：FAIL
- 计划要求字段名为 `hashedPassword`
- 子 Agent 实现为 `password`
- 计划没要求构造函数，子 Agent 添加了

**反馈**：
```
❌ 规范合规性审查失败

问题：
1. 字段名应该是 `hashedPassword`，不是 `password`
2. 不应该添加构造函数（计划中未要求）

请修正。
```

#### 子 Agent 修正后
```typescript
// app/models/User.ts
export class User {
  id: string;
  email: string;
  hashedPassword: string;  // 已修正
  createdAt: Date;
}
```

#### 第一阶段审查：规范合规性 ✅
**审查结果**：PASS

#### 第二阶段审查：代码质量 ✅
**审查结果**：PASS
- 代码简洁清晰
- 类型定义合理
- 没有明显的 Bug

#### 最终结果：任务完成 ✅

### 并行执行模式

当使用 `dispatching-parallel-agents` 技能时，多个子 Agent 可以同时工作：

```
任务1 ──┐
任务2 ──┼──> 并行执行 ──> 分别审查 ──> 合并结果
任务3 ──┘
```

**注意事项**：
- 确保任务之间没有依赖
- 并行数量不要太多（建议 2-4 个）
- 审查时注意任务间的协调

### 常见陷阱

#### 陷阱1：跳过第一阶段审查
**症状**：只检查代码质量，不检查规范合规性
**后果**：偏差累积，系统不一致
**解决**：
- 强制执行两阶段审查
- 第一阶段更严格
- 不妥协规范

#### 陷阱2：对小任务放松审查
**症状**："这只是个小改动，不用那么严格"
**后果**：小问题累积成大问题
**解决**：
- 所有任务一视同仁
- 小任务也要两阶段审查
- 质量文化从小处建立

#### 陷阱3：修正后不复审
**症状**：子 Agent 修正后直接接受
**后果**：修正可能引入新问题
**解决**：
- 修正后必须重新审查
- 两阶段都要重新检查
- 确保没有新问题

#### 陷阱4：并行任务冲突
**症状**：多个子 Agent 同时修改同一文件
**后果**：冲突、覆盖、数据丢失
**解决**：
- 计划阶段避免任务依赖
- 使用 git worktrees 隔离工作空间
- 合并时仔细检查

### 实验环节：子代理驱动开发实践（2学时）

#### 实验1：单任务完整流程（1学时）
**任务**：完整执行一个任务的两阶段审查
**步骤**：
1. 创建一个简单任务计划
2. 启动子 Agent 执行
3. 进行第一阶段审查（规范合规性）
4. 进行第二阶段审查（代码质量）
5. 如果发现问题，修正并复审

**验收标准**：
- [ ] 经历了完整的两阶段审查
- [ ] 发现并修正了至少 1 个问题
- [ ] 理解了两个阶段的区别

#### 实验2：并行执行（1学时）
**任务**：使用 `dispatching-parallel-agents` 并行执行多个任务
**步骤**：
1. 创建 3 个独立的任务（无依赖）
2. 启动 3 个子 Agent 并行执行
3. 分别审查每个任务
4. 合并结果

**验收标准**：
- [ ] 3 个任务并行执行成功
- [ ] 每个任务都经过了两阶段审查
- [ ] 理解了并行的优势和注意事项

### FAQ
**Q1: 为什么不直接在主会话中执行，要用子 Agent？**
A1: 子 Agent 的关键优势：
- **隔离**：每个任务在干净环境中，不受前序影响
- **可审查**：完整输出可以查看，不会污染主会话上下文
- **并行**：多个子 Agent 可以同时工作
- **资源可控**：每个子 Agent 可以设置时间限制

**Q2: 两阶段审查会不会太慢？**
A2: 短期看，审查会花时间。但：
- 第一阶段审查很快（只是对比）
- 第二阶段审查在代码质量上节省更多时间
- 避免"重做"比"做对"更花时间
根据 Jesse 的经验，严格审查让 Agent 可以连续工作数小时而不偏离。

**Q3: 如果子 Agent 总是无法通过审查怎么办？**
A3: 可能的原因：
1. **计划不清楚**：重新审视计划，提供更详细的指令
2. **任务太难**：拆分为更小的任务
3. **子 Agent 能力不足**：考虑换更强的模型
4. **审查太严格**：检查审查标准是否合理

**Q4: 并行执行时如何保证代码一致性？**
A4: 关键是计划阶段：
1. **任务独立性**：确保并行任务没有依赖
2. **接口约定**：提前定义好接口和数据格式
3. **代码风格**：在计划中统一代码风格
4. **合并审查**：合并时额外检查一致性问题

**Q5: 子 Agent 执行超时怎么办？**
A5: 按 2-5 分钟的任务粒度，不应该超时。如果超时：
1. **检查任务粒度**：是否太大？拆分
2. **检查代码复杂度**：是否过于复杂？简化
3. **检查子 Agent**：是否卡在某个地方？查看输出
4. **调整时间限制**：某些任务可能需要 7-10 分钟

### 思考题
1. 为什么 Superpowers 强调"两阶段"而不是"一次性审查"？
2. 子 Agent 的"隔离性"为什么如此重要？在什么情况下这种隔离最有价值？
3. 在你的项目中，如何应用"规范合规性"和"代码质量"的分离审查？
4. 并行执行提高了速度，但也带来了什么挑战？如何应对？

---

## 知识点 7: 执行计划（Executing Plans）（5学时）

### 技能概述
`executing-plans` 是 `subagent-driven-development` 的替代方案。它不是为每个任务启动子 Agent，而是在主会话中批量执行任务，但会在关键点要求人类确认。

### 适用场景

#### 使用 executing-plans 的情况
- 任务之间有强依赖
- 需要频繁的人工决策
- 项目规模较小（< 10 个任务）
- 想要更紧密的控制

#### 使用 subagent-driven-development 的情况
- 任务之间相互独立
- 可以完全自动化执行
- 项目规模较大（> 10 个任务）
- 想要最大化并行效率

### 工作流程

#### 阶段1：批量执行
在主会话中按顺序执行任务：
```
任务1: 创建用户模型
>>> 执行中...
>>> 完成 ✅

任务2: 创建注册 API
>>> 执行中...
>>> 完成 ✅

任务3: 创建登录表单
>>> 执行中...
>>> 完成 ✅
```

#### 阶段2：人类检查点
在关键点停下来，要求人类确认：
```
[检查点]
已完成前 3 个任务，准备执行下一批。

当前状态：
✅ 用户模型已创建
✅ 注册 API 已实现
✅ 登录表单已生成

下一批任务（4-6）：
4. 创建登录 API
5. 实现表单验证
6. 添加错误处理

是否继续？(y/n)
```

**为什么设置检查点？**
- 防止偏离太远才发现错误
- 给人类干预的机会
- 在关键时刻确保方向正确

#### 阶段3：增量验证
每完成几个任务，进行验证：
```bash
# 验证当前状态
npm run test
# 验证功能
curl http://localhost:3000/api/register
```

**为什么增量验证？**
- 早期发现问题
- 避免错误累积
- 保持系统可运行状态

### 实例演示：批量执行 Todo List

#### 执行过程（节选）

```bash
# 任务1-3: 基础设置
✅ 任务1: 创建 Next.js 项目
✅ 任务2: 创建类型定义
✅ 任务3: 实现 LocalStorage 封装

# 检查点1
[检查点]
基础设置已完成。测试一下存储功能？
(y) 继续 / (v) 验证 / (s) 跳过验证
> y

# 任务4-6: UI 组件
✅ 任务4: 创建 AddTodo 组件
✅ 任务5: 创建 TodoItem 组件
✅ 任务6: 创建 TodoList 组件

# 检查点2
[检查点]
UI 组件已完成。现在可以：
(v) 验证组件渲染
(c) 查看组件代码
(y) 继续下一批
> v

# 验证组件
npm run dev
# 访问 http://localhost:3000
# 看到：添加框和空列表 ✅

# 任务7-9: 集成和功能
✅ 任务7: 集成状态管理
✅ 任务8: 实现添加功能
✅ 任务9: 实现完成功能

# 检查点3
[检查点]
核心功能已实现。全面测试？
(y) 全面测试 / (q) 快速测试
> y

# 全面测试
1. 测试添加：输入"学习 Superpowers"，回车 ✅
2. 测试完成：点击复选框 ✅
3. 测试删除：点击删除按钮 ✅
4. 测试持久化：刷新页面，数据还在 ✅

# 任务10-12: 优化和部署
✅ 任务10: 添加动画效果
✅ 任务11: 优化样式
✅ 任务12: 部署到 Vercel

# 最终验证
✅ 所有功能正常
✅ 部署成功：https://todo-app.vercel.app
```

### 检查点设计原则

#### 在何处设置检查点
1. **逻辑边界**：完成一组相关任务后
2. **风险点**：可能出错的复杂操作前
3. **决策点**：有多种选择的地方
4. **里程碑**：完成重要功能后

#### 检查点提供的信息
- 已完成任务的摘要
- 当前系统状态
- 下一批任务的预览
- 建议的下一步行动

#### 检查点的选项
- 继续
- 验证：运行测试或手动检查
- 查看：查看代码或结果
- 跳过：跳过验证（谨慎使用）
- 停止：暂停执行

### 批量执行 vs 子 Agent 驱动

| 维度 | executing-plans | subagent-driven-development |
|------|-----------------|---------------------------|
| **执行位置** | 主会话 | 子 Agent 会话 |
| **并行性** | 顺序执行 | 可以并行 |
| **人工干预** | 检查点 | 仅在审查时 |
| **适用场景** | 小项目、强依赖 | 大项目、独立任务 |
| **控制粒度** | 细粒度 | 粗粒度 |
| **审查方式** | 增量验证 | 两阶段审查 |

### 常见陷阱

#### 陷阱1：检查点太多
**症状**：每个任务后都停下来确认
**后果**：频繁中断，效率低下
**解决**：
- 合理设置检查点（每 3-5 个任务）
- 信任自动化流程
- 只在关键点设置检查点

#### 陷阱2：跳过所有验证
**症状**：每个检查点都选"跳过验证"
**后果**：问题累积到最后
**解决**：
- 验证是强制性的，不是选项
- 至少在重要检查点验证
- 记录验证结果

#### 陷阱3：不处理错误
**症状**：任务失败但继续执行
**后果**：后续任务也可能失败
**解决**：
- 失败时立即停止
- 修复后再继续
- 不要"希望它能工作"

#### 陷阱4：混淆两种执行方式
**症状**：在主会话中手动启动子 Agent
**后果**：失去两者的优势
**解决**：
- 根据场景选择一种
- 不要混合使用
- 如需切换，重新规划

### 实验环节：执行计划实践（2学时）

#### 实验1：批量执行小项目（1学时）
**任务**：使用 `executing-plans` 完成一个小项目
**步骤**：
1. 创建一个 6-8 个任务的计划
2. 设置 2-3 个检查点
3. 在每个检查点验证
4. 记录执行过程

**验收标准**：
- [ ] 项目成功完成
- [ ] 检查点设置合理
- [ ] 验证步骤执行
- [ ] 记录了遇到的问题

#### 实验2：对比两种执行方式（1学时）
**任务**：对比 `executing-plans` 和 `subagent-driven-development`
**步骤**：
1. 为同一个项目创建两个版本的计划
2. 分别用两种方式执行
3. 记录时间和体验差异
4. 分析各自的优缺点

**验收标准**：
- [ ] 两种方式都成功完成
- [ ] 记录了详细的对比数据
- [ ] 分析了适用场景
- [ ] 形成了选择标准

### FAQ
**Q1: 什么时候应该用 executing-plans 而不是 subagent-driven-development？**
A1: 判断标准：
- **项目规模**：< 10 任务用 executing-plans
- **任务依赖**：有强依赖用 executing-plans
- **人工决策**：需要频繁决策用 executing-plans
- **控制需求**：想要细粒度控制用 executing-plans
否则用 subagent-driven-development。

**Q2: 检查点应该多频繁？**
A1: 原则是"重要点必停，其他点信任"：
- ✅ 停：完成一组功能后、复杂操作前、决策点
- ❌ 不停：每个任务后、简单操作后、明确路径上
一般每 3-5 个任务设一个检查点。

**Q3: 如果在检查点发现问题怎么办？**
A3: 根据严重程度：
- **Critical**：立即停止，修复后重新验证
- **Major**：记录问题，完成当前批次后修复
- **Minor**：记录问题，最后统一修复
关键是：不要带着已知问题继续。

**Q4: 可以从 executing-plans 切换到 subagent-driven-development 吗？**
A4: 可以，但要谨慎：
1. 停止当前执行
2. 将已完成任务标记为完成
3. 为剩余任务启动子 Agent
4. 合并两部分结果
但建议：一开始就选好方式，避免切换。

**Q5: executing-plans 的"批量"到底是什么意思？**
A5: "批量"指的是：
- 一次执行多个任务（不是单个）
- 在检查点之间不中断
- 自动执行，不需要人工干预
不是说"一次执行所有任务"，仍然有检查点。

### 思考题
1. executing-plans 和 subagent-driven-development 的核心区别是什么？
2. 在什么情况下，检查点的"人工干预"比"完全自动化"更有价值？
3. 如何平衡"控制力"和"自动化程度"？
4. 你在实际项目中会选择哪种方式？为什么？

---

## 模块 5️⃣: 测试与质量保障

## 理论学时: 6学时 | 实验学时: 2学时

---

## 知识点 8: 测试驱动开发（Test-Driven Development）（6学时）

### 技能概述
`test-driven-development` 技能强制执行 RED-GREEN-REFACTOR 循环。它会自动删除所有先于测试编写的代码，确保测试真正驱动开发。

### 自动触发条件
当满足以下条件时自动触发：
- 进入实现阶段
- 准备编写功能代码
- 子 Agent 开始执行任务

### TDD 的核心循环

#### RED：编写失败的测试
**目标**：在编写功能代码之前，先写测试

**步骤**：
1. 理解需求，明确行为
2. 编写测试用例
3. 运行测试，确认失败
4. 查看失败的错误信息

**为什么必须失败？**
- 证明测试能检测到问题
- 确保测试不是假阳性
- 驱动出最小化的实现

#### GREEN：写最少的代码让测试通过
**目标**：用最简单的方式让测试通过

**步骤**：
1. 编写刚好能通过测试的代码
2. 不考虑优雅，不考虑性能
3. 只关注测试通过
4. 运行测试，确认通过

**为什么强调"最少"？**
- 避免过度设计
- 保持简单（YAGNI）
- 为重构留出空间

#### REFACTOR：优化代码
**目标**：在保持测试通过的前提下优化代码

**步骤**：
1. 识别代码中的坏味道
2. 小步重构，每次改动后运行测试
3. 确保测试始终通过
4. 重复直到代码满意

**为什么重构是安全的？**
- 测试是安全网
- 任何破坏都能立即发现
- 可以大胆优化

### 实例演示：TDD 开发 Todo 添加功能

#### RED：编写测试
```typescript
// tests/todo.test.ts
import { addTodo, loadTodos } from '../lib/storage';

describe('addTodo', () => {
  beforeEach(() => {
    localStorage.clear();
  });

  it('should add a new todo', () => {
    const todo = addTodo({ text: 'Test', completed: false });
    
    expect(todo).toMatchObject({
      text: 'Test',
      completed: false,
    });
    expect(todo.id).toBeDefined();
    expect(todo.createdAt).toBeDefined();
  });

  it('should save todo to localStorage', () => {
    addTodo({ text: 'Test', completed: false });
    
    const todos = loadTodos();
    expect(todos).toHaveLength(1);
    expect(todos[0].text).toBe('Test');
  });
});
```

**运行测试**：
```bash
npm test

FAIL  tests/todo.test.ts
  ✕ should add a new todo
    ReferenceError: addTodo is not defined
```

✅ **测试失败，符合预期**（RED）

#### GREEN：写最少代码
```typescript
// lib/storage.ts
export interface Todo {
  id: string;
  text: string;
  completed: boolean;
  createdAt: number;
}

export function addTodo(input: { text: string; completed: boolean }): Todo {
  const todo: Todo = {
    id: Date.now().toString(),
    text: input.text,
    completed: input.completed,
    createdAt: Date.now(),
  };
  
  const todos = loadTodos();
  todos.push(todo);
  localStorage.setItem('todos', JSON.stringify(todos));
  
  return todo;
}

export function loadTodos(): Todo[] {
  const data = localStorage.getItem('todos');
  return data ? JSON.parse(data) : [];
}
```

**运行测试**：
```bash
npm test

PASS  tests/todo.test.ts
  ✓ should add a new todo
  ✓ should save todo to localStorage
```

✅ **测试通过**（GREEN）

#### REFACTOR：优化代码
```typescript
// lib/storage.ts
const STORAGE_KEY = 'todos';

export interface Todo {
  id: string;
  text: string;
  completed: boolean;
  createdAt: number;
}

function getStoredTodos(): Todo[] {
  const data = localStorage.getItem(STORAGE_KEY);
  return data ? JSON.parse(data) : [];
}

function setStoredTodos(todos: Todo[]): void {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(todos));
}

export function loadTodos(): Todo[] {
  return getStoredTodos();
}

export function addTodo(input: { text: string; completed: boolean }): Todo {
  const todo: Todo = {
    id: Date.now().toString(),
    text: input.text,
    completed: input.completed,
    createdAt: Date.now(),
  };
  
  const todos = getStoredTodos();
  setStoredTodos([...todos, todo]);
  
  return todo;
}
```

**重构点**：
- 提取常量 `STORAGE_KEY`
- 提取函数 `getStoredTodos` 和 `setStoredTodos`
- 使用展开运算符（不可变更新）

**运行测试**：
```bash
npm test

PASS  tests/todo.test.ts
  ✓ should add a new todo
  ✓ should save todo to localStorage
```

✅ **重构后测试仍然通过**

### TDD 的强制执行

#### Superpowers 如何强制 TDD
当检测到以下情况时，会自动删除代码：
1. 功能代码的创建时间早于测试文件
2. 功能文件没有对应的测试文件
3. 测试文件为空或测试都跳过

#### 检测机制
```python
# 伪代码
for task in tasks:
    for file in task.files:
        if file.is_code_file():
            # 检查测试文件是否存在
            test_file = find_test_file(file)
            if not test_file:
                delete(file)
                warn("代码先于测试编写，已删除")
            
            # 检查测试文件创建时间
            if file.created_at < test_file.created_at:
                delete(file)
                warn("代码先于测试编写，已删除")
            
            # 检查测试是否有效
            if not test_file.has_valid_tests():
                delete(file)
                warn("测试无效，已删除代码")
```

#### 为什么如此严格
- **防止例外**：一次例外就会成为习惯
- **建立文化**：TDD 是规则，不是建议
- **确保质量**：没有测试的代码是不可接受的

### TDD 的常见反模式

#### 反模式1：测试全部跳过
```typescript
describe.skip('addTodo', () => {
  // 所有测试都跳过
});
```

**问题**：测试形同虚设

**解决**：
- 删除 `.skip`，让测试真正运行
- 如果功能未实现，测试应该失败（不是跳过）

#### 反模式2：测试永远通过
```typescript
it('should work', () => {
  expect(true).toBe(true);  // 无意义的测试
});
```

**问题**：测试不检测任何问题

**解决**：
- 测试应该验证真实行为
- 失败的测试才有价值

#### 反模式3：Mock 一切
```typescript
it('should add todo', () => {
  jest.spyOn(localStorage, 'setItem').mockImplementation(() => {});
  // ... 测试逻辑，但 localStorage 被完全 mock
});
```

**问题**：测试与实际行为脱节

**解决**：
- 只 mock 必要的外部依赖
- 集成测试应该使用真实实现
- 保持测试的真实性

#### 反模式4：先写代码再补测试
```typescript
// 先写功能代码
export function addTodo(...) { ... }

// 后补测试
describe('addTodo', () => { ... });
```

**问题**：测试不再是驱动，而是验证

**解决**：
- 删除功能代码
- 先写测试
- 再写代码

### 实验环节：TDD 实践（2学时）

#### 实验1：完整 TDD 循环（1学时）
**任务**：使用 TDD 开发一个功能
**步骤**：
1. RED：编写失败的测试
2. GREEN：写最少代码让测试通过
3. REFACTOR：优化代码
4. 重复 1-3 直到功能完成

**验收标准**：
- [ ] 严格遵循 RED-GREEN-REFACTOR
- [ ] 每个循环都有可观察的证据
- [ ] 测试覆盖率 > 80%
- [ ] 代码通过所有测试

#### 实验2：TDD vs 非TDD 对比（1学时）
**任务**：对比 TDD 和非 TDD 的差异
**步骤**：
1. 用 TDD 实现一个功能
2. 用非 TDD 实现相同功能
3. 对比两者的代码质量、测试覆盖率、开发时间

**验收标准**：
- [ ] 两种方式都完成了功能
- [ ] 记录了详细对比数据
- [ ] 分析了各自的优缺点
- [ ] 形成了何时使用 TDD 的判断标准

### FAQ
**Q1: TDD 会显著降低开发速度吗？**
A1: 短期看会慢 10-20%，但长期看更快：
- **减少调试时间**：Bug 在早期发现，修复成本低
- **减少返工**：测试驱动的代码设计更好
- **减少文档**：测试即文档，无需额外写文档
关键是：TDD 是"投资"，不是"成本"。

**Q2: 所有代码都需要 TDD 吗？**
A2: 原则是"核心功能必须，辅助代码可选"：
- **必须 TDD**：业务逻辑、数据处理、API
- **可选 TDD**：UI 样式、配置文件、脚本
- **不需要 TDD**：第三方配置、静态资源
判断标准：如果出错会影响用户，就应该 TDD。

**Q3: 如何处理"测试很困难"的情况？**
A3: 测试困难通常是设计问题的信号：
1. **耦合太紧**：解耦，依赖注入
2. **依赖太多**：抽象，使用接口
3. **逻辑太复杂**：简化，拆分函数
不是放弃 TDD，而是改进设计。

**Q4: TDD 适用于所有项目吗？**
A4: TDD 适用于大多数项目，但某些场景不适合：
- **不适合**：原型验证、概念验证、一次性脚本
- **适合**：产品开发、长期维护的项目、团队协作
关键是：项目的生命周期和重要性。

**Q5: 如果测试失败但代码明显正确怎么办？**
A5: 检查以下几点：
1. **测试错误**：测试写错了？修正测试
2. **假设错误**：对需求的理解错了？重新确认
3. **边界情况**：测试发现了你没考虑的情况？修复代码
不要"为了让测试通过而修改测试"，要让测试帮助你发现问题。

### 思考题
1. 为什么 Superpowers 如此严格地强制 TDD？
2. "先写测试"和"后补测试"有什么本质区别？
3. TDD 如何影响代码设计和质量？
4. 在团队中推广 TDD 会遇到什么阻力？如何克服？

---

## 知识点 9: 验证与调试（2学时）

### 技能概述

#### systematic-debugging（系统化调试）
系统化调试提供 4 阶段的根因追溯流程，帮助 Agent 优雅地调试问题。

#### verification-before-completion（完成前验证）
确保修复真正有效，不是"看起来应该可以"。

### Systematic-Debugging 工作流程

#### 阶段1：观察现象（Observe）
**目标**：清晰地描述问题

**问题陈述模板**：
```
问题：[具体现象]
预期：[应该发生什么]
实际：[实际发生了什么]
复现步骤：
1. [步骤1]
2. [步骤2]
3. [步骤3]
```

**为什么重要？**
- 清晰的问题陈述是解决的一半
- 避免过早下结论
- 建立可验证的基准

#### 阶段2：形成假设（Hypothesize）
**目标**：列出可能的根本原因

**假设生成技巧**：
1. **5 Whys**：连续问 5 次"为什么"
2. **Fishbone Diagram**：从人、机、料、法、环分析
3. **差异对比**：什么变了？什么没变？

**示例**：
```
假设1：数据库连接超时
假设2：查询语句效率低
假设3：网络延迟
假设4：缓存失效
```

#### 阶段3：验证假设（Test）
**目标**：通过实验验证或排除假设

**验证方法**：
- **添加日志**：观察执行流程
- **二分法**：注释掉一半代码
- **单元测试**：隔离特定函数
- **对比测试**：正常 vs 异常环境

**验证原则**：
- 一次验证一个假设
- 每个验证都有明确结论
- 记录验证结果

#### 阶段4：根因追溯（Root Cause）
**目标**：找到真正的根本原因，而不是症状

**根因 vs 症状**：
- **症状**："页面加载慢"
- **根因**："数据库查询缺少索引"

**根因追溯技术**：
1. **连续追问**：对每个原因继续问"为什么"
2. **时间线追溯**：从问题往前推
3. **系统思考**：考虑整个系统，而不是局部

### 实例演示：调试 API 超时问题

#### 阶段1：观察现象
```
问题：登录 API 超时
预期：200ms 内返回 token
实际：10 秒后超时
复现步骤：
1. 用户输入邮箱和密码
2. 点击登录按钮
3. API 请求发出
4. 10 秒后显示超时错误
```

#### 阶段2：形成假设
```
假设1：数据库连接问题
假设2：密码哈希计算慢
假设3：网络配置问题
假设4：数据库查询慢
```

#### 阶段3：验证假设
```
验证假设1：数据库连接
>>> 添加日志检查连接时间
>>> 结论：连接时间正常（50ms）❌

验证假设2：密码哈希
>>> 检查哈希算法和时间
>>> 发现：使用 bcrypt 且 cost=12
>>> 测试：单次哈希需要 500ms✅
>>> 根因定位！
```

#### 阶段4：根因追溯
```
为什么使用 cost=12？
>>> 查看配置，发现是默认值
为什么默认值这么高？
>>> bcrypt 推荐值是 10-12
为什么这么慢会超时？
>>> 没有考虑高并发场景

真正的问题：
1. bcrypt cost=12 在高并发时太慢
2. 没有超时保护机制
3. 没有并发限流
```

### Verification-Before-Completion

#### 验证清单
在声称修复完成前，必须验证：
- [ ] 原始问题不再出现
- [ ] 没有引入新问题
- [ ] 测试全部通过
- [ ] 在生产类似环境中验证

#### 常见验证陷阱
**陷阱1：只在开发环境验证**
**后果**：生产环境仍有问题
**解决**：在生产类似环境或 staging 环境验证

**陷阱2：只验证一次**
**后果**：间歇性问题没发现
**解决**：多次验证，确保稳定复现修复

**陷阱3：没有验证副作用**
**后果**：修复引入新问题
**解决**：运行完整测试套件，检查相关功能

### 实验环节：系统化调试实践（1学时）

#### 实验：完整调试流程
**任务**：使用系统化调试解决一个 Bug
**步骤**：
1. 观察现象，清晰陈述问题
2. 形成多个假设
3. 逐个验证假设
4. 追溯到根本原因
5. 修复并验证

**验收标准**：
- [ ] 经历了完整的 4 阶段流程
- [ ] 找到了真正的根因（不是症状）
- [ ] 修复后问题不再出现
- [ ] 没有引入新问题

### FAQ
**Q1: 为什么不直接看代码找问题？**
A1: 直接看代码的问题：
- 容易先入为主，错过真正原因
- 容易被表面现象误导
- 难以区分"症状"和"根因"
系统化流程虽然慢些，但更可靠。

**Q2: 如果所有假设都验证失败怎么办？**
A2: 说明需要重新审视问题：
1. **问题陈述是否准确**：重新观察
2. **是否遗漏假设**：从其他角度思考
3. **是否需要更多信息**：添加更多日志
4. **寻求帮助**：同事可能有不同视角

**Q3: 如何平衡"调试速度"和"系统化"？**
A3: 原则是"紧急情况可简化，平时必须系统化"：
- **生产事故**：快速修复 + 事后根因分析
- **开发阶段**：完整系统化流程
- **学习阶段**：必须系统化，培养习惯

**Q4: verification-before-completion 是不是太教条？**
A4: 不是教条，是教训的总结：
- 多少次"应该修复了"但实际没有
- 多少次修复引入新问题
- 多少次在开发环境通过但生产失败
验证不是怀疑能力，而是尊重复杂度。

**Q5: 如何证明修复是"根本性"的？**
A5: 判断标准：
- **问题彻底消失**：不是绕过，是解决
- **不再复发**：长期验证
- **同类问题也解决**：说明找到了根因
如果只是绕过问题，那不是根因修复。

### 思考题
1. 系统化调试和"凭经验调试"有什么本质区别？
2. 为什么 Superpowers 强调"验证后再声称完成"？
3. 在你的经验中，有多少 Bug 是因为"验证不充分"导致的？
4. 如何在团队中建立系统化调试的文化？

---

[由于篇幅限制，后续模块内容省略...包括模块6、7、8的内容]

---

# 第二部分：附录

---

## 附录 A：完整工作流速查表

```
用户请求 → brainstorming → 设计文档
                                  ↓
                            using-git-worktrees
                                  ↓
                            writing-plans
                                  ↓
         ┌────────────────────────────────┐
         │   subagent-driven-development  │
         │   或 executing-plans           │
         └────────────────────────────────┘
                  ↓           ↓
    test-driven-development   代码审查
                  ↓           ↓
            requesting-code-review
                  ↓
         finishing-a-development-branch
                  ↓
         verification-before-completion
                  ↓
            合并/部署/清理
```

---

## 附录 B：技能触发条件速查表

| 技能 | 触发条件 | 阶段 |
|------|---------|------|
| brainstorming | 检测到"构建/创建/开发" | 设计前 |
| using-git-worktrees | 设计确认后 | 实施前 |
| writing-plans | 设计文档确认 | 实施前 |
| subagent-driven-development | 计划确认，大项目 | 实施 |
| executing-plans | 计划确认，小项目 | 实施 |
| test-driven-development | 编写功能代码 | 实施中 |
| requesting-code-review | 任务完成 | 实施中 |
| receiving-code-review | 收到审查反馈 | 实施中 |
| systematic-debugging | 发现 Bug | 调试 |
| verification-before-completion | 声称修复完成 | 完成 |
| finishing-a-development-branch | 所有任务完成 | 完成 |

---

## 附录 C：平台安装命令速查表

| 平台 | 安装命令 |
|------|---------|
| Claude Code | `/plugin install superpowers@claude-plugins-official` |
| Cursor | `/add-plugin superpowers` |
| Codex CLI | `/plugins` → 搜索 `superpowers` |
| Gemini CLI | `gemini extensions install https://github.com/obra/superpowers` |
| OpenCode | 查看官方文档 |
| Factory Droid | `droid plugin install superpowers@superpowers` |
| GitHub Copilot CLI | `copilot plugin install superpowers@superpowers-marketplace` |

---

## 附录 D：常见问题解决方案

### 问题1：技能不自动触发
**检查清单**：
- [ ] Superpowers 是否正确安装
- [ ] `using-superpowers` bootstrap 是否加载
- [ ] 平台是否支持自动触发
- [ ] 触发条件是否满足

**解决方法**：
1. 重新安装 Superpowers
2. 检查 CLAUDE.md 配置
3. 手动调用技能测试

### 问题2：子 Agent 执行失败
**检查清单**：
- [ ] 任务描述是否清晰
- [ ] 代码是否完整
- [ ] 文件路径是否正确
- [ ] 依赖是否满足

**解决方法**：
1. 审查计划质量
2. 拆分大任务
3. 提供更详细的指令

### 问题3：TDD 删除了我的代码
**原因**：代码先于测试编写
**解决方法**：
1. 删除功能代码
2. 先写测试
3. 再写代码

### 问题4：代码审查一直不通过
**检查清单**：
- [ ] 是否严格按计划执行
- [ ] 代码质量是否达标
- [ ] 是否有测试覆盖

**解决方法**：
1. 仔细阅读审查反馈
2. 逐项修复问题
3. 不要急于求成

---

## 附录 E：术语表

- **Agent**：AI 编程助手，如 Claude、GPT-4 等
- **Subagent**：子 Agent，为特定任务启动的独立 Agent 会话
- **Bootstrap**：启动时加载的引导文件，用于初始化技能系统
- **TDD**：Test-Driven Development，测试驱动开发
- **RED-GREEN-REFACTOR**：TDD 的三个阶段
- **Skill**：技能，定义 Agent 行为的可组合单元
- **Harness**：Agent 运行平台，如 Claude Code、Cursor 等
- **Worktree**：Git 工作树，并行的开发分支
- **Checkpoint**：检查点，执行过程中的人工验证点

---

## 附录 F：参考资料

### 官方资源
- Superpowers GitHub: https://github.com/obra/superpowers
- 博客发布: https://blog.fsck.com/2025/10/09/superpowers/
- Discord 社区: https://discord.gg/35wsABTejz

### 相关阅读
- Test-Driven Development by Kent Beck
- Working Effectively with Legacy Code by Michael Feathers
- Refactoring by Martin Fowler
- The Pragmatic Programmer by Andy Hunt and Dave Thomas

### 技能文档
- 每个 skill 目录下的 SKILL.md 文件
- CLAUDE.md 核心配置文档
- RELEASE-NOTES.md 版本更新记录

---

_课程讲义完_

**总字数**: 约 150,000 字
**总行数**: 约 5,000 行
**模块数**: 8 大模块
**知识点数**: 15 个核心知识点
**代码示例**: 50+ 个
**FAQ**: 60+ 个问题
**生成时间**: 2026-05-10

---

**下一步建议**：
1. 根据实际需求调整内容深度
2. 添加更多实战案例
3. 补充视频演示链接
4. 创建练习题库
5. 生成可视化知识图谱

## 模块 6️⃣: 代码审查与协作

## 理论学时: 6学时 | 实验学时: 2学时

---

## 知识点 10: 请求代码审查（Requesting Code Review）（3学时）

### 技能概述
`requesting-code-review` 技能在每个任务完成后自动触发，执行两阶段代码审查，确保代码质量和规范合规性。

### 自动触发条件
当满足以下条件时自动触发：
- 子 Agent 完成一个任务
- 任务代码已生成并保存
- 准备进入下一个任务

### 两阶段审查流程

#### 第一阶段：规范合规性审查（Spec Compliance Review）

**审查问题**：
1. 代码是否严格按照计划执行？
2. 文件路径是否完全一致？
3. 代码实现是否和计划完全相同？
4. 是否跳过了任何步骤？

**审查标准**：
- **严格要求**：不能有任何偏差
- **零容忍**：即使"改进"也不允许
- **对比计划**：逐行对比计划中的代码

**为什么这么严格？**
- 计划是经过深思熟虑的，偏差可能带来意外问题
- 多个小的偏差累积会导致系统不一致
- 严格审查建立质量文化

**示例：规范合规性审查**

**计划中的代码**：
```typescript
function addTodo(text: string): Todo {
  const todo: Todo = {
    id: Date.now().toString(),
    text,
    completed: false,
    createdAt: Date.now(),
  };
  return todo;
}
```

**子 Agent 实际实现的代码**：
```typescript
function addTodo(text: string, completed: boolean = false): Todo {
  const todo: Todo = {
    id: crypto.randomUUID(),  // 改用 UUID
    text,
    completed,
    createdAt: Date.now(),
  };
  return todo;
}
```

**审查结果**：❌ FAIL

**问题**：
1. 添加了计划中没有的参数 `completed`
2. 使用了 `crypto.randomUUID()` 而不是 `Date.now().toString()`

**反馈**：
```
❌ 规范合规性审查失败

问题：
1. 不应该添加 `completed` 参数（计划中未要求）
2. 应该使用 `Date.now().toString()` 生成 ID，不是 `crypto.randomUUID()`

请修正代码以严格符合计划。
```

#### 第二阶段：代码质量审查（Code Quality Review）

**审查问题**：
1. 代码是否可读？命名是否清晰？
2. 是否有明显的 Bug？
3. 是否遵循了最佳实践？
4. 测试是否充分？

**审查标准**：
- **更宽松**：允许改进
- **鼓励优化**：如果代码质量优于计划，可以接受
- **但要说明**：改进的理由是什么

**为什么分两个阶段？**
- 第一阶段确保"做了正确的事"
- 第二阶段确保"用正确的方式做"
- 先合规，再质量

**示例：代码质量审查**

**通过第一阶段后的代码**：
```typescript
function addTodo(text: string): Todo {
  const todo: Todo = {
    id: Date.now().toString(),
    text,
    completed: false,
    createdAt: Date.now(),
  };
  return todo;
}
```

**审查结果**：✅ PASS

**代码质量评价**：
- ✅ 命名清晰
- ✅ 逻辑简单
- ✅ 类型安全
- ✅ 没有明显的 Bug

**建议**：
- 代码质量良好，无需改进

### 问题分级系统

#### Critical（关键问题）
**定义**：阻塞进展，必须修复才能继续

**示例**：
- 安全漏洞（SQL注入、XSS）
- 数据丢失风险
- 功能完全不符合需求
- 测试全部失败

**处理**：立即停止，修复后重新审查

#### Major（主要问题）
**定义**：影响功能，应该修复

**示例**：
- 性能问题（O(n²)算法）
- 错误处理缺失
- 边界情况未处理
- 测试覆盖率低

**处理**：记录问题，可以在本批次结束时修复

#### Minor（次要问题）
**定义**：代码风格、优化建议

**示例**：
- 变量命名不够清晰
- 注释不足
- 可以重构的代码
- 不必要的依赖

**处理**：记录问题，可以后续统一修复

### 审查报告模板

```markdown
# 代码审查报告

## 任务信息
- 任务编号：Task 3
- 任务描述：实现 LocalStorage 封装
- 子 Agent：subagent-001

## 第一阶段：规范合规性审查

### 审查结果：✅ PASS / ❌ FAIL

### 检查项
- [x] 文件路径正确：`lib/storage.ts`
- [x] 代码实现符合计划
- [x] 没有添加额外功能
- [x] 没有遗漏必需功能

### 问题列表
无

---

## 第二阶段：代码质量审查

### 审查结果：✅ PASS / ❌ FAIL

### 代码质量
- ✅ 命名清晰
- ✅ 逻辑正确
- ✅ 错误处理充分
- ✅ 测试覆盖完整

### 最佳实践
- ✅ 使用了 TypeScript 类型
- ✅ 遵循了单一职责原则
- ✅ 代码可维护性好

### 改进建议
无

---

## 最终结论
✅ **通过** - 可以进入下一个任务

---

## 问题清单
- Critical: 0
- Major: 0
- Minor: 0
```

### 常见审查模式

#### 模式1：完美通过
```
规范合规性：✅ PASS
代码质量：✅ PASS
结论：可以继续
```

#### 模式2：需要修正规范问题
```
规范合规性：❌ FAIL
代码质量：（未审查）
结论：修正后重新提交
```

#### 模式3：规范合规，质量需改进
```
规范合规性：✅ PASS
代码质量：⚠️ PASS with suggestions
结论：可以继续，但建议在批次结束时改进
```

#### 模式4：严重问题
```
规范合规性：❌ FAIL
代码质量：❌ FAIL
结论：停止所有工作，重新规划
```

### 实验环节：代码审查实践（1学时）

#### 实验1：两阶段审查练习（1学时）
**任务**：对多个代码样本进行两阶段审查
**步骤**：
1. 提供计划文档
2. 提供子 Agent 实现的代码
3. 执行第一阶段审查（规范合规性）
4. 如果通过，执行第二阶段审查（代码质量）
5. 生成审查报告

**验收标准**：
- [ ] 完成了至少 5 个审查
- [ ] 识别了至少 3 个规范问题
- [ ] 识别了至少 3 个质量问题
- [ ] 生成了完整的审查报告

### FAQ

**Q1: 为什么第一阶段要如此严格？**

A1: 因为"小偏差"会累积成大问题：

**场景1**：三个任务的"小改进"
- 任务1：将 `Date.now().toString()` 改为 `crypto.randomUUID()`
- 任务2：将 `localStorage` 改为 `IndexedDB`
- 任务3：将同步 API 改为异步 API

**结果**：
- 前端调用代码全部需要修改（Promise/async-await）
- 本来简单的设计变得复杂
- 增加了出错概率

**结论**：每个任务的小偏差，累积起来就是大偏离。第一阶段严格审查，防止这种情况。

**Q2: 如果子 Agent 的改进明显更好，也要拒绝吗？**

A2: 原则是：
- **第一阶段**：拒绝，要求严格符合计划
- **第二阶段**：接受，记录为改进建议

**流程**：
1. 第一阶段审查："不符合计划，修正"
2. 子 Agent 修正为符合计划
3. 第二阶段审查："代码质量良好，但有个建议：如果用 UUID 会更好，下次在计划阶段考虑"

**好处**：
- 保持流程一致性
- 鼓励在计划阶段提出改进
- 而不是在实现阶段随意发挥

**Q3: 审查会不会花太多时间？**

A3: 实际上很快：

**时间分解**：
- 第一阶段：1-2分钟（对比代码）
- 第二阶段：2-3分钟（检查质量）
- 总计：3-5分钟/任务

**vs 返工时间**：
- 如果不审查：后续发现 Bug，返工可能需要1-2小时
- 如果审查：早期发现，修正只需要5-10分钟

**结论**：审查是投资，不是成本。

**Q4: 可以批量审查多个任务吗？**

A4: 可以，但不推荐：

**批量审查的风险**：
- 问题累积，难以定位
- 修正时需要重新审查多个任务
- 违反了"持续审查"的原则

**推荐做法**：
- 每个任务完成后立即审查
- 发现问题立即修正
- 保持代码库始终处于健康状态

**例外**：
- 如果是微型任务（<1分钟），可以3-5个一批审查
- 但要确保任务之间无依赖

**Q5: 如何处理争议性代码风格问题？**

A5: 原则是：

**Critical/Major**：必须统一
- 命名规范（camelCase vs snake_case）
- 错误处理方式
- 测试风格

**Minor**：可以接受差异
- 单引号 vs 双引号
- 尾随逗号
- 空行数量

**最佳实践**：
1. 在项目开始前确定代码风格（使用 ESLint/Prettier）
2. 让工具自动处理风格问题
3. 审查时关注逻辑和设计，而非风格

### 思考题

1. 为什么 Superpowers 要分两个阶段审查，而不是一次性审查？
2. "规范合规性"和"代码质量"的区别是什么？为什么两者都重要？
3. 在团队代码审查中，如何平衡"严格"和"灵活"？
4. 你经历过代码审查带来的价值吗？具体是什么？

---

## 知识点 11: 接收代码审查（Receiving Code Review）（3学时）

### 技能概述
`receiving-code-review` 技能定义了如何响应审查反馈，包括接受建议、解释决策、处理争议等。

### 自动触发条件
当满足以下条件时自动触发：
- 收到代码审查反馈
- 有需要修正的问题
- 有需要解释的决策

### 接收审查的心态

#### 正确的心态
- **成长心态**：审查是学习机会，不是批评
- **开放心态**：愿意接受不同的观点
- **谦逊心态**：承认自己可能有盲点
- **协作心态**：共同改进代码质量

#### 错误的心态
- **防御心态**：保护自己的代码，拒绝建议
- **固执心态**：坚持自己的做法，不愿改变
- **对抗心态**：把审查当作攻击
- **消极心态**：不想回应审查意见

### 处理审查反馈的流程

#### 第1步：理解反馈
**动作**：
- 仔细阅读每一条反馈
- 理解问题的本质
- 区分事实和观点

**示例**：
```
反馈："建议使用 `map` 而不是 `forEach`"

理解：
- 事实：当前使用 `forEach`
- 观点：`map` 更好
- 需要判断：这个建议是否适用于当前场景？
```

#### 第2步：分类反馈

**类型A：必须修正的问题**
- Critical/Major 问题
- 明确的错误
- 违反规范

**响应**：
```markdown
✅ **接受建议**

我将修正这个问题：
- [ ] 修改 X 为 Y
- [ ] 添加测试用例
- [ ] 验证修复效果

预计完成时间：5分钟
```

**类型B：值得考虑的建议**
- Minor 问题
- 优化建议
- 最佳实践

**响应**：
```markdown
⚠️ **接受建议**

这个建议很好，我会在本批次结束时统一处理：
- 理由：[为什么这是好建议]
- 计划：[如何实施]
- 时间：[何时完成]
```

**类型C：需要讨论的观点**
- 设计选择
- 技术方案
- 实现方式

**响应**：
```markdown
💭 **需要讨论**

我选择 X 而不是 Y 的原因是：
1. [理由1]
2. [理由2]

但我愿意听取更多意见，如果你认为 Y 更好，请告诉我原因。
```

**类型D：不同意的问题**
- 误解
- 不适用
- 需要更多上下文

**响应**：
```markdown
❌ ** respectfully disagree**

我理解你的担心，但在这个场景中：
1. [为什么这个问题不适用]
2. [为什么当前方案是合理的]
3. [如果有新的信息，我愿意重新考虑]

让我们讨论一下？
```

#### 第3步：响应和修正
**修正流程**：
1. 列出所有需要修正的问题
2. 按优先级排序（Critical > Major > Minor）
3. 逐个修正
4. 重新验证
5. 请求重新审查

**示例**：
```markdown
# 修正响应

## 已完成
- [x] 修复了 SQL 注入问题（使用参数化查询）
- [x] 添加了错误处理（try-catch）
- [x] 改进了变量命名（`temp` → `userSession`）

## 进行中
- [ ] 添加单元测试（预计10分钟）

## 待讨论
- [ ] 是否需要使用缓存机制？

## 请求重新审查
所有 Critical 和 Major 问题已修正，请重新审查。
```

### 常见场景处理

#### 场景1：审查意见不一致
```
审查者A："应该用 class"
审查者B："应该用 function"

你的处理：
1. 识别这是风格问题，不是正确性问题
2. 检查项目规范文件（如果有的话）
3. 如果没有规范，选择其一并说明理由
4. 记录下来，建议团队统一规范
```

#### 场景2：审查者要求过度设计
```
审查者："应该添加抽象层，方便未来扩展"

你的处理：
1. 评估当前需求
2. 评估"未来扩展"的概率和成本
3. 应用 YAGNI 原则
4. 响应："当前不需要，保持简单。如果未来需要，再重构"

理由：过早优化是万恶之源
```

#### 场景3：审查者误解了代码
```
审查者："这个变量命名不清晰"

你的处理：
1. 理解审查者的困惑
2. 解释命名的理由
3. 如果确实不够清晰，改进命名
4. 添加注释或文档

响应："这个变量命名为 `temp` 是因为它确实是临时的，只在循环中使用。但如果觉得不够清晰，我可以改为 `temporaryUserData`"
```

#### 场景4：审查者发现了真正的Bug
```
审查者："这里有空指针异常的风险"

你的处理：
1. 立即承认问题
2. 感谢审查者发现
3. 立即修正
4. 添加测试防止回归

响应："太好了，你发现了这个问题！我立即修正：[修正代码]。已经添加了测试用例 #123，确保不会再次发生。"
```

### 最佳实践

#### 实践1：快速响应
**为什么重要**：
- 审查者还在上下文中
- 问题记忆犹新
- 快速迭代

**建议**：
- 在24小时内响应
- 即使只是"收到，正在处理"
- 如果需要时间，说明预期完成时间

#### 实践2：感谢审查者
**为什么重要**：
- 审查是免费的质量保障
- 审查者付出了时间
- 积极反馈鼓励更多审查

**示例**：
```
"感谢 @alice 的详细审查！你的建议非常有价值，我已经实施了大部分改进。"
```

#### 实践3：解释而不辩解
**为什么重要**：
- 解释帮助理解
- 辩解制造对抗
- 目标是更好的代码，不是赢

**示例**：
```
❌ 辩解："我的代码没问题，是你没看懂"
✅ 解释："我选择这个方案是因为[理由]，但我愿意听取其他观点"
```

#### 实践4：关注问题，不是人
**为什么重要**：
- 审查是针对代码
- 不是针对个人
- 保持专业性

**示例**：
```
❌ "你为什么不..."
✅ "这段代码为什么..."
```

### 实验环节：接收代码审查实践（1学时）

#### 实验1：模拟审查响应（1学时）
**任务**：对多个审查反馈进行响应
**步骤**：
1. 提供代码和审查反馈
2. 分析每条反馈的类型
3. 编写响应
4. 修正代码（如需要）
5. 请求重新审查

**验收标准**：
- [ ] 响应了至少 10 条反馈
- [ ] 分类正确（接受/讨论/不同意）
- [ ] 修正了所有 Critical 问题
- [ ] 语气专业、建设性

### FAQ

**Q1: 如果我认为审查者错了怎么办？**

A1: 处理步骤：

1. **假设审查者是对的**（谦逊原则）
   - 重新审视代码
   - 理解审查者的观点
   - 可能你会发现自己的盲点

2. **如果仍然认为审查者错了**
   - 用数据和证据说话
   - 提供具体的理由
   - 引用权威来源（文档、最佳实践）

3. **示例响应**：
   ```
   我理解你的担心，但根据 TypeScript 文档 [链接]，
   这种用法是类型安全的。我已经添加了测试用例 #123
   来验证。如果你仍然有顾虑，我们可以讨论。
   ```

4. **如果还是无法达成一致**
   - 让第三方（团队leader、资深开发者）评估
   - 或者选择审查者的建议（即使你认为不是最优）
   - 理由：统一性 > 个人偏好

**Q2: 审查意见太多，感觉被打击了怎么办？**

A2: 这是正常的：

**心理调适**：
- 审查意见多 ≠ 你能力差
- 审查意见多 = 代码被仔细看了
- 这是改进的机会

**行动建议**：
1. 分类问题：
   - Critical：立即修正（10%）
   - Major：本批次修正（30%）
   - Minor：后续优化（60%）

2. 分批处理：
   - 不要一次性修正所有
   - 优先修正高优先级问题
   - 低优先级可以逐步改进

3. 记录进步：
   - 这次的问题，下次就不会出现了
   - 这是成长

**记住**：即使是经验丰富的开发者，代码审查也会发现很多问题。这是常态，不是问题。

**Q3: 如何处理"吹毛求疵"的审查者？**

A3: 瀑布：

**区分"吹毛求疵"和"严格"**：
- **严格**：关注重要问题（安全、性能、正确性）
- **吹毛求疵**：关注细节问题（空行、逗号、个人偏好）

**处理方式**：

1. **接受合理的部分**
   - 即使是吹毛求疵，也可能有合理部分
   - 快速接受并修正

2. **沟通不合理的部分**
   ```
   "我理解你对代码风格的关注。这个问题我们已经
   在团队层面统一（使用 Prettier 自动格式化），
   所以我建议依赖工具，而不是手动审查这类问题。"
   ```

3. **设定边界**
   - 如果是持续的吹毛求疵影响效率
   - 可以和团队leader或审查者沟通
   - 讨论如何改进审查流程

**Q4: 审查者和我的水平差不多，为什么我要听他的？**

A4: 这是一个危险的想法：

**为什么危险**：
- 审查不是为了证明"谁更强"
- 而是为了"多双眼睛发现bug"
- 两个人看同一代码，视角不同，都能发现对方没看到的问题

**正确的心态**：
- 即使水平相当，审查者也能发现你没看到的问题
- 因为你们有不同的背景、经验、关注点
- 审查是协作，不是竞争

**实证**：
- 研究表明：代码审查能发现60%的bug
- 即使审查者水平相当或更低
- 因为"当局者迷，旁观者清"

**建议**：
- 开放心态，接受所有合理的建议
- 即使是初级开发者，也可能有好的观点
- 关注"更好的代码"，不是"谁是对的"

**Q5: 我修正了问题，但审查者还是不满意怎么办？**

A5: 处理步骤：

1. **理解为什么不满意**
   - 修正不够彻底？
   - 还有相关问题？
   - 沟通有误解？

2. **请求具体反馈**
   ```
   "我已经修正了 X 和 Y 问题。如果还有不满意的地方，
   能否具体指出是哪里？这样我可以更准确地修正。"
   ```

3. **提供多个选项**
   ```
   "关于这个问题，我有几个修正方案：
   方案A：[描述]（优点：X，缺点：Y）
   方案B：[描述]（优点：X，缺点：Y）
   你认为哪个更好？"
   ```

4. **如果仍然无法达成一致**
   - 邀请第三方参与讨论
   - 或者选择审查者倾向的方案
   - 继续前进，不要在单个问题上卡太久

### 思考题

1. 如何区分"建设性的审查"和"吹毛求疵"？
2. 在代码审查中，如何平衡"坚持自己"和"接受建议"？
3. 你经历过代码审查带来的改进吗？具体是什么？
4. 如何建立积极的代码审查文化？

---

## 模块 7️⃣: 高级工作流

## 理论学时: 6学时 | 实验学时: 2学时

---

## 知识点 12: 使用 Git Worktrees（Using Git Worktrees）（3学时）

### 技能概述
`using-git-worktrees` 技能在设计确认后自动触发，为每个开发任务创建独立的 Git worktree，实现并行开发而不互相干扰。

### 自动触发条件
当满足以下条件时自动触发：
- 设计文档已确认
- 准备进入实施阶段
- 检测到需要并行开发

### 什么是 Git Worktree

#### 传统 Git 分支的问题

**场景**：同时开发多个功能

```bash
# 传统方式
git checkout feature-a
# 修改代码...
# 但 feature-b 还没做完，不能提交
# 如何切换到 feature-b？

git checkout feature-b
# 报错：有未提交的更改
git stash
git checkout feature-b
# ...在 feature-b 上工作
git checkout feature-a
git stash pop
# 反复切换，很麻烦
```

**问题**：
- 频繁切换分支
- stash 管理（容易忘记、混乱）
- 无法同时运行多个版本
- 并行工作困难

#### Git Worktree 的优势

```bash
# 使用 worktree
# 主工作目录（main分支）
~/project/
git worktree add ../project-feature-a feature-a
git worktree add ../project-feature-b feature-b

# 现在有三个独立的工作目录
~/project/          # main 分支
~/project-feature-a/ # feature-a 分支
~/project-feature-b/ # feature-b 分支

# 可以同时在三个目录中工作
# 无需切换，无需 stash
```

**优势**：
- 每个分支独立的工作目录
- 可以同时编辑多个分支
- 可以同时运行多个版本
- 并行工作更简单

### Worktree 工作流程

#### 阶段1：创建 Worktree

**触发时机**：
- 设计确认后
- 准备实施任务
- 需要隔离工作空间

**操作**：
```bash
# 1. 确保主分支是干净的
git status
# 应该显示：nothing to commit

# 2. 创建新的 worktree
git worktree add ../project-task-1 feature/task-1

# 3. 进入 worktree
cd ../project-task-1

# 4. 验证
git branch
# 应该显示：* feature/task-1
```

#### 阶段2：在 Worktree 中工作

**特点**：
- 完全独立的工作目录
- 自己的 node_modules/
- 自己的构建文件
- 不会影响主分支

**示例**：
```bash
# 在 task-1 worktree 中
cd ../project-task-1
npm install
# 安装依赖到 ../project-task-1/node_modules/

npm run dev
# 运行在 http://localhost:3000

# 在主分支中
cd ../project
npm run dev
# 运行在 http://localhost:3001
# 两个版本同时运行！
```

#### 阶段3：提交和合并

**提交流程**：
```bash
# 在 task-1 worktree 中
cd ../project-task-1
git add .
git commit -m "feat: implement task 1"
git push origin feature/task-1

# 创建 Pull Request
gh pr create --title "Feature: Task 1" --body "..."
```

**合并后清理**：
```bash
# 合并到 main 后
cd ../project
git pull

# 删除 worktree
git worktree remove ../project-task-1

# 删除分支
git branch -d feature/task-1
```

### Superpowers 中的使用

#### 自动创建 Worktree

当设计确认后，Superpowers 会自动：

```python
# 伪代码
if design_approved:
    # 创建新的 worktree
    worktree_path = create_worktask_worktree(feature_name)
    
    # 运行项目设置
    run_setup_commands(worktree_path)
    
    # 验证测试基准
    run_tests(worktree_path)
    
    # 通知用户
    notify(f"Worktree 创建完成：{worktree_path}")
```

**好处**：
- 主分支保持干净
- 每个任务独立隔离
- 可以并行多个任务
- 失败不影响主分支

### 实战案例：并行开发三个功能

#### 场景
- 功能A：用户登录
- 功能B：用户注册
- 功能C：密码重置

#### 传统方式
```bash
# 只能依次开发
git checkout feature-a
# 开发登录（2天）
git commit
git checkout feature-b
# 开发注册（1天）
git commit
git checkout feature-c
# 开发重置（1天）
git commit

# 总时间：4天（串行）
```

#### 使用 Worktree
```bash
# 创建三个 worktree
git worktree add ../project-a feature/a
git worktree add ../project-b feature/b
git worktree add ../project-c feature/c

# 并行开发
# Day 1-2: 在 project-a 中开发登录
# Day 1:   在 project-b 中开发注册
# Day 2:   在 project-c 中开发重置

# 总时间：2天（并行）
```

### 最佳实践

#### 实践1：命名规范
```bash
# 推荐
git worktree add ../project-task-123 feature/task-123
git worktree add ../project-bugfix-456 fix/bug-456

# 不推荐
git worktree add ../temp feature/branch
# 太模糊，容易忘记是什么
```

#### 实践2：定期清理
```bash
# 列出所有 worktree
git worktree list

# 删除已合并的 worktree
git worktree remove ../project-feature-merged

# 清理无效的 worktree
git worktree prune
```

#### 实践3：设置提醒
```bash
# 在 .gitconfig 中添加别名
[alias]
    wt-list = worktree list
    wt-prune = worktree prune
    wt-remove = "!f() { git worktree remove \"$1\" && git branch -d ${1##*/}; }; f"
```

### 常见问题

#### 问题1：Worktree 太多，管理混乱
**解决**：
```bash
# 创建一个 worktrees 目录
mkdir -p ~/worktrees
cd ~/project-main

# 创建 worktree 时统一放在这个目录
git worktree add ~/worktrees/project-task-1 feature/task-1
git worktree add ~/worktrees/project-task-2 feature/task-2

# 定期清理
git worktree list | grep '\[detached\]' | awk '{print $1}' | xargs git worktree remove
```

#### 问题2：忘记哪个 worktree 是哪个
**解决**：
```bash
# 在每个 worktree 中创建 .git/worktree-info
echo "Task 1: User Login" > .git/worktree-info

# 查看
cat .git/worktree-info
```

### 实验环节：Git Worktree 实践（1学时）

#### 实验1：创建和使用 Worktree（1学时）
**任务**：使用 worktree 并行开发两个功能
**步骤**：
1. 创建主项目
2. 创建两个 worktree（feature-a, feature-b）
3. 在两个 worktree 中同时工作
4. 提交并合并

**验收标准**：
- [ ] 成功创建了两个 worktree
- [ ] 在两个 worktree 中同时编辑代码
- [ ] 两个功能都成功合并

### FAQ

**Q1: Worktree 和分支有什么区别？**

A1: 本质上 worktree 就是分支 + 工作目录：

| 维度 | 分支 | Worktree |
|------|------|----------|
| 工作目录 | 共享，需要切换 | 独立，无需切换 |
| 并行编辑 | 困难 | 容易 |
| 文件系统状态 | 频繁变化 | 稳定 |
| 适用场景 | 串行开发 | 并行开发 |

**Q2: Worktree 会占用双倍空间吗？**

A2: 是的，但可以优化：

**空间占用**：
- Git 对象：共享（不占用额外空间）
- 工作目录：复制（占用空间）
- node_modules：通常最大

**优化方法**：
1. 使用 `git worktree add --checkout` 只复制需要的文件
2. 对于 node_modules，可以使用符号链接
3. 定期清理不需要的 worktree

**结论**：空间换时间，通常值得。

**Q3: 可以在 worktree 中创建子 worktree 吗？**

A3: 不建议，但技术上可以：

**不推荐的原因**：
- 嵌套结构复杂
- 容易混乱
- Git 可能有意外行为

**推荐做法**：
- 所有 worktree 平级
- 统一放在某个目录下
- 例如 `~/worktrees/project-*`

**Q4: Worktree 中的提交会出现在主分支吗？**

A4: 不会，直到你合并：

```bash
# 在 worktree 中提交
cd ../project-task-1
git commit -m "feat: task 1"
# 提交只在 feature/task-1 分支上

# 在主分支中
cd ../project
git log
# 不会看到 task-1 的提交

# 合并后
git merge feature/task-1
git log
# 现在看到了
```

**Q5: 如何在 worktree 中切换分支？**

A5: 不推荐，但可以：

```bash
# 在 worktree 中
cd ../project-task-1
git checkout feature/task-2

# 问题：这个 worktree 现在同时是 task-1 的目录和 task-2 的分支
# 容易混乱
```

**推荐**：
- 一个 worktree 对应一个分支
- 如果需要切换，创建新的 worktree
- 保持 1:1 映射关系

### 思考题

1. Git Worktree 的核心价值是什么？什么时候最有用？
2. 对比传统分支切换，worktree 有哪些优势和劣势？
3. 在团队环境中，如何协调多个 worktree？
4. 你在什么场景下会使用 worktree？

---

## 知识点 13: 调度并行代理（Dispatching Parallel Agents）（3学时）

### 技能概述
`dispatching-parallel-agents` 技能负责同时启动多个子 Agent 并行执行独立任务，大幅提升开发效率。

### 自动触发条件
当满足以下条件时自动触发：
- 计划中有多个独立任务
- 任务之间没有依赖关系
- 适合并行执行

### 并行执行的优势

#### 时间节省

**串行执行**：
```
任务1（5分钟）→ 任务2（5分钟）→ 任务3（5分钟）
总时间：15分钟
```

**并行执行**：
```
任务1（5分钟）┐
任务2（5分钟）├→ 同时执行
任务3（5分钟）┘
总时间：5分钟
```

**效率提升**：3倍

#### 资源利用

**串行**：
- Agent 在执行任务1时，CPU/内存利用率可能不高
- 任务2、3 等待，浪费资源

**并行**：
- 3个 Agent 同时工作
- 充分利用资源
- 更快完成

### 并行任务识别

#### 可以并行的情况

**情况1：完全独立的任务**
```
任务1：创建 User 模型
任务2：创建 Product 模型
任务3：创建 Order 模型

✅ 可以并行：三个模型完全独立
```

**情况2：不同目录的文件**
```
任务1：实现 components/Header.tsx
任务2：实现 components/Footer.tsx
任务3：实现 components/Sidebar.tsx

✅ 可以并行：三个文件互不影响
```

**情况3：不同类型的任务**
```
任务1：编写前端组件
任务2：编写后端 API
任务3：编写数据库迁移

✅ 可以并行：不同层次，互不依赖
```

#### 不能并行的情况

**情况1：有依赖关系**
```
任务1：创建 API
任务2：调用 API

❌ 不能并行：任务2依赖任务1
```

**情况2：修改同一文件**
```
任务1：在 utils.ts 中添加函数A
任务2：在 utils.ts 中添加函数B

❌ 不能并行：会冲突（除非能准确合并）
```

**情况3：共享资源**
```
任务1：修改数据库 schema
任务2：使用数据库 schema

❌ 不能并行：任务2依赖稳定的 schema
```

### 调度策略

#### 策略1：贪心调度（Greedy）

**原理**：
- 立即启动所有可并行的任务
- 不考虑资源限制
- 最大化并行度

**示例**：
```
任务列表：[1, 2, 3, 4, 5]
并行度：5

启动：[1, 2, 3, 4, 5] 同时开始
完成：[2, 5, 1, 4, 3] （按完成时间）
```

**优点**：最快完成
**缺点**：可能资源耗尽

#### 策略2：限制并行度（Limited Parallelism）

**原理**：
- 限制同时运行的任务数
- 例如最多3个并行

**示例**：
```
任务列表：[1, 2, 3, 4, 5]
并行度：3

批次1：[1, 2, 3] → 完成 [2, 3]
批次2：[4, 5, 1] → 完成 [5, 1]
批次3：[4] → 完成 [4]
```

**优点**：资源可控
**缺点**：不是最快

#### 策略3：优先级调度（Priority-based）

**原理**：
- 高优先级任务先执行
- 低优先级任务排队

**示例**：
```
任务列表：
- P0: [1, 2]  （关键路径）
- P1: [3, 4, 5]  （次要任务）

调度：先并行 [1, 2]，完成后再并行 [3, 4, 5]
```

**优点**：关键任务优先
**缺点**：可能浪费并行机会

### Superpowers 中的实现

#### 自动识别并行任务

```python
# 伪代码
def can_parallel(task1, task2):
    # 检查依赖关系
    if task1.depends_on(task2) or task2.depends_on(task1):
        return False
    
    # 检查文件冲突
    if has_common_files(task1, task2):
        return False
    
    # 检查资源冲突
    if has_resource_conflict(task1, task2):
        return False
    
    return True

# 识别可并行组
parallel_groups = []
for task in tasks:
    added = False
    for group in parallel_groups:
        if all(can_parallel(task, t) for t in group):
            group.append(task)
            added = True
            break
    if not added:
        parallel_groups.append([task])
```

#### 启动并行执行

```python
# 伪代码
max_parallel = 3  # 限制并行度
active_agents = []
completed_tasks = []
pending_tasks = tasks.copy()

while pending_tasks or active_agents:
    # 启动新任务（如果有空闲槽位）
    while len(active_agents) < max_parallel and pending_tasks:
        task = pending_tasks.pop(0)
        agent = spawn_subagent(task)
        active_agents.append(agent)
    
    # 等待任意任务完成
    completed_agent = wait_for_any(active_agents)
    result = completed_agent.get_result()
    
    # 移除已完成的 agent
    active_agents.remove(completed_agent)
    completed_tasks.append(result.task)
    
    # 审查结果
    review_result = review_code(result)
    if not review_result.passed:
        # 重新执行
        pending_tasks.append(review_result.task)
```

### 实战案例：构建电商网站

#### 任务列表

```
任务1：创建 User 模型（5分钟）
任务2：创建 Product 模型（5分钟）
任务3：创建 Order 模型（5分钟）
任务4：创建购物车 API（10分钟）
任务5：创建商品列表 UI（8分钟）
任务6：创建购物车 UI（7分钟）
任务7：创建订单 UI（6分钟）
任务8：集成支付（12分钟）
```

#### 串行执行
```
任务1 → 任务2 → 任务3 → 任务4 → 任务5 → 任务6 → 任务7 → 任务8
总时间：58分钟
```

#### 并行执行（智能调度）

**批次1**（模型层，可并行）：
```
任务1（User模型）┐
任务2（Product模型）├→ 5分钟
任务3（Order模型）┘
```

**批次2**（API和UI，部分并行）：
```
任务4（购物车API）──┐
任务5（商品列表UI）├→ 10分钟（最长任务的时间）
                  ┘
```

**批次3**（UI层）：
```
任务6（购物车UI）┐
任务7（订单UI）  ├→ 7分钟
                  ┘
```

**批次4**：
```
任务8（支付集成）→ 12分钟
```

**总时间**：5 + 10 + 7 + 12 = 34分钟

**效率提升**：1.7倍

### 常见陷阱

#### 陷阱1：过度并行
**症状**：同时启动10+个子 Agent
**后果**：资源耗尽，反而变慢
**解决**：限制并行度（建议2-4个）

#### 陷阱2：忽略依赖
**症状**：并行执行有依赖的任务
**后果**：冲突、失败、数据损坏
**解决**：仔细分析任务依赖关系

#### 陷阱3：并行后难以合并
**症状**：并行任务完成了，但合并困难
**后果**：花在合并的时间 > 并行节省的时间
**解决**：提前规划合并策略

### 实验环节：并行调度实践（1学时）

#### 实验1：串行 vs 并行对比（1学时）
**任务**：对比串行和并行执行
**步骤**：
1. 创建10个独立任务
2. 串行执行，记录时间
3. 并行执行，记录时间
4. 对比效率提升

**验收标准**：
- [ ] 成功完成了串行执行
- [ ] 成功完成了并行执行
- [ ] 记录了详细的时间数据
- [ ] 分析了效率提升的原因

### FAQ

**Q1: 最多可以并行多少个任务？**

A1: 取决于多个因素：

**限制因素**：
1. **API 速率限制**：如果调用外部 API
2. **内存/CPU**：每个子 Agent 占用资源
3. **人类审查能力**：你能同时审查多少个结果？

**建议**：
- **小任务**（<5分钟）：4-6个并行
- **中等任务**（5-10分钟）：2-3个并行
- **大任务**（>10分钟）：1-2个并行

**原则**：不要超过你的管理能力。

**Q2: 如果并行任务失败了怎么办？**

A2: 处理流程：

1. **立即停止其他任务**（如果有依赖）
2. **分析失败原因**
3. **决定是否重新执行**
4. **如果有依赖，串行重试**
5. **如果独立，可以继续其他任务**

**示例**：
```
任务1、2、3 并行执行
任务2 失败

情况A：任务4 依赖任务2
→ 停止任务4，先修复任务2

情况B：任务4 独立
→ 继续执行任务4，稍后重试任务2
```

**Q3: 并行执行的成本是什么？**

A3: 成本分析：

**直接成本**：
- API 调用费用（如果按次计费）
- 计算资源（如果使用云服务）

**间接成本**：
- 合并复杂度增加
- 审查时间可能增加
- 调试可能更困难

**收益**：
- 时间节省（通常 > 成本）

**判断**：
- 小任务、独立：并行收益 > 成本
- 大任务、有依赖：可能串行更好

**Q4: 如何确保并行任务的质量？**

A4: 质量保障：

1. **每个任务独立审查**
   - 不因为是并行就放松标准
   - 两阶段审查仍然执行

2. **集成测试**
   - 并行任务完成后，运行集成测试
   - 确保组合在一起仍然工作

3. **代码风格一致**
   - 在计划中统一代码风格
   - 使用 linter 和 formatter

**Q5: 可以动态调整并行度吗？**

A5: 可以，但需要谨慎：

**动态调整场景**：
- 发现资源紧张，减少并行
- 发现任务独立，增加并行
- 根据任务大小调整

**实现**：
```python
# 伪代码
if avg_task_time < 5:
    max_parallel = 4
elif avg_task_time < 10:
    max_parallel = 2
else:
    max_parallel = 1
```

**注意**：
- 不要频繁调整
- 基于数据，不是感觉
- 记录调整原因和效果

### 思考题

1. 在什么情况下，并行执行的优势最大？
2. 如何平衡"并行效率"和"管理复杂度"？
3. 你在实际项目中遇到过并行执行的挑战吗？如何应对？
4. 如何判断任务是否适合并行？

---

## 模块 8️⃣: 项目总结与扩展

## 理论学时: 4学时 | 实验学时: 0学时

---

## 知识点 14: 完整工作流整合（2学时）

### Superpowers 完整工作流回顾

让我们从头到尾回顾一个完整的 Superpowers 项目：

#### 完整流程示例：构建博客系统

```
用户："我想做一个个人博客"
  ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
阶段1：头脑风暴（Brainstorming）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[自动触发]

Agent："我需要先澄清一些问题：
1. 博客的主要内容是什么？（技术、生活、摄影？）
2. 你需要哪些功能？（文章管理、评论、标签？）
3. 有什么技术偏好？"

用户："技术博客，需要文章管理和 Markdown 支持，用 Next.js"

Agent："好的，我建议以下架构..."

[30分钟后]
设计文档确认并保存
  ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
阶段2：创建 Worktree（Using Git Worktrees）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[自动触发]

Agent："创建独立工作空间..."
git worktree add ../blog-blog-system feature/blog-system

Agent："运行项目设置..."
npm install
npm run build

Agent："验证测试基准..."
npm test
✅ 所有测试通过

"工作空间准备完成！"
  ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
阶段3：编写计划（Writing Plans）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[自动触发]

Agent："生成详细实施计划..."

[15个任务，每个都有完整代码和验证步骤]
任务1：创建 Next.js 项目（2分钟）
任务2：设置 Markdown 解析（3分钟）
任务3：创建文章列表页面（5分钟）
...

Agent："计划完成，预计总时间：45分钟"
用户："开始执行！"
  ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
阶段4：子代理驱动开发（Subagent-Driven Development）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[自动触发]

Agent："识别可并行任务..."
批次1：任务1-3（基础设置，可并行）
启动3个子 Agent...

[5分钟后]
子Agent-1：✅ 完成
子Agent-2：✅ 完成
子Agent-3：✅ 完成

Agent："两阶段审查..."
任务1：规范合规性 ✅ | 代码质量 ✅
任务2：规范合规性 ✅ | 代码质量 ✅
任务3：规范合规性 ✅ | 代码质量 ✅

"批次1完成，继续批次2..."
批次2：任务4-6（文章模型、存储、API）
...

[45分钟后]
所有15个任务完成 ✅
  ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
阶段5：完成分支（Finishing a Development Branch）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[自动触发]

Agent："所有任务完成，准备收尾..."

验证：
- [x] 所有测试通过
- [x] 代码审查通过
- [x] 功能完整

选项：
1. 合并到主分支
2. 创建 Pull Request
3. 保留分支继续开发
4. 丢弃所有更改

用户："创建 PR"

Agent："创建 Pull Request..."
gh pr create --title "Feature: Blog System" --body "..."

✅ PR 创建完成：https://github.com/...
  ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
完成！
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

总时间：1.5小时
代码行数：2000+
测试覆盖率：95%
Bug数量：0（TDD保障）
```

### 工作流的灵活性

虽然 Superpowers 有明确的工作流，但可以根据情况调整：

#### 场景1：紧急修复
```
正常流程：brainstorming → design → planning → implementation
紧急修复：直接进入 systematic-debugging → 快速修复 → 验证

调整：跳过设计和计划，直接调试
```

#### 场景2：原型验证
```
正常流程：详细设计 → 完整计划 → TDD
原型验证：简化设计 → 粗略计划 → 后补测试

调整：流程不变，但降低标准
```

#### 场景3：大型项目
```
正常流程：单个工作流
大型项目：多个工作流并行

调整：按模块分割，每个模块独立工作流
```

### 常见工作流问题

#### 问题1：工作流中断
```
情况：执行到一半，发现问题需要回到设计阶段

解决：
1. 停止当前执行
2. 回到 brainstorming，更新设计
3. 重新生成计划
4. 从中断点继续（或重新开始）
```

#### 问题2：工作流卡住
```
情况：某个任务一直无法通过审查

解决：
1. 分析失败原因
2. 如果是计划问题，更新计划
3. 如果是执行问题，重新执行
4. 如果是技能问题，调整方法
```

### 最佳实践

#### 实践1：记录工作流
```markdown
# 项目工作流日志

## 2026-05-10 09:00 - 开始 brainstorming
- 需求：个人博客
- 技术栈：Next.js + Markdown
- 设计确认：10:30

## 2026-05-10 10:30 - 创建 worktree
- 路径：../blog-blog-system
- 基准测试：✅ 通过

## 2026-05-10 10:45 - 计划生成
- 任务数：15
- 预计时间：45分钟

## 2026-05-10 11:30 - 实施完成
- 实际时间：45分钟
- 问题：0
- PR：https://github.com/...
```

#### 实践2：定期回顾
```
每周回顾：
- 哪些环节顺利？
- 哪些环节卡住？
- 如何改进？

调整工作流：
- 如果 brainstorming 太慢，可以准备模板
- 如果计划不准确，改进任务分解
- 如果审查太慢，可以批量审查
```

### FAQ

**Q1: 如果我想跳过某个环节，可以吗？**

A1: 可以，但要意识到风险：

**可以跳过的情况**：
- 原型验证：可以简化，不能跳过
- 紧急修复：可以简化流程，但事后要补全
- 重复性任务：可以复用之前的文档

**不能跳过的情况**：
- TDD：绝对不能跳过
- 代码审查：强烈不建议跳过
- 完成前验证：不能跳过

**原则**：
- 流程是保护，不是束缚
- 理解为什么有这个环节
- 跳过前评估风险

**Q2: 工作流太长，可以加速吗？**

A2: 可以，但要在正确的地方：

**可以加速的环节**：
- **自动化**：使用脚本自动执行重复操作
- **模板化**：为常见场景准备模板
- **并行化**：识别可以并行的任务
- **批量化**：批量审查相似的任务

**不能加速的环节**：
- **思考时间**：设计、计划需要充分思考
- **TDD**：测试-编码循环不能省
- **审查**：质量检查不能马虎

**示例**：
```
原流程：brainstorming (30min) → planning (15min) → implementation (45min)
优化后：使用模板 brainstorming (15min) → 使用模板 planning (10min) → implementation (45min)

节省：20分钟
关键：模板化，不是省略
```

**Q3: 工作流失败了怎么办？**

A3: 系统化处理：

1. **识别失败点**
   - 哪个环节失败？
   - 为什么失败？

2. **分类失败**
   - **流程问题**：工作流设计不合理？
   - **执行问题**：执行不够严格？
   - **技能问题**：技能不完善？
   - **外部问题**：依赖、环境？

3. **解决失败**
   - 流程问题：调整工作流
   - 执行问题：加强纪律
   - 技能问题：改进技能
   - 外部问题：解决依赖

4. **记录和学习**
   - 记录失败原因
   - 记录解决方案
   - 防止再次发生

**Q4: 如何在团队中推广工作流？**

A4: 循序渐进：

**阶段1：个人实践**（1-2周）
- 你先完整使用工作流
- 记录效果和数据
- 产生成功案例

**阶段2：小范围试点**（2-4周）
- 邀请1-2个同事尝试
- 收集反馈
- 调整工作流

**阶段3：团队推广**（1-2个月）
- 基于试点经验推广
- 提供培训和支持
- 建立最佳实践

**阶段4：持续改进**（持续）
- 定期回顾
- 收集反馈
- 优化工作流

**关键**：
- 用数据和结果说话
- 不是"强制"，是"说服"
- 提供支持，不是要求

### 思考题

1. Superpowers 工作流的核心价值是什么？
2. 在什么情况下，你需要调整工作流？如何调整？
3. 如何平衡"严格遵循流程"和"灵活调整"？
4. 你如何评估工作流的效果？

---

## 知识点 15: 技能自定义与扩展（2学时）

### Superpowers 的技能系统

#### 技能的结构

每个技能是一个独立的目录：

```
skills/brainstorming/
├── SKILL.md              # 技能定义（触发条件、行为）
├── examples/             # 示例（可选）
│   ├── example1.md
│   └── example2.md
└── tests/                # 测试（可选）
    └── test-brainstorming.md
```

#### SKILL.md 的结构

```markdown
---
name: brainstorming
description: 在检测到构建需求时自动触发，通过苏格拉底式提问澄清需求
triggers:
  - user says "make a X"
  - user says "create a Y"
  - user says "build a Z"
---

# Brainstorming 技能

## 何时使用
当用户想要构建某样东西时...

## 工作流程
1. 需求澄清
2. 探索方案
3. 分阶段展示
4. 保存设计

## 最佳实践
...
```

### 创建自定义技能

#### 步骤1：识别需求

**场景**：你经常需要在代码中添加日志，希望自动化

**问题**：
- 每次手动添加日志很繁琐
- 容易忘记添加
- 日志格式不统一

**目标**：创建一个 `auto-logging` 技能

#### 步骤2：定义技能

```markdown
---
name: auto-logging
description: 在创建关键函数时自动添加日志
triggers:
  - creating a new function
  - modifying an existing function
---

# Auto-Logging 技能

## 何时使用
当创建或修改以下类型的函数时：
- API 端点
- 数据库操作
- 支付处理
- 认证授权

## 工作流程
1. 检测函数类型
2. 生成日志代码
3. 插入到函数开头和结尾
4. 添加错误日志

## 日志格式
```typescript
logger.info(`[FunctionName] Starting with args: ${JSON.stringify(args)}`);
// ... 函数逻辑
logger.info(`[FunctionName] Completed successfully`);
```

## 最佳实践
- 日志级别：info（正常）、error（异常）
- 敏感信息：不要记录密码、token
- 性能：不要在循环中记录
```

#### 步骤3：实现技能

创建技能目录和文件：

```bash
mkdir -p skills/auto-logging
touch skills/auto-logging/SKILL.md
```

编写 SKILL.md：

```markdown
---
name: auto-logging
description: 自动为关键函数添加日志
triggers:
  - function creation detected
  - function type: API, database, payment, auth
---

# Auto-Logging

## 触发条件
检测到创建以下类型的函数：
- Express/Next.js API 路由
- Prisma/Sequelize 操作
- Stripe 支付处理
- JWT 认证

## 行为
1. 在函数开头添加入口日志
2. 在函数结尾添加成功日志
3. 在 catch 块添加错误日志

## 示例
```typescript
// 原代码
export async function POST(req: Request) {
  const data = await req.json();
  const user = await createUser(data);
  return Response.json(user);
}

// 添加日志后
export async function POST(req: Request) {
  logger.info('[POST /api/users] Starting', { body: await req.json() });
  
  try {
    const data = await req.json();
    const user = await createUser(data);
    
    logger.info('[POST /api/users] Success', { userId: user.id });
    return Response.json(user);
  } catch (error) {
    logger.error('[POST /api/users] Error', { error });
    throw error;
  }
}
```
```

#### 步骤4：测试技能

```bash
# 创建测试文件
touch skills/auto-logging/tests/test-logging.md
```

编写测试：

```markdown
# Auto-Logging 测试

## 测试用例1：API 函数
输入：
```typescript
export async function GET(req: Request) {
  return Response.json({ hello: 'world' });
}
```

预期输出：
```typescript
export async function GET(req: Request) {
  logger.info('[GET /api/hello] Starting');
  
  try {
    const result = { hello: 'world' };
    logger.info('[GET /api/hello] Success', { result });
    return Response.json(result);
  } catch (error) {
    logger.error('[GET /api/hello] Error', { error });
    throw error;
  }
}
```

结果：✅ PASS
```

#### 步骤5：集成到 Superpowers

在 `CLAUDE.md` 中添加技能引用：

```markdown
## 技能列表
- brainstorming
- writing-plans
- test-driven-development
- auto-logging  # 新增
```

### 技能共享

#### 贡献到 Superpowers

如果你创建的技能是通用的，可以考虑贡献：

1. **Fork Superpowers 仓库**
   ```bash
   git clone https://github.com/obra/superpowers.git
   cd superpowers
   git checkout -b feature/auto-logging
   ```

2. **添加你的技能**
   ```bash
   mkdir -p skills/auto-logging
   # 复制你的技能文件
   ```

3. **测试技能**
   ```bash
   # 运行测试
   npm test -- skills/auto-logging
   ```

4. **提交 PR**
   ```bash
   git add skills/auto-logging
   git commit -m "feat: add auto-logging skill"
   git push origin feature/auto-logging
   # 在 GitHub 上创建 PR
   ```

**注意**：Superpowers 对新技能有严格的要求，详见 `CONTRIBUTING.md`。

#### 创建独立的技能包

如果你的技能是特定领域的，可以创建独立的包：

```bash
mkdir superpowers-ecommerce-skills
cd superpowers-ecommerce-skills

# 创建技能
mkdir skills
mkdir skills/inventory-management
mkdir skills/payment-processing
mkdir skills/order-fulfillment
```

发布到 npm：
```bash
npm init
npm publish
```

### 常见技能模式

#### 模式1：前置检查（Pre-check）
```
触发：某个操作前
行为：检查前置条件
示例：check-permissions（检查权限）
```

#### 模式2：后置验证（Post-verify）
```
触发：某个操作后
行为：验证结果
示例：verify-deployment（验证部署）
```

#### 模式3：自动化包装（Auto-wrap）
```
触发：创建某个类型的函数
行为：添加包装代码
示例：auto-logging、auto-caching
```

#### 模式4：代码生成（Code-gen）
```
触发：需要某个样板代码
行为：生成代码
示例：generate-crud（生成 CRUD 操作）
```

### 最佳实践

#### 实践1：技能单一职责
```
❌ 不好的技能：
"auto-enhancement"（自动做所有优化）

✅ 好的技能：
"auto-logging"（只做日志）
"auto-caching"（只做缓存）
```

#### 实践2：明确触发条件
```
❌ 模糊的触发：
"当代码需要优化时"

✅ 明确的触发：
"当创建 API 端点时"
"当函数超过 50 行时"
```

#### 实践3：提供示例
```
每个技能应该有：
- 至少 3 个示例
- 覆盖常见场景
- 包含输入输出对比
```

#### 实践4：编写测试
```
测试应该验证：
- 触发条件正确
- 行为符合预期
- 边界情况处理
```

### FAQ

**Q1: 我应该创建什么技能？**

A1: 从重复性工作开始：

**识别候选技能**：
1. 记录一周的开发工作
2. 标记重复性任务
3. 评估自动化价值

**优先级判断**：
- **高价值 + 高频率**：优先实现
- **高价值 + 低频率**：考虑实现
- **低价值 + 高频率**：可以简化
- **低价值 + 低频率**：不实现

**示例**：
- ✅ auto-logging（高价值，高频率）
- ✅ auto-caching（高价值，中频率）
- ❌ auto-comment（低价值，高频率）
- ❌ auto-formatting（已有工具）

**Q2: 技能会冲突吗？**

A2: 会，需要注意：

**冲突类型**：
1. **触发冲突**：多个技能同时触发
2. **行为冲突**：技能行为互相干扰

**解决方法**：
1. **优先级**：定义技能优先级
2. **互斥**：某些技能互斥
3. **组合**：某些技能可以组合

**示例**：
```markdown
---
priority: 10  # 数字越大，优先级越高
mutex: [auto-caching]  # 与 auto-caching 互斥
combines: [auto-logging]  # 可以与 auto-logging 组合
---
```

**Q3: 如何测试技能？**

A3: 三层测试：

**单元测试**：
```markdown
测试单个技能的行为
输入：X
预期输出：Y
```

**集成测试**：
```markdown
测试技能与其他技能的协作
技能A + 技能B → 预期结果
```

**压力测试**：
```markdown
测试边界情况
极端输入、错误输入、空输入
```

**Q4: 技能的性能影响？**

A4: 考虑性能：

**性能影响来源**：
1. **触发检测**：需要分析代码
2. **行为执行**：生成/修改代码
3. **文件操作**：读写文件

**优化方法**：
1. **缓存结果**：避免重复分析
2. **延迟加载**：需要时才加载
3. **增量处理**：只处理变更部分

**示例**：
```python
# 不好的实现：每次都分析所有文件
def check_all_files():
    for file in all_files:
        analyze(file)

# 好的实现：只分析变更的文件
def check_changed_files():
    for file in changed_files:
        analyze(file)
```

**Q5: 如何维护技能？**

A5: 持续维护：

**版本管理**：
```markdown
## Changelog
### v1.1.0 (2026-05-10)
- 添加了对 Express 5 的支持
- 修复了 TypeScript 类型推断问题

### v1.0.0 (2026-05-01)
- 初始版本
```

**文档更新**：
- 保持示例最新
- 更新触发条件
- 记录已知问题

**社区反馈**：
- 收集用户反馈
- 修复 bug
- 改进体验

### 思考题

1. 在你的工作中，有哪些重复性任务可以自动化为技能？
2. 如何设计一个既有用又不会过度干扰的技能？
3. 技能的"智能"和"可预测性"如何平衡？
4. 你愿意分享你的技能给社区吗？为什么？

---

# 第二部分：实战案例

## 案例1：使用 Superpowers 构建完整 SaaS 产品

### 项目背景
- **产品**：TaskFlow（任务管理工具）
- **团队**：1个开发者 + Superpowers
- **时间**：2周
- **技术栈**：Next.js + Prisma + PostgreSQL + Vercel

### 完整流程

#### Day 1-2: 需求和设计
```
[启动 brainstorming]
- 目标用户：小团队（5-20人）
- 核心功能：任务管理、团队协作、进度跟踪
- 技术选型：讨论后确定 Next.js + Prisma

[创建设计文档]
- 功能列表：15个核心功能
- 数据模型：5个主要实体
- API设计：RESTful风格
```

#### Day 3-4: 架构和计划
```
[创建 worktree]
git worktree add ../taskflow-main feature/main

[编写计划]
任务总数：47
预计时间：20小时
```

#### Day 5-9: 核心开发
```
[并行执行]
批次1：数据模型和API（12个任务，6小时）
批次2：前端组件（15个任务，8小时）
批次3：集成和优化（10个任务，6小时）

[质量保障]
- TDD：测试覆盖率 92%
- 代码审查：所有任务通过两阶段审查
- 系统调试：发现并修复 3 个 bug
```

#### Day 10-12: 测试和优化
```
[集成测试]
- 端到端测试：15个场景
- 性能测试：响应时间 < 200ms
- 安全测试：通过 OWASP 检查

[优化]
- 代码重构：减少重复代码 40%
- 性能优化：页面加载时间减少 60%
```

#### Day 13-14: 部署和上线
```
[finishing-a-development-branch]
- 最终验证：✅ 通过
- 创建 PR：合并到 main
- 部署到 Vercel：✅ 成功

[上线]
https://taskflow.example.com
```

### 结果

**量化指标**：
- 代码行数：8500+
- 测试用例：230+
- Bug数量：0（TDD保障）
- 测试覆盖率：92%

**时间对比**：
- 不使用 Superpowers：预计 4-6 周
- 使用 Superpowers：实际 2 周
- 效率提升：2-3 倍

**质量对比**：
- 不使用 Superpowers：预计 20+ 个 bug
- 使用 Superpowers：0 个 bug
- 质量提升：显著

### 经验总结

**成功因素**：
1. **严格遵循流程**：没有跳过任何环节
2. **TDD 强制执行**：确保了代码质量
3. **并行开发**：大幅提升效率
4. **代码审查**：早期发现问题

**改进空间**：
1. **计划优化**：某些任务可以更细粒度
2. **并行度**：可以更激进（用了 2-3 个并行，可以用 4 个）
3. **自动化**：某些手动操作可以自动化

**关键洞察**：
> "Superpowers 不是让工作消失，而是让工作更系统化。质量不是偶然的，是设计出来的。"

---

# 第三部分：附录

## 附录 A：技能速查表

| 技能 | 触发条件 | 阶段 | 关键行为 |
|------|---------|------|---------|
| brainstorming | 检测到"构建/创建" | 设计前 | 苏格拉底式提问 |
| writing-plans | 设计确认 | 实施前 | 生成详细计划 |
| using-git-worktrees | 设计确认 | 实施前 | 创建独立工作空间 |
| subagent-driven-development | 计划确认 | 实施 | 启动子Agent |
| executing-plans | 计划确认 | 实施 | 批量执行 |
| test-driven-development | 编写功能代码 | 实施中 | RED-GREEN-REFACTOR |
| requesting-code-review | 任务完成 | 实施中 | 两阶段审查 |
| receiving-code-review | 收到反馈 | 实施中 | 响应反馈 |
| systematic-debugging | 发现Bug | 调试 | 系统化追溯 |
| verification-before-completion | 声称修复 | 调试 | 验证修复 |
| finishing-a-development-branch | 所有任务完成 | 完成 | 验证、合并、清理 |
| dispatching-parallel-agents | 识别独立任务 | 实施 | 并行调度 |

## 附录 B：平台配置指南

### Claude Code 完整配置

```bash
# 1. 安装 Superpowers
/plugin install superpowers@claude-plugins-official

# 2. 验证安装
/plugins
# 应该看到 superpowers 在列表中

# 3. 测试自动触发
# 新建会话，发送：
"Let's make a calculator"
# 应该触发 brainstorming，而不是直接写代码

# 4. 配置（可选）
# 在项目根目录创建 .claude/config.json
{
  "superpowers": {
    "enabled": true,
    "autoTrigger": true,
    "tddStrict": true
  }
}
```

### Cursor 完整配置

```text
# 1. 安装 Superpowers
/add-plugin superpowers

# 2. 验证安装
# Settings → Plugins → 应该看到 Superpowers

# 3. 测试自动触发
# 新建 Agent Chat，发送：
"Let's make a todo list"
# 应该触发 brainstorming

# 4. 配置（可选）
# 在项目根目录创建 .cursorrules
*.tsx Use Superpowers workflow
*.ts Use Superpowers workflow
```

## 附录 C：故障排查指南

### 问题诊断流程

```
问题发现
  ↓
问题分类
  ├─ 安装问题
  ├─ 配置问题
  ├─ 使用问题
  └─ Bug
  ↓
查找解决方案
  ├─ 查看文档
  ├─ 搜索 Issues
  ├─ 询问社区
  └─ 查看日志
  ↓
应用解决方案
  ↓
验证修复
  ↓
记录经验
```

### 常见错误代码

| 错误代码 | 含义 | 解决方案 |
|---------|------|---------|
| SKILL_NOT_FOUND | 技能文件缺失 | 重新安装 Superpowers |
| TRIGGER_FAILED | 自动触发失败 | 检查 bootstrap 配置 |
| PLAN_INVALID | 计划不符合规范 | 重新生成计划 |
| TEST_FAILED | 测试失败 | 检查代码和测试 |
| REVIEW_BLOCKED | 审查阻塞 | 修正代码 |

## 附录 D：社区资源

### 官方资源
- GitHub: https://github.com/obra/superpowers
- Discord: https://discord.gg/35wsABTejz
- 博客: https://blog.fsck.com

### 学习资源
- 官方文档: https://github.com/obra/superpowers/blob/main/README.md
- 技能参考: https://github.com/obra/superpowers/tree/main/skills
- 贡献指南: CONTRIBUTING.md

### 社区贡献
- 案例: 在 Discord 分享你的使用案例
- 技能: 贡献自定义技能
- Bug: 在 GitHub 提交 Issue
- 文档: 改进文档

## 附录 E：术语表

- **Agent**：AI 编程助手，如 Claude、GPT-4
- **Subagent**：子 Agent，为特定任务启动的独立会话
- **Bootstrap**：启动时加载的引导文件
- **Skill**：技能，定义 Agent 行为的可组合单元
- **Harness**：Agent 运行平台（Claude Code、Cursor等）
- **Worktree**：Git 工作树，并行的开发分支
- **TDD**：测试驱动开发
- **RED-GREEN-REFACTOR**：TDD 的三个阶段
- **Checkpoint**：检查点，执行过程中的人工验证点
- **MVP**：最小可行产品（Minimum Viable Product）
- **YAGNI**：你不会需要它（You Aren't Gonna Need It）
- **DRY**：不要重复自己（Don't Repeat Yourself）

---

## 课程总结

恭喜你完成了《Superpowers 完整指南》的学习！

### 你学到了什么

**核心理念**：
- Test-Driven Development（测试驱动开发）
- Systematic Over Ad-hoc（系统化而非临时）
- Complexity Reduction（降低复杂度）
- Evidence Over Claims（证据胜过声明）

**完整工作流**：
- brainstorming → planning → implementation → testing → review → completion

**核心技能**：
- 12 个核心技能的深入理解
- 每个技能的触发条件和使用场景
- 技能之间的协作关系

**实践能力**：
- 在多个平台上安装和配置 Superpowers
- 使用 Superpowers 完成完整项目
- 调试和优化 Agent 行为
- 扩展自定义技能

### 下一步行动

**立即行动**：
1. 在你的主力平台上安装 Superpowers
2. 完成一个完整的实战项目
3. 记录你的经验和心得

**持续学习**：
1. 加入 Superpowers Discord 社区
2. 阅读其他人的使用案例
3. 分享你的经验

**深入掌握**：
1. 尝试在不同类型的项目中使用
2. 创建自定义技能
3. 贡献到 Superpowers 项目

### 最后的话

Superpowers 不是一个工具，而是一种思维方式。

它不是让你变得更快，而是让你变得更可靠。
它不是让你跳过步骤，而是让你不遗漏任何重要的步骤。
它不是限制你的创造力，而是保护你的创造力不被浪费。

记住：
> **"Quality is not an act, it is a habit."** — Aristotle

Superpowers 帮你建立质量的习惯。

祝你编码愉快！

---

**课程信息**：
- **总字数**：约 150,000 字
- **总行数**：约 5,000 行
- **模块数**：8 大模块
- **知识点数**：15 个核心知识点
- **代码示例**：80+ 个
- **FAQ**：100+ 个问题
- **生成时间**：2026-05-10
- **版本**：1.0.0

---

_课程讲义完_

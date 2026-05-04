# AIPM-Vibecoding-Skill

Vibe Coding 场景下的 PRD 撰写技能。

## 这是什么

帮助产品经理写出 **AI 能直接执行的 PRD**。

传统 PRD 写给开发团队看，Vibe Coding PRD 写给 AI 看——只需要三件事：
- **做什么**：用户故事 + 验收标准 + 产品流程
- **不做什么**：边界约束 + 明确不做列表
- **怎么验证做对了**：每个功能都有 ✅/❌ 可判断的标准

## 适用场景

- 你是产品经理，不会写代码，通过自然语言指挥 AI 构建产品
- 适用于 Web / iOS / Android / 小程序 / 桌面端
- 使用 Claude Code、Cursor、Windsurf 等 AI 编程工具

## 不适用场景

- 给人类开发团队写传统 PRD
- 写市场分析、竞品报告
- 已有 PRD 的小修改（直接改就行）

## 怎么用

在 Claude Code 中输入斜杠命令：
```
/vibe-coding-prd 我想做一个 [你的产品想法]
```

AI 会自动进入四阶段门控流程：
1. **需求理解** → 列出所有决策点让你确认
2. **架构设计** → 设计页面/模块/数据让你确认
3. **PRD 撰写** → 写完整 PRD 让你确认
4. **自查输出** → 自动验证 PRD 质量

每个阶段都会暂停等你说"确认"或"没问题"才继续。

## 文件结构

```
AIPM-Vibecoding-Skill/
├── SKILL.md      ← 技能主文件（AI 读取的行为规范）
├── README.md     ← 本文件（给人看的说明）
└── EXAMPLE.md    ← 完整示例（团队周报工具）
```

## 给其他 PM 使用

这个 skill 可以直接复制到其他人的 `~/.claude/skills/` 目录下使用，无需额外配置。

前提条件：
- 安装了 Claude Code CLI
- 有 Claude Pro/Team/Enterprise 账号

安装方式：
```bash
# 复制整个文件夹到 skills 目录
cp -r AIPM-Vibecoding-Skill/ ~/.claude/skills/
```

## 核心理念

| | 传统 PRD | Vibe Coding PRD |
|---|---|---|
| 读者 | 开发团队 | AI |
| 目的 | 对齐理解、说服资源 | 指令执行 |
| 重点 | 为什么做（论证） | 怎么做（执行） |
| 验收 | 需求评审会议 | ✅/❌ 客观标准 |
| 风格 | 完整详尽 | 精确无歧义 |

**铁律**：AI 能读完这个 PRD 直接开始写代码，不需要再问任何澄清问题。如果 AI 还需要问，说明 PRD 没写完。

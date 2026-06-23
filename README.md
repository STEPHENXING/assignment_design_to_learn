# 🧠 Copilot Assignment Toolkit

> 一个 VS Code 工作区，克隆即用 —— 让 GitHub Copilot 帮你把任何学习课题变成**大学级别的大作业**。

## 快速开始

```bash
git clone https://github.com/你的用户名/复刻gpt-study.git
code 复刻gpt-study
```

然后在 Copilot Chat（`Ctrl+Shift+I`）里说：

```
做一个链表数据结构的大作业
```

Copilot 自动加载 skill，生成一份带 TODO 填空、测试框架、Feynman 报告模板的完整 Jupyter Notebook。

## 有什么

| 内容 | 说明 |
|------|------|
| `notebook-assignment-designer` skill | 核心：把任意课题转为 15 节结构化 Notebook 大作业 |
| `tutor-study` skill | 苏格拉底式教学法：强制主动学习，绝不直接给答案 |
| `stack_assignment.ipynb` | 示例大作业：从零实现 Stack + 括号匹配 |

## 大作业长什么样

每份生成的 Notebook 包含：

1. 场景设定 + 学习契约
2. 内置测试数据（无需外部依赖）
3. 完整可运行的 Baseline 实现
4. **TODO 填空区**（核心算法骨架）
5. 三层评测框架（单元 + 集成 + 对比）
6. 失败案例诊断表
7. Feynman 报告模板
8. 5 级扩展挑战（从易到难）

## 原理

VS Code 的 Copilot 会自动发现 `.github/skills/` 下的 `SKILL.md` 文件。你的 `description` 字段里写了什么关键词，就会被什么触发。

```yaml
# .github/skills/notebook-assignment-designer/SKILL.md
description: "Use when: user asks to create a '大作业', 'assignment', ..."
```

## 自定义

1. Fork 本仓库
2. 在 `.github/skills/` 下添加你自己的 skill
3. 在 Copilot Chat 里用自然语言触发

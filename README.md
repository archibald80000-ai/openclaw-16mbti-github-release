# openclaw-16mbti-github-release

`openclaw-16mbti-github-release` 是一个面向 OpenClaw / LLM 场景的 16 型人格风格 Skill。

它的重点不是“做人格测试”，而是把 16 种常见 MBTI 风格抽象成一组可调用的提示词角色包，让模型在相同任务下切换表达方式、分析偏好和互动语气，用于文案改写、头脑风暴、视角对比和风格化输出。

## 项目定位

- 面向提示词风格切换与角色化输出
- 支持单人格输出、自动推荐和多人格对比
- 不用于心理诊断、招聘筛选或临床用途

## 功能概览

- 16 种人格风格配置
- 自动推荐合适人格视角
- 多人格对比分析
- 机器可读的 YAML / JSON 配置
- 配套示例、测试口径和开发说明

## 推荐入口

- [SKILL.md](./SKILL.md)
- [profiles/](./profiles/)
- [examples.md](./examples.md)
- [tests.md](./tests.md)
- [docs/dev/](./docs/dev/)

## 目录结构

```text
openclaw-16mbti-github-release/
├─ SKILL.md
├─ profiles/                     # 各人格的单独配置文档
├─ 03_personality_profiles.yaml
├─ 03_personality_profiles.json
├─ examples.md
├─ tests.md
├─ changelog.md
└─ docs/dev/                     # 开发与发布说明
```

## 适用场景

- 文案风格切换
- 同一议题的多视角分析
- 团队角色模拟
- 创意讨论与表达方式实验

## 安装思路

1. 阅读 [SKILL.md](./SKILL.md)
2. 将仓库放入你的技能目录或按你的工作流引入
3. 结合 `profiles/` 和 `03_personality_profiles.*` 做二次扩展

## 边界说明

- 本仓库用于风格化表达与任务视角切换
- 不能把输出当作人格测评、心理咨询或筛选结论
- 如果你要在生产环境中使用，请自行增加审核与安全约束

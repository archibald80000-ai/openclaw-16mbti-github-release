# openclaw-16mbti

一个面向 OpenClaw 的 16 型人格视角切换 Skill，用于按指定人格风格输出、自动推荐合适视角，或对比不同人格的分析路径。

## 项目简介

`openclaw-16mbti` 不是性格测试工具，也不是心理诊断或招聘筛选工具。它的目标是把 16 种 MBTI 风格抽象成可调用的角色包，让 AI 在同一任务上切换表达方式、关注重点和行动偏好。

## 功能概述

- 支持 16 种人格视角的单人格输出
- 支持无指定人格时的自动推荐模式
- 支持两种及以上人格的对比分析模式
- 内置非临床诊断、非招聘筛选的伦理边界
- 提供示例、测试口径和机读索引文件，方便二次扩展

## 适用场景

- 文案改写与沟通风格切换
- 方案评审与风险视角对比
- 头脑风暴与创意发散
- 团队沟通、安抚、组织与推进类任务

## 项目结构

```text
openclaw-16mbti/
├── SKILL.md
├── README.md
├── changelog.md
├── examples.md
├── tests.md
├── 03_personality_profiles.yaml
├── 03_personality_profiles.json
├── profiles/
│   ├── INTJ.md
│   ├── ENFP.md
│   └── ...
└── docs/
    └── dev/
```

## 安装方式

1. 将项目目录复制到本地 OpenClaw `skills/` 目录下。
2. 保持目录名为 `openclaw-16mbti`。
3. 在 OpenClaw 环境中执行校验。

示例：

```powershell
Copy-Item . "$env:USERPROFILE\\.openclaw\\workspace\\skills\\openclaw-16mbti" -Recurse -Force
openclaw skills info openclaw-16mbti
openclaw skills check
```

## 配置方式

本项目默认不需要 API Key、数据库、Cookie 或 `.env` 配置。

如果需要自定义人格内容或路由信息，可按以下方式调整：

- 修改 `profiles/*.md` 中的人格定义
- 修改 `03_personality_profiles.yaml`
- 如有外部流程依赖 JSON 索引，可同步使用 `03_personality_profiles.json`

## 使用方法

单人格模式：

```text
用 ESTJ 的风格帮我改写这封延期催办邮件。
```

自动推荐模式：

```text
我这份商业计划书太冷了，请帮我推荐两种更适合做故事化表达的人格视角。
```

对比模式：

```text
分别用 INTJ 和 ESFJ 的视角审视这套团队重组方案。
```

更多可直接复用的提示语见 `examples.md`。

## 需要用户自行填写的配置项

当前版本没有必须手填的敏感配置项。

如需做私有化扩展，可自行维护：

- 新增人格文件
- 自定义推荐逻辑
- 本地路由脚本或上层工作流接入

## 注意事项

- 本项目不能用于心理健康诊断、疾病判断或治疗建议。
- 本项目不能用于招聘筛选、裁员决策或能力评级。
- 项目依赖 OpenClaw 的 Skill 加载能力，不是独立 Web 应用。
- `docs/dev/` 中保留了开发阶段文档，便于人工审查，但不属于运行入口。

## 后续可扩展方向

- 增加更多人格体系或职业角色体系
- 为推荐模式补充更细的任务路由规则
- 增加多语言人格包
- 为 OpenClaw 前端补充截图、GIF 和演示素材

## 许可证说明

本发布版默认采用 MIT License，详见 `LICENSE`。

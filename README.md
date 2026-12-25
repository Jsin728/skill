# Muse Skills

这里收集 Jiang 给 Muse 安装的技能，以及为 Muse 运行时做的适配说明。

## 已收录

### Matt Pocock Skills

- 来源：https://github.com/mattpocock/skills
- 收录版本：commit `688f28b1fffc493a91d0d92f4a41ec1a8a853194`
- 收录范围：上游 README 推荐的 Engineering 与 Productivity 技能，共 27 个
- 重点技能：`grill-with-docs`，通过连续提问把模糊想法 sharpen 成可执行计划，并同步沉淀术语表与 ADR
- 本地位置：`skills/mattpocock/engineering/` 与 `skills/mattpocock/productivity/`
- Muse 适配：每个技能目录内保留原版 `SKILL.md`，另加 `skill.yaml` 描述文件，并在 `SKILL.md` 末尾补充 Muse 运行时适配说明

常用入口：

- `/ask-matt`：不知道该用哪个技能时先问它
- `/grill-with-docs`：规划项目、产品或功能，并生成文档
- `/grill-me`：非代码场景的深度追问
- `/setup-matt-pocock-skills`：在具体代码仓库里首次使用工程技能前配置 issue tracker、标签和文档布局
- `/tdd`：测试驱动开发
- `/diagnosing-bugs`：系统化排查 bug
- `/code-review`：按规范与规格两条线审查改动

## 许可

Matt Pocock Skills 使用 MIT License，原文见本仓库 `LICENSE`。各技能的原始作者与来源链接保留在对应文件中。

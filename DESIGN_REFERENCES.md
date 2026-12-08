# 设计参考

核查日期：2026-12-08。Stars 和最近推送会变化。这里参考 Skill 的模块组织与维护方式，不复用代码、提示词文本或素材。

| 项目 | Stars | 许可证 | 最近推送 | 借鉴内容与本项目取舍 |
| --- | ---: | --- | --- | --- |
| [Anthropic Skills](https://github.com/anthropics/skills) | 205,517 | GitHub API 未提供 SPDX，仓库未发现 LICENSE 文件 | 2026-12-04 | 参考一个清晰的入口 Skill、分离补充参考材料的组织方式；本项目明确事实、推断、来源和核验边界，不复制其内容。 |
| [GitHub Awesome Copilot](https://github.com/github/awesome-copilot) | 41,914 | MIT | 2026-12-07 | 参考按场景发现技能、显示适用范围和快速示例的文档方式；不引入仓库代码。 |

没有找到与本项目完全等同且值得直接复刻的高 Star 反诈骗陪练 Skill；上述项目只作为 Skill 结构参考，不代表具有相同专业功能。

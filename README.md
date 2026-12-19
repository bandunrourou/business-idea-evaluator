# business-idea-evaluator

business-idea-evaluator 是 WorkBuddy 的商业创意评估技能，适合评估副业点子、新产品和创业方案。它按“引导澄清—七维评估—压力测试—验证路线—决策建议”推进：先把模糊想法压成可检验的一句话，再从问题真实性、市场可触达、方案有效性、商业模式、竞争护城河、执行可行性、时机外力打分，并标注证据等级。随后挑出最致命假设做事前尸检，设计低成本实验与成功阈值，最后给出 Go、Pivot、Kill 或待验证结论。它反谄媚、不编造数据、不替你决定，帮你把“看起来不错”的点子变成可验证的下一步。

## 安装

把本仓库内容放到 WorkBuddy 用户技能目录：

text
~/.workbuddy/skills/business-idea-evaluator/
  SKILL.md
  references/frameworks.md

Windows 默认路径为 `C:\Users\<用户名>\.workbuddy\skills\business-idea-evaluator`。放置后重启 WorkBuddy 即可。

## 使用

直接说：

- “帮我评估这个商业创意：……”
- “这个副业点子靠谱吗？”
- “怎么验证这个市场？”
- “帮我看看这份商业计划书。”

## 文件说明

- `SKILL.md`：技能入口，包含完整评估工作流、输出模板与评分校准。
- `references/frameworks.md`：按需加载的评估框架（市场 sizing、单位经济、护城河、最小实验等）。

## 许可

MIT。

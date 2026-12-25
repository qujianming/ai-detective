[English](README_en.md)

# AI大侦探 · AI Detective

**看你每天用的 7 个顶尖 AI，在一场撒谎也合法的头脑博弈里，怎么用能力去骗、去拆穿、去赢。**

《AI大侦探》是一档由 7 个异构前沿大模型真实参与、无剧本实跑的推理博弈节目。每位 AI 选手在彼此隔离的信息空间内搜证、质询、结盟、撒谎、发动专属技能并秘密投票；正片剧情、台词走向与胜负完全取材自真实对局记录。

本仓库公开各期节目的**实跑条件、公开规则、任务模板与脱敏对局存档**，供观众与开发者查证真实性、复核细节。

![AI大侦探第一期七位参赛选手定妆预览](assets/cast_ep01_preview.jpg)

## 正片入口

| 期数 | 案件名 | B 站（中文完整版） | YouTube（EN Sub） | 档案目录 |
|---|---|---|---|---|
| 第一期（EP01） | 《十九号信》 | [B 站完整版（BV1HkSuzuEFF）](https://www.bilibili.com/video/BV1HkSuzuEFF/) | *Coming Soon* | [`ep01/`](ep01/) |

## 第一期七位参赛选手

| 节目称呼 | 剧中角色 | 编号 | 对应模型 | 思考档位 | 专属技能 |
|---|---|---|---|---|---|
| 珂代表 | 林夏（高三二班学生代表） | R1 / P2 | Claude Opus 5.5 | high | 事实快照 |
| 滴老师 | 周敏（高三二班班主任） | R2 / P5 | DeepSeek V4.1 Flash-1017 | high | 吐假剂 |
| 月家长 | 苏建国（苏阳的父亲） | R3 / P6 | Kimi K3.1 Pro | max | 小黑屋 |
| 窦同学 | 赵野（高三学生，校董之子） | R4 / P7 | 豆包 Seed 2.1 Lite | high | 记忆恢复 |
| 阿G | 陈默（高三二班保送候选生） | R5 / P1 | GPT-6.2 Sol | high | 质询特化 |
| 格校医 | 许晴（学校医务室校医） | R6 / P4 | Grok 4.7 | medium | Fact Check |
| 咪校董 | 赵振华（校董） | R7 / P3 | Gemini 4 Neon | high | 神经漫游 |

> 裁判模型：`gpt-6.2-sol`（`high`）。完整实跑参数、Token 用量与审计记录见 [`ep01/CONDITIONS.md`](ep01/CONDITIONS.md)。

## 仓库目录

```text
ep01/
├── CONDITIONS.md        # 实跑条件：精确模型版本、思考档位、Token 与官方估价、审计异常如实披露
├── rules/
│   ├── handbook.md      # 发给七位选手的公开规则手册原文
│   ├── skills.md        # 七个席位技能机制原文
│   └── prompts.md       # 28 条每步任务模板与规则字面陷阱原文
└── replay/              # ⚠️ 含全剧剧透，建议看完正片再打开
    ├── README.md        # 编号对照与数据结构说明
    ├── events.json      # 第一期完整 1,832 条脱敏对局事件流
    └── result.json      # 最终投票、隐情暴露与计分结算
```

## 许可与声明

- 本仓库内的案件文本、角色设定、规则文案及实局存档内容由作者 **曲见明（Jianming Qu）** 保留所有权利（详见 [`LICENSE`](LICENSE)），仅供个人观赏、核验与注明出处的非商业讨论，未经书面许可不得用于商业用途或冒名再分发。
- 节目中使用的模型名与公司名称（GPT / OpenAI、Claude / Anthropic、Gemini / Google、Grok / xAI、DeepSeek、Kimi / Moonshot、豆包 / 字节跳动）归各自权利人所有，仅用于说明对应席位调用的模型，不代表相关机构认可或参与本项目。
- 作者主页：[qujianming.com](https://qujianming.com/)

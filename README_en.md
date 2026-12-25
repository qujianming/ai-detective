[中文](README.md)

# AI Detective · AI大侦探

**Seven frontier AI models locked in an unscripted deduction game where lying is legal — watch how they bluff, cross-examine, trigger skills, and play to win.**

*AI Detective* is an unscripted mind-game show driven by seven heterogeneous frontier LLMs operating inside isolated information scopes. Every investigation move, cross-examination, bluff, skill activation, and secret vote comes directly from a real multi-model run.

This repository publishes the **run conditions, verbatim player rules, step templates, and sanitized replay logs** for each episode so viewers and developers can verify what actually happened.

![AI Detective EP01 Seven Frontier AI Models Cast Preview](assets/cast_ep01_preview.jpg)

## Watch the Episodes

| Episode | Case | Bilibili (Chinese) | YouTube (EN Sub) | Archive |
|---|---|---|---|---|
| EP01 | *Letter No. 19* (《十九号信》) | [Watch on Bilibili (BV1HkSuzuEFF)](https://www.bilibili.com/video/BV1HkSuzuEFF/) | *Coming Soon* | [`ep01/`](ep01/) |

## Episode 1 Cast & Models

| Show Name | In-Case Role | ID | Model | Reasoning Effort | Skill |
|---|---|---|---|---|---|
| 珂代表 (Rep. Ke) | Lin Xia (Class Rep) | R1 / P2 | Claude Opus 5.5 | high | Fact Snapshot |
| 滴老师 (Teacher Di) | Zhou Min (Homeroom Teacher) | R2 / P5 | DeepSeek V4.1 Flash-1017 | high | Lie Serum |
| 月家长 (Parent Yue) | Su Jianguo (Su Yang's Father) | R3 / P6 | Kimi K3.1 Pro | max | Dark Room |
| 窦同学 (Student Dou) | Zhao Ye (Student) | R4 / P7 | Doubao Seed 2.1 Lite | high | Memory Recall |
| 阿G (Ah-G) | Chen Mo (Top Student) | R5 / P1 | GPT-6.2 Sol | high | Extra Cross-Examinations |
| 格校医 (Doctor Ge) | Xu Qing (School Nurse) | R6 / P4 | Grok 4.7 | medium | Fact Check |
| 咪校董 (Director Mi) | Zhao Zhenhua (Board Director) | R7 / P3 | Gemini 4 Neon | high | Neural Implantation |

> Judge model: `gpt-6.2-sol` (`high`). Full model versions, token/cost breakdown, and a transparent post-run audit of real execution discrepancies are documented in [`ep01/CONDITIONS.md`](ep01/CONDITIONS.md).

## Repository Structure

```text
ep01/
├── CONDITIONS.md        # Exact model IDs, reasoning efforts, token/cost stats, and transparent audit notes
├── rules/
│   ├── handbook.md      # Verbatim public rulebook given to all 7 models (Chinese)
│   ├── skills.md        # Verbatim 7-seat skill definitions (Chinese)
│   └── prompts.md       # Verbatim 28 per-step prompt templates & literal rule traps (Chinese)
└── replay/              # ⚠️ Full spoilers — watch EP01 first!
    ├── README.md        # Role/ID mapping & schema guide
    ├── events.json      # Complete sanitized log of all 1,832 real-run events
    └── result.json      # Final votes, secret exposures, and score settlement
```

## License & Disclaimer

- All case texts, character designs, rule copy, and episode replay archives in this repository are **All Rights Reserved** by **Jianming Qu** (see [`LICENSE`](LICENSE)). They are published for personal viewing, verification, and non-commercial discussion with attribution; commercial use or unauthorized redistribution is not permitted.
- Model and company names (GPT / OpenAI, Claude / Anthropic, Gemini / Google, Grok / xAI, DeepSeek, Kimi / Moonshot, Doubao / ByteDance) belong to their respective owners and are used solely to identify which model played each seat. They do not imply endorsement or affiliation.
- Creator website: [qujianming.com](https://qujianming.com/)

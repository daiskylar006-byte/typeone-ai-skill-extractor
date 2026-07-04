# typeone-ai-skill-extractor

把 AI 长对话提炼成可迁移的新窗口上下文 Skill。

这个仓库提供一组中文 Prompt、输出模板和脱敏示例，帮助用户从旧窗口、长项目对话或多轮协作记录中提取稳定的长期上下文：目标、偏好、工作方式、约束、反复纠正过的问题，以及下一次开启新窗口时应该继承的信息。

> 当前仓库只包含公开、脱敏、示例化内容；不包含私人 Skill 原文、API Key、手机号、真实财务信息、后台地址、本地路径、真实姓名或客户信息。

## 四个 Prompt

- 轻量版：`prompts/01-lite.md`，适合普通用户快速提取一个旧窗口的重点。
- 标准版：`prompts/02-standard.md`，适合长期项目、多窗口迁移和项目背景提取。
- 严格证据版：`prompts/03-strict-evidence.md`，适合需要逐条证据、避免过度推断的高可信提取。
- 隐私审查版：`prompts/04-privacy-review.md`，适合发布前检查是否包含敏感信息。

## 仓库结构

```text
.
├── README.md
├── LICENSE
├── prompts/
│   ├── 01-lite.md
│   ├── 02-standard.md
│   ├── 03-strict-evidence.md
│   └── 04-privacy-review.md
├── templates/
│   └── skill-output-template.md
└── examples/
    ├── sanitized-input.example.md
    └── sanitized-output.example.md
```

## 推荐用法

1. 先确认旧窗口内容可以被处理，必要时删除或替换敏感信息。
2. 按场景选择一个 Prompt：
   - 只想快速迁移重点：用轻量版。
   - 要迁移长期项目背景：用标准版。
   - 要严格保留证据边界：用严格证据版。
   - 要对外发布：先用隐私审查版。
3. 把输出整理到 `templates/skill-output-template.md` 的结构里。
4. 对照 `examples/` 中的虚构示例检查格式。
5. 发布前再次确认没有私人、真实或内部敏感信息。

## 适合提取什么

- 用户长期目标和项目背景。
- 用户偏好的协作方式、表达风格和交付格式。
- AI 曾经误解、用户后来纠正过的事项。
- 跨窗口继续工作需要保留的约束。
- 不应被写入公开资料的敏感内容清单。

## 不适合记录什么

- 短期事件、一次性情绪、临时安排或无长期价值的细节。
- 私人 Skill 原文、完整内部提示词或未授权内容。
- API Key、Token、Cookie、密码或其他凭据。
- 手机号、真实姓名、住址、客户信息或身份信息。
- 真实财务信息、账户余额、交易记录或报价。
- 后台地址、内网域名、未公开接口或本地路径。

## 许可证

本项目使用 MIT License，见 `LICENSE`。

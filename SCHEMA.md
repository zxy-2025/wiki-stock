# Wiki Schema — 炒股知识库

## Domain
股票投资研究 — 投资策略、技术分析、个股研究、市场理解、交易记录。

## Conventions
- 文件名：小写、连字符、无空格
- 每个 wiki 页面以 YAML frontmatter 开头
- 使用 `[[wikilinks]]` 链接其他页面，每页至少 2 个外部链接
- 更新页面时更新 `updated` 日期
- 新页面必须添加到 `index.md` 正确章节
- 所有操作追加到 `log.md`

## Frontmatter
```yaml
---
title: 页面标题
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query | summary
tags: [标签列表]
sources: [raw/articles/source-name.md]
confidence: high | medium | low
contested: true
contradictions: [其他页面-slug]
---
```

## Tag Taxonomy
- 策略：价值投资、趋势交易、波段、止损
- 分析：技术分析、基本面、资金流、消息面
- 标的：行业、个股、ETF
- 记录：交易、持仓、盈亏、复盘
- 市场：A股、港股、美股、指数

## Page Thresholds
- 研究内容出现 2+ 来源，或为重要交易决策依据
- 快速变化的市场判断建议设 `confidence: medium`

## Update Policy
新信息与现有内容冲突时：标注双方立场 + 日期来源，标记 `contradictions:`，提请审核。

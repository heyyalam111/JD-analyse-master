# JD Review Analyzer

Language: [中文](README.md) | English

`JD-analyse-master` is a Claude Code Skill definition for analyzing 5-star reviews on JD.com product pages, extracting product strengths, and generating an HTML report. The repository currently contains the Skill definition only; it does not include a standalone browser scraper. Execution relies on Claude Code browser interaction, page reading, and file-writing capabilities.

## Use Cases

Trigger the Skill when the user provides a JD product link and asks for review analysis, for example:

```text
分析京东链接：https://item.jd.com/100012345.html
分析京东商品评论 https://item.jd.com/100012345.html
```

It is not intended for Taobao, Pinduoduo, negative-review analysis, or product Q&A analysis.

## Workflow

1. Validate that the URL is from `jd.com` or `item.jd.com`.
2. Open the product page and check whether login is required.
3. Navigate to the review section and filter positive or 5-star reviews.
4. Collect up to 100 text reviews.
5. Stop if fewer than 20 5-star reviews are available.
6. Extract selling points, keywords, advantage dimensions, and representative quotes.
7. Generate and open an HTML report.

## Report Contents

- Product name, URL, analysis date, and review count.
- 3-5 core selling points.
- High-frequency positive keywords.
- Dimension analysis for quality, value, logistics, support, appearance, and other strengths.
- 10-15 representative review excerpts.

## Repository Layout

```text
.
└── SKILL.md      # Claude Code Skill definition
```

## Installation

Place `SKILL.md` inside a Skill directory, for example:

```text
skills/jd-review-analyzer/SKILL.md
```

Then make sure the `skills/` directory is discoverable by Claude Code.

## Usage

In Claude Code, say:

```text
分析京东链接：https://item.jd.com/100012345.html
```

If the page requires login, the Skill pauses and asks you to log in through the browser. Reply `已登录` or `OK` after login to continue.

## Defaults

| Item | Default |
|---|---:|
| Review collection cap | 100 |
| Minimum review count | 20 |
| Page load timeout | 30 seconds |
| Report language | Chinese |
| Report format | HTML |

## Limitations

- JD page structure changes can break selectors.
- Login state, risk-control checks, or regional restrictions may affect scraping.
- This repository is an agent workflow definition, not a standalone CLI.
- Report quality depends on the amount and quality of collected review text.

## License

MIT

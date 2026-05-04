# Low-Patience Product Review

![Skill](https://img.shields.io/badge/Codex%20Skill-product%20review-2563eb)
![Report](https://img.shields.io/badge/output-Markdown%20report-0f766e)
![License](https://img.shields.io/badge/license-MIT-2f855a)
![Contributions](https://img.shields.io/badge/contributions-welcome-f59e0b)

[Chinese](README.md) · [English](README.en.md)

A Codex skill for reviewing internet products through a low-patience, low-trust, low-cognitive-bandwidth, high-price-sensitivity user lens, then generating an archival Markdown report.

[Quick Start](#quick-start) · [Features](#features) · [AI Usage](#ai-usage) · [Origin](#origin) · [Contributing](#contributing) · [License](#license) · [Star History](#star-history)

## Positioning

Low-Patience Product Review is a Codex skill for reviewing apps, websites, landing pages, onboarding flows, payment flows, PRDs, prototypes, screenshots, README files, and code implementations. It turns the state of "the user is impatient, skeptical, overloaded, and price-sensitive" into a practical product review checklist.

After each review, the skill does not only reply in chat. It generates a standalone `.md` report that product managers, designers, engineers, and founders can archive, share, and act on.

| Status | Audience | Main Use Cases | README Language |
| --- | --- | --- | --- |
| Usable | Product managers, designers, indie developers, founders, AI agent users | Product critique, conversion funnel review, README/setup diagnosis, pre-launch checks | Chinese README.md + English README.en.md |

## Features

- Low-patience user lens: assume users do not read instructions, do not trust claims, and will leave quickly.
- Survival tests: check 3-second clarity, first-action obviousness, fastest path to value, price conviction, error recovery, and user control.
- Rage Map: map each step to the trigger, user thought, likely behavior, and fix.
- Priority fix backlog: label problems as P0/P1/P2 based on activation, purchase, trust, and retention impact.
- Copy and flow replacements: generate directly usable CTA labels, error states, empty states, onboarding steps, payment explanations, or README setup flows.
- Markdown reports: create a standalone `.md` report after each review by default.

## Quick Start

Requirements:

- Codex app or another agent environment that supports Codex skills
- Local access to `~/.codex/skills`

Install:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/clenji/low-patience-product-review.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/low-patience-product-review"
```

If you cloned it elsewhere, you can also copy it manually:

```bash
cp -R low-patience-product-review "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Use:

```text
Use $low-patience-product-review to review this product: https://example.com
```

Or:

```text
Use $low-patience-product-review to review the README and quick-start flow in the current repository.
```

The skill writes reports to:

- Local projects: `<project-root>/docs/product-reviews/YYYY-MM-DD-<slug>-low-patience-review.md`
- Remote URLs or GitHub repositories inspected from a workspace: `<current-workspace>/product-reviews/YYYY-MM-DD-<slug>-low-patience-review.md`

## Report Output

The report includes:

- Executive Verdict: one blunt verdict sentence
- Survival Score: 0-100
- Context And Assumptions: review context and assumptions
- Scorecard: 0-5 scores for clarity, speed, trust, price conviction, and more
- Most Rage-Inducing Moments: the moments users are most likely to complain about
- Rage Map: step, trigger, user thought, likely behavior, and fix
- Priority Fix Backlog: P0/P1/P2 fixes
- Copy And Flow Replacements: directly usable copy and flow changes
- Validation Plan: tests, metrics, thresholds, and failure signals
- Sources: URLs or files reviewed

## AI Usage

Use this prompt when asking Codex, Claude Code, Cursor Agent, or a similar agent to use the skill:

```text
Use $low-patience-product-review to review <product/repository/page/PRD/screenshot>.

Requirements:
- First identify the target user, entry point, device context, and core promise.
- Review through a low-patience, low-trust, low-cognitive-bandwidth, high-price-sensitivity user lens.
- Do not give generic advice. Every issue must include user behavior, business consequence, and recommended fix.
- Generate a Markdown report after the review, then reply in chat with the report link, verdict, survival score, and P0/P1 summary.
```

Good AI tasks:

- Review new products, new features, landing pages, onboarding, payment, and retention flows.
- Review open-source README files, installation paths, and first-run experience.
- Review PRDs, prototypes, screenshots, or implemented code for experience risks.
- Produce pre-launch product experience fix lists.

Tasks that need human confirmation:

- Changing product positioning, pricing, or target users.
- Publishing negative review reports.
- Turning review conclusions directly into a roadmap.

## Why Low-Patience Product Review

| Dimension | Common Approach | Low-Patience Product Review |
| --- | --- | --- |
| User assumption | Users will read, understand, and wait | Users scan, distrust, and leave quickly |
| Review output | Generic "UX could be better" feedback | Rage Map, priorities, and replacement copy |
| Value proof | Focus on visual polish and feature completeness | Force proof of value before time, data, or money |
| Follow-up | Feedback disappears in chat | Markdown report for archiving and execution |

## Project Structure

```text
low-patience-product-review/
  README.md
  README.en.md
  SKILL.md
  agents/
    openai.yaml
  LICENSE
```

## Origin

The review lens is based on this product management maxim:

> 周倩如的产品经理曾在《非你莫属》中提到：要做好互联网产品，要把用户想象成脾气非常大，智商非常低，非常没耐心，又非常小气的人

This skill translates that sharp statement into executable product review variables: low patience, low trust, low cognitive bandwidth, high frustration sensitivity, and strong price sensitivity. It is not meant to insult real users. It is meant to remind product teams that comprehension cost, trust cost, time cost, and money cost should be carried by the product.

## Contributing

Issues and pull requests are welcome, especially for:

- New review dimensions or scoring rules.
- Better Markdown report templates.
- Specialized review extensions for SaaS, consumer apps, open-source projects, AI tools, and content communities.
- Chinese and English wording improvements.

## License

MIT

## Star History

<a href="https://www.star-history.com/#clenji/low-patience-product-review&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=clenji%2Flow-patience-product-review&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=clenji%2Flow-patience-product-review&type=Date" />
    <img alt="clenji/low-patience-product-review Star History Chart" src="https://api.star-history.com/svg?repos=clenji%2Flow-patience-product-review&type=Date" />
  </picture>
</a>

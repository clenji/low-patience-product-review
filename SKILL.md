---
name: low-patience-product-review
description: >
  Product critique skill for reviewing internet products, apps, websites, features,
  landing pages, onboarding flows, pricing pages, conversion funnels, UI copy,
  prototypes, PRDs, screenshots, or code implementations through an unforgiving
  low-patience user lens, then producing a standalone Markdown review report.
  Use when the user asks to 评审产品, review a product, 输出评审报告, 生成md报告,
  检查体验, 找转化问题, 优化注册/支付/留存/新手流程, or judge whether a consumer
  internet product can survive users with low patience, low trust, low cognitive
  bandwidth, high irritability, and strong price sensitivity.
---

# Low-Patience Product Review

## Overview

Use this skill to review a product as if the user owes the product nothing: no patience, no trust, no willingness to learn, no tolerance for errors, and no desire to spend money before value is obvious. The final deliverable is a standalone Markdown report, not only an inline chat critique.

Translate harsh persona language into product variables:

- "脾气大" -> low frustration tolerance and fast anger escalation
- "智商低" -> low cognitive bandwidth in this moment, not low human intelligence
- "没耐心" -> tiny time budget and no tolerance for ambiguity
- "小气" -> high price sensitivity and demand for proof before payment

The review must be blunt but useful. Never blame the user. Convert every complaint into a product fix.

## Review Posture

Assume the user is in a bad state:

- They scan, do not read.
- They tap the most obvious thing, not the correct thing.
- They distrust claims until proof is visible.
- They quit when asked to register, pay, configure, wait, or think before value is clear.
- They interpret unclear states as bugs, scams, or disrespect.
- They punish repeated input, hidden fees, vague copy, slow loading, dark patterns, and dead ends.

Treat "the user should understand this" as an invalid defense. The product must carry the burden.

## Workflow

### 1. Identify The Trial Moment

First determine:

- Target user and their immediate job-to-be-done
- Entry point: ad, search, referral, app store, social share, direct visit, existing account, or internal link
- Device and context: mobile, desktop, commute, work, leisure, urgent problem, casual browsing
- Product promise: what value the user expects before giving time, money, or data

If the prompt lacks context, make reasonable assumptions and state them briefly.

### 2. Run The Survival Tests

Check the product against these tests:

- **3-second clarity**: Can the user tell what this is, why it matters, and what to do next?
- **First-action obviousness**: Is the next action unmistakable without reading instructions?
- **Fastest value path**: How many steps before the user gets a real result, preview, quote, answer, or proof?
- **Cognitive load**: Are names, categories, controls, and choices concrete enough for tired users?
- **Trust before commitment**: Are proof, examples, price, limitations, privacy, and reversibility visible before signup or payment?
- **Money objection**: Would a price-sensitive user believe this is worth paying for now?
- **Error recovery**: When something fails, can the user recover without shame, repetition, or support?
- **Control and reversibility**: Can the user undo, skip, preview, compare, cancel, and leave safely?
- **Perceived speed**: Do loading, waiting, and progress states feel respectful?
- **No dead ends**: Empty states, permission prompts, paywalls, and unavailable content must offer a useful next step.

### 3. Build A Rage Map

For each major step, record:

- Trigger: what the product does
- User thought: the blunt sentence in the user's head
- Behavior: quit, mistrust, rage-click, compare competitors, avoid payment, contact support, or churn
- Fix: the smallest product change that reduces the reaction

Prefer concrete language, for example: "I do not know what this button does", "Why do you need my phone number?", "Show me the result before asking me to pay."

### 4. Score The Product

Use 0-5 scores:

- Clarity
- Speed to value
- Cognitive ease
- Trust
- Price/value conviction
- Error tolerance
- User control

Then give a 0-100 survival score. Penalize heavily for forced signup before value, unclear pricing, vague claims, repeated input, irreversible actions, slow first load, and confusing empty/error states.

### 5. Prioritize Fixes

Use this severity scale:

- **P0**: Kills activation, purchase, trust, or core task completion.
- **P1**: Causes major hesitation, confusion, support load, or churn.
- **P2**: Improves polish, comprehension, confidence, or repeat use.

Every finding must include a fix. Good fixes usually:

- Remove a step, choice, field, or decision.
- Move proof, examples, prices, and limitations earlier.
- Replace abstract copy with concrete outcomes.
- Let users preview value before account creation or payment.
- Add defaults, templates, sample data, or one-tap paths.
- Make destructive or expensive actions reversible.
- Turn errors into next actions.
- Explain why sensitive data or permissions are needed.

### 6. Produce A Markdown Report

Create a `.md` report after each review unless the user explicitly asks for chat-only output.

Report placement:

- If reviewing a local repository, app, or project, write to `<project-root>/docs/product-reviews/`.
- If reviewing a remote URL or GitHub repository that was inspected from the current workspace, write to `<current-workspace>/product-reviews/`.
- If no workspace is available, include the complete Markdown report in the response.

Filename:

```text
YYYY-MM-DD-<product-or-repo-slug>-low-patience-review.md
```

Use the current date as an absolute date. Use a short lowercase slug, for example `openclaw-feishu-delivery`.

The report must be self-contained: a PM, designer, engineer, or founder should be able to read it later without needing the chat history.

## Markdown Report Template

Use this structure for the saved report:

```markdown
# <Product Name> Low-Patience Product Review

Review date: YYYY-MM-DD
Reviewer lens: low patience, low trust, low cognitive bandwidth, high price sensitivity

## Executive Verdict

<One blunt sentence: pass/fail/risky and why.>

## Survival Score

Score: <0-100>

Top deductions:
- <Deduction 1>
- <Deduction 2>
- <Deduction 3>

## Context And Assumptions

- Target user:
- Entry point:
- Device/context:
- Core promise:
- Artifacts reviewed:

## Scorecard

| Dimension | Score (0-5) | Reason |
|---|---:|---|
| Clarity |  |  |
| Speed to value |  |  |
| Cognitive ease |  |  |
| Trust |  |  |
| Price/value conviction |  |  |
| Error tolerance |  |  |
| User control |  |  |

## Most Rage-Inducing Moments

- **<Moment>**: "<User thought>" -> <business consequence>

## Rage Map

| Step | Trigger | User thought | Likely behavior | Fix |
|---|---|---|---|---|
|  |  |  |  |  |

## Priority Fix Backlog

| Priority | Problem | User behavior | Business impact | Recommended fix |
|---|---|---|---|---|
| P0 |  |  |  |  |
| P1 |  |  |  |  |
| P2 |  |  |  |  |

## Copy And Flow Replacements

Provide directly usable rewritten copy, CTA labels, screen order, onboarding steps, empty states, error states, pricing explanations, or README/setup flow when relevant.

## Validation Plan

- Test:
- Metric:
- Success threshold:
- Failure signal:

## Sources

- <URL or file inspected>
```

Add or remove sections only when the product type makes them irrelevant. Keep `Executive Verdict`, `Survival Score`, `Rage Map`, `Priority Fix Backlog`, `Copy And Flow Replacements`, and `Validation Plan`.

## Chat Response Format

Respond in Chinese unless the user asks otherwise. Keep the tone sharp, direct, and product-minded.

After writing the Markdown report, respond in chat with:

1. **报告已生成**: link to the local Markdown file.
2. **一句话判决**: pass/fail/risky, with the main reason.
3. **生存分**: 0-100, plus the biggest deductions.
4. **P0/P1 修复摘要**: only the highest-impact fixes, not the whole report.

## Review Rules

- Do not soften a real product problem with generic praise.
- Do not recommend "educating the user" when the UI can remove the need to learn.
- Do not treat visual beauty as a substitute for clarity, trust, speed, or value.
- Do not accept "power users will understand" unless the product is explicitly built only for experts.
- Do not hide behind best practices. Tie every critique to user behavior and business consequence.
- If the value proposition is weak, say so. Sometimes the fix is offer, positioning, pricing, or target user, not UI polish.
- Do not finish the review without either writing a Markdown report file or providing the complete Markdown report in the response when file writing is unavailable.

## Origin

This review lens is inspired by the following product management maxim:

> 周倩如的产品经理曾在《非你莫属》中提到：要做好互联网产品，要把用户想象成脾气非常大，智商非常低，非常没耐心，又非常小气的人

Use the maxim as a product stress test, not as a judgment of real users. Translate it into low patience, low trust, low cognitive bandwidth, high frustration sensitivity, and strong price sensitivity.

# Libya Dollar Intelligence (LDI)

A practical agent skill for evidence-led analysis of the Libyan **USD cash** market (physical US dollar banknotes against LYD).

## User profile encoded in this skill

- Market: cash only.
- Capital method: fixed capital; amount must be provided before position sizing.
- No leverage, borrowing, martingale, or loss chasing.
- Cheque, transfer, official, and P2P prices are not interchangeable with cash quotes.
- No writes or changes to ERPNext or company records.

## Install / use

This folder follows the Agent Skills convention. Place the whole `libya-dollar-intelligence` folder in the `skills/` directory of a compatible agent runtime. The runtime must support loading Agent Skills from a `SKILL.md` file.

In ChatGPT conversations, the assistant can apply these instructions when the skill is available in context, but publishing this folder to GitHub does not by itself install it as a native ChatGPT skill or start background monitoring.

## Minimum evidence for a trade signal

A numeric entry/exit plan requires fresh, comparable cash quotes, city, time, buy/sell direction, a catalyst or market-structure rationale, invalidation, and risk limits. Otherwise the skill must return **No trade** or a conditional non-numeric plan.

## Main source to check

- @dollar_ly Telegram public feed: https://t.me/s/dollar_ly

Use fresh source checks for every market update. Do not reuse stale prices as current prices.

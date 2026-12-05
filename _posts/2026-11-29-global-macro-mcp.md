---
title: "A macro desk in my pocket: building global-macro-mcp"
description: "What I'm building: a free connector that brings rates data from the publishers into Claude, and a skill that turns it into a personal macro analyst on my phone."
tags: [claude, mcp, rates, macro]
last_modified_at: 2026-12-05
---

On a trading desk, staying on top of markets and research is the easy part: four to six screens, half of them Bloomberg. But my questions about macro tend to show up away from the desk, on the commute or at home. Lately I've been working on bringing that information into a Claude chat, where I can get at it easily and talk it through.

I use Claude on my phone a lot: walking to work, waiting for a coffee, or when a data print drops and I'm nowhere near a screen (top 5 trader sin, I know). For macro and rates questions it kept hitting the same wall. *Where's SOFR against the policy rate? How much has the curve steepened since the last FOMC? What did gilts do while I was on the Tube?* These are simple questions, but the answers live in a dozen places. Bloomberg is a great tool, but not everyone has access to a terminal.

So I'm building two things: a connector that gives Claude free, public rates data straight from the publishers, and a skill that teaches Claude how to combine it with other tools, so it works like a personal macro analyst.

## What it is

**global-macro-mcp** is a small, open-source connector for Claude. "MCP" stands for Model Context Protocol, the standard way to plug outside data and tools into Claude. In the Claude app these show up as *connectors*, and once one is added on the web it works on the phone too.

It gives Claude the rates data I reach for most, straight from the people who publish it:

- **Overnight fixings:** SOFR, EFFR, OBFR, BGCR and TGCR from the New York Fed, SONIA from the Bank of England, and EUR STR from the ECB.
- **Policy rates:** Bank Rate, plus the ECB deposit and main refinancing rates.
- **Yield curves:** US Treasury par and TIPS real yields, the gilt and SONIA OIS curves, and euro AAA yields, with the standard spreads (2s10s, 5s30s and so on) and "what moved since a given date".
- **Euro area inflation:** HICP headline and core.

A few rules shape every design decision:

1. **Data comes straight from the publisher.** Every number arrives with its source and the date it refers to, so you can check it.
2. **Answers fit on a phone screen.** No 400-row tables in a chat.
3. **It only reads.** There are no accounts and no sign-in, and it never places an order. It stores nothing about you.
4. **It doesn't rebuild what already exists.** That last rule turned out to matter most.

## Three connectors, one answer

The most useful part isn't the connector on its own. It's what happens when you pair it with two connectors that already exist:

- 📈 **Interactive Brokers' official connector**, so Claude can see my own positions and futures prices.
- 🏛️ **FRED's official connector** from the St. Louis Fed, for US inflation, jobs, growth, breakevens and credit spreads.

Each one serves what it's best at, and Claude combines them in one answer:

| Question | Who answers it |
|---|---|
| Curve shape, spreads, what moved since Wednesday | global-macro-mcp |
| SOFR, SONIA, EUR STR; Bank Rate and ECB rates | global-macro-mcp |
| US CPI, PCE, payrolls, breakevens, credit spreads | FRED |
| My positions, futures and option prices | Interactive Brokers |

<figure class="figure">
{% include diagrams/connectors.svg %}
<figcaption>Each connector serves what it's best at. Claude puts the pieces together into one answer.</figcaption>
</figure>

I didn't plan it that way at first. My early versions served FRED data themselves, and I spent a fair amount of time handling API keys. Then I found the St. Louis Fed already runs an official connector: you sign up once and there's no key to copy. Using it beat every design I'd tried, so I deleted my FRED code. The same thinking applies to IBKR. Its connector already does accounts and prices well, so mine doesn't touch them.

The result works like a small macro analyst in my pocket. I can ask:

> *"Pull my SR3 strip from IBKR, turn it into implied rates and compare it with SOFR today."*

Claude gets the futures from the broker and the SOFR fixing and the curve from my connector, then puts them together into one sourced answer, usually within seconds.

**The skill is the other half.** A connector gives Claude data; a skill tells it how to use it. Mine is a set of instructions for reading macro news like an analyst: what kind of shock it is, what was already priced, how it passes through to rates, and what would confirm it across other markets. It knows which connector answers what, and when an answer needs one you haven't added, such as FRED or your broker, it tells you which one and what it would bring. Answers stay short, sourced and read-only.

## What I've learned so far

**Claude is a quick analyst but a sloppy rates quant.** In the first test on my phone with IBKR alongside, Claude did exactly what I asked and pulled the strip, the fixing and the curve. Then it compared every futures-implied rate with *today's* SOFR. That mixes forward rates with spot. The number you actually want is the implied path, meeting by meeting. It also converted bill yields between day-count conventions by hand and called the result "approximate". The lesson for me was that arithmetic I'd want to be exact shouldn't be left to the model. It belongs in tested, deterministic tools, and those come next.

**Publishers' websites have quirks.** The US Treasury's site answered in about 0.3 seconds, unless the request's identifying string included a contact web address, in which case it took 17 seconds every time. The ECB quietly moved euro area inflation to a new dataset, and the old codes simply stopped updating in December 2025. Nothing failed with an error; the series just went stale. Now I check that every series is up to date before each release.

The first week of December brought two more. The Bank of England publishes the current month's curves in one file and older months in separate archives, so on 1 December every November date dropped out of my connector's history. And the Treasury's curve feed returned "not found" errors from 2 December before coming back a few days later. Both are on the fix list: read the archives too, and when a publisher is down, return the last good curve clearly marked as stale instead of nothing.

**One slow source shouldn't freeze the rest.** In an early version, a single source that stopped answering made a "what moved" question take over a minute. Now a source that times out is skipped for a couple of minutes, so one bad source costs one wait, and the answer explains what's missing instead of hanging.

**The tools should talk like a desk and leave the story to Claude.** The first answers were correct, but they didn't read the way a desk talks. So I wrote a short style guide for the connector's own output. The first line says what the number is and the date it refers to: the data's date, not today's. Changes are in basis points, with the date they're measured from ("since 18 Nov"). Spreads use the names a desk uses, like 2s10s and 5s30s. And there are no adjectives or causes: no "surged", no "because of". The connector reports the numbers and Claude does the interpreting. I also taught its search the words traders actually type. "Base rate" and "fed funds" now find the right series, and "2s10s", "gilts" or "SONIA OIS" point Claude to the curve tool instead of returning nothing.

## What's next

- **Rates calculators:** turning a futures strip into a meeting-by-meeting path, carry and DV01, done properly so Claude doesn't have to improvise.
- **Failing gracefully:** when a publisher is down, the last good value, clearly marked as stale, rather than an error.
- **Repo and collateral:** US general collateral rates are in; UK and euro repo data are next.
- **Positioning and supply:** CFTC futures positioning and Treasury auctions.
- **More central banks:** the rest of the G7, so "what's priced across the developed world" is one question.

The code is on GitHub at [kevinramlal/global-macro-mcp](https://github.com/kevinramlal/global-macro-mcp). It isn't ready for other people to set up yet; when it is, I'll write that up here.

I'm building it for myself first. If you work in rates or macro, I'd love to hear what you would want Claude to answer from your phone.

<p class="disclaimer">Not investment advice. This is a personal project, not affiliated with or endorsed by my employer, Anthropic, Interactive Brokers, the Federal Reserve or any data provider. Data is the latest published by each source, not a live feed.</p>

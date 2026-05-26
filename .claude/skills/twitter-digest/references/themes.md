# Digest selection guide

The digest should choose useful posts first, then decide how to group them. The labels below are interest anchors, not a fixed taxonomy. Tune freely; edits flow into the next digest with no SKILL.md changes.

## Interest anchors

### 🤖 AI
LLM releases, model benchmarks, lab announcements (Anthropic / OpenAI / Google / Meta / xAI / DeepSeek / Mistral), agent frameworks, AI-product launches, AI-policy news. Skip generic "AI hype" tweets unless they contain a concrete fact.

### 💼 Startups & VC
Funding rounds, founder threads with substantive content, YC batch news, acquisition rumors, notable hiring/firing, post-mortems, market maps, pricing, GTM, distribution, fundraising mechanics. Skip pure motivational content.

### 🗽 NYC
Anything substantively about New York: openings, closings, transit, politics, food scene, real estate, neighborhood happenings, weather events. Lower East Side and Manhattan generally are higher signal.

### ✨ Random Interesting
High-signal content outside the anchors: science, health, policy, weird internet artifacts, well-written threads, contrarian takes, beautiful media, useful tools, culture, history, markets, infrastructure, personal writing.

## Scoring before grouping

Score every substantive candidate before assigning a section. Use 0-5 integers:

- `importance`: consequential news, useful decision context, or something likely to matter later.
- `novelty`: not obvious from headlines or ambient Twitter chatter.
- `personal_relevance`: matches the operator's interests, especially AI, startups, NYC, and unusually good internet finds.
- `substance`: contains enough concrete detail to summarize without clickbait.
- `delight`: surprising, elegant, funny, beautiful, or otherwise worth seeing even if not important.

Prefer posts with high total score, but let a single strong dimension through when it is clearly valuable: very important, very personally relevant, or genuinely delightful.

## Dynamic sections

Create sections from the selected posts. Use 2-5 sections per digest, named after the actual clusters in the run. The old anchors can appear when they fit, but do not force them.

Good dynamic section names:

- `🤖 AI Models & Labs`
- `🧰 AI Tools & Workflows`
- `💼 Startup Markets`
- `💸 Fundraising & VC`
- `🗽 NYC`
- `🧬 Science & Health`
- `⚖️ Policy & Immigration`
- `🧠 Sharp Takes`
- `✨ Good Internet`

Rules:

- A selected post can have multiple candidate labels in the audit, but appears in one final section.
- No section must exist. Omit empty anchors entirely.
- Keep most sections to 3-5 items. It is okay for a dominant cluster to have 6 if the items are genuinely strong and Telegram space allows.
- Preserve a small `✨ Good Internet` / wildcard lane when there are high-scoring oddballs that do not belong in the main clusters.

## Triage rules

- **Drop it if it's not interesting to a smart, curious reader.** Engagement-bait, sub-tweet drama, and "just shipped" with no detail are all out.
- **Always drop promoted posts.** If the tweet's container text contains "Promoted", "Ad", or X's sponsored-content badge, skip it; never include ads in the digest. This check happens before scoring.
- **Always drop marketing / influencer-shill content.** Signs to watch for:
  - Affiliate/discount codes ("use code X for 20% off", "link in bio").
  - Sponsorship disclosures ("#ad", "#sponsored", "partnered with", "in collaboration with", "gifted by").
  - Product testimonial threads that read like a commercial ("this [product] changed my life, thread 🧵" followed by screenshots/feature rundown).
  - Pseudo-milestone posts that pivot to a product pitch ("I hit $10k MRR - here's the stack [product names]").
  - Hype-adjacent "you NEED this" framing with a single brand or token as the answer.
  - Celebrity/creator-style ambassador content with no informational substance.
  Apply judgement: a founder genuinely discussing their product's engineering choices is legitimate; a thread that's really just an ad dressed up as a story is not.
- **Quote the tweet's substance briefly** (one line), don't just link. The reader is checking this on their phone over coffee.
- **When dropping a plausible candidate, record why in the candidate audit.** Useful reason codes: `low_substance`, `marketing`, `promoted`, `already_digested`, `stale_time_sensitive`, `duplicate_topic`, `lower_score_than_cluster`, `telegram_budget`, `no_status_url`.
- **Long-form X Articles are NOT forced into a tweet section.** They normally go in their own `📰 Long-form articles` section with title + author + 2-3 sentence summary. Article triage also applies the promoted/marketing filter above; skip sponsored articles.

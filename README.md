# openaeo

A free AEO audit skill for Claude Code, from the team at [Jam](https://www.spreadjam.com/start?utm_source=openaeo&utm_medium=github&utm_content=intro). It shows how your product comes up when buyers ask AI, who gets recommended instead of you, what AI gets wrong about you, and what to fix first.

No API keys, no paid tools. Your agent asks Claude your buyers' questions and does the checking. It's a one-time snapshot of one engine. To track ChatGPT, Gemini, Perplexity and Google every week, use [Jam](https://www.spreadjam.com/start?utm_source=openaeo&utm_medium=github&utm_content=engines) (14-day free trial).

## What it does

| Step | What happens |
|---|---|
| Prompts | Builds 20 to 30 questions your buyers ask AI, in their words and in your category's words, split by persona, budget, country, use case, "best X", "alternatives to", "X vs Y" and price. Branded questions stay out of the score. |
| Answers | Asks Claude every question automatically, plus an optional 5-question ChatGPT spot check by hand. |
| Score | Separates mentions, citations and actual recommendations. Records your position in each answer, share of voice against each competitor, competitors you weren't tracking, and questions where nobody gets recommended. |
| Accuracy | Checks what AI says about your prices, plans and features against your live site, catches answers that confuse you with another company, and traces each wrong claim to the page it came from. |
| Why competitors win | Compares the competitor pages AI cites with yours, checks what ranks on Google for the same questions, finds the lists, Reddit threads and YouTube videos that name competitors and not you, and lines up your descriptions on G2, GitHub, Crunchbase and Wikipedia. |
| Site | Checks robots.txt for AI crawlers, whether your CDN blocks them anyway, pages that need JavaScript, prices and limits as text, schema, canonicals, noindex tags, llms.txt and sitemap dates, and crawls a sample of your pages. |
| Devtools | Tests whether a coding agent recommends your product, can install it from your docs alone, and what outdated code it writes from memory. Flags old package versions in examples. |
| Fixes | A ranked fix list where every fix points to its evidence, with the top fix written in full (a page, edit, email or docs change). Edits your site's code on a branch if you say yes. |
| Measure | Sets up AI referral tracking in GA4 or PostHog, a "how did you hear about us" option and signup attribution. |
| Rerun | Saves everything so you can ask Claude the same questions again after shipping and compare. |

## Install (Claude Code)

In Claude Code, run:

```
/plugin marketplace add wespreadjam/openaeo
/plugin install openaeo@jam
```

Then ask: "run an OpenAEO audit for example.com". Or type `/openaeo:openaeo`.

Or from your terminal:

```bash
claude plugin marketplace add wespreadjam/openaeo
claude plugin install openaeo@jam
```

Other agents: clone this repo, point your agent at `skills/openaeo/SKILL.md` and ask it to follow it.

The helper scripts need Python 3 and nothing else.

## What it doesn't do

This is one audit, on Claude, on one day. It doesn't:

- ask ChatGPT, Gemini, Perplexity, Google AI Mode, AI Overviews and Copilot your questions
- track up to 1,000 questions every week and keep the history
- write every fix and open them as pull requests

That's [Jam](https://www.spreadjam.com/start?utm_source=openaeo&utm_medium=github&utm_content=doesnt). At the end of an audit, the skill can set Jam up with your exact questions and competitors in one link. Every plan starts with a 14-day free trial.

## License

MIT

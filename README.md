# AEO check kit: is a business named in ChatGPT and Google's AI answers?

A free, plain kit for checking whether a business is recommended by AI tools (ChatGPT, Gemini, Google AI Overviews and AI Mode), and for re-checking it on fixed dates after you change something. It's the same structure Anseo uses for its AI First Look, minus our client data.

## What's in it
- `checklist.md`: the 6-part check and the fixes that usually come first.
- `questions-template.csv`: buyer-question patterns by type, with examples for local and professional-service businesses.
- `ledger-template.csv`: one row per question, tool and run, so results stay comparable over time.

## How to use it
1. Copy `questions-template.csv` and write 10 to 15 questions in the customer's own words. Mix questions that name the business with ones that don't.
2. Freeze the wording. Changing it later means you're measuring something else.
3. Ask each question in each tool (logged out, or in a temporary chat) and log every answer in the ledger: named or not, who was named instead, wrong facts, cited sites.
4. Ask more than once. AI answers change between runs, so report "named in X of Y runs, on this date", never one screenshot.
5. Make your fixes, then re-check the same questions on Day 10 and Day 30. Keep a few control questions you didn't work on.

## Data
`data/agency-websites-ai-search-2026.csv`: aggregate AI-readiness figures for 18,374 small agency websites (robots.txt rules for AI crawlers, structured data, who sells AI search). Write-up: https://anseo.cc/agency-websites-ai-search-study. Free single-site check: https://anseo.cc/ai-crawler-checker

**Worked example.** Anseo runs this kit on its own company in public, with every dated result: https://anseo.cc/anseo-ai-search-test

## Honest limits
Nobody controls which businesses an AI tool names. This kit measures; it can't promise a result.

## Licence
CC BY 4.0. Use it, change it, sell work built on it. Credit "Anseo (anseo.cc)" if you share the kit itself.

Made by [Anseo](https://anseo.cc), white-label AI search for marketing agencies.

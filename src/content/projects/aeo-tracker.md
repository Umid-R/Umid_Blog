---
title: 'AEO Tracker: AI Visibility Monitor'
summary: 'Asks ChatGPT, Gemini and Claude the same questions every day and measures which brands they recommend, how often, in what order and in what tone.'
repo: 'https://github.com/Umid-R/aeo-tracker-AI-visibility-tracker-'
demo: 'https://aeo-tracker-ai-visibility-tracker-d.vercel.app/'
demoLabel: 'Live dashboard'
role: 'Solo: idea, data pipeline, database, brand matching, metrics, dashboard, tests, CI'
duration: 'Running daily since Nov 27, 2026'
stack: ['Python', 'PostgreSQL', 'Supabase', 'GitHub Actions', 'JavaScript', 'Vercel']
---

![Dashboard overview](/projects/aeo-tracker/overview.png)

## The problem

More and more people ask ChatGPT, Gemini or Claude what to buy instead of searching Google. That raises a question every brand now has to answer: **when someone asks an AI about our category, does it name us?** This is what **AEO (Answer Engine Optimization)** is about, and you can't improve something you don't measure.

AI answers are also not stable. The same question can name a brand today and leave it out tomorrow, and different AIs can disagree completely. So a single check is not enough; it has to be measured every day, with numbers that can be trusted.

## What it does

Every day the tracker asks **3 AI models** (Gemini, GPT and Claude) the same **20 questions**, in English and Korean. It stores every answer, finds which brands each answer names, and shows the results on a public dashboard. The live example tracks **coffee chains in Korea**, but the category is set in two config files, so it works for any market.

What it measures:

- **Visibility:** the share of answers that name a brand.
- **Average order:** where a brand appears among the brands named (named first = 1).
- **Consistency:** 10 questions are asked 3 times a day. If a brand appears in all 3 answers, the AI recommends it reliably, not by luck.
- **Sentiment:** whether each answer recommends, just lists or criticizes the brand.
- **English vs Korean:** the same AI can favor different brands in each language.
- **Per question:** which questions ("cheapest", "best for studying") bring up which brand.

![How the AIs talk about each brand](/projects/aeo-tracker/sentiment.png)

## Architecture

A scheduled **GitHub Actions** job runs four Python steps, all writing to one **Supabase PostgreSQL** database:

1. **Collect:** sends every question to every model through its API. The three models run in parallel.
2. **Extract:** finds brand names in each answer using a list of every spelling (English and Korean) and keeps the order they appear in.
3. **Sentiment:** a cheap model labels the tone of each brand mention, several answers per request.
4. **Export:** computes the metrics into JSON. The job commits it, and **Vercel** redeploys the dashboard (plain HTML, JavaScript and SVG, no framework).

![Ranking table](/projects/aeo-tracker/ranking.png)

## Problems I hit and how I solved them

**1. The free Gemini tier failed all the time.** Daily quotas, per-minute limits, "model overloaded" errors and requests that hang. I built a fallback chain: try Gemini 3.8, then 3.7, then 3.6, then the next API key. Overload errors are not retried on the spot (that only burns quota); those questions wait until the end of the run. If two questions in a row fail on every option, the provider is treated as down and the rest is left for the next run.

**2. A run hung for 30 minutes on the first call.** The API call had no timeout. Every call now has one, and the log prints line by line so a stuck step is visible.

**3. Runs got killed before saving.** Models ran one after another, so a slow Gemini day used up the job's time limit and Claude got nothing. Running the models in parallel fixed it, and a **data health** card on the dashboard now shows every gap instead of hiding it.

**4. Brand matching had to be accurate.** English names must match whole words, but Korean particles attach directly to the name (스타벅스는, 스타벅스에서), so Korean needs substring matching. That caused false matches like 카페24시 ("24-hour cafe") counting as the brand 카페24. I hand-labeled answers to measure it: **100% precision and 95.6% recall**.

**5. Can an AI judge sentiment?** I checked the AI sentiment labels against my own hand labels: they agree **89%** of the time, and the dashboard shows this number live.

**6. Averages that lie.** A weekly rate that averages daily percentages lets a short day (cut off by a quota) count as much as a full one. Weekly and monthly numbers are computed from answer counts instead.

![Data health](/projects/aeo-tracker/data-health.png)

## Results

- Running automatically every day since Nov 27, 2026: **900+ answers** analyzed, **33 brands** found.
- Findings the data shows: Gemini is much more critical than GPT and Claude, and the AIs disagree strongly on some brands (Ediya: 76% visibility in Claude vs 21% in GPT).
- **40 automated tests** (brand matching, the metric math, the fallback chain with fake APIs) run on every push.
- Costs about **$1 a month**: Gemini on the free tier, GPT and Claude on their smallest models.

## Next steps

- A search-enabled mode that also records **which websites each AI cites**, the part of AEO a brand can act on.
- More AI models (Perplexity, Google AI Mode) and more questions per day.

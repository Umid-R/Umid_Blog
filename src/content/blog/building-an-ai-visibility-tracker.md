---
title: 'I built a tool that checks whether AI recommends your brand'
description: 'An AI visibility (AEO) tracker: it asks ChatGPT, Gemini and Claude the same questions every day and measures which brands they name, in what order and in what tone.'
date: 2026-12-15
tags: ['project', 'aeo', 'ai', 'data']
---

A lot of people don't Google "best laptop under $1000" anymore. They ask ChatGPT. And the answer isn't ten blue links, it's a short list of names. If your brand isn't on that list, you basically don't exist for that person.

There's a name for working on this: **AEO, Answer Engine Optimization**. It's like SEO, but for AI answers. And like with SEO, the first step is measuring. You can't improve something you can't see.

So I built a tool that measures it.

## What it does

Every day it asks three AI models (**Gemini, GPT and Claude**) the same set of questions, stores every answer, and works out which brands each answer names. Then it shows everything on a [live dashboard](https://aeo-tracker-ai-visibility-tracker-d.vercel.app/).

It works for any market. You write the questions and the list of brands to look for in two config files, and the dashboard takes its words ("bank", "app", "chain") from the config too. To test it with real data, I picked one example market: **coffee chains in Korea**, with 20 questions in English and Korean, like *"Which cafe chain in Korea is the cheapest?"* or *"공부하기 좋은 카페 프랜차이즈 알려줘"*.

![Dashboard overview](/projects/aeo-tracker/overview.png)

For each brand it measures:

- **Visibility:** how often it's named at all
- **Order:** named first, or fifth?
- **Consistency:** some questions are asked 3 times a day. Does the brand show up every time, or only sometimes?
- **Sentiment:** is the AI recommending it, just listing it, or criticizing it?

## Things I didn't expect

**The AIs disagree a lot.** In the coffee example, one chain shows up in 76% of Claude's answers but only 21% of GPT's. Same questions, same day. So "how visible am I in AI?" has no single answer. It depends on which AI you ask.

**Gemini is much harsher than the others.** For the same brands, GPT and Claude mostly recommend them, while Gemini criticizes some of them in around 40% of its mentions.

![How each AI talks about each brand](/projects/aeo-tracker/sentiment.png)

**Language changes the answer.** The same model can favor different brands in English and in Korean. One brand showed up in about half of the English answers but only 10% of the Korean ones.

## What broke along the way

Honestly, most of the work wasn't the AI part. It was making it run every day without breaking.

- **The free Gemini tier fails all the time:** quotas, "model overloaded" errors, and requests that just hang. I ended up building a fallback chain: try the newest Gemini version, then an older one, then another one, then another API key. And if everything fails twice in a row, stop and try again in the next run instead of wasting the quota.
- **One request hung for 30 minutes** because I never set a timeout. Lesson learned: every network call gets a timeout.
- **Korean broke my brand matching.** In English I can match whole words, but in Korean the particles stick to the name (스타벅스는, 스타벅스에서), so I have to match inside words. Then "카페24시" (just "24-hour cafe") started counting as the brand "카페24". I fixed it and added a test so it can't come back.
- **Can I trust an AI to judge sentiment?** I labeled answers by hand and compared. They agree 89% of the time, and the dashboard shows that number, so nobody has to just trust me.

![Data health: answers collected per AI per day](/projects/aeo-tracker/data-health.png)

That last grid is one of my favorite parts. Instead of hiding the days when Gemini failed, the dashboard shows them. If the data has gaps, you should be able to see them.

## The stack

Python for the pipeline, **PostgreSQL on Supabase** for storage, **GitHub Actions** to run it every day, and a plain HTML/JavaScript dashboard on **Vercel**. 40 automated tests run on every push. The whole thing costs about **$1 a month**.

## What's next

Right now it uses the plain APIs, without web search. The real ChatGPT and Gemini apps often search the web and cite sources, and *which websites an AI cites* is the part a brand can actually act on. That's the next thing I want to add.

The code is on [GitHub](https://github.com/Umid-R/aeo-tracker-AI-visibility-tracker-), and the [project page](/projects/aeo-tracker/) has more of the technical details.

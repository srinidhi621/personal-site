+++
title = "Weekly Links: 11 December 2026"
date = 2026-12-11T12:00:00+05:30
draft = false
summary = "Anthropic tests repeated checks, Google and Cohere release new models, and QuickBooks adds ledger updates in Claude."
tags = ["links"]
+++

## At a glance

Anthropic measured what it costs to make Claude repeat a check. Google released an image model that lets you edit one object at a time. In the US, QuickBooks now lets Claude propose changes to the books for someone to review before saving.

## Top Stories

### What should a coding agent check?
[Lance Martin on agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) · [Freehand](https://arxiv.org/abs/2612.02442) · [Martin Fowler’s December 5 Fragments](https://martinfowler.com/fragments/2026-12-05.html)

Anthropic asked Claude to look up the same order again after a refund or escalation. Across 44 support tickets, the extra check raised the average cost per ticket by about 23%. Claude did no better on the test.

In Freehand, which AINews covered, the agent gets a command line and notes it can edit. It can see how much of its budget is left. It scored 5.1 points higher on average across 11 comparisons with frontier models. With the less capable models tested, the tools supplied by the model makers did better.

Fowler covers a different problem. Two changes can each look right in review and still encode different rules for the same business process. He links to a demo by Matt Pocock, who talks through what the business terms mean with a coding agent before writing code. I’d try dropping the instruction to check every step before dropping a test for a specific business rule.

### New image, speech and text models

- [Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) lets you select an object and edit it without starting over. As AINews noted, the API and Flow can produce SVG files with text you can edit. The artwork in the file may still be a flat image.
- [Gemini Transcribe 1 and Transcribe Live 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) are available through Google’s API for recordings and live audio. You can supply up to 1,000 words or phrases you want the model to recognise, such as names it tends to get wrong.
- [Cohere Transcribe 2 and Nano](https://cohere.com/blog/transcribe-2) are available to download under Apache 2.0. [Simon Willison tried a smaller version of Nano](https://simonwillison.net/2026/Dec/7/transcribe-2/) that runs in the browser. It transcribes short chunks of audio as you speak.
- [Muse Ember 1.1](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1) is a small hosted model from Meta. The list price is $0.07 per million input tokens and $0.35 per million output tokens. If you compare it with a larger model, count the retries when you work out the cost of a job.

### AI tools for office work
[Claude Duet](https://claude.com/resources/articles/claude-duet-waitlist-lifted) · [Gemini at Work](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent) · [QuickBooks in Claude](https://claude.com/resources/articles/intuit-quickbooks-in-claude)

Anthropic removed the Duet waitlist for eligible plans in more than 150 countries. Duet has its own computer in the cloud, so it can keep working after you close your laptop. You can take over its browser and hand it back. Google is adding its agent to Workspace. Administrators can opt in to Claude models. Google said OpenAI models would follow in preview the next week.

The QuickBooks plugin is available in the US. You can ask Claude to categorise transactions and review the proposed changes before it saves them. QuickBooks keeps a record that links each change to the conversation. If someone questions a transaction later, there’s a record of what Claude proposed and what someone approved. The plugin is for small businesses and their accountants.

## Miscellaneous Links

- [How Web Time Travel Helps Post-Train Models in Forecasting](https://lspace.beehiiv.com/p/time-travel). Richard MacManus looks at tools that let an agent search archived pages as of a particular date. That keeps later pages out of a backtest, though it doesn’t remove anything the model already learned. In a [200-question test](https://thinkingmachines.ai/news/training-a-scalable-forecasting-agent/), Mantic says its tuned Inkling 2 Small roughly matched Fable 5.2 Medium at one-fifteenth the cost per forecast.
- [Pi adds Radius memberships](https://github.com/earendil-works/pi/releases/tag/v1.9.1). Radius is an optional paid service for running models in Pi. Separately, [Google AI Ultra includes a quota shared across eligible third-party coding tools](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/) through January 9. Pi is one of them. Check [Google’s data terms](https://aistudio.google.com/docs/google-ai-plan-in-other-apps#data-handling) before using it with private code.
- [Software factories should have a low output volume](https://www.seangoedecke.com/software-factories-should-have-a-low-output-volume/). Sean Goedecke argues that a team can run a lot of experiments and still ship a small change that someone can read in review. He makes exceptions for work such as migrations. TLDR also picked up this one.
- [Claude can keep working while a tool runs](https://claude.com/changelog/async-tools-keep-claude-working). If a file import takes a while, your app can tell Claude the import has started and send the result later. Your app still has to run the import and handle failures.
- [Grafana’s Gavel-1](https://grafana.com/blog/introducing-gavel-1/). Grafana released 2B and 5B models you can run to score agent conversations. I’d compare their scores with a few conversations your own reviewers have already graded.
- [A review catches a missing input](https://github.com/jerrylin96/rewinding-the-extremes/pull/7). A weather research script could produce results for one model instead of two and still tell the caller it had succeeded. The change made the script fail if the input was missing and added tests for that case. It’s one example from Jerry Lin’s [git-signoff preprint](https://arxiv.org/abs/2612.13894).
- [A squirrel census on Bluesky](https://simonwillison.net/2026/Dec/9/dbshare-town/). Simon Willison shared the Central Park squirrel census as a SQLite file on the servers that also host Bluesky data. You can query it in your browser. The [census records](https://github.com/mine-cetinkaya-rundel/nycsquirrels18#example) include 3,023 sightings. Three were marked as moans.
- [Exa’s billboard](https://x.com/itsss_chidu/status/2129167113432809553). Exa is 10¹⁸ and a googol is 10¹⁰⁰. The billboard puts them the wrong way round to make a point about search quality. Chidu said he had to Google it.

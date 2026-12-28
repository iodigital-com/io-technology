---
title: "Faster and better with AI? It's not that simple."
date: '2026-12-28'
tags: ['ai', 'developer-experience']
images: ['/articles/faster-and-better-with-ai/hero.jpg']
summary: 'Does AI make us better at delivering software, or only faster at writing code? I looked at what the research says about speed, quality and what actually reaches the user.'
authors: ['dave-bitter']
theme: 'blue'
---

I keep having the same conversation. Someone asks whether we are really shipping more, faster and better with AI, or just writing more code. Everyone has an opinion and hardly anyone brings numbers.

My hunch was that AI has made us faster and probably better too, but that you'd see a lot more of it at the keyboard than at the finish line. So I went and looked at what the research says at the time of writing (December 2026). The part about speed held up. The "better" part turned out to be harder.

## Yes, we write code much faster

The largest study I found follows more than 500,000 GitHub developers ([Demirer, Musolff and Yang, NBER working paper 35275](https://www.nber.org/papers/w35275)). Autocomplete raised weekly commits by about 30%. With interactive agents on top of that the total went to about 180%, and with autonomous agents to about 240%.

It also keeps growing as the models improve. The gain for Claude Code users rose sharply once Opus 4.5 arrived, and the authors mainly credit the better models for that, more than developers getting better at using them ([full paper](https://www.mertdemirer.com/Papers/Demirer_Writing_vs_shipping_code.pdf)).

You might remember the METR trial from 2025, where experienced developers were 19% slower with AI. The follow-up from February 2026 points the other way: tasks took 18% less time for returning developers and 4% less for new ones. Neither result is statistically significant, and METR itself calls the data very weak evidence on the size of the speed-up ([METR](https://metr.org/blog/2026-02-24-uplift-update/)).

So I'm confident that we write code faster. By how much, nobody can tell you yet.

## Yes, more ships

In that same GitHub study, releases went up by 30%. Across the four software marketplaces the authors looked at, the number of new apps per month has roughly doubled since early 2025.

Inside companies it's less certain. [Chen and Stratton at Harvard](https://fion.ac/jellyfish.pdf) followed 655 software firms. Twelve months after adopting agents, resolved issues were up 13.7% and epics up 18.0%, but neither is statistically significant. The real effect could be close to zero or quite a bit larger.

Then there are the success stories. A team at Marsh rebuilt its process around coding agents and went live about twelve months ahead of its original plan, with a team roughly half the size ([experience report](https://arxiv.org/html/2612.15607)). This is one team writing about itself without a control group, though. Your mileage will vary.

## And better?

This is where my hunch ran into trouble.

Chen and Stratton find no significant change in bug reports. That sounds like good news, until you see that the estimate is too imprecise to rule out a moderate rise. They also see reviewers leaving more comments and taking longer, and read that as a possible sign of declining code quality. [DORA's 2025 research](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf) links AI adoption to higher throughput and to higher instability, so more goes out and more of it needs fixing afterwards. My colleague Jake Ortega described what that looks like in [How I Use Agents Without Losing Ownership of My Code](/articles/using-agents-without-losing-ownership): the feature looks done on Friday, and then you spend Monday and Tuesday cleaning up.

Vendor data looks friendlier. In [Jellyfish's data](https://jellyfish.co/ai-engineering-trends/), the median company went from 16.7 bugs per 100 merged pull requests in October 2025 to 12.2 in November 2026. Of course, that ratio also drops if you simply merge more or smaller pull requests. [CircleCI](https://circleci.com/landing-pages/assets/2026-q4-state-of-software-delivery-report.pdf) saw the success rate on main branches hit a five-year low of 70.8% in September 2025, then recover to 79.8% by October 2026.

I can't conclude from this that we got better. I can't conclude that we got worse either.

## So why isn't it simple?

Because the gain shrinks on its way to the user. With the latest agents, commits rose 240%, projects 80% and releases 30%.

Some of that is people trying things, and I think that's great. With interactive agents, developers add seven times as many lines but delete twelve times as many, and they open far more branches. Trying something has become cheap, so we try more and throw more away.

At some point, though, somebody has to decide what goes through. Think of a toll plaza. Faster cars just get you to the queue sooner. You can open more booths, but you also want to get each car through quicker and decide which cars need to stop at all.

The clearest booth is review. After agents arrive, the time from submitting a change to merging it rises by 56.1%. Only about 63% of the extra pull requests get merged, against 86% before ([Chen and Stratton](https://fion.ac/jellyfish.pdf)). My colleague Mohamed Elmedany ran into the same thing in his own work and wrote about it in [What AI Secretly Changed About My Engineering](/articles/what-ai-secretly-changed-about-my-engineering). And if you do make it through, there's no guarantee that anyone is waiting on the other side. There are far more new apps, but total usage of new apps didn't go up. The authors can't say whether that's down to quality or to people not finding them.

What I find most interesting is how much teams differ. In [CircleCI's data](https://circleci.com/landing-pages/assets/2026-q4-state-of-software-delivery-report.pdf), main-branch activity for the median team rose 2% between September 2025 and October 2026. For the top 5% it rose 35%. That isn't purely an AI effect, but some teams clearly get a lot more through than others.

## AI across the development lifecycle

At iO we look further than the editor, at everything from pre-sales to operations. One person working faster in isolation is nice for that person. I think the real value comes when the entire lifecycle is connected.

That starts with what you see as the work. Code is the "what". The value sits in the "how" and the "why": understanding the problem, designing something coherent, deciding what quality looks like and noticing when a result is wrong. The more of the "what" AI produces, the more we need people who are good at the rest.

It also means getting your quality systems in order before you hand over more. If requirements are unclear, tests are thin or documentation is stale, AI just gives you more output with the same problems. As agents take over more steps, reviewing every line stops being realistic. You have to check outcomes, specs and tests, which only works if those specs and tests exist and are any good.

And you don't have to go all the way. Our maturity model runs from conversational AI to orchestrated agents, but it isn't a race to the last level. For each workflow you pick what fits, based on its value, its risk and how well you can govern it.

The Marsh team ended up in a similar place. They found that verification was their bottleneck, so they made constraints machine-checkable and scaled review to risk. They changed too much at once to credit any single practice, and they say so themselves. For me, the interesting part is that they redesigned the whole process.

## So where do you start?

I'd start with measuring the right thing. Commits and pull requests went up in both main studies, and that told us little about what reached users. Lead time, released work and change failure rate tell you more. If pull request volume and review time turn out to grow together, you have probably found your toll booth.

Fix that before you buy faster cars. It's not the most exciting work: better tests, clearer specs and giving your agents the right context, so a reviewer doesn't have to work everything out from the code. For that last one, [Avoid Config Slop](/articles/avoid-config-slop) by my colleague Zakaria Taissate is worth a read.

## Before you quote these numbers

The two main studies are working papers and haven't been peer-reviewed. Jellyfish, which sells engineering analytics, supplied the data for the Harvard one. Commits, issues, epics and releases are all proxies, and none of them tells you whether a user is better off. The GitHub study looks at public, open-source work, so the 240% may not describe your team. The authors themselves point out that effects inside companies are considerably smaller.

I also have to be honest about something I wrote earlier this year. In [Coding Is Being Commoditized. Engineering Is Not.](/articles/coding-is-being-commoditized-engineering-is-not) I said the bottleneck is now framing the right problem, among other things. My colleague Fiko Ceylan makes a similar case in [Code Was Never the Bottleneck](/articles/i-wired-ai-directly-into-my-workflow-turns-out-code-was-never-the-bottleneck), pointing at requirements and legacy systems. I still believe it, but I found no direct evidence for it. What the data does show is review.

And all of this might look different in six months. The authors of the GitHub study say the gap between code and shipped software may narrow, if tools start to take over more of the later stages.

## Are we faster and better?

We're faster, although you'll see far less of it at the finish line than at the keyboard. Whether we're better, I honestly can't tell you. My bet is on the teams that rebuild the rest of the lifecycle to keep up.

But the next time someone starts that conversation, we'll at least have some numbers to bring. Just bring the caveats too.

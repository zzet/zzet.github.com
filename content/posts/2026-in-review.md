---
title: "2026 in review: Where did the extra hour go?"
layout: "page"
date: 2026-12-30
description: "In 2026 we got faster at answering questions that used to take days. I keep thinking about what we did with the time we got back."
tags: ["year in review", "software engineering", "AI", "open source", "Gortex"]
---

Say it's Monday morning. We're looking at a chart of cancellations and someone asks, “If I booked in March and cancelled in April, which month do I show up in?”

I used to hate how easily a question like that could follow me into Thursday. Overall, I memorize that pretty well, however, when the scope of work and responsibility grows, it became easier to miss some details.

The answer might take five minutes once I'd found the person who built the dashboard, the person who knew the data warehouse and, with a bit of luck, the person who remembered why we'd agreed to count it that way.

This year I could ask an AI assistant to trace the number back through the SQL and check the calculation myself. Say the answer is March. Now I can go to the colleague who remembers the decision and ask, “Does March still make sense?” Or even better, to challenge the decision and came with the concrete proposal and facts behind it. Better yet, we can put both charts side by side. One shows how many of March's bookings eventually fell through. The other shows how many cancellations we dealt with in April. We might want both.

Prototypes now is not a problem at all and now I can often send one around with the meeting notes. And somewhere along the way I stopped writing prompts to analyse the transcript and rewrite the notes. Rich collection of skills turned into agentic flows where I delegate routine to machines. The summaries, fact checks, and other routine artefacts got good enough that I just check them and hit send.

I'd say most of us moved faster this year. I felt it most on the days we could finish a conversation while everyone still remembered how it started.

## The review queue

There's a particular kind of optimism you feel when you leave a coding agent running tests, make a new branch and start working on something else. You've just found an extra hour in the day.

Then both tasks finish and you have two diffs to review.

What I hadn't counted on was how much I'd miss those few minutes while the tests ran.

Halfway through the first review, the other agent asks a perfectly reasonable question. To answer it, I have to put the first problem down, remember why we chose a particular approach for the second one and check an assumption in the code. By the time I get back to the first diff, I'm reading the same function for the third time.

That's where I felt the extra cognitive load this year. I could finish work at my usual time and still feel completely drained. I'd found a way to fill every little pause in the day with another decision.

By September, more than 40% of pull requests on GitHub started with an agent's first draft. In March that figure was 17%. [GitHub's 2026 Octoverse report](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)

I wonder what happens to the new hire when we hand all the small bugs to an agent. Some of my best lessons came from watching an experienced engineer spend half an hour pursuing a perfectly reasonable explanation, then spot the one detail that proved it wrong. A tidy pull request gives very little of that away.

As an engineering manager, I worry about how easily a particularly productive week can become the pace we expect from people every week. A chart of merged pull requests can look fantastic while the same two engineers spend every afternoon trying to clear the review queue.

So please be careful with that extra hour. I know how easy it is to spend the whole day in fight mode, treating every notification as something that needs an answer right now. Keep that up long enough and you're risking [burnout](https://www.who.int/standards/classifications/frequently-asked-questions/burn-out-an-occupational-phenomenon).

One thing I want to do more often in 2027, especially when I'm the one asking for work, is to say which things can wait. Sometimes that includes the second diff. With the small if (which is important) - if it can't be automated and requieres human's attention and involvement.

## The third comment on Stack Overflow

One thing I missed this year was the detour through Stack Overflow. I'd find the accepted answer, scroll down a bit and discover, three comments in, that it broke on Windows.

[Stack Overflow asked nearly 17,000 people](https://survey.stackoverflow.co/2026/community/data) how AI had changed their use of the site. Of those, 64% said they visited less often for simple questions and 27% said they contributed less.

I can paste an error into a private chat and ask as many follow-up questions as I like. But when I finally figure out the Windows problem, where does the next person find my comment?

I got to answer that one myself this year.

In April I started [Gortex](https://zzet.org/gortex/from-gitnexus-to-gortex/) after getting tired of explaining the same handful of repositories to an AI assistant. By the time we'd followed a request from the frontend through a couple of services, I was already deciding which files to drop from the conversation to make room for the next one.

I wanted a map of the code that lived on my machine and stayed up to date as I worked. That meant watching files for changes. Months later, our Windows tests kept crashing, and I traced it to a watcher problem.

I sent [a fix to fsnotify](https://github.com/fsnotify/fsnotify/pull/782), the Go library we use to watch files. There was my third comment.

By then I knew what it felt like to be on the receiving end, too. In January, curl had [ended its bug bounty](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/) in part because of the time maintainers spent investigating low-quality AI-generated reports. It can take an evening to rule out a problem someone described in minutes. I've come to appreciate the generosity of a person who sends a small example I can run.

Peter Bednarčík gave me a particularly good one. Gortex said a C# field had zero uses. You could see the code reading it. Peter found that we'd already stored the read in the database, then filtered it out when someone asked for it. His test has a field written once and read once. The answer should be two. If we ever get that wrong again, the test will tell us. [Peter's fix](https://github.com/zzet/gortex/commit/35331b0034c7a5d3745c977822f8bd3b0186705d)

### From my side project to ours

I [moved Gortex to Apache 2.0](https://github.com/zzet/gortex/commit/28bafa7f8d7f8dd3545cd00357682ab9a0e03265) in May. On December 30 we shipped [v0.64.16](https://github.com/zzet/gortex/releases/tag/v0.64.16), with [3,107 stars and 451 forks](https://github.com/zzet/gortex) on GitHub. Today [21 coding agents](https://github.com/zzet/gortex#what-your-agent-can-do) can use the same local map to trace calls across repositories, see what a change might affect and find the tests to run.

In April I was wondering if anyone else would find it useful. By December there were people who knew parts of Gortex better than I did. I want to thank a few of them here.

**[Tien Dung Dao](https://github.com/tiendungdev)**, you helped people discover Gortex when hardly anyone knew it existed. You were learning as you went and kept coming back with patches of your own. Thanks to you, an agent that gets 100 search results can [tell when there might be more](https://github.com/zzet/gortex/pull/751).

**[Vitalii Pedchenko](https://github.com/vitaliyslion)**, you've been here since the early days and now maintain the Pi integration. Thank you for taking care of details like [making sure the tools are ready](https://github.com/zzet/gortex/commit/c32491efadef64bd625c6c4ea39d01019fe67a3b) the very first time someone asks Pi a question.

**[Peter Bednarčík](https://github.com/pbednarcik)**, I could fill another post with your contributions. What I'd really like you to know is how much I enjoy our conversations. It's a pleasure to work with you, and I'm rooting for you to reach the goals you've set yourself.

**[Peter Chanthamynavong](https://github.com/peterkc)**, I love how ready you are to challenge an idea we've all settled on, and how calmly you put your own ideas to the test. Your database experiments paid off. In [one SQLite case](https://github.com/zzet/gortex/commit/9bf33ba202f2fed3c9410ce2fcbf30faecedae6a), refreshing the same set of relationships took 0.6 seconds instead of 42.

**[protereus](https://github.com/protereus)**, you came along early and caught Gortex calling perfectly good Python code dead. Anyone who's ever written `len(items)` has quietly called `__len__`. Thank you for [teaching Gortex about that](https://github.com/zzet/gortex/pull/601).

**[timkjr](https://github.com/timkjr)**, you were one of the first to look out for those of us with too many branches open at once. When Gortex couldn't tell which copy of a file you meant, you made it [stop before editing the wrong one](https://github.com/zzet/gortex/pull/816). I particularly appreciate that on days when both tasks finish at once.

**[Dmitry Molotkov](https://github.com/aldarund)**, a huge thank you for the sheer amount of work you've put in, from [making edits faster](https://github.com/zzet/gortex/pull/2072) to figuring out how [a change to Cargo.toml](https://github.com/zzet/gortex/commit/a8c08965a110177d45a4673860892843bbfa5722) could leave us pointing to the wrong Rust function. I'm very happy to have you with us.

**[Kane Nguyen](https://github.com/KaneNguyen03)**, thank you for thinking of the second person on the team to install Gortex. With [`gortex init --team`](https://github.com/zzet/gortex/pull/2510), teammates can share the Claude Code plugin settings through the repository.

To [everyone who contributed](https://github.com/zzet/gortex/graphs/contributors), and to everyone who reported a bug, fixed the instructions or came back after a release to say “that worked”, thank you. That last message is a particularly nice one to get.

And one special thank you I can't miss - [Pavel Popov](https://github.com/velppa) for dozens of long conversations, brainstorming and enormous challenges.

## Happy New Year

I'm glad that Monday's question can get an answer on Monday. It leaves more time for the part I enjoy most, sitting down with someone who sees the problem differently. Some of my favourite conversations this year were with people I met because I put a project on GitHub.

I wish you and the people you love good health, peace and plenty of time together in 2027. I hope you get to start that project you've been thinking about and find good people to share it with.

Take care of yourselves and each other. And once in a while, when you find an extra hour in the day, I hope you get to catch the earlier train home.

p.s. Let AI "take your job" so you can spend more time with family and focus on the real problems, not routine.

Happy New Year!

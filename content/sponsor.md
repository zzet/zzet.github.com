---
title: "Support my work on Gortex"
description: "Help Andrey Kumanyaev maintain Gortex, review community contributions, and write about code intelligence."
showDate: false
showEdit: false
showReadingTime: false
showAuthor: false
showPagination: false
showComments: false
sharingLinks: false
---

In 2014 I wrote a tool to [search code and commits across Git repositories](https://github.com/zzet/elasticsearch-git/commit/e1748e4618b95bfb76073c727d3fef1026c3427d). Twelve years later I was back at the same problem, with a more specific question. If I change this endpoint, which services do I need to update?

That question led me to build [Gortex](https://gortex.dev/). It keeps a map of your code on your machine so you and your coding agent can follow a call from one repository into another.

**[Sponsor me on GitHub](https://github.com/sponsors/zzet?metadata_campaign=blog_sponsor_en)**

## What your support makes possible

A contributor once asked why Gortex reported zero uses of a C# field when you could see the code reading it. We’d already recorded the read. We were filtering it out when someone asked for it. [Peter’s fix](https://github.com/zzet/gortex/commit/35331b0034c7a5d3745c977822f8bd3b0186705d) came with a tiny test that checks for one write and one read.

That’s the kind of work your sponsorship gives me time for. I reproduce reports, review patches, test them on other projects, and [write about what we learn]({{< relref "/gortex" >}}).

If Gortex helped you track down a bug, a one-time contribution is a welcome thank-you. If your team uses it every day, monthly sponsorship helps me plan time for maintenance.

You can also help by [sharing a small example of a bug](https://github.com/zzet/gortex/issues/new/choose) or [contributing a fix](https://github.com/zzet/gortex/blob/main/CONTRIBUTING.md). Thank you for taking the time.

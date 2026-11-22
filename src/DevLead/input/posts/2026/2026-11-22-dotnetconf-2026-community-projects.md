---
title: Community projects at .NET Conf 2026, my favorites
tags:
    - .NET
    - OSS
    - Conference
    - Cake
    - Opinion
author: devlead
description: A roundup of community-led .NET Foundation projects spotted at .NET Conf 2026, with takeaways from the talks I've watched on demand
published: 2026-11-22
image: https://cdn.devlead.se//clipimg-vscode/2026/11/22/dfc8e84a-8fc0-43d4-b597-4a0dca207c5c.png?sv=2025-07-05&spr=https&st=2026-11-22T12%3A25%3A04Z&se=2037-11-23T12%3A25%3A00Z&sr=b&sp=r&sig=7%2B6WoQ8EmvaGn9iYNA8UllwXjN41OO5A46Y3Rnwhx%2FY%3D
---

I was one of the presenters at .NET Conf 2026, and if I'm honest, most of my attention went to my own session, [Taking Cake 7 to Eleven: Pipelines as Code with C# and .NET 11](https://www.youtube.com/watch?v=uszy8DGurcs). The week was busy, as I was also part of shipping [Cake 7](https://cakebuild.net/blog/2026/11/cake-v7.0.0-released) with day one support for .NET 11. Now that every session is available on YouTube on demand, I've been catching up on the ones I missed. There was no dedicated .NET Foundation state of the union this year, but the impact of community-led projects was impossible to miss. They turned up in demos, in code samples and in the talks themselves.

Here are the ones that stuck with me, starting with two favorites and then a quick roundup of the rest.

## Build a .NET TUI in 30 Minutes

[Isaac Levin's](https://www.youtube.com/watch?v=BQk3T1Ljrk4) talk from Community Day 1 is the one I'd point anyone to first if they want to build something in the terminal. Isaac walks through terminal user interfaces (TUIs) in .NET, and [Spectre.Console](https://spectreconsole.net/) is the library he uses throughout. Prompts, tables, colors, spinners and progress bars all come from it, and the difference from plain `Console.WriteLine` is night and day once you've seen it live.

What I liked most was the part about testing. Isaac shows how to mock the Spectre.Console abstractions so the UI code can be tested without a real terminal, and then separates the concerns into layers so the prompting and rendering don't leak into the rest of the application. It's a practical talk, built live, and it does exactly what the title promises.

## C# File-based apps turned up to 11!

[Damian Edwards'](https://www.youtube.com/watch?v=Yvn7liNioto) Day 2 session was a live coding tour of file-based apps, starting with the basics from .NET 10 and moving on to what landed in .NET 11. No slides, just code, which I always appreciate.

The part that made me smile was when Damian opened a `cake.cs` file. I'm one of the lead maintainers of Cake, so seeing it on a .NET Conf stage was nice recognition. It was great to see community projects like Cake, Humanizer and Spectre.Console getting airtime across the sessions, not just in their own talks.

## The rest of the roundup

Beyond the two favorites, a handful of community projects showed up across the sessions.

- **Rx.NET**: [Ian Griffiths](https://www.youtube.com/watch?v=OJl-hgGrQg8) talked about where Async Rx.NET is today and what's planned next. It's part of the .NET Foundation Rx.NET project, and it's a good reminder that Rx is still very much alive.
- **Oqtane and DNN**: [Shaun Walker](https://www.youtube.com/watch?v=PURTGbu6q_Y) introduced BlazorKit, which is built on Oqtane, a Blazor application framework. He also gave a bit of history on DNN, which he started back in 2003 and which is still widely used today.
- **Verify and FsCheck**: [Davide Bellone's](https://www.youtube.com/watch?v=Yd_fI485naI) talk on unit tests not being enough covers snapshot tests with Verify and property-based tests with FsCheck, all on top of xUnit. If you've ever stared at a large expected object in a test, this one is worth your time.
- **Orchard Core**: [Zoltán Lehóczky's](https://www.youtube.com/watch?v=Xclc_0sYZ5A) session on end-to-end testing uses an Orchard Core site as the demo app, combining xUnit, Selenium, accessibility checks with axe and security scanning with ZAP.
- **NUnit**: [Jeffrey Palermo](https://www.youtube.com/watch?v=k_DUJR6Zhrc) mentioned that he still uses NUnit, in this case for architecture tests that check patterns rather than behavior.
- **Polly**: [Marc Gravell's](https://www.youtube.com/watch?v=bEaK4JIGuTc) SE.Redis talk compares retries inside the library with retries you'd normally add using Polly. His argument is that the library has more context about what's going on, so it can retry when it's safe rather than just failing.

## Other favorites from .NET Conf

A few more sessions that stuck with me, beyond the community ones mentioned.

* **[What's new in C#](https://youtu.be/ls0rNrJsnkY)**: Union types and `closed` classes for exhaustive pattern matching, plus labeled `break`/`continue` and `with` args in collection expressions.
* **[Moving `dotnet` Ahead (of Time)!](https://youtu.be/d_2bTXnJQqQ)**: Core CLI commands running as Native AOT for snappier execution, plus deduplicated SDK downloads.
* **[More Processes, More Problems: how to speed up your builds with Multithreaded MSBuild](https://youtu.be/9WDTK828qtg)**: In-process worker threads (`-mt`) drastically speeding up cold and incremental builds.

## Closing thoughts

What I took away is that community projects are part of the core of the .NET ecosystem. Most are maintained by volunteers, often with little thanks, so it was great to see them show up in the demos, the testing talks, and the tools people use every day, even when the session itself was about something else. Watching the sessions on demand is the best way to see that for yourself, and the full [.NET Conf 2026 playlist](https://www.youtube.com/playlist?list=PLJL9Ln_f6sGM) is there whenever you have time.

A big thank you to all the maintainers of .NET community projects. The hours spent on issues, pull requests, documentation, and releases mostly go unseen, yet they are what keep these projects alive for the rest of us. Thank you for your service.

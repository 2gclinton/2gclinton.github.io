---
layout: post
title: "I Made My Own Browser"
date: 2026-12-23 15:50:00 +0000
categories: 
---
![The Spectra logo, an S made of four color bands](/assets/2026-12-23-spectra-logo.png){: width="160" height="160"}

I have a new web browser. It's called Spectra, it runs on my Mac, and for right now it has exactly one user.

I made it because the browser I was using is going away. [Arc's last day was December 22](https://techcrunch.com/2026/10/22/arc-browser-sunsets-december-22-as-the-browser-company-doubles-down-on-dia/). Arc changed how I organize my work: particularly the spaces feature, which kept different Google accounts separate. I think I have four different Google accounts, sometimes more, sometimes less depending on the projects I'm working on. If you have ever juggled Google accounts, it's a big pain, and in Chrome it is cumbersome to move between them. Arc did this so beautifully and I basically lived in that app for two years. I had a lot of habits built into it. Then the company that created it decided to let Arc die and move on to a new project.

This has happened to me enough times now. I've found tools I love, I arrange habits around them, and then the rug-pull.

## Thank you, Cra

Spectra exists because of [Cra](https://github.com/crabrowser/cra), a free, open-source browser that Victor Kildahl and a group of volunteer contributors built to replace Arc. ("Cra" is "Arc" in reverse. I didn't get that at first.) It is remarkable work. They rebuilt the things people loved about Arc and gave the code away under a license that lets anyone take it and make something else. So I did. Thank you to everyone on that team.

![The Cra browser, with its sidebar on the left](/assets/2026-12-23-cra-banner.jpg)
*Cra, the browser Spectra started from (screenshot from the Cra project)*

Cra is very much alive, and if you miss Arc you should go and download it. My reasons for going my own way are about me, and the state of tech right now, and what I think is emerging from all the uncertainty and chaos. More on that belief in a moment. But put very simply, I used Claude to help me fork the Cra project, and now I'm forging my own path with my own browser. It will take extra effort to keep it secure and up to date, but I'm learning a ton about browsers and security along the way, so the effort is worth spending.

## What I'm building into it

I'm now adding features that make sense for me.

1. **Running docs for meetings.** My calendar is full of recurring meetings, and I keep one running Google Doc for each. Opening the right one is probably the thing I repeat by hand more than anything else. In Spectra, I link the doc to the meeting once. After that, one keyboard shortcut opens the right doc for whatever meeting is happening now or coming up next.
2. **Send to Running Doc.** When I'm reading something I want to bring to a meeting, I can send it to the running doc without breaking off to go and find the doc first.
3. **Right account for Google files.** I have several Google accounts, for school, for projects, and for home. Links to files love to open in the wrong one and tell me I need access. Spectra will remember which account each file belongs to.
4. **A Drive folder in the sidebar.** I pick a folder in Google Drive, and its files show up next to my tabs and stay up to date as the folder changes.

No company would put my list at the top of its roadmap, and it shouldn't. These are my meetings and my habits. But I no longer have to wait for a company to agree with me, I just build what I want to help me achieve my own goals.

## Making your own interface

This project matters to me mostly as yet another step toward something I've been talking about for a long time now.

In 2024 I wrote that [AI is a UI problem](https://gclinton.com/speculation/2024/09/02/AI-UI-problem.html), that the big changes would come from how we interact with these models more than from how smart they get. This past March I wrote that [you can make whatever tool you need](https://gclinton.com/ai/code/operations/2026/03/30/you-can-make-whatever-tool-you-need.html). Put those two ideas together and you get to where I think we're headed: people will create their own interfaces and their own experiences, for their entire digital life.

Think about how much of your day happens inside screens that somebody else designed for somebody else. The way you read the news, do research, keep up with friends, plan a project, learn a language, play a game. We adapt ourselves to those designs so completely that we forget they were choices. Also, all that software has an impact on us -- it requires us to form habits, it requires training, it requires us to *adapt to it*. Most of this happens unseen and unfelt.

I want to make those choices and shape those digital environments for myself, and I think everyone should have this as an option, at least. A researcher builds a reading space that works the way she thinks. A student builds a study tool around the thing that confuses him. A family makes its own private place to share photos, with no feed and no ads. A group of friends makes the game they wish existed. (My son and I did [that one](https://www.playvoidspark.com) already. And we continue to build new games -- I'm currently tinkering with [a super-powered battle chess game](https://bonkmate.com).)

![The Voidspark title screen](/assets/2026-12-23-voidspark-banner.jpg)

I've been doing this in pieces: a little tool for writing blog posts, [a monsoon warning app](https://gclinton.com/2026/12/05/i-built-a-monsoon-early-warning-app-for-our-school-in-about-an-hour.html) for school closure decisions, apps that feed me the right info at the right time. A browser feels different because so much of my work and learning passes through it. Changing the browser changes the room I work in.

![District risk map around Chennai in the monsoon app](/assets/2026-12-23-monsoon-banner.jpg)
*The district risk map in my monsoon app*

It's early, and it isn't easy enough yet. I had to be comfortable with code and with things breaking, and most people shouldn't have to be. But the distance between "I wish it worked like this" and "it works like this" is getting shorter every month. I'd like our students to grow up expecting to cross it.

Spectra is a small step, built for one person. I think a lot of people are going to take their own steps in the coming year.

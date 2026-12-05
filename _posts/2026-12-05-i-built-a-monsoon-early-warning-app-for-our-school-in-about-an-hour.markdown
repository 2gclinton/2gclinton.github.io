---
layout: post
title: "I built a monsoon early-warning app for our school in about an hour"
date: 2026-12-05 01:00:00 -0400
categories: 
---
Every year from October to December, the northeast monsoon decides a good part of our school calendar in Chennai. The hard part is the timing. District Collectors usually announce school holidays late in the evening or very early in the morning, and by then our families, staff and bus drivers are already asking what we are doing. A closure the next morning can also land on an exam day, a field trip or a parent event.

The information I need to make a good call exists. The problem is that it is scattered across a dozen places: IMD warnings, the Tamil Nadu Weatherman's posts, Tamil TV channels, English and Tamil news sites, and forecast maps like Windy and Ventusky. Much of the fastest news is in Tamil. Checking all of it at 5:30 am, every day of the monsoon, is not a good use of anyone's attention.

So I built TN Weather Watch, a small app on my iPhone home screen that watches all of these sources for me and tells me when something matters for our campus.

![01-today.png](/assets/01-today.png)
*The Today screen on a quiet Saturday in December*

**What it does**

Every 15 minutes the app collects the latest forecasts, official alerts and news for all 38 districts of Tamil Nadu. It then gives each of the four districts our community lives in (Chennai, Chengalpattu, Kancheepuram and Tiruvallur) a closure risk score for today, tomorrow and the next school day.

The score combines two things:

1. Rules I can explain: forecast rainfall, how confident the forecast models are, IMD alert colour, cyclones nearby, and whether a holiday has already been reported.
2. An AI analyst (Claude) that reads all the news and alerts, translates the Tamil headlines, sorts rumours from official orders, and writes me a short briefing in plain English.

Here is the real briefing from this morning, 5 December:

![02-briefing.png](/assets/02-briefing.png)
*The AI analyst's briefing for 5 December*

It correctly noticed that the rain is in the south, that Ramanathapuram closed schools yesterday, and that this weekend is not a concern for us in Chennai.

**When the weather turns**

On a quiet day the app stays quiet. When a system builds in the Bay of Bengal, the Today screen changes. Official alerts and holiday announcements move to the top, and the closure dials climb. The screenshot below is a simulated storm scenario I used for testing, so you can see what the app looks like on a bad day.

![03-storm.png](/assets/03-storm.png)
*A simulated heavy-rain day, with a holiday already declared*

I can also compare what four different global forecast models expect at our campus. When ECMWF, GFS, ICON and GEM all agree on heavy rain, I take it seriously. When one model is an outlier, I wait.

![04-models.png](/assets/04-models.png)
*Four forecast models compared day by day*

**The translated news feed**

The feed pulls English and Tamil news and Tamil TV updates into one list. Each item is tagged (heavy rain, closure possible, holiday declared) with the date it refers to and the districts it mentions. Tamil headlines get a one-line English summary underneath.

![05-feed.png](/assets/05-feed.png)
*Real news from 4 and 5 December, tagged and translated*

**The map**

The map shows a circle for each district, sized by forecast rain and coloured by risk, with live rain radar on top. One tap switches to Windy, and there are quick links to Ventusky and IMD.

![07-map.png](/assets/07-map.png)
*District risk map with live radar*

**Alerts I control**

The app sends push notifications to my phone. I choose which districts to watch, how serious something has to be before it wakes me, quiet hours, and a morning and evening digest. If I connect our school calendar, it also warns me when a heavy-rain day lands on an exam or event.

![06-alerts.png](/assets/06-alerts.png)
*Notification timing settings*

**Where the data comes from**

* Forecasts: Open-Meteo, for every district plus our campus, including the ECMWF, GFS, ICON and GEM models and a 51-member ECMWF ensemble that gives a real probability of heavy rain (64.5 mm or more, IMD's own threshold).
* Official warnings: IMD alerts as published through the National Disaster Management Authority's Sachet system.
* Cyclones: the Global Disaster Alert and Coordination System (GDACS).
* News: English and Tamil news searches, plus Sun News, Puthiya Thalaimurai and Polimer on YouTube.
* Tamil Nadu Weatherman: his X and Facebook posts can be added as a feed, and there are direct links in the app.
* Radar and maps: RainViewer radar, Windy and Ventusky.
* Our school calendar: any calendar link from Google Calendar or Outlook.

The AI reads faster than I can, in two languages, and points me at what changed. Whether to close the school remains our decision.

**What it cost**

This took me about an hour of my time, and the AI usage cost a few cents in credits. I described what I wanted to Claude, answered a few questions about my accounts and priorities, and asked for changes when something did not look right on my phone. Claude wrote the code, set up the database and hosting, and fixed the problems we found along the way.

A few years ago, an app like this would have needed a developer and a budget. For me it took an hour, a clear description of the problem, and accounts I already had. If you want to learn how to do this easily and safely, join the Lab.
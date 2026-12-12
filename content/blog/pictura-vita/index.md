---
title: "My Favorite Hobby Project Should Never Be on the Internet"
date: 2026-12-12
description: "The story of Pictura Vita, a personal timeline generator I built, took offline and rebuilt to run only on my own machine."
image: cover.jpg
imageAlt: "A person pointing at a glowing timeline of life events: a car, a graduation cap, a briefcase, a plane and a house"
---

As a software engineer, I've built a lot of hobby projects over the years. Some of them are live and publicly available. My favorite one only runs on my own machine. This is the story of Pictura Vita, a personal timeline generator.

## Speeding tickets and spreadsheets

In my 20s I got more speeding tickets than I care to admit.

Every time I shopped for car insurance, I got the same questions: how many tickets in the past five years, and how many in the past two? Back then my favorite software tool was Excel. So I put the dates in a spreadsheet and wrote a formula to work out how long ago each one was. After that, I didn't have to remember dates or do math when I filled out an insurance application.

It was a handy little reference, so I added to it. First came jobs, schools and places I'd lived. It turns out that start dates, end dates and "how long ago" questions show up on all kinds of applications. Then I added even more: vehicles, memberships, vacations, even friends.

Excel was clearly the wrong tool for this. At the time I was what I'd call a "limited-stack" developer. I was pretty good with ASP.NET and SQL Server and not much else (I'm better now, I swear!). Then I had an idea: I could turn this into an application anyone could use. Building it would sharpen my skills, and it might even be my ticket to bigger things. (I was a little naive about making money from hobby projects.)

I made a mockup (in Excel, of course) and showed it to friends and family. They all liked the idea, and they were all kind enough not to tell me I'd never make any money from it.

![The original mockup, built in Excel](excel-mockup.png)

## Pictura Vita goes live

I didn't have much free time back then, and I knew nothing about running software in production. I was used to writing code, running it locally, and then "throwing it over the wall" to operations. Hosting my own web server and database sounded hard and expensive, so I put it off for a while.

The turning point was a one-day Microsoft seminar. The presenter, to whom I'm still grateful, was handing out memberships to a startup program that came with generous monthly Azure credits for three years. I showed him my mockup spreadsheet. He liked the idea and invited me into the program.

With free hosting sorted, I had an ASP.NET MVC web application with a SQL Server backend running in Azure within a few months. I'd been calling it *BioGraphX*, but that domain was already taken, so it launched as *Pictura Vita*, "picture of life," a nod to *curriculum vitae*, "course of life."

I learned enough AngularJS to build a frontend that worked surprisingly well. At its heart was an expensive function that drew the timeline by working out the pixel width of every event, category and label through sheer brute force. The JavaScript wasn't pretty, but the timelines looked great.

I bought picturavita.com (it's no longer active, so don't bother looking). I added my own timeline (behind a login, of course) and some sample timelines of famous people for demos, and then... nothing happened. As I said, I had no idea how to make money from it or promote it, and I can't say I tried very hard at either.

That's okay. Building it, hosting it and being responsible for everything in between was worth it on its own. Pictura Vita made me learn at least a little about operations, even though nothing was at stake for me if the site went down.

## Why it came down

Three years later the Azure program ended. I'd have liked to keep the site running for my own use, but I wasn't willing to pay for it. I could still run it locally, so I took the public site down. It has stayed down, and I have no plans to bring it back, at least not in that form.

Since then I've realized something I should have seen much earlier: nobody should give this kind of data to a website like that. A complete personal timeline is **identity-verification-grade data**. Past addresses, former employers, vehicles you've owned, schools you attended, and the dates for all of it: those are exactly the questions a bank or credit card company asks to prove you are who you say you are.

Given that, I don't see any safe way to run this application online. Even if the app were designed to keep all data in the browser and never save it to a server, users would have no good reason to trust that it actually did.

## The rebuild

For my own use, though, I didn't want to go back to the spreadsheet. I kept running the old site locally until I switched to a MacBook and could no longer run .NET Framework or SQL Server. (Yes, I could have dug out an old Windows machine, but that's too much hassle for an app I want to use often.)

I had ideas about rebuilding it in a modern JavaScript framework, or maybe in Blazor. I worked on that here and there but never got far.

Then, of course, LLMs came along and got really good at writing code. I gave Claude my original source code, and it moved the app to modern .NET with a React + Vite frontend. It also helped me clear the entire backlog. Every feature I'd wanted to add to the original and never got to, Claude could now build quickly and easily.

Most importantly, the application is now designed for two things: running only on your own machine, and keeping your data easy to take elsewhere.

## Built to stay local, built to be portable

I've already explained why it has to run locally. This is a personal database that should never leave your machine. (You can still share a *view* of it.) With Docker Compose, anyone can have the API and frontend running in minutes: clone [the repo](https://github.com/OsborneSupremacy/pictura-vita) and run `docker compose up`.

The second goal is portability. I won't maintain this application forever, and better things will come along. So I want your data stored in a clear, readable format that an LLM could easily convert into something else. Each timeline is saved as JSON on your machine. Images and longer pieces of writing (which I call *narratives*) go in folders next to it, and the narratives are plain Markdown.

## What it actually does

![A sample timeline in Pictura Vita](timeline-overview.png)

You record *episodes*: anything with a date, and an end date if it has one. Jobs, homes, schools, cars, trips, relationships, illnesses and, yes, speeding tickets. Each episode belongs to one or more categories, and each category gets its own horizontal band across a shared time axis. Everything is drawn to scale, so a job you held for four years is exactly twice as wide as one you held for two.

That sounds simple, but drawing your life to scale tells a very different story from listing it. You find yourself saying things like:

> "I was at that job for most of my 20s and 30s!"
>
> "There was a lot of upheaval in those 18 months."
>
> "That was a good ten year stretch with no speeding tickets."

A few features I use all the time:

- **Time since and time until.** Click any episode to see exactly how long ago it was. This answers the speeding ticket question that started all of this.
- **Zoom.** Zoom in on any stretch of years, or on a single episode, to see what else was happening at the time.
- **Audience filter.** Mark each episode for yourself, for friends or for anyone. Then switch the view between *Everything*, *Friends* and *Public*, and export what's on screen as a static image. That image is what you share: the view, never the database behind it.
- **Narratives and photos.** Attach a longer write-up (a Markdown file) and pictures to any episode. Old social media posts make good narratives: they finally sit next to everything else that was going on when you wrote them.
- **Icons and colors** for each category, and a one-click export of everything to a single JSON file.

![An episode's details, including time since and duration](episode-detail.png)

![The narrative attached to an episode](narrative.png)

And because of what's in it, the app takes privacy seriously. It listens only on your own machine and makes no outbound network calls at all. It won't even fetch an image from a URL. When you upload a photo, it re-encodes the image, which strips the GPS coordinates your phone wrote into it.

I looked for an existing tool that does this before I rebuilt it, and I couldn't find one. If you know of one, I'd honestly like to hear about it.

## Try it

You don't have to type in your own life to see what it looks like. [The repo](https://github.com/OsborneSupremacy/pictura-vita) includes a sample timeline for a fictional person, Andrew Kessler, complete with narratives. All you need is Git and Docker:

```bash
git clone https://github.com/OsborneSupremacy/pictura-vita.git
cd pictura-vita
cp -R src/Pictura.Vita.Data/test/timelines/* data/
PICTURA_VITA_TIMELINES_DIR=./data docker compose up --build
```

Then open http://127.0.0.1:5173. When you're ready to start your own timeline, [the README](https://github.com/OsborneSupremacy/pictura-vita#readme) explains how to point the app at a folder outside the repo, which is where your real data belongs.

## Why I keep coming back to it

I think it's a really neat application. You may be surprised by how your life looks when it's all laid out on one screen. I open it a few times a year to add what's happened since last time. Usually I spot some small UX problem and ask Claude to fix it.

It was never going to be my ticket to the next big thing, and I'm fine with that. I'm fine with it being an app that only I will ever use. I still think it's the best software idea I've ever had, and I'll keep maintaining and improving it until something comes along that makes it obsolete. If that day comes, I'll move my data into the shiny new thing — *if* I can trust it to keep everything local!
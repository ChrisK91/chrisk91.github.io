---
summary: Time for some fresh paint. This website has had this *nice* layout for over three years, so it's time for a bit of a refresh. I dive into the history of this site and share my thought about AI assistance.
comments: false
date: 2026-12-21
toc: true
tags:
- personal, programming
title: Websites and vibes
image: /images/web_history/2018.png
imagealt: A screenshot of the website in 2018
imagecaption: In 2018 there was little color
---

## History

Nowadays everyone can create a website. Set up a GitHub repository and you have a free one in just a few minutes. But this site here has been going for over 10 years. I always loved static site generators. They are easy to use and you can add content in just a few minutes. What a time to be alive!

{{<fig src="/images/web_history/2018.png">}}Back in 2018 there was little color. But there was already a distinctive blocky layout. Maybe inspired by Windows 8, who knows...{{</fig>}}

The first archivel in the [WayBackMachine](https://web.archive.org/web/20260000000000*/http://chrisk91.me/) is from early 2018, where this site already had some posts. The style has always been functional with a blocky structure and content. Back then, the line length was quite long, maybe a bit uncomfortable to read on desktop.

The old site was using Jekyll, and I even came up with some code for pagination. The time-spent-to-visitors ratio maybe wasn't all that good, but if you're running a blog yourself you might relate. With hobbies, it's not always about the return but more often about learning something and having fun.

{{<fig src="/images/web_history/2019.png">}}A year later, in 2019, there were a few signs of color!{{</fig>}}

## Content and visitors

The original projects were gaming related (a [small watchdog to restart a server](https://chrisk91.me/CWSRestart/index.html)). While beeing a hobby project, I got quite a few views and a bit of attention in a small niche of the internet. Later, a few posts about Anki garnered attention, providing some surface level understanding of CSS and HTML.

The list of posts grew, and so did the Jekyll template. I added Google analytics and webmaster tools, and was happy to see a few users from time to time. And even to this day, when your search for "Anki Hints", you usually find me in the top results. Quite a bit of traffic seems to stem from Anki hints.

If you care about privacy don't worry - Google analytics has since been removed.

## New styles and some color

{{<fig src="/images/web_history/2023.png">}}The greate coloring of 2023 brought a bold font. But the textmark stayed.{{</fig>}}

In 2023 [a large redesign](2023-03-06-Moving-to-Hugo.md) was due and the site finally gained some color. I wanted to keep the "blocky" layout but give it a bit of color. And I wanted to keep the textmark at the top. The move from Jekyll was in most parts painless. Later, Google analytics was removed for Umami, which according to them provides "GDPR compliant tracking". The content grew a bit more, now delving into Home Assistant.

## How to update a website with AI

I haven't really used AI much before. Of course I did try a bit of ChatGPT and CoPilot, but mainly in chat mode. But after spending a lot of tokens on a [travel video animator](2026-12-19-Maps-and-vibes.md), I wanted to see how a redesign of this website would work. And I have to say, it was more "work" than I thought.

I connected Claude to my repository, and asked it to create 3 designs. The should respect the nature of this blog with its functional design. The resulting layouts were indeed nice, but I think they strayed too far from the "original layout".

{{<fig wide="true" src="/images/web_history/montage.png">}}Claude came up with these three designs. They are nice, but the end result is quite different.{{</fig>}}

One issue I had was the missing wordmark at the top and the lack of "blocks". So I tried an "interview" approach.

> [!TIP] Prompting and interview
> To get a good result, I asked Claude to "interview" me, for a good design. It gave me a few questions and worked out what I like.
>
> In the future I will try that earlier, because the results were quite impressive!

Claude asked me what I liked, and worked out that I wanted the wordmark (I did indeed not specify it) and the "blocky" nature (which I did specify in earlier prompts). And it came up with a "Kardex" design. I was impressed!

So you most likely won't know what a "Kardex" is. In the medical world in Germany (well only in a few hospitals I've worked in) "Kardex" is the colloquial term for the medication chart, which usually holds a lot of other paper too. I loved it! To be honest, in the end it doesn't look much like a medication chart, but the general idea fits well: a folder that holds a lot of notes.

The general idea fits quite well with the weird collection of topics on this site. The other prompts weren't that difficult. Claude generated quite readable CSS and removed tailwind css. There were a few issues, for instance my infusion rate calculator became a "fragrance tool", but the general layout files and CSS was fine. With a few minor tweaks it was entirely usable!

This was a case, were I really felt, that AI can take away work. Claude suggested (to my surprise) to not use Google analytics or remotely embed fonts (however, I still do embed the inter font for the titles). The main work was done by Sonnet, I did however let Opus do a "final review".

> [!Tip] Which model?
> I had great success using Sonnet for most of the work. Checking for errors and inconsistencies is a visual task and can easily be done yourself.
>
> Before finishing however, I told Sonnet to "ask Opus for a detailed design and ux review" which found a few inconsistencies

The result might not be "mind blowing" or win the next design award. The new site features "plain" CSS, at a level I think I could have done myself. Since I know CSS, HTML and Hugo quite well now, I don't really think that AI took something away from me. I had fun working through the layouts. Next task is my personal, photography related website. Let's see what Claude and I can "cook up".
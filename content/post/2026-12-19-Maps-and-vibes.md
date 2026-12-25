---
title: Maps and vibes
comments: true
date: 2026-12-19
outline: true
image: /images/maps/road-trip.webp
imagealt: A route animated on a map of Portugal
imagecaption: A short animated trip in Portugal
tags:
- Programming
summary: I've always wanted a quick way to show routes on maps. So I succumbed to vibe coding...
---

I really like to take videos while on vacation. To be honest, they do pile up on my PC, but from time to time I really do edit them together. They remind me of watching VHS tapes as a kid.

For the sake of "storytelling", I really like to show maps where the route is animated. I used to do that in quite a convoluted way using DaVinci resolve. First I exported a map from OpenStreetMap, then I used the drawing tools to draw a line which was animated.

{{< fig src="/images/maps/road-trip.webp" >}}A short animated trip in Portugal{{< /fig >}}

The problem is, that this takes a huge amount of time and is quite fragile. I've always thought, that there must be an easier way. I do know how to code, so I've thought that a "small"(tm) program must be able to achive that...

So I thought: why not ask Copilot if that is possible? And so began my vibe coding journey.

And if you are just here for a link - go to https://chrisk91.me/CopilotMapCreator or read the [short overview of the app](/map-route-animator/).

## How it began

So it all started with a few colleagues. They know nothing about code, but whipped up some nice looking and functional apps for easy use. So while I had the idea of coding a map app outlined above, it always felt a bit out of scope for a small side project. But still, what if it was possible? So I gave it a go - and in the end it worked (somehow).

The first stuff was done by CoPilot. I asked it to come up with a plan for a single-page-application that exports an MP4 from a route on an OpenStreetMap. And after a few more prompt it did just that. It produced huge amounts of unreadable code - but it worked - and burned through my few tokens. So after a few days I had this huge SPA, unmaintainable by a human.

It had a lot of bugs - weird camera movements, routing errors, layout inconsistencies, but somehow it worked. And then the feature creep came...

## More features

So how about a tilting camera? A globe? Multiple markers on the map? I switched to Claude and told it to rewrite the app in typescript hoping it would be maintainable by me. It should be a small app after all, right?

{{< video src="/images/maps/alpine-race.mp4" />}}

After a few prompts the ideas came in... What if I could import photos with gps-tags? What about auto routing for rail? GPX-import? Camera movements? And prompts were flying, Claude was working and the code was growing.

And after all I was impressed. After a few hours I had what I wanted. Quick mp4 export of map animations. And while I am impressed I felt a bit cheated. In the end it wasn't an app *I* created. I did ask it a few prompts, gave it some bugs and pleaded to not spend hours in playwright tests. But the digging in documentation, working with API quirks and learning about something new was something that was missing.

## Is there something to take away?

I'm not sure... I feel a bit cheated that I didn't get to dive into something new. But on the other hand, I'm not sure if I even had enough time to come up with such an app. With a quick search there are a lot of similar websites now. They all look vibe coded - every website has some pricing, and the ones I did take a look at all used open source software or OpenStreetMap data. To me, it feels wrong to take money for this use case. The main "work" is the maps data.

So what did I notice

- Claude loves to write tests and spends a lot of time in them. My current "prompt" is to take them into real unit tests
- It is helpful to ask for mockups (html-mockups or screenshots)
- Claude could discuss the plan with itself, which often came up with good working implementation details
- Claude is not succint, it loves to spell out whole sentences

Apart from that it just works. If you want to have some animations yourself go to https://chrisk91.me/CopilotMapCreator and enjoy yourself.

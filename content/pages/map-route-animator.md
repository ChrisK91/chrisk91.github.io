---
title: Map Route Animator – animate routes on a map and export MP4
layout: landing
url: /map-route-animator/
date: 2026-12-25
description: A free browser app for animated route maps. Add stops, a GPX track or holiday photos and export the trip as an MP4 video. Works on phones too.
image: /images/maps/road-trip.webp
imagealt: A route animated on a map of Portugal
app_url: https://chrisk91.me/CopilotMapCreator/
post_url: /post/2026-12-19-Maps-and-vibes/
repo_url: https://github.com/ChrisK91/CopilotMapCreator
tagline: Add a few stops, a GPX track or your holiday photos and get an animated map of the route as an MP4 for your video editor.
keywords: animated route map, map animation, GPX to video, route animation, travel map animation, animated map mp4, trip map video, route animator
faq:
- q: What is Map Route Animator?
  a: A free web app that animates a route on a map and exports it as an MP4 video. I use it for my holiday videos.
- q: Can I turn a GPX file into a video?
  a: Yes. Import the GPX track, the app draws it on the map, and you export the animation as an MP4.
- q: Does it cost anything, or add a watermark?
  a: No. It is free, needs no account and does not add a watermark. The map credits are shown in the video unless you switch them off for videos you keep to yourself.
- q: Does it work on a phone?
  a: Yes. You can edit and export on a phone. 720p export always works there, 4K might not.
---

I like to film my holidays, and a short animated map between two clips makes the story a lot easier to follow. Doing that by hand in DaVinci Resolve took ages and broke all the time. So I built a small web app that does it for me.

## What you do

1. Add places. Type a city, an address or a flight number like `LH400`, or right-click the map. If your holiday photos have GPS tags, they can build the route for you.
2. Pick how you travelled: road, bike, walking, train, flight, boat or your own GPX track. Roads and rails follow the real network.
3. Pick one of the twelve map styles. One of them uses satellite images.
4. Export an MP4 in 16:9, 9:16, 1:1 or 4:5, at up to 4K and 60 fps.

{{< fig wide="1" src="/images/maps/editor.jpg" alt="The editor with the route on the left, the map in the middle and the timeline below" >}}The editor: route on the left, map in the middle, timeline below.{{< /fig >}}

That is enough for a simple clip. If you want more control, the whole video sits on a timeline below the map. There you can stretch legs and pauses, add camera moves, zoom in when you arrive somewhere or tilt the map into 3D. Planes fly in an arc, on the globe as well, and you can let several markers race each other with a leaderboard.

## On your phone

The app also runs on a phone. The preview goes full screen and you tap things on the timeline to change them. Exporting in 720p always works there, 4K might not.

{{< fig src="/images/maps/phone.jpg" alt="The editor on a phone" >}}The same editor on a phone.{{< /fig >}}

## Free, and no account

Nothing gets uploaded. Your trip only lives in your browser, so save it as a file if you want to keep it. Your photos never leave your device. There is no account and no watermark.

The map data comes from [OpenStreetMap](https://www.openstreetmap.org/copyright) and is served by free community projects. They do most of the real work. If you make something nice with it, consider [donating to OpenStreetMap](https://supporting.openstreetmap.org/donate/).

## About the code

The app is vibe coded. Copilot and Claude wrote almost all of the code, I mostly steered and tested. It works for my own videos, but expect some rough edges. If something breaks, please [open an issue on GitHub](https://github.com/ChrisK91/CopilotMapCreator/issues). The long version of how it came about is in [Maps and vibes](/post/2026-12-19-Maps-and-vibes/).

---
title: MakeMKV Best Practices
description: It's seemingly simple to rip DVDs and Blu-rays with MakeMKV. However, I've found there are some obfuscations along the way that can cause frustrations. Collected here are some tips and tricks I've picked up along the way of digitizing movies and tv shows.
author: userjrd
categories: [Technology, Digital Ownership]
tags: [physical media, drm, piracy]
---

## Why buy tomorrow what you can stream today?
I first started ripping movies in 2023 after building an Unraid media server. At the time I desperately needed a project to get my mind off life and building and coding a server seemed like a great project. Unraid is a great server software if you want to add HDDs as you go. It also allows you to install and run virtual machines and plugins from a catalog. One of the first containers I installed was Jellyfin, a media server similar to Plex but free and open source--my favorite!

In order to physically rip Blu-rays I ordered an LG WH16NS60 to put in my desktop. I think at the time it was the fastest drive available for DVDs and Blu-rays offering 16x read speeds. LG has since stopped selling Blu-ray drives making them hard to find.[^fn1] As of right now the same drive is going on eBay for around $270 (nearly triple of MSRP). Between this and Sony’s announcement that physical game sales will cease by 2028, the state of physical media is looking bleak.[^fn2] All the more reason to buy a drive and own your own media while you can! 

The bright side of this is that there are so many good movies and shows that have already been created and are available on disc. eBay, Marketplace, or Goodwill are all great for finding cheap physical media that are just waiting for you to go find them! So on the off chance you decide to follow in my footsteps I wanted to record some tips and tricks I’ve found helpful. 

## Issue 1: Correct Drive Firmware

## Issue 2: Movies Scrambled or Episodes Out of Order

The first issue I ran into when ripping movies was tricky because I didn’t notice until they were already uploaded to my server. Certain movies would seem to be fine but then halfway through the movie I would notice that certain scenes would be out of order. 

- Now You See Me (about 900 different playlists)
- understanding `.m2ts` and `.mpls` file structures
- using VLC and ProcMon to find the correct playlists
- recording playlist number to file
  - Preferences < General < Expert mode (on)
  - Preferences < Advanced (`{NAME1}{-:CMNT1}{-:DT}{title:+DFLT}{_s:SN}{_t:N2}`)

## Issue 3: Movies Fail to Save
- Avatar Last Airbender
- run MakeMKV as admin
- or restart MakeMKV

## Bonus 1: Windows PowerTools Are Your Friend
- PowerRename makes naming TV episodes so much easier
  - re = `.*`
  - `S01E${start=2;increment=1;padding=2}`

 

## Sources
[^fn1]: [https://www.flatpanelshd.com/news.php?subaction=showfull&id=1733902062](https://www.flatpanelshd.com/news.php?subaction=showfull&id=1733902062)
[^fn2]: [https://blog.playstation.com/2026/07/01/physical-disc-production-ending-in-january-2028-for-new-games-releasing-on-playstation-consoles/](https://blog.playstation.com/2026/07/01/physical-disc-production-ending-in-january-2028-for-new-games-releasing-on-playstation-consoles/)

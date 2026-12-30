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

The first issue I ran into when ripping movies was tricky because I didn’t notice until they were already uploaded to my server. Certain movies would seem to be fine but then halfway through the movie I would notice that certain scenes would be out of order. The movie Now You See Me is a good example of this. When I load it in MakeMKV there are about 900 different tracks to choose from!

![Desktop View](/assets/img/posts/2026-12-29-makemkv-best-practices/makemkv-too-many-playlists.png)

I should talk briefly about Blu-ray file structure, although I know very little. Blu-rays include a modified Java runtime to handle all the menus and interactive portions of the disc. This is why MakeMKV uses Java in the first place. The raw data of the Blu-rays are stored in `.m2ts` files. As best I can tell the extension is derived from <ins>M</ins>PEG-<ins>2</ins> <ins>T</ins>ransport <ins>S</ins>tream and the files contain the different audio and video clips of a movie. The combination or order that different streams should be played are stored in `.mpls` <ins>M</ins>ovie <ins>Pl</ins>aylist<ins>s</ins>. These are the files we are intetested when ripping Blu-ray’s to get the clips of the movie in the correct order. [^fn3]

Typically the Java integration in MakeMKV tries to find the main feature in all the playlists. You can think of this as it going through the menu and guessing which menu item plays the movie. But sometimes it doesn’t get it right and so we need a way to tell it which menu item (corresponding to a playlist) is correct. 

To find the right playlist we use a combination of VLC to go to the Blu-ray menu and pick the right item and Process Monitor to record which playlist is being used. Once we have the right playlist we can go back to MakeMKV and select the right playlist.[^fn4] 

You want to make sure to setup filters for Process Monitor as there are thousands of processes happening at once. The key filters are:
- Process Name **contains** VLC
- Operation **is** CloseFile
- Path **ends with** .mpls

![Desktop View](/assets/img/posts/2026-12-29-makemkv-best-practices/procmon-filter.png)

With Process Monitor open and these filters in place, play the Blu-ray in VLC (File < Open and select the Blu-ray checkbox). You should see Process Monitor begin to populate with different playlists. The one you are interested in is after you start the movie. The results for Now You See Me is shown below. 

![Desktop View](/assets/img/posts/2026-12-29-makemkv-best-practices/procmon-playlist-results.png)

Now that I know I’m looking for Playlist 763, I can go back to MakeMKV and find that playlist. I actually had trouble doing this because it wasn’t next to Playlist 764. I’m not sure why but MakeMKV doesn’t always display the tracks in order of playlist. It does do this in the console thankfully and after checking I was able to see it placed playlist 763 as track 17. Done!

![Desktop View](/assets/img/posts/2026-12-29-makemkv-best-practices/makemkv-correct-playlist.png)

Adjacent to this issues, I’ve sometimes found TV shows to have episodes out of order. The latest offender was Psych. For some reason MakeMKV was choosing an order for the tracks which didn’t follow the playlist order. I’ve started saving the playlist to the file name of each file in MakeMKV to help sort episodes after ripping. 

To change the file name specification you need to turn expert mode on in Preferences < General. This reveals an Advanced tab with the string specification for the file name. I changed mine to `{NAME1}{-:CMNT1}{-:DT}{title:+DFLT}{_s:SN}{_t:N2}` so the playlist number is listed before the track number for easy sorting in File Explorer. 

## Issue 3: Movies Fail to Save
- Avatar Last Airbender
- run MakeMKV as admin
- or restart MakeMKV
- 

## Bonus 1: Windows PowerTools Are Your Friend
- PowerRename makes naming TV episodes so much easier
  - re = `.*`
  - `S01E${start=2;increment=1;padding=2}`

 

## Sources
[^fn1]: [News article about LG ceasing Blu-ray drive production](https://www.flatpanelshd.com/news.php?subaction=showfull&id=1733902062)
[^fn2]: [Sony announcement about ceasing physical disc production](https://blog.playstation.com/2026/07/01/physical-disc-production-ending-in-january-2028-for-new-games-releasing-on-playstation-consoles/)
[^fn3]: [Forum discussion on Blu-ray file structure](https://forum.doom9.org/showthread.php?t=141361)
[^fn4]: [Forum post about finding correct playlist](https://forum.makemkv.com/forum/viewtopic.php?p=99645#p99645)


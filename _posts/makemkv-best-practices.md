---
title: MakeMKV Best Practices
description: It's seemingly simple to rip DVDs and Blu-rays with MakeMKV. However, I've found there are some obfuscations along the way that can cause frustrations. Collected here are some tips and tricks I've picked up along the way of digitizing movies and tv shows.
author: userjrd
Date: 2027-01-01 17:02:00 +0800
categories: [Technology, Digital Ownership]
tags: [makemkv, physical media, drm, piracy]
---

## Why buy tomorrow what you can stream today?
I first started ripping movies in 2023 after building an Unraid media server. At the time I desperately needed a project to get my mind off life and building and coding a server seemed like a great project. Unraid is a great server software if you want to add HDDs as you go. It also allows you to install and run virtual machines and plugins from a catalog. One of the first containers I installed was Jellyfin, a media server similar to Plex but free and open source—my favorite!

In order to physically rip Blu-rays I ordered an LG WH16NS60 to put in my desktop. I think at the time it was the fastest drive available for DVDs and Blu-rays offering 16x read speeds. LG has since stopped selling Blu-ray drives making them hard to find.[^fn1] As of right now the same drive is going on eBay for around $270 (nearly triple of MSRP). Between this and Sony’s announcement that physical game sales will cease by 2028, the state of physical media is looking bleak.[^fn2] All the more reason to buy a drive and own your own media while you can! 

The bright side of this is that there are so many good movies and shows that have already been created and are available on disc. eBay, Marketplace, or Goodwill are all great for finding cheap physical media that are just waiting for you to go find them! The best software to burn movies that I’ve found is MakeMKV. As opposed to HandBrake which re-encodes your movies, MakeMKV leaves your files untouched in full quality. 

> MKV stands for Matroska Video and is a container format capable of holding video, audio, and subtitle tracks—in other words, it holds all the information on a movie disc. 
{: .prompt-info }

I’ve run into a surprising number of issues using MakeMKV to rip movies to my library. On the off chance you decide to follow in my footsteps I wanted to record some tips and tricks I’ve found helpful. 

## Issue 1: Movies Scrambled

The first issue I ran into when ripping movies was tricky because I didn’t notice until they were already uploaded to my server and I went to watch them. Certain movies would seem to be fine but then halfway through the movie I would notice that scenes would be out of order. The movie Now You See Me is a good example of this. When I load it in MakeMKV there are about 900 different tracks to choose from!

![Desktop View](/assets/img/posts/2027-01-01-makemkv-best-practices/makemkv-too-many-playlists.png){: width=“972” height=“589” }
_An example of playlist obfuscation, movies having too many playlists to discourage anyone trying to rip them. Lionsgate is notorious for using this anti-piracy technique._

I should talk briefly about Blu-ray file structure, although I am not an expert. 
- Menus and interactive portions of the a movie disc uses a modified Java runtime. This is why MakeMKV uses Java in the first place to try and find the right file for the main feature. 
- The content of the Blu-rays are stored in `.m2ts` files. As best I can tell the extension is derived from <ins>M</ins>PEG-<ins>2</ins> <ins>T</ins>ransport <ins>S</ins>tream and the files contain the different audio and video clips of a movie. 
- The combination or order that different streams should be played are stored in `.mpls` <ins>M</ins>ovie <ins>Pl</ins>aylist<ins>s</ins>. These are the files we are intetested when ripping Blu-ray’s to get the clips of the movie in the correct order. [^fn3]

Typically the Java integration in MakeMKV tries to find the main feature in all the playlists. You can think of this as it going through the menu and guessing which menu item plays the movie. But sometimes it doesn’t get it right and so we need a way to tell it which menu item (corresponding to a playlist) is correct. 

To find the right playlist ourself we use a combination of VLC to go to the Blu-ray menu and pick the right item and Process Monitor to record which playlist is being used. Once we have the right playlist we can go back to MakeMKV and select the right playlist.[^fn4] 

You want to make sure to setup filters for Process Monitor as there are thousands of processes happening at once. The key filters are:
- Process Name **contains** VLC
- Operation **is** CloseFile
- Path **contains** .mpls

![Desktop View](/assets/img/posts/2027-01-01-makemkv-best-practices/procmon-filter.png){: width=“972” height=“589” }
_Process Monitor filters to find movie playlists._

With Process Monitor open and these filters in place, play the Blu-ray in VLC (File < Open and select the Blu-ray checkbox). You should see Process Monitor begin to populate with different playlists. The one you are interested in is after you start the movie. The results for Now You See Me is shown below. 

![Desktop View](/assets/img/posts/2027-01-01-makemkv-best-practices/procmon-playlist-results.png){: width=“972” height=“589” }
_Process Monitor results after navigating through the movie menu and starting the main feature._

Now that I know I’m looking for Playlist 763, I can go back to MakeMKV and find that playlist. I actually had trouble doing this because it wasn’t next to Playlist 764. I’m not sure why but MakeMKV doesn’t always display the tracks in order of playlist. It does do this in the console thankfully and after checking I was able to see it placed playlist 763 as track 17. Done!

![Desktop View](/assets/img/posts/2027-01-01-makemkv-best-practices/makemkv-correct-playlist.png){: width=“972” height=“589” }
_The corresponding playlist in MakeMKV that should be saved._

## Issue 2: Episodes Out of Order

Adjacent to movies being scrambled, I’ve sometimes found TV shows to have episodes out of order. The latest offender was Psych. For some reason MakeMKV was choosing an order for the tracks which didn’t follow the playlist order (I have yet to find a show that puts episodes in anything besides sequential playlist order). 

I’ve started saving the playlist to the file name of each file in MakeMKV to help sort episodes after ripping. To change the file name specification you need to turn expert mode on in Preferences < General. This reveals an Advanced tab with the string specification for the file name. I changed mine to `{NAME1}{-:CMNT1}{-:DT}{title:+DFLT}{_s:SN}{_t:N2}` so the playlist number is listed before the track number for easy sorting in File Explorer. 

## Issue 3: Movies Fail to Save

This is a strange one. I was ripping Avatar: The Last Airbender and certain episodes were failing to save after it went through the entire processing. Unfortunately I wasn’t able to reproduce this error so I don’t have a screenshot of the error message. The solution for me ended up running MakeMKV as admin and the issues went away.[^fn5]

## Bonus 1: Window PowerRename Is Your Friend
PowerRename makes naming TV episodes so much easier for streaming software like Jellyfin. Simply put all your episodes in their folder and use PowerRename to
  - Search for: `.*`
  - Replace with: `S01E${start=1;increment=1;padding=2}`

This example assumes you’re on season 1 (`S01`) but you can change this as needed as well as the starting episode (`start=1`). 

## Final Thoughts
Hopefully these quick-fixes are helpful for you. If you go the route of ripping movies you’ll likely acquire your own set of problems! In the future I may get away from Windows and use MakeMKV on Linux. The last time I tried this I ran into tons of issues so we’ll see. Until next time!

## Sources
[^fn1]: [News article about LG ceasing Blu-ray drive production](https://www.flatpanelshd.com/news.php?subaction=showfull&id=1733902062)
[^fn2]: [Sony announcement about ceasing physical disc production](https://blog.playstation.com/2026/07/01/physical-disc-production-ending-in-january-2028-for-new-games-releasing-on-playstation-consoles/)
[^fn3]: [Forum post on Blu-ray file structure](https://forum.doom9.org/showthread.php?t=141361)
[^fn4]: [Forum post on finding correct playlist](https://forum.makemkv.com/forum/viewtopic.php?p=99645#p99645)
[^fn5]: [Forum post on titles failing to save](https://forum.makemkv.com/forum/viewtopic.php?t=16680)
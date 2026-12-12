---
title: "Claude Solved a 35-Year Mystery"
date: 2026-09-22
description: "Why the arcade version of Sega's Columns I remember had different music from every copy I could find, and how Claude tracked it down to a single switch on the US circuit board."
image: cover.webp
imageAlt: "Columns of glowing jewels falling between Greek pillars, surrounded by bongos, congas, tambourines, maracas, drumsticks and music notes"
---

In the summer of 1990, Sega's Columns showed up in arcades in North America. I played it at Sega's Time Out, an arcade in Southridge Mall in Greendale, Wisconsin. I distinctly remember the game having upbeat, fast-paced, percussion-driven background music that I really enjoyed. That music was one of the reasons I wanted the game at home.

## The music that wasn't there

A few months later the game was released for the Sega Genesis. I bought it as soon as I could (paper route money). I got home and started up the game, looking forward to that great music. Except, the music was different. It wasn't bad, but it was very different from the music I remembered, and I didn't enjoy it nearly as much.

I didn't think much of it at first. I assumed Sega had changed the music for the home version for some legal or technical reason.

Fast forward to retro arcade games being generally available for scholarly research via The Internet Archive. I temporarily checked out the arcade version of Columns (for academic purposes). Surely that would have the music I remembered. But nope, the music was identical to the Genesis version.

I was really starting to doubt my memory. Maybe the music I remembered was from a different game? Maybe it was next to Columns in the arcade I frequented. I couldn't totally convince myself of that theory, but I didn't know how else to explain it.

## A clue that made it worse

More time went by, and somehow I came across a track on YouTube called "Arabian Jewelry," filed under Columns II: The Voyage Through Time. That was it! That was the music I remembered from the first Columns.

That should have settled it, but it only deepened the mystery. Columns II was a 1990 arcade game that was released in Japan. It never came to arcades in the United States, so there was no way I'd heard it at Southridge Mall.

## Asking Claude

Recently, remembering this unsolved mystery, I decided to ask Claude. I laid out the whole story and admitted that "your memory is wrong" was a possible answer, just not a satisfying one.

Claude's first answer was that my memory was almost certainly right. It pointed to Sega's own soundtrack album for Columns and Columns II, which was released in Japan in 1991. In the Columns section, track 6 is "Arabian Jewelry (U.S.A. Version)." So Sega itself had documented that the American Columns had its own piece of music. I'd found it filed under Columns II only because the two games share a soundtrack album.

That explained what the song was, but not why I'd never heard it again. Then a YouTube comment on that very track gave me the next clue: the commenter said the song only plays on the US arcade version, and only if one of its switches is changed from the factory setting.

## One switch on one board

Arcade circuit boards have banks of small switches, called DIP switches, that operators use to set things like difficulty, the number of credits per coin, and whether the game plays sounds when nobody is playing.

I asked Claude about the comment, and it checked the source code of MAME, the open-source arcade emulator. MAME describes each version of each game it emulates, including what every DIP switch does. MAME knows of three versions of Columns: World, US and Japan. On the World and Japan versions, the third switch on the second bank does nothing. On the US version, it does this:

```c
PORT_DIPNAME( 0x04, 0x00, "Background Music" ) PORT_DIPLOCATION("SW2:3") /* listed in the manual, ON by default */
PORT_DIPSETTING(    0x04, "BGM #1" )
PORT_DIPSETTING(    0x00, "BGM #2" )
```

The US board had a switch that picked between two background tracks. The factory default was the "less good" music, the same music as every other version of the game.

Claude theorized that the operators of my childhood arcade had flipped that switch. It suggested that I try out the game (my legitimate licensed copy) on an arcade emulator, choose the US version specifically, and toggle the setting in question.

Sure enough, it was the music I remembered! 35-year-old mystery solved.

That also explains why I could never find the music on my own. The version I'd played in an emulator didn't have the switch at all, and even on a US cabinet you'd only hear the song if someone opened the machine and changed it. Most people who played Columns in America presumably never heard it.

## Same composer, different song

There's one more twist. On YouTube, "Arabian Jewelry" is credited to "Bo," and Bo is Tokuhiko Uwabo. He's the same Sega composer who wrote the Genesis music for Columns, so the song I loved and the one I was disappointed by came from the same person.

Uwabo joined Sega in 1985 and wrote or arranged music for a long list of Master System and Genesis games, including Alex Kidd in Miracle World, Phantasy Star, Phantasy Star II and Space Harrier II. He was later the sound director on Sonic the Hedgehog 3 and Sonic & Knuckles. He also wrote a sound driver that many Japanese third-party developers ended up using in their own games.

## What surprised me

I expected Claude either to tell me my memory was wrong or to offer a vague theory about regional versions. Instead, it found Sega's own soundtrack listing and read an emulator's source code to find the exact switch. Then it gave me a 30-second experiment to confirm it myself. I wouldn't have thought to look in either place.

BTW, here's the music I'm talking about, if you're interested:

{{< youtube id="nR8bXVH_9Q8" loading="lazy" title="Columns - 06 - Arabian Jewelry (U.S.A. Version)" >}}

*An expanded version of a post I [originally shared on LinkedIn](https://www.linkedin.com/posts/benosborne_claude-solved-a-35-year-mystery-1990-share-7508231789627371520-Sbdf/).*

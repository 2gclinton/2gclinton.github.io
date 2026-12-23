---
layout: post
title: "I Made a Chess Game While Waiting in Line"
date: 2026-12-23 16:14:46 +0000
categories: 
---
Airports are mostly lines. Check-in, security, passport control, boarding. I spent a lot of time in them this past weekend, and I came out with a chess game.

It’s called Bonkmate!, and you can play it right now at [bonkmate.com](https://bonkmate.com). It’s real chess, with all the rules, but every capture turns into a short pixel-art fight. The pieces become characters, Heroes on one side and Skeletons on the other, and somebody gets bonked. Then the winner takes the square and the game goes on. If you remember Battle Chess from the late 80s, you get the idea.

Each piece has four possible attacks, 48 in all. The Heroes have a cream pie and a giant boot. The Skeletons go bowling with a skull.

<style>
.attack-grid { display: grid; grid-template-columns: 330px 330px; justify-content: center; gap: 15px; margin-bottom: 15px; }
.attack-grid figure { margin: 0; text-align: center; }
.attack-grid img { display: block; width: 100%; image-rendering: pixelated; }
.attack-grid figcaption { margin-top: 4px; font-style: italic; }
@media (max-width: 760px) { .attack-grid { grid-template-columns: 220px; } }
</style>
<div class="attack-grid">
<figure><img src="/assets/2026-12-22-bonkmate-giant-boot.gif" alt="Animation: the Heroes' king calls down a giant boot on a Skeleton knight"><figcaption>Giant boot</figcaption></figure>
<figure><img src="/assets/2026-12-22-bonkmate-cream-pie.gif" alt="Animation: a Hero pawn throws a cream pie at a Skeleton rook"><figcaption>Cream pie</figcaption></figure>
<figure><img src="/assets/2026-12-22-bonkmate-skull-bowling.gif" alt="Animation: a Skeleton pawn bowls its own skull at a Hero knight"><figcaption>Skull bowling</figcaption></figure>
<figure><img src="/assets/2026-12-22-bonkmate-frog-curse.gif" alt="Animation: a Skeleton bishop turns the Heroes' king into a frog"><figcaption>Frog curse</figcaption></figure>
</div>

## Built in line

I made most of it on my phone. I’d tell Claude what I wanted, move up a few places, and look at what came back. Claude wrote the code. I decided what the game should be, tried it, and asked for changes.

The bulk of the first iterations were completed while I waited in the immigration line in the Chennai airport. It was a long line that day, which isn’t always the case, but it gave me 40 minutes or so to get the basics in place.

That was Saturday morning, December 19. By that evening, after a flight, some updates during transit, another flight, and a cab ride to the hotel, my game had a computer opponent, power cards, all 48 attacks and a name. By Sunday it had its own web address. The project’s history crosses three time zones in three days. (Travel coding?)

My part was making decisions, commenting on things as Claude made suggestions, drawing on my experience with chess apps and other two-player games. One decision I made was to forego chat and offer only a set of pre-made silly faces and phrases -- because I want kids to be able to play it safely. Also: The special powers can’t be bought. You earn them by playing. And however ridiculous the fights get, the board always has to be easy to read, because it’s still chess and pattern recognition is a big part of chess skill.

![The Bonkmate! home screen on a phone](/assets/2026-12-22-bonkmate-home.jpg){: width="320"}

## Next: playing each other

Right now you can play against the computer (Stockfish mobile) at four levels, or pass one phone back and forth with a friend. In Brawl mode each player also gets three power cards. You might freeze an enemy piece for a turn, or promote a humble pawn to a knight. Once it’s loaded, it all works without a connection, which is handy on a plane.

What I want next is for people to compete against each other from anywhere. The first version of online play is written, with ratings and leaderboards, but I haven’t switched it on yet. Groups will get their own leaderboards, so a class, a school or a bunch of old friends could have a private rivalry. I’ve just added friends lists and clans. Then I’ll keep improving it as people play and tell me what’s missing.

## Making your own fun

Look down any airport line and nearly everyone is on a phone, passing the time with something made by somebody else. I do it too. This time I passed the time by making the thing.

I think this will soon feel normal. We’re used to choosing our entertainment from a menu. If you want to stretch your mind for twenty minutes, or laugh with a friend who lives far away, you go looking for the app that comes closest. Now you can start from the goal itself and describe what would get you there. I wanted something that made me think, made me laugh, and gave me a way to play with other people. So that’s what I created.

Other people will want other things. A grandparent and a grandchild in different countries could have a word game that only the two of them play. Classroom games are going to be a lot more localized and thus a lot more fun. Games with potentially only a handful of players rarely get made, because somebody had to build them and the effort was too high. Now the people who want to play can do it themselves.

I’ve been saying for a while that people will create their own interfaces and their own experiences. I used to say it about the future. This one got made on a phone, between security and the gate.

Go play [Bonkmate!](https://bonkmate.com) and tell me what you’d change. (It’s free and there’s no tracking or anything -- I’ll add accounts soon so you can save your level ups and coins to buy different skins.) Or make your own game, and send it to me.

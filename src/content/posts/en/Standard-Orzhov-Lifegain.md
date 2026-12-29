---
title: "Orzhov Lifegain Deck Tech: Gaining Life and Drawing Cards at the Same Time?"
date: "12/15/2026, 9:56:49 PM"
preview: false
categories:
  - "Construct"
  - "Standard"
authors:
  - "T1BloodMoon"
cover: "https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/74d8c6f6ae77-cover.jpg"
thumbnail: "https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/74d8c6f6ae77-cover.jpg"
excerpt: "A whole season of near misses, then a qualification in a single event this season: my complete practical guide to Orzhov Lifegain"
---

> **Note:** This article was translated from Chinese by AI and may contain errors. [Read the original Chinese version](../../Standard-Orzhov-Lifegain/).

## Introduction

Hi, I'm T1BloodMoon, the player people say can only play combo. During the 14th Standard season, I played five completely different decks in events (Omniscience, Selesnya Landfall, Esper Ninjas, and Dimir Midrange), and in the end settled on Orzhov Lifegain as my final answer to the Taipei metagame. Unfortunately, I lost my win-and-in match in the top 8 more times than I can count, and in the end I only qualified by playing draft.

That brought me to the first event of season 15, [ALG's MITQ](https://www.facebook.com/share/p/1FXPhVvQzw/). I completely misread the metagame that day. I expected Dimir Midrange and two-color Azorius/Boros Momo to outnumber four-color control, and as a result the friend who came with me got beaten up by control while playing Azorius Momo. But thanks to my friend's magnet-like pull, every control deck went their way, and my pairings that day looked almost hand-picked. Apart from [Omniscience](https://guildmagesforum.tw/en/Standard-4C-Omniscience-Combo/), against which I have relatively little interaction, every matchup was even or even favorable, and I won the whole thing, qualifying in a single event! Besides happily treating my friend to dinner that day, of course I couldn't escape an enthusiastic article request from our [pig-nosed MTG world](https://guildmagesforum.tw/en/authors/cephille/), and that is how this article was born. Below, I'll share everything I know about Orzhov Lifegain, along with practical details from real games.

> By the way, [that Momo player who got beaten up by control](https://www.facebook.com/share/p/1CvFUR7vTF/) took Looting the very next day, beat up control, and qualified, while showing off top-tier play like keeping exactly one card in the graveyard and going into three combat phases with Mayhem.

## Decklist

[Decklist link](https://www.mtggoldfish.com/deck/8070018#paper)

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/e49560027668.webp)

## Card Analysis

### Lifegain Buddies

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/c11068925c0a.webp)

The five cards above are the core that makes this deck work. If none of them is on the battlefield, the whole deck can't function at all. So when deciding whether to mulligan, I try to make sure my hand has at least one source of lifegain before I keep.

Two of these cards deserve a closer look.

{% mtgcard "Haliya, Guided by Light" %}

I just said I want at least one lifegain source to keep a hand, but Haliya is a lower priority in an opening hand than the other four. So why play a full four copies instead of choosing {% mtglink "Liliana the Faultless" %} or {% mtglink "Aunt May" %}? Mainly because she is also a key source of card draw.

Pay special attention to a rules detail here: her "at the beginning of the end step" trigger is worded unusually. It triggers and goes on the stack whether or not you've gained 3 life this turn. That means even if you only gained 2 life during your main phase, as long as you gain more life during the end step with {% mtglink "Moseo, Vein's New Dean" %} or {% mtglink "Lunar Convocation" %} to reach 3 life, Haliya still draws you a card when the trigger resolves! This matters a lot in real games.

{% mtgcard "Case of the Uneaten Feast" %}

This Case's Solved effect is also an important engine for the deck, which we'll come back to shortly. I'm calling it out because its condition works differently from {% mtglink "Haliya, Guided by Light" %}: you must gain 5 life during your main phase for the solve trigger to go on the stack at the end step. Life gained during the end step doesn't count toward the To solve condition, so don't miscount.

What makes this card truly crucial is its ability once solved: "Sacrifice this Case: Creature cards in your graveyard gain 'You may cast this card from your graveyard' until end of turn." This is a nuclear-grade recursion tool for grinding resource battles in the mid-to-late game or recovering from a board wipe! After a stalemate or a sweeper, you just need to gain 5 life in your main phase (often easily done with one or two lifegain buddies plus other creatures entering). Once the Case is solved, on any later turn you can sacrifice it and bring back a whole pile of dead two-drop power players, lifegain sources, or even key threats from your graveyard all at once. It's not just a lifegain engine; it's the deck's scariest late-game resource explosion.

### Two-Drop Power Players

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/0658b03090b4.webp)

{% mtgcard "Amalia Benavides Aguirre" %}

{% mtglink "Amalia Benavides Aguirre" alt="Grandma" %} is the deck's key source of combat damage and a card-filtering engine, and she's extremely strong in a lifegain shell. If she grows for two or three turns, there's probably no creature in Standard that can beat her.

Things to note:

1. Her power must be exactly 20 after she explores to trigger the board wipe (21 or 22 won't work). Whether you're at 19 power and reveal a nonland card to reach 20, or you're at 20 and reveal a land to stay at 20, she destroys every creature in the way, and then you can boldly attack.

2. The correct resolution order in real games is: "multiple lifegain triggers go on the stack → the first lifegain resolves → Grandma's explore triggers → the next lifegain resolves → Grandma's explore triggers again." Throughout this, always check whether your opponent wants to respond at any point where they can. Only when you've confirmed your opponent can't respond, or chooses not to, can you skip the intermediate steps, gain all the life at once, and then explore several times in a row.

{% mtgcard "Starscape Cleric" %}

This deck's "out-of-nowhere damage dealer." As long as it enters successfully and survives until the lifegain resolves, it deals unavoidable and very significant damage. Imagine you have three lifegain sources on the battlefield; casting it with Offspring gains 6 and drains for 12. See how great that feels!

Here's a quick formula: if your opponent can't respond, casting it with Offspring means "with X lifegain sources on the battlefield, gain 2X life and your opponent loses (number of bats × 2X) life" (normally this is just 4X). However, if your opponent has removal in hand and kills it before the lifegain resolves, you won't get that burst of damage.

{% mtgcard "Enlightened Confidant" %}

One of the card-advantage buddies. It lets you gain life and draw cards at the same time, so you never run short on resources in a game.

Note that you must have gained life during your main phase (even just 1 life) for it to trigger and surveil at the end step. Also, even if you only gained 1 life, revealing a land still lets you put it into the graveyard and reveal the card to put into your hand.

{% mtgcard "Lunar Convocation" %}

Another card-advantage buddy, and also a machine for out-of-nowhere damage. This deck has so much life that it doesn't know what to spend it on. With this enchantment on the battlefield, every turn you can trade 2 mana and 2 life for cards, and bury your opponent under sheer resources.

Remember that its first ability only cares whether you gained life during your main phase; if you did, your opponent loses 1 life. The second ability cares whether you both gained life and lost life during your main phase, and only creates a bat when both happened.

{% mtgcard "Salt Vampire" %}

Finally, there's the new buddy from [Star Trek](https://scryfall.com/sets/trk). It's even more outrageous than [Deep-Cavern Bat](https://scryfall.com/card/lci/102/deep-cavern-bat): it exiles the card outright, so you don't have to worry about the card coming back from the graveyard via reanimation or flashback after you make them discard it. Your opponent does draw a card in return, but what if they draw a land?

### Graveyard Recursion

{% mtgcard "Moseo, Vein's New Dean" %}

As the current dean of Witherbloom College, it's only reasonable that he knows a bit of necromancy! In this deck, paired with just one lifegain source, he can return one of the "two-drop power players" introduced above from your graveyard at the end step. Whether it's {% mtglink "Amalia Benavides Aguirre" %} unfortunately killed on turn two, or a {% mtglink "Salt Vampire" %} killed right after it came down, bringing it back to look at another card from your opponent's hand widens the resource gap, and it's super satisfying.

> By the way, the dean's creature types include Warlock, so he can't be killed by {% mtglink "Shoot the Sheriff" %}, because he's a bad guy.

{% mtgcard "Raise the Past" %}

This one is my personal pet card. A normal build probably wouldn't include it, but I just love the thrill of bringing back a pile of creatures from my graveyard along with {% mtglink "Starscape Cleric" %} all at once and finishing my opponent on the spot.

### Removal

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/c67e1caf3141.webp)

Most builds currently play two or three {% mtglink "Erode" %}. Playing extra {% mtglink "Seam Rip" %} was an adjustment based on my read of the ALG metagame at the time, but now quite a few people use the same 2-2 split as I do.

### The All-Important Lands

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/1c51c8876321.webp)

The lands get their own section because a key mechanic of this deck is "paying life on purpose," which is how you trigger {% mtglink "Lunar Convocation" %} to create bats. {% mtglink "Starting Town" %} in particular lets you reliably spend just 1 life each turn to create a flier or a blocker, while also helping satisfy the draw condition for {% mtglink "Haliya, Guided by Light" %} or growing {% mtglink "Amalia Benavides Aguirre" %} a bit more. Back and forth, the gap keeps widening.

### My Sideboard Choices

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/cb609ee8f635.webp)

They fall into a few categories:

**1. Utility Creatures**

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/b5098527b594.webp)

- {% mtglink "Cathar Commando" %} is my creature choice for destroying artifacts and enchantments, with targets like {% mtglink "Torpor Orb" %}, {% mtglink "The Naked Time" %}, and {% mtglink "Earthbender Ascension" %}. I'll mention a few alternatives shortly.
- {% mtglink "Salt Vampire" %}: two in the main deck and two in the sideboard, so I go up to the full four against control.
- {% mtglink "Crystal Barricade" %} is for red aggro and the currently popular Jund Sacrifice. Its biggest highlight is giving yourself hexproof.
- Finally, {% mtglink "Enduring Innocence" %} is a card-draw engine for the long game against midrange and control.

**2. Disruption and Removal**

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/f71b8a6c2bc7.webp)

- {% mtglink "Ghost Vacuum" %} is graveyard hate, for Dimir Spider-Man decks and the mirror.
- {% mtglink "Pyrrhic Strike" %} is flexible removal that handles both big creatures and artifacts and enchantments.
- {% mtglink "Day of Judgment" %} cleans up go-wide decks, such as two-color Momo aggro.
- {% mtglink "Duress" %} is only for control.

**3. Other**

{% mtgcard "Decorum Dissertation" %}

This card is very useful against midrange or control, whether to refill your hand or to finish off your opponent's last few points of life.

### Alternative Sideboard Options

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/1b47993601fb.webp)

All three of the cards above are creatures that can deal with artifacts and enchantments, and each sees play in the metagame. I personally prefer {% mtglink "Cathar Commando" %} for its flash timing and 3 power.

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/014d189fa4da.webp)

These two lean toward utility: {% mtglink "Enduring Tenacity" %} (the black snake) is like a {% mtglink "Starscape Cleric" %} that comes back and forces your opponent to remove it twice; {% mtglink "Bloodthirsty Conqueror" %} is a combo creature that can form an "infinite drain-and-gain loop" with {% mtglink "Starscape Cleric" %} or the black snake.

{% mtgcard "Space-Time Anomaly" %}

Another finisher against control, though honestly, after testing it myself, I didn't like it much.

{% mtgcard "Vicious Rivalry" %}

If the Taiwanese metagame had more Jeskai artifact decks, I'd play this instead to sweep away lots of artifacts too; otherwise {% mtglink "Day of Judgment" %} is more than enough.

## Tournament Tips

Here's a life-tracking tip for paper events: on your life pad, at the end of each turn, draw a line under your latest life total to mark your life at the end of that turn. Then when you need to check things at the end of the next turn, just compare against the last line, and you can clearly see how much life you gained this turn and whether you lost any. It makes the math much more comfortable!

> I also recommend bringing a few extra life pads. I once used up two sheets in a single BO3 XDD

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/fa4ddc4d00b7.webp)

## Conclusion

From losing several times at the door of the top 8 last season, to this season unexpectedly fighting my way through to a qualification thanks to "the good friend who attracted all the control decks," this Orzhov Lifegain deck has taken me on quite a winding journey.

Many people still think of lifegain decks as "mindlessly gaining life to stall," but this deck is really more like a precisely tuned resource and combo machine. You need to carefully calculate how much life you gain each turn and the order of triggers on the stack, and even sweat the details of paying your own life. I hope this write-up helps players interested in the deck. Whether you want to experience the control of "so much life, so many cards, such a hopeless opponent," or want to better understand how it works and where its weaknesses are when you face it in a tournament, I hope you get something out of this article. See you at the next event!

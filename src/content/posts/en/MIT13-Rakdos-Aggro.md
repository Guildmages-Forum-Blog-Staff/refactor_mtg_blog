---
title: "MIT Round 13 Champion Report: Modern Rakdos Aggro"
date: "11/16/2026, 2:47:23 PM"
updated: "2026-11-16 14:49:32"
preview: false
categories:
  - "Tournaments"
  - "MIT"
authors:
  - "Weihow"
cover: "https://images.guildmagesforum.tw/posts/MIT13-Rakdos-Aggro/caff556eb99e-cover.jpg"
thumbnail: "https://images.guildmagesforum.tw/posts/MIT13-Rakdos-Aggro/caff556eb99e-cover.jpg"
excerpt: "\"Weihow, when will you be the champion of Taiwan?\" \"I don't know, you tell me.\" \"It's today! It's today!\""
---

> **Note:** This article was translated from Chinese by AI and may contain errors. [Read the original Chinese version](../../MIT13-Rakdos-Aggro/).

## Foreword

Hi everyone, I'm Weihow. Many thanks to [sertyple](https://guildmagesforum.tw/en/authors/sertyple/) for the invitation to write (?). I say invitation, but really I dug this hole and jumped into it myself. In the sixth round of MIT Round 13 I happened to be paired against sertyple, who said that if I made top 8 I should write a Rakdos guide. I talked back stubbornly: "I'll only write it if I win the whole thing." In the end my luck turned out pretty good and I really did win the title, which is how this article gets to meet you all.

I'll start with my pre-tournament preparation and how I moved from other decks to Rakdos, then cover why I chose this deck, how it works, the sideboard choices, and how to board in each matchup. I hope it helps anyone who wants to try Rakdos Aggro or is preparing for a Modern event.

## Preparation

A little over a month before the event, I didn't have many ideas. A big part of the reason was that [Boros Energy](https://www.mtggoldfish.com/archetype/modern-boros-energy#paper) had lost {% mtglink "Phlage, Titan of Fire's Fury" alt="Phlage" %}, so Energy couldn't really win many of its matchups anymore. Phlage was Boros Energy's late-game engine: it dealt 3 damage and gained 3 life when it entered or attacked, and could then Escape from the graveyard to be used again and again. Without it, the deck lacked ways to come back and regain life once a game dragged on, and could only rely on early pressure. At the time, [Izzet Prowess](https://www.mtggoldfish.com/archetype/modern-izzet-prowess#paper) was the deck with a relatively stable win rate. I tried a few games on MTGO and found that sometimes, when I had to race, I would easily run out of spells with no follow-up. Izzet Prowess builds up damage with prowess creatures plus a chain of cheap spells, and once the opponent removes the first few threats, it's hard to rebuild the board. I like attacking aggressively, but I don't like a style that burns all its resources in one go, so in the end this deck was out of consideration too.

![01-azorius-control-kaheera](https://images.guildmagesforum.tw/posts/MIT13-Rakdos-Aggro/ab5f865a38ea.webp)

After giving up on aggro, I originally wanted to go with [Ruby Storm](https://www.mtggoldfish.com/archetype/modern-ruby-storm#paper). But then I saw Gregg, Kaya win the North American event in Ottawa with [Azorius Control (Kaheera)](https://melee.gg/Decklist/View/34961b8c-b05a-42e3-9ee2-b4d60108c432) (a list running 4 {% mtglink "Orim's Chant" %} and 3 {% mtglink "Silence" %}), which basically ended the Storm dream. Storm has to cast many spells in a single turn, and both {% mtglink "Orim's Chant" %} and {% mtglink "Silence" %} stop the opponent from casting spells that turn. Just throwing out one of them before Storm goes off wastes the whole turn. A deck this targeted winning the title meant more people in the metagame would follow, which is the last development Storm wants to see.

![02-nakamura-rakdos-aggro](https://images.guildmagesforum.tw/posts/MIT13-Rakdos-Aggro/1e227401dee8.webp)

In early October this year, Shuhei Nakamura put up a superb result at the Japan RC with his [Rakdos Aggro](https://melee.gg/Decklist/View/289b7bb2-b002-459d-a800-b4d700510e6c), going 10-1-1 in the Swiss to make top 8. Only then did I see a ray of hope for aggro. The biggest highlight of his list was {% mtglink "Dark Matter Manipulator" %} from the new set Reality Fracture ([FRA](https://scryfall.com/sets/fra)): for 1 mana, it mills three when it enters, letting graveyard-reliant creatures such as {% mtglink "Moonshadow" %} and {% mtglink "Nethergoyf" %} grow sooner.

![03-dmm-order](https://images.guildmagesforum.tw/posts/MIT13-Rakdos-Aggro/983f9ca85046.webp)

Having watched the stream to the end, I immediately bought 4 {% mtglink "Dark Matter Manipulator" %} from [GameSquare](https://gamesquare.tw/).

![04-mcandrew-rakdos-aggro](https://images.guildmagesforum.tw/posts/MIT13-Rakdos-Aggro/790f4e683b2b.webp)

Near the end of October, HEAVY PLAY's Joel McAndrew switched to {% mtglink "Stitcher's Supplier" %} and {% mtglink "Flare of Malice" %}, and replaced the Mountain with {% mtglink "Blackcleave Cliffs" %}. These changes improved Rakdos Aggro against some of the unfair matchups. {% mtglink "Stitcher's Supplier" %} adds depth to the graveyard, and I really like builds with {% mtglink "Flare of Malice" %}, because it extends the reach of your removal. The original removal was mainly {% mtglink "Lightning Bolt" %} and {% mtglink "Fatal Push" %}, which can't handle creatures that are big or have Ward. {% mtglink "Flare of Malice" %} doesn't target, doesn't care about mana value, and can be cast for free by sacrificing {% mtglink "Stitcher's Supplier" %}, so you have a way to deal with big Eldrazi or {% mtglink "Kappa Cannoneer" %}. The two cards work together perfectly: {% mtglink "Stitcher's Supplier" alt="Supplier" %} is the cost for {% mtglink "Flare of Malice" alt="Flare" %}, and mills another three when sacrificed. Swapping the Mountain for Blackcleave Cliffs means one more early land that produces both colors without costing life, leaving you with a healthier life total against aggro.

In the end I decided to use Joel McAndrew's build as the base for my Rakdos Aggro. Compared with Shuhei Nakamura's version, its graveyard is deeper and its removal more complete, and it also fares better in matchups like Eldrazi and [Izzet Affinity](https://www.mtggoldfish.com/archetype/modern-affinity#paper). The main threats and plan of Rakdos are unchanged; it just has more tools for dealing with specific opponents. With only a month to prepare, it was the safest choice for me. Once the base was settled, I spent the remaining time focusing on getting practiced with the deck and tuning the sideboard for the opponents commonly seen in Taiwan.

The biggest reason for choosing this deck is that it has an edge over Azorius Control, and its overall win rate is also high. According to the [official statistics from the five fall RCs](https://magic.gg/news/metagame-mentor-modern-developments-at-five-2026-fall-regional-championships), the most played deck at events abroad was [Broodscale Combo](https://www.mtggoldfish.com/deck/7997876#paper), but its barrier to pilot is high and not necessarily many players would bring it. Azorius Control, on the other hand, was the more common sight. So while preparing for MIT, I cared most about two things: whether I could beat Azorius Control, and whether the overall win rate was high enough. Rakdos happened to satisfy both.

Using the deck selection method I mentioned in [my MIT#8 article](https://guildmagesforum.tw/en/MIT-8-Review/), my considerations this time were roughly:

- **Deck strength**: Results-wise, the Australia RC alone had 3 Rakdos Aggro decks in the top 8, and the Singapore RC had 2. In the [October 12 banned and restricted announcement](https://magic.wizards.com/en/news/announcements/banned-and-restricted-october-12-2026), Wizards also listed Rakdos Aggro as one of the decks putting up results.
- **Play style**: I'm a player who likes fast decisions and aggressive attacks. Rakdos Aggro's plan is simple: deploy threats, fill the graveyard, attack, with relatively few decisions each turn. The threats are cheap and big, so if the opponent fails to respond in time in the first few turns, the game ends quickly. Fewer decisions and faster games also make a full day of play less tiring, so you can stay focused in the later rounds.
- **Familiarity**: I moved to this deck after watching the Japan RC in early October, leaving nearly a month to prepare before the event on November 1. A month doesn't sound long, but I had played Boros Energy before, so I was already familiar with the rhythm of aggro and how to count damage. Since the deck's plan is simple, what really takes time to practice is deciding whether to shuffle with a fetch land after looking at the top of your library with {% mtglink "Mishra's Bauble" %}, plus how to board in each matchup. There was enough time to get familiar with all of this before the event.

## Decklist and How It Works

![05-my-rakdos-aggro](https://images.guildmagesforum.tw/posts/MIT13-Rakdos-Aggro/d1fae6d2dd9e.webp)

[Decklist link](https://melee.gg/Decklist/View/5962b85b-8879-4338-9a52-b4f3009f0822)

The core of this deck is to assemble card types and card count in the graveyard through milling, cycling, fetching lands, and so on, to make your creatures bigger. Abroad it is also called Rakdos Delirium, because its mid-to-late-game strength is built on having four or more card types in the graveyard. The usual sources are lands, artifacts, creatures, instants, sorceries, and enchantments. {% mtglink "Fear of Missing Out" %} and {% mtglink "Detective's Phoenix" %} are enchantment creatures, so one card counts as two types.

### Creature Threats

{% mtgcard "Moonshadow" %} 
It costs only 1 mana and has menace. Its body is 7/7, but it enters with six -1/-1 counters. Whenever permanent cards are put into your graveyard, one counter is removed. So fetch lands, sacrificing {% mtglink "Mishra's Bauble" %}, and cycling {% mtglink "Street Wraith" %} all help it grow faster. Note that permanents being countered, and creatures going to the graveyard from combat, also trigger Moonshadow's ability.

{% mtgcard "Nethergoyf" %} 
Its power equals the number of card types in your graveyard, its toughness is that plus 1, and it can come back from the graveyard with Escape, which costs {2}{<span style="color:#808080">B</span>} and exiling other cards with four or more card types among them from your graveyard. After the opponent deals with it using spot removal, it can come back for another round later in the game.

{% mtgcard "Detective's Phoenix" %} 
It's a 3-mana 2/2 with flying and haste, but the main way to use it is to Bestow it from the graveyard. The Bestow cost is {<span style="color:#AF2321">R</span>} plus exiling cards with total mana value 6 or more from your graveyard, and the enchanted creature gets +2/+2, flying, and haste. The usual approach is to put it on a creature that just entered, so that creature can attack the same turn. Even if the enchanted creature dies, {% mtglink "Detective's Phoenix" alt="Phoenix" %} stays on the battlefield and becomes a creature, so it's very resilient against spot removal.

{% mtgcard "Fear of Missing Out" %} 
A two-mana 2/3 that discards one and draws one when it enters, commonly used to throw Detective's Phoenix into the graveyard. Once delirium is achieved, the first time it attacks each turn it can untap a creature and give you an additional combat phase.

### Tools for Filling the Graveyard

{% mtgcard "Dark Matter Manipulator" %} 
The most crucial new card Reality Fracture brought to this deck: a 1-mana 1/2 that mills three when it enters and gets +2/+0 for every seven cards in your graveyard. As soon as it enters it can add card types for Nethergoyf, with a chance of milling Detective's Phoenix into the graveyard as well. In the mid-to-late game it's a 3/2 with 7 cards in the graveyard and a 5/2 with 14, so it isn't a dud even when drawn late.

{% mtgcard "Stitcher's Supplier" %} 
A 1-mana 1/1 that mills three both when it enters and when it dies, so a single card can put up to six cards into the graveyard. Its body is worse than Dark Matter Manipulator's, but its mill can trigger twice. The best time to use it is to pay the cost of Flare of Malice, removing an opposing creature for free while milling another three. Against aggro, it can also simply chump block and trade for the mill.

{% mtgcard "Mishra's Bauble" %} 
A 0-mana artifact. Tap and sacrifice it to look at the top card of a player's library, and draw a card at the beginning of the next turn's upkeep. It adds the artifact type without spending mana, and doesn't cost you a card in hand either. If you have Moonshadow in hand, you can wait until it lands before sacrificing the Bauble, removing one more counter. When looking at the top of your own library, you can also decide whether to shuffle it away with a fetch land.

{% mtgcard "Street Wraith" %} 
Cycles for 2 life and has mana value 5, so exiling just one more 1-mana card covers Phoenix's bestow cost.

{% mtgcard "Troll of Khazad-dûm" %} 
Similar in effect to Street Wraith, it can be cycled for {1} to find a Swamp. It has mana value 6 all by itself, so you can simply exile Troll of Khazad-dûm from the graveyard to cast Phoenix.

### Removal and Disruption

{% mtgcard "Flare of Malice" %} 
You can sacrifice a nontoken <span style="color:#808080">black</span> creature instead of paying its cost, making the opponent sacrifice their creature or planeswalker with the highest mana value. I ran 4, because it costs no mana and can handle targets that are hard to target. It also fills the graveyard: after it's cast, both Flare of Malice itself and the sacrificed creature go to the graveyard, adding the instant and creature types at once, and sacrificing Stitcher's Supplier mills another three. Note that Fear of Missing Out and Phoenix are <span style="color:#AF2321">red</span> and can't be sacrificed for it.

![removals](https://images.guildmagesforum.tw/posts/MIT13-Rakdos-Aggro/cc37e11ff7bf.webp)

{% mtglink "Thoughtseize" %} protects your threats and shows you what removal the opponent has. {% mtglink "Lightning Bolt" %} and {% mtglink "Fatal Push" %} handle early creatures; combined with fetch lands and {% mtglink "Mishra's Bauble" %}, Fatal Push can hit creatures with mana value 4 or less.

## Sideboard Choices

- 2 {% mtglink "Blood Moon" %} - Against decks with many nonbasic lands or many colors, such as Goryo's Vengeance, Tron, Broodscale, Amulet Titan, Zoo, Living End, Azorius Control, and so on.
- 2 {% mtglink "Meltdown" %} - Mainly for Izzet Affinity, which is an unfavorable matchup for Rakdos Aggro. The opponent uses {% mtglink "Pinnacle Emissary" %} to make a 1/1 flying [Drone](https://scryfall.com/card/teoe/3/drone) whenever they cast an artifact spell. Drones are tokens with mana value 0, so Meltdown clears them all for just {<span style="color:#AF2321">R</span>}.
- 1 {% mtglink "Steel Wrecking Ball" %} - Discard it from your hand and pay {1}{R} to destroy an artifact. This is an activated ability, not a spell, and after being discarded it's still an artifact in the graveyard. It can also be used to take out Azorius Control's {% mtglink "Isochron Scepter" %}.
- 1 {% mtglink "Obsidian Charmaw" %} - A must against Eldrazi. It costs 1 less for each land the opponent has that can produce colorless mana, and destroys a nonbasic land when it enters. It can take out {% mtglink "Eldrazi Temple" %} or {% mtglink "Ugin's Labyrinth" %} to slow the opponent's ramp, or deal with {% mtglink "Urza's Saga" %} before it reaches chapter three. Honestly though, I don't like this card much in the current metagame: Rakdos Aggro often can't make its land drops on time, and most of the time you can't put together {<span style="color:#AF2321">R</span>}{<span style="color:#AF2321">R</span>} or {1}{<span style="color:#AF2321">R</span>}{<span style="color:#AF2321">R</span>} to cast it. Still, the sideboard should have one to put pressure on the opponent.
- 2 {% mtglink "Glistening Deluge" %} - Gives everything -1/-1, and <span style="color:#4A8A3D">green</span> or <span style="color:#C3B270">white</span> creatures an additional -2/-2. Mainly for Boros Energy and [Devoted Combo](https://www.mtggoldfish.com/archetype/modern-devoted-combo#paper).
- 2 {% mtglink "Ob Nixilis, the Adversary" %} - For control and matchups that go late. It costs 3 and uses Casualty: sacrifice a creature with power X to copy it as a planeswalker with loyalty X. The usual play is to sacrifice a creature wearing Detective's Phoenix for Casualty: Phoenix's +2/+2 gives the copy higher loyalty, and after the creature is sacrificed, Phoenix stays on the battlefield and becomes a creature.
- 2 {% mtglink "Nihil Spellbomb" %} - Graveyard hate is needed in the current Modern metagame. It can clear the opponent's graveyard, for example exiling the target when they cast {% mtglink "Goryo's Vengeance" %}. Against {% mtglink "Living End" %}, clear the opponent's graveyard before Living End resolves.
- 1 {% mtglink "Grafdigger's Cage" %} - Besides graveyard matchups, this metagame also has combo decks like [Simic Neoform](https://www.mtggoldfish.com/archetype/neobrand#paper), [Devoted Combo](https://www.mtggoldfish.com/archetype/modern-devoted-combo#paper), and [Ruby Storm](https://www.mtggoldfish.com/archetype/modern-ruby-storm#paper). While Cage is on the battlefield, creature cards can't enter from graveyards or libraries, and players can't cast spells from graveyards or libraries. It stops Neoform and Devoted Combo from putting creatures from the library directly onto the battlefield, and also stops Ruby Storm from recasting spells from the graveyard with {% mtglink "Past in Flames" %}.
- 1 {% mtglink "Inquisition of Kozilek" %} - Specifically for cheap combos. Like Thoughtseize it costs only {<span style="color:#808080">B</span>}; the difference is that it can only take a nonland card with mana value 3 or less, but doesn't cost 2 life. Against decks like Broodscale Combo and Azorius Control, where most of the key cards are cheap, take a combo piece or key disruption on turn one, then let your threats do the beating. It also lets you see the opponent's hand first and decide whether to go all out. Once used it goes to the graveyard, adding the sorcery type as well.
- 1 {% mtglink "Fatal Push" %} - An instant for {<span style="color:#808080">B</span>} that destroys a creature with mana value 2 or less; if a permanent you control left the battlefield this turn (Revolt), it can hit up to mana value 4. You can trigger Revolt with a fetch land, by sacrificing Mishra's Bauble, or by using a creature to pay for Flare of Malice. Against aggro decks such as Boros Energy and Izzet Prowess, it trades with an early creature for {1} mana; against Broodscale Combo it also answers {% mtglink "Basking Broodscale" %}.

## Sideboard Plan

Here are the sideboard plans for common matchups.

![06-sideboard-plan](https://images.guildmagesforum.tw/posts/MIT13-Rakdos-Aggro/609de4775913.webp)


## Closing Thoughts

At this MIT I went 6 wins and 1 draw in the Swiss to make top 8 and finally took the title, making good on what I told sertyple in round six: "I'll only write it if I win the whole thing." This article can finally be handed in.

Actually, the day before the event I already felt I had a chance to go to the PT this time (I've forgotten how many people I told beforehand that I had a hunch I would win...). Thinking about it now, this is probably what they call "manifesting", and the Kardashian sticker on my deck box should get a little credit too. Compared with the last few events, I was actually less nervous this time. I tried to keep a calm mind all day, not thinking about winning or losing and just focusing on each game. Looking back, choosing a deck with a simple plan and few decisions also made this easier for me.

![07-deckbox-playmat](https://images.guildmagesforum.tw/posts/MIT13-Rakdos-Aggro/caff556eb99e.webp)
<p style="text-align: center;"><a class="small">The night before, my girlfriend put a pink Kardashian portrait sticker on my deck box. Little did I know this deck box would stay with me all the way to the title.</a></p>

It's a little embarrassing to say, but I've been telling everyone that I would start practicing Amulet Titan, combo, or control decks, and I still haven't done it. In the end I still had to rely on aggro to win. Looks like I just can't leave aggro XD. But I'll keep that goal in mind, and maybe next time you'll see me show up at an event with Amulet Titan (hopefully it's not just talk again this time).

Thanks for reading.

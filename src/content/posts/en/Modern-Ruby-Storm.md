---
title: "WhiskyBlackBoss on Modern Ruby Storm"
date: "11/18/2026, 8:11:46 PM"
updated: "2026-11-18 21:43:06"
preview: false
categories:
  - "Modern"
authors:
  - "WhiskyBlackBoss"
cover: "https://images.guildmagesforum.tw/posts/Modern-Ruby-Storm/1550535dd0f9-cover.jpg"
thumbnail: "https://images.guildmagesforum.tw/posts/Modern-Ruby-Storm/1550535dd0f9-cover.jpg"
excerpt: "Storm count 19 plus the original Grapeshot hits you for 20"
---

> **Note:** This article was translated from Chinese by AI and may contain errors. [Read the original Chinese version](../../Modern-Ruby-Storm/).

## Foreword

"Does [Orim's Chant](https://scryfall.com/card/mh3/265/orims-chant) resolve?" "Uh... it resolves..."
"Huh? It does? Then do you want to go downstairs and buy some fried chicken? I should be just about done performing by the time you get back!"

Did you think conversations like this only happen in the game next door, famous for its "card performances"? Modern in Magic also has a powerful deck that lets you experience the thrill of "performing", and that is today's star: Ruby Storm!

## What Is Storm?

Newer players may not be familiar with this once-infamous ability, but fortunately the great [Jru](https://guildmagesforum.tw/en/authors/JruMTG/) has already written a complete introduction, so I don't need to go through the long history.
> **Portal:** [How Does Storm Work?](https://guildmagesforum.tw/en/How-does-Storm-Work/)

## Decklist and Card-by-Card Breakdown

Now that you understand what the Storm mechanic is, let's look at the decklist!
> [MTG Goldfish decklist link](https://www.mtggoldfish.com/deck/7878267#paper)

![](https://images.guildmagesforum.tw/posts/Modern-Ruby-Storm/7c4d81c53105.webp)

Storm is made up of four major elements: **cost reducers**, **mana sources**, **card advantage**, and **relays & finishers**.
We win by landing a cost reducer, then alternating mana sources and card advantage pieces to build up the storm count, and finally firing off one huge {% mtglink "Grapeshot" %} or {% mtglink "Stormscale Scion" %} to win the game.

This is a deck with a single plan, a game-one advantage against most decks, and extremely high explosiveness. It's very skill-testing and fun~ Let's break down which cards make up these four elements, and get familiar with what to watch out for with each of them!

### 1. Cost Reducers

These are the key to getting the whole deck moving. Unless you're very sure the opponent can't remove it, or you have multiple copies in hand, try not to just throw one out on turn two. If the opponent removes it, your deck will simply crash!

{% mtgcard "Ruby Medallion" %}
The deck is named after it. It makes all red spells cost one less to cast. Yes~ all red spells. So {% mtglink "Ral, Monsoon Mage//Ral, Leyline Prodigy" %}, {% mtglink "Artist's Talent" %}, and even the sideboard's {% mtglink "Stormscale Scion" %} enjoy the discount. Being an artifact makes it less likely to be removed in game one.

{% mtgcard "Ral, Monsoon Mage//Ral, Leyline Prodigy" %}
Compared with {% mtglink "Ruby Medallion" %}, he only makes instant and sorcery spells cost one less, and the original sin of being a creature means he easily dies to removal. Even when the opponent taps out, he may be sent to another dimension by a {% mtglink "Solitude" %} appearing out of thin air. And when your luck is terrible, you lose every coin flip and ping yourself to death...

But that doesn't mean {% mtglink "Ral, Monsoon Mage//Ral, Leyline Prodigy" alt="Ral" %} is worse. As long as you manage to cast 6 or more instants and sorceries and win a coin flip, you can use his ultimate right after he flips to the back face. It brings you a large number of free cards, which pretty much announces your victory.

This card also has the most intricacies in the whole deck and affects your win rate the most. If you want to play this deck, you must commit the following to memory!

1. **How Ral's flip is counted**: When Ral flips, he looks at how many instants and sorceries have been "cast" (not "resolved") before that to gain extra loyalty. So when mana allows, before reaching the magic number 6, we hold priority and put as many instants on the stack as possible, which greatly increases the chance of flipping Ral.

> **Can't make sense of the paragraph above? Here's an example so you'll get it quickly!**
>
> Suppose you have already cast three instants and sorceries this turn. You have only three {% mtglink "Desperate Ritual" %} left in hand, and you win as long as Ral flips. What do you do?
> If you foolishly cast and resolve them one by one, the coin flips on the fourth and fifth are basically completely WASTED, because even if you win the flip you can't choose to transform (a flipped Ral couldn't ultimate right away). You can only gamble on the sixth spell's 50% chance, which is very, very unreliable~
> **The correct play is**: when you cast the fourth spell and Ral's coin flip trigger goes on the stack, hold your priority, then cast the fifth and sixth in turn and put them on the stack too. Now all three coin flip triggers see "you have already cast 6 instants and sorceries", so if you win any one of the three flips, you can choose to transform. This raises your chance of winning to **87.5%**! A difference of nearly forty percentage points is like night and day, and this technique comes up extremely often, so be sure to memorize it!!
 
2. **How to dodge removal**: If the opponent uses a removal spell on Ral during your turn, you can respond by casting an instant to trigger a coin flip, and if you win it, Ral can transform and dodge the removal. So if you suspect the opponent has removal in hand, the order in which you cast and hold spells becomes very important. When mana allows, you want to preserve as many chances of saving Ral as possible.
Reference video: [Mengucci anticipates that the opponent has Solitude and adjusts his play order](https://youtu.be/A9j9CtkdeEE?t=1140)
*Note, though, that Ral's coin flip only triggers on your own turn and does nothing on the opponent's turn. So don't naively throw out spells on the opponent's turn trying to save him. This is something many people often overlook.*

3. **Counted separately**: Ral counts the number of instants and sorceries you cast this turn, not the storm count (storm also includes non-instant, non-sorcery spells, as well as what the opponent does). So don't mix them up! Count the two separately, or it'll be awkward when you flip him and find out you can't ultimate.

{% mtgcard "Artist's Talent" %}
<p style="text-align: center;"><a class="small">(Optional)</a></p>
   You have to spend mana to level it up to get the cost reduction, but it additionally provides a discard-and-draw effect to filter out dead cards in hand. It's great for baiting counterspells, and if it does land, the value it provides is actually quite good. Few copies are played, and it's usually among the first things to go when boarding.

### 2. Mana Sources

![Rituals](https://images.guildmagesforum.tw/posts/Modern-Ruby-Storm/9c26e4f9a522.webp)
With a cost reducer on the battlefield, each of these nets 2 extra mana. Among them, {% mtglink "Desperate Ritual" %} has Splice onto Arcane. Besides {% mtglink "Desperate Ritual" %} itself, {% mtglink "Hex Magic" %} in this deck is also Arcane. Remember to do it when the situation allows, as it gets you extra mana.

{% mtgcard "Manamorphose" %}
With a cost reducer on the battlefield, it nets 1 extra mana and draws a card. It also fixes colors for the sideboard.

{% mtgcard "Strike It Rich" %}
<p style="text-align: center;"><a class="small">(Optional)</a></p>
It doesn't net you any mana, but since this deck basically has nothing to do on turn one, some people run 1–2 copies for a chance to kill the opponent a turn earlier. If you don't draw it on turn one, though, it probably only serves to pad the storm count. So not everyone runs it, and it's also among the first things to go when boarding.

### 3. Card Advantage and Filtering

![Exile_2](https://images.guildmagesforum.tw/posts/Modern-Ruby-Storm/b3c3ecdb0476.webp)
These net you a card, and are also the starting point that supplies the firepower for your performance. They're great to throw out on turn two to set up a turn-three explosion. Some people also use {% mtglink "Opera Love Song" %}, but that comes down to personal preference.

{% mtgcard "Hex Magic" %}
A new toy from [MSH](https://scryfall.com/sets/msh) that has by now pretty much taken over the jobs of the next few cards. It can provide 4–5 cards of advantage early on. Pulling it off is nearly a guarantee of victory. But once you start comboing, it gets worse and worse as your hand shrinks. It's a card that sharpens the deck into something even more pointed and extreme.

{% mtgcard "Glimpse the Impossible" %}
<p style="text-align: center;"><a class="small">(Optional)</a></p>

Number one to have its job stolen by {% mtglink "Hex Magic" %}. Though it provides a burst of three cards, its cost of three mana and the requirement to use them that same turn make it a bit inflexible, so even when it's in the main deck, it's usually among the first to be boarded out.
> *Tip:* This card has a trick for a small number of scenarios: after using it, deliberately don't cast those cards, to make 3 [Eldrazi Spawn](https://scryfall.com/card/tmh3/38/eldrazi-spawn) as blockers to stay alive. The unused cards go to the graveyard rather than exile, so if you survive this turn, they become a source of firepower in the graveyard.

{% mtgcard "Heroes' Hangout" %}
<p style="text-align: center;"><a class="small">(Optional)</a></p>

Number two to have its job stolen by {% mtglink "Hex Magic" %}. As mentioned, since this deck has nothing to do on turn one, people used to run this card. But it can't benefit from cost reduction and doesn't net any cards, so I personally really dislike it.

{% mtgcard "Valakut Awakening//Valakut Stoneforge" %}

Number three, which nearly had its job stolen by {% mtglink "Hex Magic" %}. Because it's similar in nature, it was expected to be among the first replaced. But the flexibility of having a land on its back face has let it keep its job for now. In post-board games, when the opponent has locked you with hate cards, you can use it at the end of the opponent's turn to filter a large number of cards at once and find an answer.

### 4. Relays & Finishers

{% mtgcard "Past in Flames" %}
It gives all instants and sorceries in your graveyard Flashback, and is the relay point of this deck. It's simple and intuitive to use, but the skill you need to learn is how to force out the opponent's graveyard hate!

> **For example:**
> Say the opponent has {% mtglink "Tormod's Crypt" %} on the battlefield, or you know they have {% mtglink "Endurance" %} in hand. What do you do?
> The prerequisite is that you already have a few mana sources and card advantage cards in the graveyard, and a few in hand as well.
> First cast {% mtglink "Past in Flames" %}, and the opponent will usually respond by using their {% mtglink "Tormod's Crypt" %} or {% mtglink "Endurance" %} (of course, if they do nothing, you happily use those cards in your graveyard). Let the opponent's graveyard wipe resolve first, then while {% mtglink "Past in Flames" %} is still on the stack, respond by casting the instant mana sources in your hand. Those cards will then gain Flashback, letting you get a large amount of mana to explode with.
> This way you can force out the opponent's graveyard hate while taking minimal damage. It's a very practical technique.

{% mtgcard "Wish" %}
An important card that can find either a relay or a win, and sometimes even a sideboard answer. Pay special attention that its effect is **you may play one card from your sideboard this turn**; you aren't forced to use it right as it resolves! You also don't need to announce which card you'll use; just take the card you want from the sideboard when you need it. As for when to wish, and what to wish for:
- Usually the first one finds {% mtglink "Past in Flames" %} as a relay. Remember to do the mana math here: with one cost reducer, you need `2 + 3 + 1 = 6` mana ({% mtglink "Wish" %} + {% mtglink "Past in Flames" %} + casting a mana source from the graveyard) to keep performing. Don't get greedy with one or two more card advantage spells, only to run short of mana and break your own combo.
- If the storm count builds up smoothly, of course you just wish for {% mtglink "Grapeshot" %} and kill. And you don't actually need to bring the storm count all the way to 20 to kill. If you have plenty of mana (7 or more) and the opponent is at 20 life, you only need to reach storm count 7. Then {% mtglink "Wish" %} + {% mtglink "Grapeshot" %} (storm count 8 + the original = <font color="#FF0000">9 damage</font>) + {% mtglink "Past in Flames" %} + {% mtglink "Grapeshot" %} (storm count 10 + the original = <font color="#FF0000">11 damage</font>) deals exactly <font color="#FF0000">20 damage</font>. If the opponent is at only 18 because of their lands, storm count 6 is enough. So as long as you have the right cards, the storm count needed to kill isn't as high as you'd imagine. But this line is very easily overlooked.
- Of course, when you can't take this line (for example, facing {% mtglink "Rest in Peace" %}) and can't build the storm count all the way to lethal, two other options appear: {% mtglink "Stormscale Scion" %} vs. {% mtglink "Empty the Warrens" %}
- If mana allows, be sure to make {% mtglink "Stormscale Scion" %} your first priority, because it's hard to stop and the Dragons are huge. {% mtglink "Empty the Warrens" %} is the last resort for when you truly don't have enough mana and are about to fizzle.

> You say making ten or twenty Goblins is strong too? Then take a look at Mengucci's tragic lesson!
> [Mengucci's lesson video](https://youtu.be/A9j9CtkdeEE?t=1866)

{% mtgcard "Grapeshot" %}
Apart from occasionally clearing the board to stay alive, it's mostly used as the finishing blow. Drawing it normally just means it's stuck in your hand. So some lists move it from the main deck to the sideboard and run one more {% mtglink "Wish" %}, which is more flexible. But if the opponent's sideboard has {% mtglink "Surgical Extraction" %}, remember to put a {% mtglink "Grapeshot" %} back into the main deck for post-board games; otherwise, if {% mtglink "Wish" %} gets extracted, you simply can't win.
> Also note that storm itself is a triggered ability and can be countered by {% mtglink "Consign to Memory" %}. If it is, you're left with only the original copy!

## Piloting the Deck and Key Decisions

### When Should You Go Off?

This is probably the biggest question for someone new to this deck. In theory, the more cards in hand or the more mana you have, the higher the chance of performing to the end. But the opponent isn't a training dummy and won't just stand there obediently waiting for you to perform. In theory, the earlier you go off, the fewer chances there are for you to be interrupted, so learning when to go off is a very important subject.

First, with absolutely no disruption, Ruby Storm's golden time to go off is usually **turn three**. With three lands, spend two on a cost reducer and one on a mana source, then start alternating mana sources with card advantage/filtering cards to win. This golden turn three is known to you, to me, and to absolutely everyone, so at the moment when you'll face the most disruption and pressure, ask yourself these questions:
- What type of deck is my opponent on?
- If I don't go off now, will I die next turn?
- If I go off now, what disruption might I face?

Adopt different strategies depending on the opponent's type:
- **Midrange decks** (e.g. Izzet Affinity, Blink, Yawgmoth, etc.): Relatively little disruption, or mostly at sorcery speed, and from the board you can tell very clearly when you might die. Here you can be a bit patient, using card advantage spells to accumulate mana and firepower, making sure that when you go off you can withstand one piece of disruption and still win.
- **Control decks** (e.g. Azorius Control, Dimir Frog): These lean controlling with lots of disruption (counterspells, discard), and the longer you drag it out, the worse it gets for you. In game one, win as soon as possible. Post-board you rely heavily on the protection of {% mtglink "Orim's Chant" %}.
- **Racing decks** (e.g. Prowess, Amulet Titan, Neoform, and the like): Very little disruption, but they race to see who kills whom first. If you sense danger, you may even need to go for a riskier turn-two kill.

> **A classic example:**
> A classic example is the deciding match (Win & In) for my MIT qualification. I was tied 1-1 against a Prowess opponent and on the draw in game three. On turn one the opponent played {% mtglink "Monastery Swiftspear" %}, then on turn two plotted {% mtglink "Slickshot Show-Off" %}. Alarm bells went off in my head! In game two the opponent had boarded in a lot of disruption, played rather passively, and always held up mana. Yet now they simply tapped out to plot {% mtglink "Slickshot Show-Off" %}, Prowess's most explosive card.
> I immediately felt that if I didn't win this turn, I might not have a next turn, or that even if I did, my life total might be low enough for my own {% mtglink "Ral, Monsoon Mage//Ral, Leyline Prodigy" alt="Ral" %} to ping me to death. Looking at a hand that would fizzle if the draws were bad but had a shot, I gritted my teeth and charged, accepting the risk of failure! In the end luck was on my side, and I completed the kill by playing right at the limit. The opponent could only helplessly show the 17 damage in hand that would have taken me out on the next turn.
> If I hadn't asked myself whether I'd die next turn and had taken the safer turn-three route, the outcome would have been completely different.

So being familiar with the opponent's deck type, knowing what disruption they may have, whether being disrupted would leave you completely stuck, and most importantly, whether you'll die next turn if you don't do it now: these are the focal points when practicing this deck. You can practice the combo itself against a wall, but when practicing with real people, if you want to review and learn, be sure to focus on these points.

### Sideboarding Approach

I personally really dislike copying a sideboard guide and mindlessly following it. To me, understanding why each sideboard card exists and when it should come in is what keeps you from panicking when you run into unexpected matchups or cards.

Storm is especially unusual here. Other decks' sideboards are usually hate cards for disrupting others. Only Storm has no interest at all in disrupting others; its sideboard exists entirely to keep others from disrupting us.

So to explain sideboarding, we first need to understand what Storm is afraid of.
1. **Spell-count limits and cards that restrict exile**:
   Public enemy number one! {% mtglink "High Noon" %}, {% mtglink "Deafening Silence" %}, {% mtglink "Damping Sphere" %}, {% mtglink "Mai, Scornful Striker" %}, {% mtglink "Soulless Jailer" %}, {% mtglink "Drannith Magistrate" %}, {% mtglink "Trinisphere" %}, and so on. Once locked under one of these, the whole deck basically can't move.
2. **Graveyard hate**:
   It slows the deck down somewhat, but isn't very fatal, and there are ways to handle it even without the sideboard.
3. **Counterspells and silence effects**:
   {% mtglink "Force of Negation" %}, {% mtglink "Orim's Chant" %}, and so on. Having your starting point countered or being cut off midway easily leaves you stuck for several more turns.

Once you understand these natural enemies, the sideboard list makes it easy to see how to board~

![](https://images.guildmagesforum.tw/posts/Modern-Ruby-Storm/153d96fd513e.webp)
As soon as the opponent lands one of our public enemies, we have almost no chance of winning, so these cards that sweep away hate cards are your saviors. Whenever the opponent may have those cards, bring in four or more answers according to the types they'll bring.

{% mtgcard "Orim's Chant" %}
Protects against counterspells, silence effects, and instant-speed graveyard wipes. Occasionally you can also kick it to save your own life.

If you're playing an event without open decklists, I'd suggest writing down on your sideboard notes beforehand which sideboard cards from the top ten popular decks are good against you. That way you'll know what to bring in to deal with them when boarding.

Once you know how to board, playing around the opponent's hate cards is also very important:
> Let's watch how the great Pierre Liebsch makes a brilliant escape and wins when the opponent can kill on the next turn, under an absolute lock with {% mtglink "Damping Sphere" %} + two {% mtglink "Tormod's Crypt" %} on the battlefield + {% mtglink "Ral, Monsoon Mage//Ral, Leyline Prodigy" alt="Ral" %} shut off by {% mtglink "Pithing Needle" %}!
> [Super exciting match video](https://youtu.be/OR6I2TPNtzw?t=2973)

### Matchup Analysis

- **Esper Goryo's**: Not easy
    *   *Pre-board*: Your key cards get hit by {% mtglink "Thoughtseize" %}, {% mtglink "Ruby Medallion" %} may run into {% mtglink "Force of Negation" %}, and {% mtglink "Ral, Monsoon Mage//Ral, Leyline Prodigy" alt="Ral" %} may die to {% mtglink "Solitude" %} or {% mtglink "Fatal Push" %}. But once you're over the hump, it's smooth sailing: if your cost reducer survives, after you go off the opponent can only throw up their hands and wait for you to finish performing.
    *   *Post-board*: Apart from a little graveyard hate, the opponent still basically revolves around various counterspells to disrupt you. Bring in {% mtglink "Orim's Chant" %} to make sure you can perform in peace!

- **Esper Blink**: Fairly favorable
    *   *Pre-board*: The opponent can probably only kill {% mtglink "Ral, Monsoon Mage//Ral, Leyline Prodigy" alt="Ral" %} and won't interact with you much. The deck is also on the slow side, so your life total usually isn't under much pressure. As long as you don't draw too badly and are a bit careful, there shouldn't be much of a problem.
    *   *Post-board*: They will have {% mtglink "High Noon" %}, so remember to bring in removal for it. They'll also have more counterspells, so you can bring in some {% mtglink "Orim's Chant" %}.

- **Izzet Prowess**: Very hard
    *   *Pre-board*: The opponent is super fast and your life total will be under huge pressure. Especially once they know you're on Storm, they'll mercilessly go all-in. But they basically have zero disruption for you either, so you can go all-in with peace of mind too. It becomes a pure race, so pray that you win the die roll~
    *   *Post-board*: The opponent brings in more counterspells, so they'll be a little slower. But that means you have to bring {% mtglink "Orim's Chant" %}, so you'll be slower too. In short, the key is what I said earlier: sense the danger and win as quickly as possible!

- **Mono-Green Broodscale (nicknamed "Lizard Blade" in Taiwan)**: Favorable
    *   *Pre-board*: Only {% mtglink "Vexing Bauble" %} may get in the way of {% mtglink "Ral, Monsoon Mage//Ral, Leyline Prodigy" alt="Ral" %}'s ultimate. Otherwise they're basically helpless against you. Just kill them before they assemble their infinite.
    *   *Post-board*: They'll have disruption like {% mtglink "Damping Sphere" %} or {% mtglink "Soulless Jailer" %}. Bring your artifact removal. Once those are gone, again you can perform as you please.

- **Affinity**: Favorable
    *   *Pre-board*: The opponent only has {% mtglink "Tormod's Crypt" %} and a few {% mtglink "Metallic Rebuke" %} to slow you down, so as long as you aren't beaten down by a turn-one or turn-two {% mtglink "Kappa Cannoneer" %}, you can perform happily with room to spare. Even if they do land it, you still have a chance to assemble the combo and win before dying.
    *   *Post-board*: You'll again run into {% mtglink "Damping Sphere" %} and a few counterspells. Bring your artifact removal squad; I think {% mtglink "Orim's Chant" %} is optional.

- **Boros Energy**: Fairly favorable
    *   *Pre-board*: You're probably only afraid of {% mtglink "Ranger-Captain of Eos" %} cutting you off and {% mtglink "Ral, Monsoon Mage//Ral, Leyline Prodigy" alt="Ral" %} getting killed. Otherwise the opponent basically can't interact with you.
    *   *Post-board*: Again there will be the annoying {% mtglink "High Noon" %}, so bring the demolition squad.

- **Eldrazi Tron**: Average matchup
    *   *Pre-board*: There's usually not much pressure on your life total; it mainly depends on how many {% mtglink "Trinisphere" %} the opponent runs main deck. Just be careful not to get stuck by having your graveyard cleared by {% mtglink "Kozilek's Command" %} when you cast {% mtglink "Past in Flames" %}.
    *   *Post-board*: There will be a pile of artifact disruption, so again bring the artifact demolition squad.

- **Dimir Frog**: Very hard
    *   *Pre-board*: They have a pile of counterspells and will counter you silly. You can only look for openings, such as when they tap out for {% mtglink "Psychic Frog" %}, and quickly combo off. Or if they don't counter your card advantage spells, see whether you can win through resources.
    *   *Post-board*: Bring in the full set of {% mtglink "Orim's Chant" %}, and again it's a battle of timing and resources.

- **Eldrazi Trudge**: Favorable
    *   *Pre-board*: As long as you don't face a turn-two {% mtglink "Emrakul, the Promised End" %}, you can probably win easily.
    *   *Post-board*: Same as against Mono-Green Broodscale, there will only be artifact disruption. Demolition squad, go~.

- **Boros Ponza**: Favorable
    *   *Pre-board*: If they have {% mtglink "High Noon" %} main deck and it's an open decklist event, it's harder, because they'll actively mulligan for it. You have no answer main deck, so it's simply GG. But Storm has been less popular lately, so some lists no longer run {% mtglink "High Noon" %} in the main deck or run very few. In that case it's an easy match. You have a pile of basic lands and aren't afraid of them blowing up lands at all.
    *   *Post-board*: Basically you're only afraid of {% mtglink "High Noon" %}. Please bring all of your enchantment removal.

- **Neoform**: Very hard
    *   *Pre-board*: They don't have much disruption, but on average they're faster than us. I often die to them assembling it on turn two. It's usually hard to win on the draw...
    *   *Post-board*: Bring in the full set of {% mtglink "Orim's Chant" %} to cut them off and buy time. Remember that you have to respond when they go to cast {% mtglink "Allosaurus Rider" %}. If you wait until they cast {% mtglink "Neoform" %} or {% mtglink "Eldritch Evolution" %}, it's too late and you just die...

- **Devoted Druid Combo**: Favorable
    *   *Pre-board*: The opponent has no disruption for you at all and usually isn't as fast as you.
    *   *Post-board*: At most they'll use {% mtglink "Abrupt Decay" %} on your cost reducer. If the opponent brings in {% mtglink "Crystal Barricade" %}, just go for {% mtglink "Stormscale Scion" %} instead.

- **Amulet Titan**: Favorable
    *   *Pre-board*: The opponent has no disruption for you at all, and you usually get going a turn faster than they do.
    *   *Post-board*: There will be some artifact disruption. Four cards from the demolition squad are enough.

There are many more decks that I can't list one by one, but I've done my best to cover the popular ones. After reading this, you should have a general idea of which types of decks are strong and weak matchups for this deck.


## Notes for Playing in Paper

Storm is a special deck. Because of its nature, it's simple to play online, but in paper there are a great many things that need special attention. So I've set aside a separate section for advice on playing Storm at paper events.

To play it well in paper, the key comes down to one word: **"clarity"**!

1. **Clear counting**
   You need to clearly record how much mana you have and what the storm count is. And don't forget, Ral looks at the number of instants and sorceries, while storm looks at all spells (including the opponent's), so you also have to track them separately, and it'll be very awkward if you mix them up.
   Normally people use dice because it's fastest and most convenient, but at competitive events I'd personally recommend recording these numbers with pen and paper. If the opponent bumps the table, intentionally or not, your dice may roll and you won't remember what the counters were. If handled badly, that could affect the outcome of the match.

2. **Clear zones**
   Storm sends a pile of cards to exile. There's only one exile zone, but the cards that go there have many different statuses: "castable until next turn", "must be cast this turn", "must be cast this turn, or it becomes Eldrazi Spawn", and "must be cast this turn, without paying its cost".
   So when playing in paper, be sure to prepare cards that label the zones!
   [See how Pierre Liebsch does it in this exciting match](https://youtu.be/OR6I2TPNtzw?si=40vrT8oYZTx_PJOa)
   Also, if you cast {% mtglink "Past in Flames" %}, clearly mark which cards gained Flashback at that moment. Exile them after use as you should, and don't mix later cards in with them.

3. **Clear communication**
   Storm involves a lot of using and manipulating the stack, so be sure to clearly tell the opponent how the stack is currently ordered, what you're doing now, and so on.
   For example, for {% mtglink "Ral, Monsoon Mage//Ral, Leyline Prodigy" alt="Ral" %}'s coin flip, people very often roll a die instead in actual play. But every time you roll, you must clearly announce which results mean a successful flip.
   This happened to me: normally I announce every time that an odd number means a successful flip. In one round, I said so when I rolled on the previous turn, but forgot to say it before rolling on the next turn, and the opponent protested that I hadn't announced it beforehand, so that roll didn't count. If you missed a crucial roll and lost because of this, it would be a great pity and very upsetting. So please be sure to announce it clearly every time.

## Conclusion

Storm may not be the strongest deck, nor the most consistent. But it's definitely second to none in fun and the feel of piloting! And because it's relatively low-profile and inexpensive, yet has a fighting chance against any deck, using it to ambush a tournament may pay off wonderfully!

If you also like this kind of brain-burning combo deck, Ruby Storm is absolutely worth a try!

## Appendix: MIT#13 Afterword
## MIT#13 Card Choices and Metagame Adjustments

Modern is in a relatively balanced state right now, so when preparing, choosing a deck that targets the meta is very important.

Opening up the meta win rate chart, the decks with the highest win rates at the time were: **Broodscale**, **Rakdos Moonshadow**, **Amulet Titan**, **Living End**, and **Azorius Chant**. Of these, except for Azorius Chant, a natural nemesis that is completely unbeatable, Storm has a fighting chance in every matchup! In particular, it's favored against Broodscale, which I predicted there would be a lot of. On top of that, it's the deck I've practiced the most and am most proficient with, so this time I resolutely chose Storm for battle!

### Why the Red-Green Version?

![](https://images.guildmagesforum.tw/posts/Modern-Ruby-Storm/157cde59ca39.webp)
[MIT#13 red-green Storm decklist](https://melee.gg/Decklist/View/5d7266b7-b261-4c4f-88d0-b4f3010db905)

Unlike the earlier red-white list, I deliberately tuned the deck into a **red-green version** to target the tournament metagame, for three main reasons:

1. **The metagame no longer suits white protection**: Because Azorius Control has turned into a Chant-style lock deck, {% mtglink "Orim's Chant" %} has completely lost its effect, and there are hardly any matchups left where it's right to bring it in.
2. **Stronger cards against discard and counterspells**: Because of Rakdos's impressive win rate, the already considerable number of {% mtglink "Thoughtseize" %} in the field shot up. {% mtglink "Veil of Summer" %} not only fights discard spells very well, but is also very useful when you do run into counterspells. Replacing {% mtglink "Orim's Chant" %} with it is perfect.
3. **Flexibility against hate cards in game one**: Because decklists were open, if the opponent has hate cards such as {% mtglink "High Noon" %} or {% mtglink "Trinisphere" %} in the main deck, they may very actively mulligan for them. After all, if the old white-splash version runs straight into these hate cards in game one, you just scoop up your cards and concede. But with the green-splash version, you can very naturally include {% mtglink "Boseiju, Who Endures" %} in the main deck, so you can fight back without lowering the deck's power! (Occasionally you can also use it to take apart [Urza's furniture](https://scryfall.com/search?as=grid&order=name&q=%28type%3Amine+OR+type%3Apower-plant+OR+type%3Atower%29+%28game%3Apaper%29+prefer%3Abest))

### Sideboard Tech and Tournament Recap

Finally, I added a little idea of my own to the sideboard: {% mtglink "Defense Grid" %}, the best weapon I could think of against Azorius Chant. Sadly, in the crucial sixth round when I was 4-1 (a win would have put me in the top 8), I happened to run into the Azorius Chant deck I least wanted to face. {% mtglink "Defense Grid" %} did work quite well, but still couldn't overturn that huge disadvantage, and I finished tenth with a **5-2** record.

Not making the top 8 is certainly a pity, but I'm very glad I chose to play this deck, because it's a fun mixture of emotions~ Every time an opponent opened the decklist, the first thing they said was almost always: "Damn! Who on earth plays this deck?", paired with a look of surprise.

Then I start thinking and looking for the best timing and way to go off, that brain-racking process of exploration; and finally, there's the thrill of going off without knowing what the next card will be. With all these emotions woven together, even after getting up early and playing all day, I didn't feel tired at all. Instead I felt the satisfaction of having truly played many fun games!

After MIT#13, I recommend it to you even more strongly: Storm is really fun, it's also quite strong, it's cheap, and you can even practice it by yourself at home.

**It's a great deck. Why not play it?**


![](https://images.guildmagesforum.tw/posts/Modern-Ruby-Storm/2963276c0284.webp)

---
title: "黑白補血套牌分享—怎麼可以又補又抽"
date: "12/15/2026, 9:56:49 PM"
preview: false
categories:
  - "Construct"
  - "Standard"
authors:
  - "T1BloodMoon"
cover: "https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/74d8c6f6ae77-cover.jpg"
thumbnail: "https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/74d8c6f6ae77-cover.jpg"
excerpt: "摔了整季才拿資格，新賽季卻一場通關：我的黑白補血實戰全攻略"
---

## 前言

嗨，我是終曲，那個被說只會打組合技的玩家。我在第十四輪標準賽季期間，使用了五套截然不同的套牌（全知全能、白綠地落、艾斯波忍者、藍黑中速）去打比賽，最終鎖定了「黑白補血」作為我對台北環境的最終解答。不幸的是在八強摔了N把，最後還是靠打現開輪抽才拿到資格。

輾轉來到了第十五賽季的第一場[ALG的MITQ](https://www.facebook.com/share/p/1FXPhVvQzw/)，雖然當時完全猜錯環境，我原本預估藍黑中速、藍白／紅白雙色的 Momo 會多於四色控制，結果害得同行的友人帶著藍白Momo被控制一頓爆打；但也多虧我朋友那宛如磁鐵般的強大吸引力，幫我吸走了所有控制，讓我當天的走位彷彿自己挑過似的。除了「[全知](https://guildmagesforum.tw/Standard-4C-Omniscience-Combo/)」我相對沒有互動性以外，其他對局都是五五開甚至優開，最終也順利拿下冠軍，一場就取得資格！當天除了開心請朋友吃頓飯之外，肯定也少不了被我們[豬鼻子的mtg世界](https://guildmagesforum.tw/authors/cephille/)熱情邀稿，這就是這篇文章的誕生過程。接下來，我會將我對黑白補血所知的一切與實戰細節，無私分享給大家。

> 順帶一提，[那位被控制爆打的Momo玩家](https://www.facebook.com/share/p/1CvFUR7vTF/)，隔天就拿著Looting爆打控制順利取得資格，還展示了甚麼叫維持墳場一張牌，進戰鬥躁狂三個戰階的頂級操作。



## 卡表

[牌表連結](https://www.mtggoldfish.com/deck/8070018#paper)

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/e49560027668.webp)

## 單卡解析

### 補血小夥伴

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/c11068925c0a.webp)

以上五位是這套牌得以運作的核心關鍵，但凡場上沒有任何一隻，整副套牌就會完全轉不動。因此在每一次起手的調度選擇上，我都會盡量確保手牌至少有一張補血源才會 Keep。

接下來有兩張牌要特別講解一下

{% mtgcard "Haliya, Guided by Light" %}

雖然剛剛有提到起手會希望有一張補血源才Keep，但Haliya算是起手優先級小於其他四張的單卡，那為什麼又要放滿四張，而不是選擇 {% mtglink "Liliana the Faultless" %} 或是 {% mtglink "Aunt May" %} 呢？主要是因為她同時也是非常關鍵的補牌手段。

這邊要特別注意規則細節：她的「回合結束時」觸發寫法比較特別，不管這回合有沒有補到三滴血，她都會觸發並上堆疊。也就是說，就算你在主回合只補了兩滴血，只要在結束階段靠著 {% mtglink "Moseo, Vein's New Dean" %} 或是 {% mtglink "Lunar Convocation" %} 額外補血、湊滿三滴血的條件，結算時Haliya依然可以抽牌！這一點在實戰中非常關鍵。


{% mtgcard "Case of the Uneaten Feast" %}

這張案件的偵結（Solved）效果也是這套牌運作的重要引擎，這部分我們等等會再提到。特別拉出來講，是因為它與 {% mtglink "Haliya, Guided by Light" %} 的判定邏輯不同：偵結必須在主回合內補滿五滴血，回合結束階段才會觸發上堆疊；在回合結束階段才補到的血量，是不會計入偵辦（To solve）條件中的，千萬別算錯了。

而這張牌之所以至關重要，更在於它偵結後的異能——「犧牲此案件：本回合中，你可以從你的墳墓場中施放生物咒語」。這簡直是中後期打資源戰或面對掃場時的「核彈級復活手段」！在進入僵局或吃掃場後，只要在主回合補滿 5 點血（往往靠一兩隻補血小夥伴加上其他生物進場就能輕鬆達成），一旦案件偵結，之後的任一回合你就能直接犧牲它，從墳場一口氣把那些死掉的兩費強力夥伴、補血源甚至是關鍵打點成堆拍回戰場。這不僅是一張補血引擎，更是這套牌最可怕的終端資源爆發點。

### 兩費強力夥伴

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/0658b03090b4.webp)

{% mtgcard "Amalia Benavides Aguirre" %}

{% mtglink "Amalia Benavides Aguirre" alt="阿罵" %} 作為本套牌的關鍵物理輸出兼濾牌引擎，在補血體系中是極強的存在。只要長個兩三回合，標準賽制內大概就沒有生物打得贏她了。

要注意的點是：
1. 她必須在勘察（Explore）後的力量剛好達到 20 整才會觸發掃場（21、22 都不行）。無論你是 19 攻翻到非地牌加到 20，或是 20 攻翻到地牌維持 20，都會直接消滅所有擋路的生物，這時候大膽 A 過去就對了。

2. 實戰中的正常結算流程應該是：「複數補血觸發上堆疊 → 第一個補血結算 → 觸發阿罵勘察 → 下一個補血結算 → 再觸發阿罵勘察」。過程中務必確認對手是否要在任何可回應的節點中間插入回應；只有在確認對手無法回應或選擇不回應時，才可以省略中間步驟，改成先把血量一口氣補完，再連續進行多次勘察。

{% mtgcard "Starscape Cleric" %}

本套牌的「異次元輸出擔當」。只要成功進場並活到補血結算，就會造成無法避免且極度可觀的傷害——試想場上有三隻補血源，繁生（Offspring）進場直接補六打十二，你看有多爽！

簡單教大家一個速算記法：如果對手無法回應，繁生進場就是「場上有 X 隻補血源就補 2X 血，並扣對手『蝙蝠數量 × 2X』的血量」（一般情況就是直接打 4X）；不過如果對手手上有解牌，在補血結算前先殺掉他的話，就不會有這波異次元傷害了。

{% mtgcard "Enlightened Confidant" %}
補牌好夥伴之一，讓你邊補血邊補牌，是讓你在對局中完全不缺資源的存在。

需要注意的是，你必須在「主回合」內補過血（但凡一滴都行），回合結束時才會觸發刺探；而且就算只補了一滴血，翻到地牌一樣可以直接進墳並展示上手。


{% mtgcard "Lunar Convocation" %}

另一張補牌夥伴，同時也是異次元打點製造機。血量在這套牌裡多到不知道該怎麼花，只要有這張結界在場，就能每回合用兩費加兩滴血換取手牌資源，用資源硬生生壓死對手。

記得它的第一個異能只關注你「主回合是否補到血」，有補就會扣對手一滴；第二個異能則同時關注主回合是否「補過血」且「扣過血」，兩者皆達成才會生出蝙蝠。


{% mtgcard "Salt Vampire" %}

最後是《[星艦迷航記](https://scryfall.com/sets/trk)》加入的新夥伴，作為比[深窟蝙蝠](https://scryfall.com/card/lci/102/deep-cavern-bat)還要過分的存在，直接放逐讓玩家不用擔心把牌棄進墳場後，還要面對挖墳或返照的壓力。雖然對手會因此補抽一張，但——他如果抽到地呢？

### 挖墳重複利用

{% mtgcard "Moseo, Vein's New Dean" %}

身為現任靡華學院的院長，會使點死靈術也是很合理的吧！在這套牌裡只要配合一張補血源，回合結束時就能從墳場復活一張前面介紹的「兩費強力夥伴」。無論是二回不幸被康掉的 {% mtglink "Amalia Benavides Aguirre" %}，或是剛下來就被殺掉的 {% mtglink "Salt Vampire" %} 復活再看對手一張手牌，資源差距直接拉開超級香。

> 順帶一提，院長的生物類別有邪術師（Warlock），所以不能被 {% mtglink "Shoot the Sheriff" %} 殺掉，因為他壞壞。

{% mtgcard "Raise the Past" %}

這張算是我的個人魂牌，常態構築應該不會放，但我就是享受一口氣把墳場一堆生物連同 {% mtglink "Starscape Cleric" %} 一起拉回來、直接把對手送走的快感。

### 解牌

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/c67e1caf3141.webp)

目前普遍構築都是放兩到三張 {% mtglink "Erode" %} 。多放 {% mtglink "Seam Rip" %} 是我當時預判 ALG 環境所做的調整，不過現在也有不少人跟我一樣採用 2-2 的配置。

### 至關重要的地牌

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/1c51c8876321.webp)

地牌之所以要特別拉出來講，是因為這套牌有個很關鍵的機制在於「主動扣血」，這樣才能觸發 {% mtglink "Lunar Convocation" %} 生出蝙蝠。尤其是 {% mtglink "Starting Town" %} ，能讓你每回合穩定只花一點血量就生出一隻飛兵或阻擋者，順便補足 {% mtglink "Haliya, Guided by Light" %} 的抽牌條件、或是讓 {% mtglink "Amalia Benavides Aguirre" %} 再長大一點，一來一回之間差距就拉開了。

### 我的備牌選擇

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/cb609ee8f635.webp)

以下分成幾類：

**1. 功能性生物**

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/b5098527b594.webp)

* {% mtglink "Cathar Commando" %} 是作為我這套拆神器結界的生物選擇，目標有像是 {% mtglink "Torpor Orb" %} 、 {% mtglink "The Naked Time" %} 跟 {% mtglink "Earthbender Ascension" %} 之類的。另外有幾個替代方案等等會提到。
* {% mtglink "Salt Vampire" %} 正編二、備牌二，打控制對局直接上滿四張。
* {% mtglink "Crystal Barricade" %} 用來對付紅快與目前主流的勇德犧牲，最大的亮點是能賦予玩家自身「辟邪」。
* 最後是 {% mtglink "Enduring Innocence" %} ，對付中速與控制時用來補充手牌的續戰引擎。

**2. 干擾用牌跟解牌**

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/f71b8a6c2bc7.webp)

* {% mtglink "Ghost Vacuum" %} 是墳場干擾，用於打藍黑蜘蛛人體系跟內戰。
* {% mtglink "Pyrrhic Strike" %} 兼顧解大怪與拆神器結界的萬用解牌。
* {% mtglink "Day of Judgment" %} 用來清理橫向展開的套牌，像是雙色 Momo 強攻。
* {% mtglink "Duress" %} 打控制專用。

**3. 其他**

{% mtgcard "Decorum Dissertation" %}

這張在打中速或控制時都非常好用，無論是補充手牌資源，抑或是用來收掉對手僅存的血量都很不錯。


### 可替換選用備牌

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/1b47993601fb.webp)

以上三張都是干擾神器與結界的解牌生物，環境中都有人採用；我個人比較偏好 {% mtglink "Cathar Commando" %} 的閃現時機與 3 點攻擊力。

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/014d189fa4da.webp)

這兩張偏重功能性： {% mtglink "Enduring Tenacity" %} （黑蛇）就像是能復活、逼對手解兩次的 {% mtglink "Starscape Cleric" %} ； {% mtglink "Bloodthirsty Conqueror" %} 則是可以跟 {% mtglink "Starscape Cleric" %} 或黑蛇達成「無限扣血補血循環」的組合技生物。

{% mtgcard "Space-Time Anomaly" %}

用來打控制的另一個終端，但我自己實際測試下來並沒有很喜歡就是了。

{% mtgcard "Vicious Rivalry" %}

如果台灣環境有比較多的潔斯凱神器套牌，我就會改放這張順便掃掉大量神器；否則帶 {% mtglink "Day of Judgment" %} 就很夠用了。

## 賽場小撇步

順便分享一個實體比賽的記血小撇步：在記血紙上，可以在每回合結束時、於最後的血量底下畫上一條槓，代表上一回合結束時的血量。這樣到了下一回合結束要結算時，只要對照上一條槓，就能很清楚地算出這回合到底補了幾滴、有沒有扣血，計算起來會舒服很多！

> 另外建議多準備幾張記血紙，我曾經有一局BO3用掉兩張紙的經驗XDD

![](https://images.guildmagesforum.tw/posts/Standard-Orzhov-Lifegain/fa4ddc4d00b7.webp)

## 結語
從上一季在八強門前連摔好幾把，到這一季在賽場上意外靠著「吸走控制的好朋友」一路過關斬將拿下資格，這套黑白補血陪我走過了相當峰迴路轉的一段旅程。

很多人對補血套牌的印象還停留在「只會無腦加血拖時間」，但這副套牌其實更像是一台精密運作的資源與組合技機器——你需要精算每回合的補血量、堆疊順序，甚至連扣自己血量的細節都要斤斤計較。希望這篇心得能幫助到對這套牌有興趣的玩家，無論是想體驗這種「血量好多、手牌好多、對手好絕望」的掌控感，或是在賽場上遇到時能更清楚它的運作邏輯與破綻，都能從此文中有所收穫。我們下個賽場見！
# [Copycat]

* **CTF Name:** idktheCTF 2026
* **Category:** OSINT
* **Challenge Author:** ForeverFlames
* **Writeup Author:** Nakata Christian (n4ct) - TCP1P
* **Solve Date:** December 28, 2026

---

## Challenge Description

> Satoshi Nakamuda is a recluse. Last spring he climbed Mt. Fuji, made a deal with something he shouldn't have, and went silent. These were his last three public posts, word for word: "The highest point in Japan is breathtaking!" "Please leave me. Let me live my finals days." "Factum est. Nunc me in pace relinquite."

> Now three accounts on a small Bitcoin forum say they are him. One of them is just a fan with a good ear. He says he lives in Osaka. He doesn't. Your task: find the city he really lives in.

> https://blockhearth-forum.idktheflag-satoshi-returns.workers.dev

> Flag format: idk{city} (lowercase, no spaces, e.g. idk{newyork})

**Attachment:** [Link](https://blockhearth-forum.idktheflag-satoshi-returns.workers.dev)

---

### Step 1: Initial Triage

We're given a link that goes to a Bitcoin forum with `satoshi_nakamuda` as the newest member. Our goal is to find what city he really lives in.

![Homepage](img/copycat-homepage.webp)

### Step 2: Finding the City

When I clicked his name, I could see his profile and all recent posts by him.

![Profile](img/copycat-satoshi.webp)

Because we're looking for a place, I clicked a topic related to places, which is `Living in Japan on sats?`. In there, I could see that there are 3 names related to `Satoshi Nakamoto`, the king of opsec and also the founder of Bitcoin whose identity has remained unknown for about 18 years since his first appearance in a white paper about Bitcoin.

So which one are we investigating now? `satoshi_nakamuda` or `nakamuda` or `S.Nakamuda`? The description said `He says he lives in Osaka`, so let's go with the only one who said he lives in Osaka, which is `S.Nakamuda`. In this topic, he only mentioned 3 places:

1. Osaka
2. Namba
3. old star-shaped fort

### Step 3: Investigating the Places

I tried to submit `idk{osaka}` and `idk{namba}`, but they were the wrong flags. Well, I had predicted it couldn't be this easy, and I saw something interesting earlier that looks like a `blunder` from `S.Nakamuda`.

![Blunder](img/copycat-blunder.webp)

He said he walked past an `old star-shaped fort`. Btw, `idk{hakodate}` is also wrong (`Goryokaku` is a five-pointed star fort in `Hakodate`). Now, what is this `old star-shaped fort`? This is too generic to find a city with only this clue. So we need to investigate further.

`S.Nakamuda` once said that he had `crab cakes` for lunch and they were better than ramen. I'm a weeb myself and I don't remember any `crab cakes` in Japan.

![Crab Cake](img/copycat-crabcake.webp)

When I searched for `crab cakes` on Google, I found this [Wikipedia](https://en.wikipedia.org/wiki/Crab_cake) page about it. There, we can see that a crab cake is a variety of fishcake popular in the `United States` and traditionally associated with the Chesapeake Bay, in the state of `Maryland`.

![Wiki](img/copycat-wiki.webp)

### Step 4: The Fort

Then I searched `old star-shaped fort in maryland` and found this.

![Google](img/copycat-search.webp)

And `Fort McHenry` is indeed a star-shaped fort!

![Fort](img/copycat-fort.webp)

When I submitted `idk{baltimore}`, it was correct!

**Flag:** `idk{baltimore}`

**BONUS!!**

SO what is the `big flag` that S.Nakamuda said? Search for `fort mchenry flag` and you'll find a [Wikipedia page](https://en.wikipedia.org/wiki/Star-Spangled_Banner_(flag)) that says:

> The Star-Spangled Banner, or the Great Garrison Flag, was the garrison flag that flew over Fort McHenry in Baltimore Harbor during the naval portion of the Battle of Baltimore during the War of 1812.
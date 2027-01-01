# [Pottuh]

* **CTF Name:** idktheCTF 2026
* **Category:** OSINT
* **Challenge Author:** Anna
* **Writeup Author:** Nakata Christian (n4ct) - TCP1P
* **Solve Date:** December 26, 2026

---

## Challenge Description

> Harry Potter: oi, Ronald! Went to the park today to feel closer to my mothuh. Bet you can’t find it!

**Attachment:** `1.jpg`

![1.jpg](img/pottuh-1.webp)

**Attachment:** `2.jpg`

![2.jpg](img/pottuh-2.webp)

---

### Step 1: Reverse Image Search

Let's do reverse image search on `1.jpg`.

**RIS Results**

![RIS Result](img/pottuh-ris.webp)

We got a Facebook post featuring a very similar park to `1.jpg`. It says `Lily Park` in `Brevard`. This post also says `Garden Club by the Sea` received an award.

![Facebook Post](img/pottuh-fb.webp)

### Step 2: Finding the Park

Now, what is `Brevard`? In USA, Brevard refers to two locations: `Brevard county in Florida` and `Brevard City in North Carolina`. So which one is the correct one? Search `garden club by the sea` on Google and we'll get [this website](https://www.gardenclubbythesea.com/). In the website, they say this club is based in `Florida`.

![Club Website](img/pottuh-web.webp)

Alright, we got the location: `Lily Park in Indialantic, Florida`. Search `lily park indialantic florida` and we'll get this park.

![Park](img/pottuh-gmaps.webp)

![Street View](img/pottuh-street-1.webp)

Look similar enough but I don't see the flag decoration. And when I go forward a bit, voila there it is!

![Exact Park](img/pottuh-street-2.webp)

**Flag:** `idk{lilypark}`

**BONUS!**

Actually, we can solve this by just 1 step. One small detail that I ignored because I thought it was just a normal decoration. What is it? It is the `gnome` right in front of my eyes! It says `Lily Park` LOL. Well, pay more attention to small details next time I guess.

![Gnome](img/pottuh-gnome.webp)

**BONUS AGAIN!**

When I tell my friend about this challenge and about the gnome, he told me something that make me shocked. The flag is always right in front of my eyes from the beginning even before I open those two picture. The description says `Went to the park today to feel closer to my mothuh`. And Harry's mother is `Lily Potter` **._.**
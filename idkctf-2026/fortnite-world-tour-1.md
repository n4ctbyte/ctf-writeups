# [Fortnite World Tour 1]

* **CTF Name:** idktheCTF 2026
* **Category:** OSINT
* **Challenge Author:** Velta
* **Writeup Author:** Nakata Christian (n4ct) - TCP1P
* **Solve Date:** December 26, 2026

---

## Challenge Description

> i really like fortnite and im trying to find really cool places around the world. i heard theres a place named after a fortnite location near here! can you tell me where i am? Flag format: idk{fortnite_location_state}

**Attachment:** `chall.png`
![Fortnite World Tour 1 Challenge Image](img/fortnite-world-tour-1.webp)

---

### Step 1: Finding the Country

As always, let's do a reverse image sear- nah nah I'll try to not use reverse image search this time. Let's actually analyze the image. Because surprisingly, this image contains far more details than I thought at my first sight. Let's dive into it!

First, let's find the country. This is the easy part because it's obviously `USA`. Why? Let me explain below.

**Master Image (We will use this image very often)**

![Details](img/fortnite-world-tour-1-details.webp)

Look at these two signs: `STOP` (red square) and `right turn only` (dark blue square). Stop signs like this are found almost everywhere, but this black-on-white ONLY design is much more distinctive. It is typical of the `USA` and `Australia`, which each have their own MUTCD named standard (the US Manual on Uniform Traffic Control Devices, and Australia's AS 1742, Manual of Uniform Traffic Control Devices).

**USA sign**

![USA right turn only sign](img/fortnite-world-tour-1-usa.webp)

**Source:** [Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_MUTCD-influenced_traffic_signs#Mandatory_or_permitted_actions)

**Australia sign**

![Australia right turn only sign](img/fortnite-world-tour-1-aus.webp)

**Source:** [Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_MUTCD-influenced_traffic_signs#Mandatory_or_permitted_actions)

Just from one `right turn only` sign, we can narrow almost 200 countries down to two strong candidates: `USA` and `Australia`. That's how useful this `MUTCD` style sign is!

So why `USA` and not `Australia`? Look at the `right turn only` sign again. It tells drivers leaving this exit to turn right into the nearest lane, so traffic in that lane flows from left to right. That means this country drives on the **right** side of the road, while `Australia` drives on the **left**. The cars in the light blue square (right) and pink square (left) also fit this direction.

**Australia driving side**

![Australia driving side](img/fortnite-world-tour-1-drive-side-aus.webp)

**Source:** [PlonkIt](https://www.plonkit.net/australia)

**USA driving side**

![USA driving side](img/fortnite-world-tour-1-usa-driving-side.webp)

**Source:** [PlonkIt](https://www.plonkit.net/united-states)

Need more proof that this is USA? Enjoy!

1. Look at the `white square` in the `Master Image`. That is a thin metal signpost with many small holes.

![USA thin signposts](img/fortnite-world-tour-1-thin-pole.webp)

**Source:** [PlonkIt](https://www.plonkit.net/united-states)

2. Look at the `yellow square`. The license plate is short compared to European license plates.

![USA short license plate](img/fortnite-world-tour-1-license.webp)

**Source:** [PlonkIt](https://www.plonkit.net/united-states)

So `stop sign` + `right turn only sign` + `drive on right` + `thin metal signpost with many small holes` + `short license plate`, the answer is `USA`!

Now we've got the country! Let's narrow it down to the state. Spoiler: I found something incredible while trying to analyze the image to get the state.

### Step 2: Finding the State

Look at the license plate once again. Looks like it is white. But there are so many states that use white license plate.

**License plate in USA**

![USA states license plate](img/fortnite-world-tour-1-license-plate.webp)

While looking at the photo once again, I noticed 2 things:
1. This place has tropical or subtropical climate because of the lush and green vegetation, not like other USA states that have dry and mediterranean climate.

2. This one is huge and I hate myself for not noticing it earlier. What is it? It's the palm tree (well, I think so)! Look at the top right of the photo and you'll see a tree sticking out higher than the trees around it. We can only see its leaves, but my gut says it's a palm tree. Palm trees grow in several US states, but the first ones that popped into my head were `Florida` and `Hawaii`!

**Palm Tree (orange square)**

![Details](img/fortnite-world-tour-1-details.webp)

### Step 3: The Exact Location

Okay so we got the state candidates, which are `Florida` and `Hawaii`. I'll start with Florida because Hawaii usually gives off these "island-ish" vibes, and this place doesn't. Now look at the big red sign in the green square. It says `LUCK` something! So let's search for "florida luck" on Google Maps and we'll get these places.

![Gmaps search](img/fortnite-world-tour-1-gmaps.webp)

`Lucky Strike` looks promising so let's check its logo.

![Lucky Strike logo](img/fortnite-world-tour-1-lucky.webp)

Yep! The red background and white letters match! Now let's examine the `Lucky Strike` locations in `Florida` one by one. And on the second attempt, BOOM, I got the right one!

**Exact spot**

![Lucky Strike Boca Raton](img/fortnite-world-tour-1-lucky-strike.webp)

And there are our palm trees! The red square is where the photo was taken and the blue square marks the palm trees.

![Palm trees](img/fortnite-world-tour-1-palm.webp)

**Coordinate:** `26.3632797,-80.125903`

### Step 4: Finding the Fortnite Location Name

After looking around `Lucky Strike`, I didn't find any places named after a Fortnite location. So I chose to brute-force it with Google Maps search bar. I try to search for things like `boca raton florida golden grove`, `boca raton florida frosted flats`, etc. Eventually I got the right one: `boca raton florida paradise palms`! Btw I used [this](https://fortnite.fandom.com/wiki/Named_Locations) website to see all the Fortnite location names.

![Paradise Palms Florida](img/fortnite-world-tour-1-paradise-palms.webp)

But when I clicked it, I still couldn't find any pin that said `Paradise Palms`. Well, I submitted `idk{paradise_palms_florida}` to the CTF platform anyway and it said correct, so we're good to go!

**Flag:** `idk{paradise_palms_florida}`

**BONUS!!**
I still wanted to know what this `Paradise Palms` actually was, so I tried to look around using Street View and yep, I found it [here](https://www.google.com/maps/place/Paradise+Palms,+Boca+Raton,+FL+33486,+USA/@26.3557765,-80.128781,6a,45.8y,143.57h,86.05t/data=!3m7!1e1!3m5!1sv3Emd2Z6KLmHFpD5aS1wQw!2e0!6shttps:%2F%2Fstreetviewpixels-pa.clients6.google.com%2Fv1%2Fthumbnail%3Fcb_client%3Dmaps_sv.tactile%26w%3D900%26h%3D600%26pitch%3D3.9524981886498978%26panoid%3Dv3Emd2Z6KLmHFpD5aS1wQw%26yaw%3D143.56662208995405!7i16384!8i8192!4m15!1m8!3m7!1s0x88d91ddb8abcb70f:0xb946c223ba81a303!2sParadise+Palms,+Boca+Raton,+FL+33486,+USA!3b1!8m2!3d26.3534111!4d-80.1261552!16s%2Fm%2F048s9c2!3m5!1s0x88d91ddb8abcb70f:0xb946c223ba81a303!8m2!3d26.3534111!4d-80.1261552!16s%2Fm%2F048s9c2?entry=ttu&g_ep=EgoyMDI2MTIxNi4wIKXMDSoASAFQAw%3D%3D)!

![Paradise Palms Boca Raton Florida](img/fortnite-world-tour-1-bonus.webp)
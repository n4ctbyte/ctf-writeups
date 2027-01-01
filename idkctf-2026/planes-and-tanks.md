# [Planes and tanks]

* **CTF Name:** idktheCTF 2026
* **Category:** OSINT
* **Challenge Author:** The Blank
* **Writeup Author:** Nakata Christian (n4ct) - TCP1P
* **Solve Date:** December 26, 2026

---

## Challenge Description

> I was competing at an event and when I got there the had a ton of cool military equipment.
> Flag: latitude, longitude-name of the event name
> Flag format idk{xx.xx,xx.xx-it_will_be_five_words}

**Attachment:**

1. `1.jpg`

![1.jpg](img/planes-and-tanks-1.webp)

2. `2.jpg`

![2.jpg](img/planes-and-tanks-2.webp)

---

### Step 1: Initial Triage

Okay so I don't think RIS will give us a useful result and yep when I did RIS on both whole photos, I didn't find anything useful. So we need to analyze these photos manually. This place looks like a park and we can also see stadium seats.

### Step 2: Finding the Country

When analyzing these photos, they give USA vibes because of the military vehicles in the park, the brown hair, and this is an English-speaking country (look at the shirt).

**Brown Hair**

![Brown Hair](img/planes-and-tanks-brown-hair.webp)

**Shirt**

![Shirt](img/planes-and-tanks-shirt.webp)

And when I analyzed `2.jpg`, I found this!

![USA Flag](img/planes-and-tanks-flag.webp)

Yep this is `USA`!

### Step 3: Finding the State

But what state? I think this license plate will give me the answer.

**License Plate**

![License Plate](img/planes-and-tanks-license.webp)

I then used this [spreadsheet](https://docs.google.com/spreadsheets/d/1P7LRYb13phYIYWlu4KSXxTosMGV44tHFU_EgqQvEXVQ/edit?gid=0#gid=0) to match the license plate. I opened the spreadsheet and I already found two strong candidates which are `Alabama` and `Alaska` but Alaska usually doesn't have this greenery so I went with `Alabama`.

Next, I did RIS on the plane and found out that this plane is `A-7D`.

![Jet](img/planes-and-tanks-jet.webp)

Then I searched for `A-7D` and found this [Wikipedia](https://en.wikipedia.org/wiki/LTV_A-7_Corsair_II) page. Go to the `Aircraft on display` section and we'll find a new [Wikipedia](https://en.wikipedia.org/wiki/List_of_surviving_LTV_A-7_Corsair_IIs) page that lists all `A-7D` or `LTV A-7 Corsair II` on display around the world.

Search for the keyword "alabama" and we'll find out that only two parks in Alabama have this aircraft on display, which are:

1. 73-1010 – Veterans Memorial Park, Alexander City, Alabama
2. 159261 – Veterans Memorial Park, University Mall, Tuscaloosa, Alabama

Let's go with number 1 first.

### Step 4: Finding the Park

I searched for `"73-1010" "alexander city"` on Google and found this [pdf](https://www.alexandercityal.gov/media/24676) stating that `A-7D` is on display at the `Charles E. Bailey Sportplex Veterans Memorial` which is at `32.9229293,-85.9802913` on Google Maps.

### Step 5: The Competition

I searched `competition 2026 in Charles E. Bailey Sportplex` and found `Lake Martin Invitational Marching Contest`.

![Contest](img/planes-and-tanks-competition.webp)

I submitted `idk{32.92,-85.98-lake_martin_invitational_marching_contest}` and the web said `incorrect` so I moved the coordinates a bit and the flag became `idk{32.92,-85.97-lake_martin_invitational_marching_contest}` and it said `correct`! Btw, I always move the coordinates a bit for geoint challenges whenever coordinates are involved.

**Flag:** `idk{32.92,-85.97-lake_martin_invitational_marching_contest}`
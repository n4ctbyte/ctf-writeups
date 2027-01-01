# [Fortnite World Tour 2]

* **CTF Name:** idktheCTF 2026
* **Category:** OSINT
* **Challenge Author:** Velta
* **Writeup Author:** Nakata Christian (n4ct) - TCP1P
* **Solve Date:** December 27, 2026

---

## Challenge Description

> that was fun! but heres a new one, i hopped on a plane and to get here. i hear the location has good food! where am i? Flag format: idk{fortnite_location_country}

**Attachment:** `chall.png`
![Fortnite World Tour 2 Challenge Image](img/fortnite-world-tour-2.webp)

---

### Step 1: Finding the Country

First, let's determine what country this is. At first glance, this looks like `China` but we need proof. Let's do a reverse image search on the purple thing on the right side of the image.

**RIS Result**

![RIS Result](img/fortnite-world-tour-2-ris.webp)

Click the `Wikipedia` result and we'll see that this is something related to `Guangzhou Metro`.

![Wikipedia](img/fortnite-world-tour-2-wikipedia.webp)

Maybe an entrance? Because in China, underground stations are common.

![Google Search Guangzhou Metro](img/fortnite-world-tour-2-station.webp)

And yep! This is a `Guangzhou Metro Entrance`. So we are indeed in China.

### Step 2: The Flag

Because the flag only requires the country name, not the city, and this challenge has unlimited attempts, we can brute-force the flag by submitting the names from [this website](https://fortnite.fandom.com/wiki/Named_Locations) one by one. And because `Fortnite World Tour 1` uses a location name from `Fortnite: Battle Royale - Athena`, let's start from here as well for this challenge.

After a few tries, I got the right answer and it's indeed on the Athena map, which is `Tomato Town`! And here is `Tomato Town` in Google Maps, a fast food restaurant which matches the description's hint that `the location has good food`.

![Tomato Town](img/fortnite-world-tour-2-maps.webp)

**Flag:** `idk{tomato_town_china}`
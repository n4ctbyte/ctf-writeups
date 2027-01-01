# [Fortnite World Tour 3]

* **CTF Name:** idktheCTF 2026
* **Category:** OSINT
* **Challenge Author:** Velta
* **Writeup Author:** Nakata Christian (n4ct) - TCP1P
* **Solve Date:** December 28, 2026

---

## Challenge Description

> okay that was yummy! now lets go the scenic route. there should be a cool neighborhood nearby. where am i?
> Flag format: idk{fortnite_location_country}

**Attachment:** `chall.png`
![Fortnite World Tour 3 Challenge Image](img/fortnite-world-tour-3.webp)

---

### Step 1: Finding the Country

This house looks Germany (you'll get this type of feeling when you've play enough geoguessr or geoint challenges) but of course in OSINT, we always need proof. Let's go to our beloved [PlonkIt](https://www.plonkit.net/germany).

Now, look at the sign back in the photo. In Germany, you'll commonly find black or dark grey sign back.

![Sign Back](img/fortnite-world-tour-3-signback.webp)

![Sign Back PlonkIt](img/fortnite-world-tour-3-plonkit-sign.webp)

**Source:** [PlonkIt](https://www.plonkit.net/germany)

Note from PlonkIt: `Italy, Romania and Albania also have black sign backs, however landscape should be sufficient to tell them apart.`

From this, we can assure that this indeed `Germany`.

### Step 2: The Flag

Just like in `Fortnite World Tour 2`, the flag for this challenge only require country name so we'll move to finding the fortnite location name. Because this challenge has unlimited attempts, we can brute-force the flag by submitting the names from [this website](https://fortnite.fandom.com/wiki/Named_Locations) one by one.

And because world tour 1 and 2 uses location from Athena map, we'll start from there too for this challenge. After a few tries, I got the right answer which is `Shift Shafts`! Here is `Shifty Shafts` in Germany in Google Maps.

![Maps](img/fortnite-world-tour-3-maps.webp)

**Flag:** `idk{shifty_shafts_germany}`
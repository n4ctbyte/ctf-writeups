# [Midnight Harbor]

- **CTF Name:** N0V4CTF 2026
- **Category:** OSINT
- **Writeup Author:** Nakata Christian (n4ct) - TCP1P
- **Challenge Author:** zeroD
- **Date:** November 28, 2026

---

## Challenge Description

> Log #42: Somewhere in Asia, during my world tour. Stopped by a hillside cafe tonight to watch the harbor lights. I forgot to pin the location on my map - help me find the exact name of this place
>
> Flag format: NVR{Cafe_Name} (e.g., NVR{Starbucks_Coffee})

---

### Step 1: Initial Triage

We're given an image of a harbor taken from a hillside cafe at night time.

![Harbor Image](img/midnight-harbor.png)

Our goal is to find the name of the hillside café. We can gather some clues from the photo. First, take a look at the pattern on one of the building's roofs and the architecture of other buildings.

![Roof Image](img/midnight-harbor-roof.png)

The roof motif and the architecture narrows our search area down to Southeast Asia, maybe Vietnam or Thailand or Indonesia.

### Step 2: Identifying the Country

Now, look at the utility pole. 

![Utility Pole](img/midnight-harbor-utility-pole.png)

It has three insulators arranged in an unbalanced pattern, meaning the main pole does not distribute the insulators evenly. Furthermore, this pole has a support strut on one side.

Judging by the utility poles and the architecture, I suspect this might be Indonesia.

![Indonesia Utility Pole](img/midnight-harbor-indonesia-poles.png)
**Source: PlonkIt**

But, I eliminated Indonesia. The roof motif in step 1 commonly found in Bali but Bali utility poles are even-type while in the image, the pole is uneven-type pole. So I move to Thailand. Why? Because of the utility pole.

![Thailand Utility Pole](img/midnight-harbor-thailand-poles.png)
**Source: PlonkIt**

And why not Vietnam? Because Vietnam's utility pole is so unique in Southeast Asia with the `holey poles`

![Vietnam Holey Pole](img/midnight-harbor-vietnam-holey.png)
**Source: PlonkIt**

### Step 3: Examining Thailand

In the picture, we can see that near the harbor there is a hill. So, we can assure that if this harbor is really in Thailand, it will be in this area.

![Thailand Area](img/midnight-harbor-thailand-area.png)
**Source: Google Maps**

Doing reverse image search with `thailand` on this image will give some `Pattaya City` results.

![Pattaya Thailand](img/midnight-harbor-thailand-search.png)
**Source: Google Search**

But after scanning all the harbor in this area, I didn't find the same harbor. The closest match is `Bali Hai Pier`, but after trying all the hillside cafes around here, none of them are right.

![Thailand Bali Hai Pier](img/midnight-harbor-bali-hai-pier.png)
**Source: Google Maps**

Then I thought "maybe this isn't thailand? but the pole in the image isn't vietnam's pole". But something in me still sure that this must be Vietnam. So, I try to look at another web beside `PlonkIt` (until now, I only use `PlonkIt`). I went to `GeoHints` and found something incredible!

![Vietnam Pole](img/midnight-harbor-vietnam-pole.png)
**Source: GeoHints**

Vietnam indeed has the same pole type!

### Step 4: Examining Vietnam

Doing reverse image search on this image with `vietnam` will give some `Vung Tau` results.

![Vietnam Reverse Image Search](img/midnight-harbor-vietnam-search.png)
**Source: Google Search**

After scanning all hill and hillside cafe in Vung Tau using Google Maps 3D, I found the right answer which is `Lightroom Coffee`. We can also see the "harbor" or more like the "ferry terminal" with the tube.

![Vung Tau Ferry Terminal](img/midnight-harbor-ferry-terminal.png)
**Source: Google Maps**

We can also see the temple in front of `Lightroom Coffee`

![Vung Tau Temple](img/midnight-harbor-temple.png)
**Source: Google Maps**

Flag: `NVR{Lightroom_Coffee}`
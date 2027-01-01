# [Ocean Source Intelligence]

* **CTF Name:** idktheCTF 2026
* **Category:** OSINT
* **Challenge Author:** bizzxrd
* **Writeup Author:** Nakata Christian (n4ct) - TCP1P
* **Solve Date:** December 26, 2026

---

## Challenge Description

> While touring the Caribbean, I couldn't resist taking a picture of the beautiful waters! Could you identify the natural tourist attraction I was visiting?
> flag format idk{attraction_name}

**Attachment:** `chall.png`

![Challenge Image](img/ocean-source-intelligence.webp)

---

### Step 1: Reverse Image Search

We're given a grayscale photo of a beach and water next to a rocky cliff, with a floating platform on the middle of the water. Let's do a reverse image search on it.

![RIS result](img/ocean-source-intelligence-ris.webp)

The top two visual matches show the same location: one is captioned as a blue hole in the Bahamas, and the other names it `Dean's Blue Hole`. Both show the same cliff, the same water, and a floating platform, which matches our photo.

After trying a few variations such as `idk{dean_blue_hole}` and `idk{dean's_blue_hole}`, I got the right one.

**Flag:** `idk{deans_blue_hole}`
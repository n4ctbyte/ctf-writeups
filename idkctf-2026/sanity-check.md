# [Sanity Check]

* **CTF Name:** idktheCTF 2026
* **Category:** OSINT
* **Challenge Author:** Qu1ck5h0t
* **Writeup Author:** Nakata Christian (n4ct) - TCP1P
* **Solve Date:** December 26, 2026

---

## Challenge Description

> What's my flight number?

> Answer format: idk{flightnumber} e.g. idk{JBU191}

**Attachment:** `aeroplanee.png`
![Sanity Check Challenge Image](img/sanity-check.webp)

---

### Step 1: Initial Triage

From the photo, we got some informations:

**1. What logo is this?**

![Airline logo](img/sanity-check-airline.webp)

Search for `airline logo with 5 pointed star` on Google and `Star Alliance` page on BaiduWiki will pop out. This is the `Star Alliance` logo, the world's largest airline alliance with 25 members from all over the world.

![Star Alliance website](img/sanity-check-star-alliance-logo.webp)

**Source:** [BaiduWiki](https://baike.baidu.com/en/item/Star%20Alliance/1506637)

**2. What Country?**

Star Alliance has 25 members: `Air Canada - Canada`, `Air China Limited - China`, `Air India - India`, `Air New Zealand - New Zealand`, `Aegean Airlines - Greece`, `All Nippon Airways - Japan`, `Austrian Airlines - Austria`, `Avianca - Colombia`, `Brussels Airlines - Belgium`, `Copa Airlines - Panama`, `Croatia Airlines - Croatia`, `EgyptAir - Egypt`, `Ethiopian Airlines - Ethiopia`, `EVA Air - Taiwan`, `ITA Airways - Italy`, `LOT Polish Airlines - Poland`, `Lufthansa - Germany`, `Shenzhen Airlines - China`, `Singapore Airlines - Singapore`, `South African Airways - South Africa`, `Swiss International Air Lines - Switzerland`, `TAP Air Portugal - Portugal`, `Thai Airways International - Thailand`, `Turkish Airlines - Turkiye`, `United Airlines - United States`.

Now, look at the country flag on the side of the plane.

![Plane Flag](img/sanity-check-flag.webp)

It is a China's flag!

**3. What Airlines?**

Only two candidates left, `Air China Limited` and `Shenzhen Airlines`. Let's take a look at their planes.

**Air China**

![Air China](img/sanity-check-air-china.webp)

**Shenzhen Airlines**

![Shenzhen Airlines](img/sanity-check-shenzhen-airlines.webp)

Yep this plane is from `Air China`! Shenzhen Airlines' planes don't have the blue strip unlike Air China.

### Step 2: Which Flight?

From the image, we can see that we'll board using gate `B47`.

![Boarding gate](img/sanity-check-gate.webp)

Search `air china gate b47` and we'll see this website.

![Gate b47 web](img/sanity-check-b47-web.webp)

This website doesn't give the exact departure gate number instead they just put arrival gate `B` or `B B`. 

![Web Trip.com](img/sanity-check-web-bb.webp)

**Source:** [Trip.com](https://id.trip.com/flights/status-ca818/)

Go to [FlightAware](https://www.flightaware.com/) and search for `ca818` (FlightAware uses `cca818` as the main name and `ca818` as alias so it will give the same result even if we search it with `ca818`).

![CA818 details](img/sanity-check-ca818-details.webp)
**Source:** [FlightAware](https://www.flightaware.com/live/flight/CCA818)

We can see that `CA818` route `IAD` to `PEK` boarded from gate `B47` so yes this is the right answer (well it's a different date but the same flight with same route most likely use the same gate).

**Note:** Screenshots taken on December 31 2026

**Flag:** `idk{CCA818}`
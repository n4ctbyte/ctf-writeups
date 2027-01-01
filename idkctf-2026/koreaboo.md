# [koreaboo]

* **CTF Name:** idktheCTF 2026
* **Category:** OSINT
* **Challenge Author:** Velta
* **Writeup Author:** Nakata Christian (n4ct) - TCP1P
* **Solve Date:** December 27, 2026

---

## Challenge Description

> I've recently been so obsessed with the sound of their whistle.. I really hope I don't get arrested... Maybe I'll queue that game they played with them next round?

> Flag format: idk{gamename_groupname}

**Attachment:** No Attachment

---

### Step 1: Google Dorking

From the title `koreaboo`, the flag format contains `groupname`, `whistle`, and `arrested`, I thought this must be a K-POP group with song evolving "arrested" and "whistle". So I searched `"korea" "whistle" "arrest"` and got these results.

![Search Result](img/koreaboo-search.webp)

Okay let's continue with `illit` as the group name.

### Step 2

Now only the game name left. Does ILLIT collaborated with games? I searched `illit collaboration with game` and got this.

![ILLIT x EA SPORT](img/koreaboo-ea.webp)

But when I tried to submit `idk{eafc_illit}`, `idk{easport_illit}`, `idk{fcmobile_illit}`, etc I haven't get the correct flag. So it is not `EA SPORT FC`. Next, I looked again at the description and it says `Maybe I'll queue that game they played with them next round?`. So this game has `round`, `queue`, and can be `played with them`. So I searched `illit collaborations with games that has queue` and got this result.

![ILLIT X LOL](img/koreaboo-reddit.webp)

I submitted `idk{leagueoflegends_illit}` and it's correct!

**Flag:** `idk{leagueoflegends_illit}`
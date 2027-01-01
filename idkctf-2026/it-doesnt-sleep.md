# [It Doesn't Sleep]

* **CTF Name:** idktheCTF 2026
* **Category:** OSINT
* **Challenge Author:** ForeverFlames
* **Writeup Author:** Nakata Christian (n4ct) - TCP1P
* **Solve Date:** December 28, 2026

---

## Challenge Description

> Three accounts on a small Bitcoin forum say they are him. One of them isn't a person.
> Once, it slipped and signed a post with its real name. Then it deleted the post.
> Your task: find the name it signed with.
> https://blockhearth-forum.idktheflag-satoshi-returns.workers.dev
> Flag format: idk{name} (lowercase, e.g. idk{beelzebub})

**Attachment:** [Link](https://blockhearth-forum.idktheflag-satoshi-returns.workers.dev)

---

### Step 1: Initial Triage

Because we need to find a `deleted post`, this must be involving `Wayback Machine`, a free digital web archive run by the Internet Archive that lets you view past snapshots of public websites. But first, we need a link to give to the Wayback Machine. Let's see if we can find the deleted post.

### Step 2: The Deleted Post

After looked around for some time, I found the deleted post!

![The Deleted Post](img/it-doesnt-sleep-post.webp)

**Link of the thread:** `https://blockhearth-forum.idktheflag-satoshi-returns.workers.dev/thread-back#p1112`

Put that link into the Wayback Machine and we'll see that this link has been saved 1 time on 23 December 2026. Click the date and we'll see the snapshot and found his real name which is `Ozrevael`!

![Name](img/it-doesnt-sleep-wayback.webp)

**Flag:** `idk{ozrevael}`
---
title: 'The Resurrection, and the Bill'
description: 'Twenty-six days without Chopper, an alarm ringing inside a sealed box, and the moment building got cheap enough to make me the bottleneck.'
pubDate: '2026-12-01T03:00:00-06:00'
---
*The Clone Wars of My Closet, part 3 of 6*

**Status:** Chopper lives. A new one, same name. It has to be; everything is addressed to it.
**Bad news first:** it was dead for 26 days, and the homelab that came back was bigger than I could keep running.

**Previously:** a summer of building. Gonk got a sibling, the family moved in, and on October 2nd the sibling died of a fever nothing was watching for. The alerts that would have told me about it lived on the machine that died.

---

### Pulling its brain out first

Chopper went back to the manufacturer under warranty. Before it went, I took the drive out.

That drive held a few things that existed nowhere else:

- the smart home's **pairing keys**. Without them, every smart device in the house would have to be set up again by hand, one at a time, with a phone held up to it like a priest at an exorcism;
- the camera brain's settings;
- the face library: 430 labelled photos of 8 people, which I'd rather not rebuild.

I'd backed up the game worlds to the cloud every night since September. I had not backed up any of *this*. The backups for these lived on the same drive as the originals, which protects you from everything except the computer dying. Which was the one that happened.

Two days later, everything was copied off and checksummed on two different machines. The worlds were fine. The keys were fine. And now I knew exactly which eggs had been in which basket.

---

### October 12th: the Great Phone Book Incident

Ten days into Chopper's absence, the internet in my house stopped working. Sort of. Again, the family report, because it's better than anything I'd write now:

> Our router keeps a phone book. Every device in this house never actually knows where "google.com" lives. It asks the router, and the router reads the number back.
>
> On Monday afternoon, the router stopped reading numbers back.

The short version: the internet signs its phone book entries, like a notary stamp, so your router can tell a real answer from a forged one. To check the stamps, my router carries a little laminated card with the official master signature on it. On October 11th, the internet changed the master signature. Nobody can mail my router a new card; it's printed into the firmware.

> So from Monday afternoon on, every answer looked, to our router, like a forgery. And our router did the honorable thing. It refused to pass along a single answer it couldn't verify. It was, technically, working perfectly. It had simply decided that the entire internet was suspicious.

Who turned on the stamp-checking? Me. On September 3rd. "Because it sounded like the responsible thing to do." It had broken the internet for 42 minutes that day too, and I blamed the router.

But here's the part that matters for this series. My monitors **caught it in about ninety seconds.** They correctly said "the router's phone book is down." Then they tried to tell me, and found they couldn't. The thing that sends alerts to my phone lived on Chopper. The fallback was email. Sending email requires looking up where the mail server lives. Which requires the phone book.

> So the smoke alarm went off perfectly, for 28 hours, inside a sealed box. I found out because you told me the house was acting weird.

A monitor that can detect a problem but can't tell anyone is just a very well-informed houseplant.

The Mayor of Minecraft was cleared of all involvement in this one, and wishes it noted that he was never charged.

---

### The resurrection (October 28th, 4:05 to 6:10 PM)

The replacement box arrived. I expected a long night. It took about two hours, and every one of them had a bit:

- **The new box couldn't see its own network jack.** Brand new, cable plugged in, and the installer looked straight at it and said "what cable". The driver only existed in newer software, so the whole thing got installed over Wi-Fi first, like a guest, and was then taught where the cable was.
- **I had to put up a "do not enter" sign.** About thirty programs had been waiting 26 days for Chopper to come back. The instant it appeared, they'd all have rushed in onto empty disks, and some of them would have cheerfully started brand-new blank worlds. So the new Chopper wore a sign: nobody starts until their stuff is moved back in.
- **I checked the worlds were really ours.** Every Minecraft world has a seed, which is basically its DNA. The restored world's DNA matched the backup exactly. Palworld reported in-game day 1,123 with both bases standing. A fresh world says day 1.
- **The relay forgot Minecraft.** Its provider had rebooted it for maintenance that morning, and it came back remembering how to forward Palworld but not Minecraft. Everything inside the house said healthy. Only knocking on the door from outside showed it wasn't.
- **HK-47 announced the comeback himself.** Eventually. On the first try he ignored me completely, because I'd tagged his job title instead of his name, and he does not answer to his job title. Very on brand.

The Mayor's whereabouts during the outage remain unclear. Investigators note that he took office at 1:12 PM on October 1st, the server failed at 1:28 PM, and the computer itself died the next morning. Two catastrophes within 24 hours of one swearing-in. We have stopped believing in coincidences.

---

### Fixing what the death exposed

The good news about a disaster is that it writes your to-do list for you.

- **A thermometer that pages.** Chopper, the graphics card and the closet itself now complain if they run hot. A week at 100 °C sent zero messages last time.
- **Backups for the things that only had one copy**, every night, off-site.
- **A rebuild runbook that's actually correct.** The old one was written while Chopper was still warm, and was wrong about two things.
- **Alerts that don't live on the thing they're alerting about.** Pages now go through Home Assistant's own notification path.
- **Palworld and Satisfactory went down for a nap.** Nobody had played them in weeks, and Chopper didn't need the extra heat.

Then November started, and the homelab kept growing:

- The Minecraft server needed a new network protocol because the game's latest update dropped the old one. (Also, I turned cheats on and made every family member an admin. Nobody has been hurt yet.)
- A scanner-to-archive pipeline for the household paperwork: scan a tax form, and the computer files it and reads the numbers out of it.
- Home Assistant learned to run the closet's cooling fan.
- The camera AI was told to stop tracking cows and horses on the backyard camera, because I live out in the country and it was reporting livestock like a very anxious ranch hand. It was also told to stop detecting a dog in the front-door planter. There is no dog in the planter.

---

### The bill

Here's the number that made me sit up.

| Month | Changes merged (main infra repos) |
|---|---|
| September | 258 |
| October | 44 |

Part of that is Chopper being dead for 26 of October's 31 days. From October 3rd to October 25th, the homelab's history has *no changes at all*. But the rest is the bill coming due.

Every service I built was a promise to keep it running. ~30 services is a lot of promises. Each one has updates to approve, alerts to read, and dependencies that release new versions on their own schedule. One day in November, one small program redeployed itself **71 times** because its own automation kept triggering itself. Nothing broke. It just needed someone to notice.

The someone was always me. Claude was doing most of the actual hands-on work by now: reading code, writing fixes, opening pull requests. But every change still waited on me three times: to start the work, to approve each command the AI wanted to run, and to merge the result. And because of Flux, merging *is* deploying. I was the release gate for everything, down to a version bump on a base image.

It wasn't that I felt I had to answer every page. Honestly, I mostly didn't. It was that any time I could give the homelab went to fixing whatever had caused the pages. I'd become the repairman and the merge button, and the new ideas sat in a list I never got to.

---

### What I'd tell you

**Every thing you build is a promise to keep it running. Count the promises.** In September the cost of building fell through the floor, and I built like it was free. It wasn't. The cost had just moved to later, and to me.

**AI made building cheap, which made me the bottleneck.** That's the thread from Post 1. The time I'd won back was being spent on keeping things alive, not making new things. The tool that saved me time had created more work than time.

---

### Current state (mid-November)

✅ Chopper resurrected, verified by DNA
✅ Backups for everything that had only one copy
✅ Temperatures that page, alerts that don't live on the thing they watch
✅ More services than ever
⚠️ Every change waits on me
⚠️ My evenings are spoken for, by maintenance
🚧 Mayor of Minecraft: investigation ongoing

The design doc for what came next has a sentence I still like: *"The estate's throughput is bounded by the operator's evenings."* My evenings were a small number. So the obvious question was: what if the AI didn't need me at the merge button at all?

The obvious answer was: because then a program I'd mostly not read would be deploying itself onto the computers that watch my family. Which is the next post.

**Next time:** I try to make the agents safe enough to let go, and give each piece of the safety a Star Wars name.

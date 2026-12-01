---
title: 'More Boxes, More Problems'
description: 'The homelab grows a fleet, the family moves in, and a three-month-old computer dies of a fever nobody was measuring.'
pubDate: '2026-12-01T02:00:00-06:00'
---
*The Clone Wars of My Closet, part 2 of 6*

**Status:** the homelab grew from one computer to a small fleet, and the family moved in.
**Bad news first:** it ends with a computer dying of a fever nobody was taking its temperature for.

**Previously:** a mini PC named Gonk, a set of cameras trained to recognise one man, and a long quiet spring. One problem written down and ignored: the thing that watches Gonk lives on Gonk.

---

### Summer, in one chart

If you count changes to the homelab, by month:

| Month | Changes merged (main infra repos) |
|---|---|
| July | 87 |
| August | 66 |
| September | 258 |

That's not a hobby any more. That's a second job I wasn't being paid for and enjoyed more than I should admit. Here's what happened.

---

### The house reads its own manual (June 30)

Until June, whenever I changed something on Gonk I'd log in and push the change by hand. That works until you forget what you changed, or change it from the wrong laptop, or change it at 1 AM and can't remember why at 7.

So I set up **Flux**. In people words: every few minutes, the cluster reads its own instruction manual from a git repository and rearranges itself to match. If I want something changed, I change the manual. If someone changes the house by hand, the house quietly changes it back.

This is called GitOps, and the important consequence for the rest of this series is simple: **merging a change to the manual is the same as deploying it.** There's no separate "go live" button. Remember that one. It comes back.

---

### The family moves in (July)

On July 5th I put up a Minecraft server. For the family.

That one decision did more to shape the homelab than anything technical. A camera system is something I care about. A Minecraft server is something my *sisters* care about, at 9 PM, when it's down. Suddenly I had users. Users with opinions. Users with group chats.

Then everything snowballed:

- **July 11:** a little ESP32 board wired to the projector's serial port, so Home Assistant can turn the media room projector on and off. (Was this necessary? Define necessary.)
- **July:** Gonk got a sibling. **Chopper** is a bigger mini PC with an old graphics card attached by cable, and it took over the heavy jobs: the game servers and the camera AI's number-crunching. (Yes, another Star Wars name. In hindsight, naming a machine after a character famous for being cranky and unreliable was foreshadowing.)
- **July 30:** a tiny rented server in a data center, the **relay station**. Friends playing Palworld connect to it, and it forwards them home.
- **July 31:** **HK-47**, a chat bot that announces game events to the family in the voice of an assassin droid who considers all organic life to be "meatbags". He has opinions about each player. They are configured. Some of them are not kind.

---

### A security camera for the computers (August)

Around here I started getting nervous in a healthy way. I had family members connecting to my house, a server on the public internet, and a growing number of programs I'd mostly written with AI help at midnight.

So on August 1st I started **Sentinel**: in people words, a security camera pointed at the computers instead of the driveway.

- Every log from every program goes to one place where I can search it.
- **Falco** watches what programs actually do at the operating-system level and shouts if one does something weird, like opening a shell it has no business opening.
- Later (September 4th), **Kyverno** became a bouncer at the door: before any program is allowed to start, it checks the paperwork. Is it running as an ordinary user? Is it asking for powers it doesn't need? No paperwork, no entry.

August 31st: a modded Satisfactory server for the factory-game people. September 3rd: off-site backups to the cloud, every night, for the game worlds. Nobody asked for that one. Hold that thought too.

---

### September: building like I had time

September was the month it all clicked. 258 changes.

For the first time I wrote the design down *before* building: a batch of thirteen small improvements across six repositories, each with a short written intent and one-line requirements that the code then cited. I also built **Holocron**, a search engine over my own documentation, because I'd started forgetting why I did things, and searching my own notes was faster than asking past me.

And I built things just because I could. A tool to curate face-recognition training photos. A tool that worked out how much of our electricity bill was the AC versus the heater versus everything else. The cost of building had collapsed, and I was spending the savings like a lottery winner.

What I wasn't doing was looking very hard at the ground under all of it.

---

### October 1st: the Great Minecraft Blackout

Here's the incident report I sent the family, mostly verbatim, because it's better than anything I'd write now.

> The storm Thursday took our power out twice, for 30 to 45 minutes each time. The computer that runs our Minecraft server was, during one of those, in the middle of writing the world down to its hard drive. The power died mid-scribble.
>
> The hard drive didn't lose the files. It kept every single one of them. It just lost everything written inside them. So the server woke up, looked at its own world, and found a perfectly organized shelf of completely blank books. Correct titles. Right order. Not one word on any page.

I had built a safety check that inspects the world before the server starts. It inspected the world. The world was blank. It had no instructions for that, so it panicked, fell over, and tried again. Then it panicked and fell over again. **It did this 79 times**, for about six hours.

> So the safety check correctly identified a catastrophe and responded by having a tiny breakdown about it, repeatedly. Honestly? Relatable.

What saved us was the nightly cloud backup from September, the one nobody asked for. We lost about four hours. Those four hours landed squarely on BB's decorating session, and on my brother-in-law T, whose **very first login ever was at 1:12 PM**. The server fell over at 1:28.

The next morning, by popular demand, HK-47 was updated to know that T is the **Mayor of Minecraft**. The investigation into the Mayor's conduct begins here. It will not end here.

---

### October 2nd, 11:32 AM

The world was restored. The safety check was taught what to do with blank books. Everything was fine.

Less than a day later, Chopper died.

Not crashed. Not "needs a reboot". Died. Power light on, nobody home. It would not answer the network, the keyboard, or my increasingly personal remarks.

When I went back through the data, the cause was sitting there in plain sight. Chopper had been running a fever for at least a week: 95 to 100 °C, the "please stop" zone, while doing about a quarter of the work it was built for. Gonk, in the same closet, sat at a comfortable 55. The cooler on Chopper's processor wasn't making proper contact. It was three months old.

I had dashboards. I had monitors that checked every service was answering. I had a security camera for the computers. And **nothing was watching for fevers**, because I'd never thought of it.

---

### What I'd tell you

**You monitor what you've thought of.** Every check I'd built was a check for a failure I'd already imagined: is the service up, is the world corrupt, is someone opening a shell. The thing that actually killed the machine was a failure I hadn't imagined, so nothing was looking. Every monitoring system has this shape. The question isn't "are we monitoring?" It's "what haven't we thought of?" And by definition, you can't answer that one by thinking harder.

**Users change everything.** The moment my family started using the homelab, an outage stopped being my problem and became a group-chat problem. That's when the backups got written, and that's why the world survived. It's also why the next three posts exist.

---

### Current state (October 2nd)

✅ A real fleet: Gonk, Chopper, a relay in a data center
✅ Flux, Sentinel, nightly backups for the game worlds
✅ HK-47 online and rude
❌ Chopper dead
❌ Minecraft, Palworld, Satisfactory down
❌ The smart alerts from the cameras: down (their brain was on Chopper)
❌ The alerts that tell me when something's wrong: **also on Chopper**
🚨 Mayor of Minecraft: under investigation

Remember the problem from last time: the thing that watches the house lived in the house. I'd moved it. To Chopper.

**Next time:** 26 days without Chopper, a router that decided the entire internet was a forgery, and an alarm ringing perfectly inside a sealed box.

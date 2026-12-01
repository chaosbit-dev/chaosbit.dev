---
title: 'The Cameras Came First'
description: 'Why I finally built a homelab: a family emergency, a sleepless night with an AI pair programmer, and a mini PC named Gonk.'
pubDate: '2026-12-01T01:00:00-06:00'
---
*The Clone Wars of My Closet, part 1 of 6*

**Status:** A Kubernetes cluster, thirteen repositories, and a fleet of AI agents now run out of a closet in my house. This is how that started.
**Bad news first:** it started because of my dad.

---

### What happened, in people words

I'll say this plainly once, and then I'm going to give him a nickname, because that's how I've survived the last two years.

My dad came apart. Over 2024 it went from strange, to embarrassing, to frightening. On Black Friday 2024 he threatened to kill himself with a gun while my kids were in the house. I took the gun away from him. Then I took the second one. He spent the next 72 hours on a psychiatric hold.

My mom filed for divorce in January 2025 and got a restraining order. In July he showed up at her ranch, a few minutes from my house, while my kids were there. When he saw me coming, he left. In October he came back, and left again before the sheriff arrived. In December a judge declined to give my mom a protective order, so we delivered a trespass warning ourselves.

You notice a pattern after a while. He ran when I was coming. He didn't run from the threat of the police. Which meant the most useful thing I could do was know he was coming *before* he got there.

From here on he's **the Priority Subject**. You'll see why in a minute.

---

### Why I didn't already have this

I've wanted a homelab for most of my career. A rack of my own, services I run, the whole nerd fantasy. I'm a software engineer by trade and an infrastructure person by temperament. It was never a skill problem.

It was a time problem. In 2025 I started a new job leading two engineering teams, my kids were five and one, and my wife was home with them all day and very reasonably expected me to be a person in the evenings. A homelab is the kind of thing you build "someday". Someday is a lie.

Then, ~late November 2025, I had one of those nights where sleep isn't coming, so you might as well do something with the hours. I opened my laptop, started Claude Code, and built `hopl`, a local pipeline runner I'd been describing to people at work for months. Twelve hours later it was real, working software. (That story is its own post: "Calibrated Defiance".)

That night did something to my head. It wasn't that AI could write code. I can write code. It was that *with* it, a project I'd have put at three weekends fit into one sleepless night. The thing that had always stopped me, time, had just gotten a lot cheaper.

A month later I bought a mini PC.

---

### Gonk

Every machine in this story has a Star Wars name. I'm sorry, and I will not be stopping.

The first one is **Gonk**, after the walking-battery droid that waddles around saying "gonk". It's a small box that lives in the network closet next to the router, and it does whatever it's told without complaint. Perfect name.

Gonk runs **Kubernetes**: in people words, a manager for programs. You tell it "I want these five things running", and it keeps them running. If one crashes, it restarts it. If you change your mind, it rearranges things to match. It's massive overkill for one small computer, and it's what I use at work, and both of those were the point.

Over the week of December 22nd, Gonk got its first jobs:

- **Vigil**, the camera brain. My house already had security cameras recording to a box in the closet. Vigil watches those feeds with AI: it spots people and animals, and recognises faces it's been taught. When it sees someone it knows, or someone it doesn't, my phone buzzes.
- **Pulse**, the watchers: a dashboard of how every machine is doing, and a monitor that checks every service is answering.
- **Vaultwarden**, a family password manager, because if I'm going to have a server I'm going to stop texting my wife the Netflix password.
- **Home Assistant** (January 5th), the brain for the smart home: lights, thermostats, the freezer sensor that tells us when the garage breaker trips in a storm.

The first version of Vigil and Pulse ran as plain containers. Two days later I'd moved them into Kubernetes, because if you're going to over-engineer something, commit.

---

### The training set

Here's where the Priority Subject earns his name.

Face recognition doesn't know anybody out of the box. You teach it. You give it photos of a person, labelled with their name, and it learns what that face looks like from different angles, in different light, at different distances.

Most people start by teaching it their own family, so it stops alerting every time their spouse comes home.

I started with him.

Somewhere in my house is a folder of training photos of my father, carefully cropped, labelled and sorted, so that a computer in my closet can text me if he walks up my driveway. I'm aware of how that sounds. It's not the hobby project I pictured when I was twenty-five. But it worked: the first face I taught my house was the one face it most needed to know.

(The cameras cover my house, not my mom's ranch. They played no part in what happened next. In January 2026 he was arrested for trespassing at the ranch, no AI involved.)

---

### Then the quiet

If you look at the history of my homelab, January to May 2026 is nearly empty. One change in January. None in February. Eleven in March, mostly setting up a new laptop and building my first **MCP server**: a small program that lets Claude talk to Home Assistant, so I could say "is the freezer OK?" and get a real answer. None in April or May.

That's not because the homelab was done. It's because my day job had a big deadline in April, and the evenings went where evenings go. It's the same constraint as before: the skills were there, the time wasn't. The difference now was that when time did come back, a lot could happen in it. Which is the next post.

---

### What I'd tell you

**Build for a need, not a hobby.** The first thing I built had a reason to exist that had nothing to do with technology. That reason is why it stayed running through four quiet months when everything else in my life was louder. Projects I build "because it would be cool" die in a branch. Projects that protect my family get maintained.

**AI didn't give me skills. It gave me time.** That's the thread through this whole series. Every post from here is about what happens when the cost of building drops, and how the bottleneck moves to something else. Spoiler: it moves to me.

---

### Current state (May 2026)

✅ Gonk alive, running Kubernetes in a closet
✅ Cameras that know who's at the door
✅ Smart home, password manager, monitoring
✅ Claude can ask the house how it's doing
⚠️ Everything lives on one small computer
⚠️ The thing that watches Gonk for problems also lives on Gonk

That last one is a real problem. If Gonk dies, the alarm that would tell me Gonk died dies with it. It's a smoke detector that only works if the house isn't on fire.

I knew that. I wrote it down. And then I did what everyone does with a problem they've written down: I built more stuff on top of it.

**Next time:** the family discovers the homelab can host Minecraft, Gonk gets a sibling, and the sibling has a fever nobody is watching for.

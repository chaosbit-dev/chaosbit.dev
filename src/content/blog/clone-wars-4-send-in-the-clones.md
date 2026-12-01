---
title: 'Send in the Clones'
description: 'Seven reasons not to let AI agents merge their own work, and the platform I built so I wouldn''t have to trust them.'
pubDate: '2026-12-01T04:00:00-06:00'
---
*The Clone Wars of My Closet, part 4 of 6*

**Status:** AI agents now write, review, merge and deploy most changes to my homelab. They built most of the platform that runs them.
**Bad news first:** the first time I tried to hand it the keys, it took twenty-five minutes to find out I couldn't.

**Previously:** the homelab grew, a computer died, and the one that came back was bigger than I could keep running. AI had made building cheap, which made me the bottleneck: every change waited on me to start it, approve it and merge it. My evenings were full of being a merge button.

---

### Seven reasons not to

The obvious fix was to let the AI merge its own work. On November 12th I sat down and wrote out why that would be a terrible idea. I got to seven. In people words:

1. **Nothing enforced a merge rule.** My repositories were on GitHub's free plan, which has no way to say "this branch needs a review" for private repos. Any program that could push could push straight to production.
2. **Everything deployed with master keys.** Flux applied every part of the homelab with full rights over the whole cluster. A change to the Minecraft settings could, in principle, grant itself anything.
3. **Nobody could see what the agents were doing.** No logs, no spend tracking. A runaway loop would be noticed by its side effects, like the bill.
4. **"Deployed" meant "Flux applied it",** not "it works". This homelab has a long history of things that were technically running and practically broken.
5. **Permission prompts need me at a keyboard.** An agent that hits a command its rules don't cover either stops dead or carries on without asking.
6. **The agents and I share one AI subscription.** A big agent job could use up my own limit for the week.
7. **My AI account was one big trust boundary.** I tested it: a cloud agent session carried *every* connection on my account. Home Assistant. My email, including send and delete. The household budget. An agent that only needed to edit a YAML file could, in principle, also turn off my freezer.

That was the moment it stopped being a productivity project. The question wasn't "can the AI do this?" It clearly could. The question was "how do I make it so I don't have to trust it?"

---

### The idea

The design doc's first line of approach became the whole philosophy:

> *The operator decides what work is worth doing; machinery the agents cannot reach decides whether each change is safe to land.*

The **operator** is me. The important words are "cannot reach". Not "is told not to". Not "promises not to". Cannot. Rules the agents can't edit, keys that only open one door, a reviewer with no hands, and a kill switch on the wall.

I called it **Kamino**, after the planet in Star Wars where they grow the clone army. The agents would build the platform that runs the agents. You see where the name came from.

That same day I paid GitHub four dollars a month for the team plan, because it turns on the merge rules for private repos. Best four dollars I've spent this year. Then I wrote the design down, all of it, before a single agent wrote a single line of code. The high-level design and ten more design documents were merged on day zero.

(The design method, "linked-intent development", is worth a disclosure. Its author is my VP at my day job. I didn't try it because of the org chart. I tried it because she'd earned my trust as an engineer first, which is the same order of operations I'm arguing for with agents.)

And yes, that whole day started with a hallway-style chat with a coworker about agent tooling. Most of my bad ideas start that way. Some of them work.

---

### The bootstrap paradox

Here's the catch. To build the safe version of Kamino, I needed agents. To run agents safely, I needed the safe version of Kamino.

So I built scaffolding. A small program on my laptop, the **watcher**, picked up work, started agent sessions, and kept track of them. Short-lived keys. And me, plus a handful of my own Claude Code sessions, reviewing and merging everything by hand. The design called this **bootstrap mode**, and it was always meant to end in one moment: the **cutover**, when authority moves from the scaffolding on my laptop to the real system in the cluster.

The first agent pull request arrived the next day. It added `kamino --version`, a command that prints the version number. It wrote the tests first, they passed, and the whole session took 58 seconds and cost **eighteen cents** of a two-dollar budget. My first clone was a very small clone.

That same day, an agent doing network setup was given a list of websites it was allowed to reach. It noticed four more sites mentioned in the issue text and **declined to add them**, because the instruction to add them came from text it had read, not from the rules. That's the exact behaviour I wanted and hadn't specifically asked for. I'd like to tell you I didn't say "good boy" out loud.

---

### Meet the cast

As Kamino grew, each piece of the safety got a job and a name. Here's who you'll meet for the rest of the series.

- **Ackbar** reviews every pull request an agent opens. He's an AI with no tools at all, no memory, and one job: read the change and spot the trap. (It's a trap.) He can't fix anything, which is the point. A reviewer that can edit the code is just another author.
- **Mothma** handles permission. When an agent wants to run a command no rule covers, my phone buzzes with three buttons: deny, allow once, always allow. If I don't answer, the answer is no.
- **Lobot** keeps the secrets. An agent never sees a password. It asks for one by name, and Lobot hands it to the program that needs it, not the agent.
- **HoloNet** records the facts about every piece of work, but only from the systems that observed it. Never from what an agent says about itself. An agent saying "tests pass" is a claim. The CI system saying it is a fact.
- **Lama Su** is the control panel. It has one big button, and it's pause.
- The **restraining bolt** is the kill switch: a toggle in Home Assistant that stops every automatic merge. If Home Assistant stops answering, the bolt counts as *on*. Fail closed.

And on my side, the humans-and-helpers side:

- **Away mode.** If I don't answer a question within fifteen minutes, every pending permission prompt across all my sessions gets denied, whatever needed me gets parked, and it all lifts at 8 the next morning. Without it, one unanswered question freezes everything until I'm back.
- **The Ops lead.** One AI session that every other session reports to. It holds no work. It routes, tracks, and tells me only what's blocked on me. The night I set it up, I told it: *"I am getting lost less often, and I am interrupting you in the middle of a long task much less frequently."* That's the nicest thing I've said to software.

---

### The pratfalls

It was not all good-boy moments.

- **The reviewer that wasn't.** 247 reviews failed silently, because the scheduled job that ran them on my laptop didn't know where the cluster was. Nothing errored loudly. Nothing got reviewed. Everything looked quiet, which is the worst way for something to look.
- **"Wait for checks" merged a broken main.** The merge script waited until GitHub said the PR wasn't *blocked*. GitHub said it was merely *unstable*. Those are different words, and I learned the difference the expensive way.
- **The registry cleanup.** I ran a cleanup on the place where all the container images live, with a flag that sounded tidy. It deleted 90 images that were still in use. Tidy.
- **The rename.** On November 23rd I renamed one repository, and every agent start across the whole system stalled for about two and a half hours, because parts of the system still knew it by its old identity and didn't follow the rename.

Each one became a fix, a test, and a line in a list of footguns that the agents now read before they touch anything. That list is long. It's also the most valuable document in the whole system.

---

### The numbers, and my place in them

By November 23rd, eleven days in, the agents had written ~80% of the pull requests that built their own platform. Over the seven days to the 23rd, Kamino and my sessions merged **886** pull requests.

**510** of those were "tier 2", the tier that needs my personal approval. Here's what happened when we went looking at those 510:

- **Zero** were reverted.
- Not one of my approvals had changed an outcome.
- Each one cost a median wait of about fifty minutes, longer when I was asleep.

I was a rubber stamp. An expensive, sleepy rubber stamp.

When I asked myself honestly what I check before I approve, it wasn't code quality. Ackbar and the tests covered that. It was one question: **does this need my hands?** A secret only I can create. A setting only I can change. A button in some vendor's website. So that's what tier 2 means now: changes that need me, or that cross a trust boundary (the rules themselves, permissions, what can talk to the internet, anything that spends money). Everything else goes through machinery I trust because I can read exactly what it checks.

**The human guardrail belongs at intake, not at the merge button.** I decide what work is worth doing. That's a judgement only I can make. Approving the five-hundredth version bump is vigilance theatre.

---

### November 23rd, 10:10 AM

The platform was built. The scaffold on my laptop was creaky. A holiday road trip was days away. On Monday morning I'd had enough of waiting and told the Ops lead to run the cutover that day.

It came back **NO-GO** twenty-five minutes later.

The plan had been to run the new in-cluster brain in **shadow mode** first: read everything, decide everything, act on nothing, and compare its decisions with what the laptop scaffold actually did. The shadow had been "running" for hours. It had matched **zero of twenty** real session starts.

Not because its judgement was off. It didn't have permission to read the thing it needed to check before starting work, so its own safety guard refused every start it considered. Fail closed, exactly as designed.

The original plan said: fourteen clean days of shadow, then cut over. Fourteen days of that shadow would have been fourteen days of measuring a permissions bug. Fourteen days of "nothing went wrong", from a thing that couldn't do anything at all.

---

### What I'd tell you

**Don't trust the agents more. Build things they can't reach.** Every piece of Kamino's safety is something the agents can't edit, from the merge rules to the reviewer to the kill switch. That's what let me stop reading every change.

**Find out what your approval is actually checking.** Mine was checking my patience. Once I named the real question, "does this need my hands?", most of the approvals went away and the few that were left got better.

---

### Current state (November 23rd)

✅ A platform built ~80% by the agents it runs
✅ A reviewer, a permission broker, a secret keeper, a kill switch
✅ 886 PRs in a week, none reverted
⚠️ Still running on scaffolding on my laptop
❌ Cutover: NO-GO
❌ The shadow test: measuring nothing

**A soak only measures what you can see.** Which raised the obvious next question: what *would* it take to see?

**Next time:** a new rule, a laptop riding in the back seat on Thanksgiving, and three days spent waiting for one boring thing to happen once.

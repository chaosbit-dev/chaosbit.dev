---
title: 'Waiting for One Revision'
description: 'A test that couldn''t see, a laptop in the back seat on Thanksgiving, Admiral Ackbar''s trap, and cutover night.'
pubDate: '2026-12-01T05:00:00-06:00'
---
*The Clone Wars of My Closet, part 5 of 6*

**Status:** the cutover happened. Kamino runs from the cluster now, not my laptop.
**Bad news first:** it took six days longer than planned, three of them spent waiting for one boring thing to happen once, and the night itself found bugs that six days of testing never could.

**Previously:** the agents built most of their own platform, and I realised my approvals were a rubber stamp. When I tried to cut over from the laptop scaffold to the real system, the test that was supposed to prove it was ready had been measuring nothing at all. NO-GO in twenty-five minutes.

---

### Thanksgiving, 2 AM

The report said what it had said all night:

```
exit criterion: NOT MET (revisions 0 of 1)
```

One. I needed *one* revision. That's when an agent opens a pull request, the reviewer pushes back with real findings, the agent fixes them, and both the new in-cluster brain and the old laptop brain agree about all of it. The platform had merged hundreds of pull requests that week. It had just never been *watched* doing that one ordinary thing.

The Ops lead had gone looking for any piece of ready work it could start, just to give the test something to chew on. Its note in the log:

> nothing qualified now.

Meanwhile, my laptop was riding in the back seat of the car under a command called `caffeinate`, which is exactly what it sounds like, keeping it awake so the whole thing could be watched while we drove.

Let me back up.

---

### A test that can see

After the NO-GO, the fourteen-day plan was dead. The shadow could run for fourteen years and prove nothing if it couldn't see what it was supposed to be judging.

So on Tuesday I posted a decision on the cutover issue:

```
decide: watched-shadow
```

The new rule was smaller and stricter. Forget the calendar. Instead, the in-cluster brain had to **agree** with what actually happened on:

- at least one start (picking up a piece of work),
- at least one revision (a round of review and fixes),
- at least one merge decision,

all inside **six continuous hours**, with no gap in its heartbeat longer than three minutes, and **every disagreement explained**. Watched by alerts that page my phone, and by a dedicated AI session reading the report on a schedule.

Six hours. One of each. How hard could it be?

---

### The Mac in the car

That same afternoon, the holiday road trip started. That was always going to happen. The cutover was supposed to be done before it.

Instead, the scaffold came with me. The laptop rode in the car, the watcher and the AI sessions kept running on my phone's hotspot, and I answered questions at gas stations ~every 90 minutes. When the lid closed, everything paused and picked back up on wake.

Two things made this survivable. The Ops lead told me only what was actually blocked on me. And away mode meant that one unanswered question at a gas station didn't freeze everything until the next stop.

My one real scare: one evening, the laptop's watcher crash-looped for three hours because of a setting it didn't recognise yet, and its "I'm dead" alert went to *email*, not my phone. We fixed the paging that night. (Yes, again. Alerts that can't reach me are a recurring character in this series.)

---

### Every fix resets the clock

Here's the thing about a "six continuous hours" rule: **every fix is also a restart.**

Merge a fix to the in-cluster brain? Flux rolls it out, the heartbeat pauses for a few minutes, clock reset. Merge anything that touches the shared code? Every image in the cluster gets rebuilt and restarted, clock reset. Record a disagreement honestly as "a bug we've now fixed"? Correct, honest, clock reset.

And the shadow kept finding real problems, which is the whole point of a shadow:

- **Ackbar rejected fourteen of fourteen pull requests.** It looked like he was being strict. He was being sent the code change and never the issue it was supposed to solve, so every change looked unmotivated. Imagine reviewing a pull request with no ticket, fourteen times in a row. I'd reject them too.
- **The merge gate could never pass one kind of pull request.** Three of the facts it checks were hard-coded to "unknown", and unknown counts as no. Fail closed again, and invisible until something tried to merge for real.
- **A revision nobody logged,** so the comparison saw the real one and had nothing to pair it with.

Eventually we put a hold on the repository: no merges that restart the cluster until the test passes, unless the merge fixes something the test depends on. Freezing your own platform so the test of your platform can finish is a strange feeling. It's also correct.

Which brings us back to Thanksgiving, 2 AM, "nothing qualified now", and the revision that wouldn't come.

---

### It's a trap

A revision needs Ackbar to reject something *with findings*, so the agent has something to fix.

In the 72 hours before the test finally passed, Ackbar returned **eight** verdicts of "too large for review". Too large isn't a revision. Nothing to fix, no round, nothing to compare. A big chunk of his output was landing in a bucket the test couldn't count, and I'd been filing it in my head as "the agents are writing big changes; we should split them up, trim the lockfiles, move tests out."

On Friday, a revision finally happened. A docs change, a real finding, a real fix, and the second round came back clean. At 12:53 PM the alert fired:

```
shadow MET  (18h02m · starts 8 · revisions 1 · merge decisions 1 · unexplained 0)
```

About an hour later, someone finally *read the logs* for those too-large verdicts instead of theorising about them. All eight said the same thing: **the answer was cut off.** Ackbar's settings capped his *reply* at 4,096 tokens. The changes were 32 to 65 KB against a 120 KB limit, so none of them was too large. Ackbar had simply run out of room to finish his sentence, and the code treated a half-finished answer as "too large".

Every fix I'd been considering would have changed nothing. The bug that starved the test for three days was found about an hour after the test passed anyway.

Admiral Ackbar was right. It was a trap. It just wasn't in the code.

---

### What the clock was measuring

I've thought a lot about whether "watched shadow" was the wrong test, given how hard it was to pass. I don't think so. Every reset was a real bug: a permission the brain didn't have, a fact nobody was producing, a reviewer who couldn't see the task, a verdict lying about its own cause. Fourteen quiet days would have found none of them. Six watched hours found all of them, because the rule was "explain every disagreement", and explaining them meant reading the logs.

It also took me most of the week to see that the fourteen-day soak and my 510 approvals were **the same mistake**. Both felt like safety. One measured a calendar and the other measured my patience. Neither measured the system.

So the cutover plan got reshaped. The new brain would start by merging only the lowest-risk tier on its own. Every repository got a temporary rule making everything else need me again, a **warranty period**, while I read the numbers. And no automatic rollback yet, because, as I told the Ops lead: *"until I manage a revert myself, I don't want to automate it."*

---

### Cutover night (Saturday, November 28)

We got home. At 7:26 PM, step one. The last test read before it was the best one yet: 47 hours, 3 agreeing revisions, 16 merge decisions, and 19 disagreements with every one explained.

The first hour went exactly to plan. Kamino paused, and the pause drained in 31 seconds because nothing was in flight. The held fixes merged, including the one-line change that ended Ackbar's "too large" era. At ~7:42 the watcher on my laptop was switched off for good. The keys moved from my laptop into the cluster without ever being shown on a screen.

Then the cluster left bootstrap mode, and the new brain refused to start. That one was designed: it saw live keys while a flag still said "bootstrap", and refused. One more merge, and at ~8:30: **mode: steady.**

Then the first real snag. Every pass of the merge controller failed, with GitHub saying "not found" for repositories it plainly had access to. Its gate was now required on 13 repositories, so **nothing in the homelab could merge until it worked.**

The cause, found in ~15 minutes: in the new mode, each key opens exactly one repository. The code that reads results *page by page* forgot to say which repository it was asking about, so every multi-page read used the wrong key. One line to fix. The test could never have caught it, because in shadow mode there were no per-repository keys.

I merged the fix past the very gate it was fixing. The same bug turned up twice more, and the second fix went in the same way. At **9:55 PM** I unpaused. Two and a half hours from step one, against an estimate of two to five. Seven minutes later, the merge controller made its first merge under its own name. It was the write-up of a bug it had hit that evening.

Then, after 11, the big one. The new brain hadn't started any work. Its refusals said its usage data was stale, which looked like the problem. Its event log said otherwise: **the deployed brain had no starter.** The piece that actually launches an agent had never been plugged in. Every "start" was a phantom: an event logged, a counter bumped, and nothing launched. Kamino after cutover was perfectly safe and did no work at all.

A shadow never starts anything for real. That's what makes it a shadow. So it could never have noticed.

"Why wait till morning?" I asked. "That just wastes clock." The fixes went in that night. At 11:50 PM, Kamino's first real start, an agent working on monitoring for Kamino itself, lasted about a minute before the next restart killed it. A freshly restarted merge controller hasn't heard from Home Assistant yet, so it assumes the **restraining bolt** is on, and it parked the agent. The kill switch worked perfectly, against my own deploy. There's a ten-minute grace period now.

After midnight I caught myself making the calendar mistake a third time. The plan said "watch it for 48 hours, then call it done". Why 48 hours, and not a list of things we've actually *seen* it do? So the finish line became a checklist: real starts including a revision, a merge of each kind of work, a correct refusal, a live dead-man alarm, plus one clean day spanning midnight so the nightly jobs run inside it.

At 1:23 AM, the first pull request to Kamino's own repository merged through the new gate, on my approval, with no bypass. It was the updated operator guide, documenting everything that had broken that night.

---

### What I'd tell you

**A test only measures what it can see.** The watched shadow was the right call, and it found real bugs. But it proved that two brains made the same *decisions*. It proved nothing about the things a shadow never does: hold a narrowed key, start a real job, merge under its own name. Those ran for the first time on the night, and that's where the night's worst bugs were.

**Fail closed is what makes a bad night survivable.** The worst bug of the night was a platform that did nothing. That's an annoying bug, not a dangerous one. Decide ahead of time how a thing fails, because it will fail at the exact moment it starts doing something for real.

---

### Current state (Sunday, November 29, ~1:30 AM)

✅ Cutover done. The scaffold is off; the cluster is in charge.
✅ First merges by the merge controller under its own name
✅ First real agent start (about a minute long, but real)
⚠️ Under warranty: everything except the lowest tier still needs me
⚠️ More than fifteen bugs found by midnight, all but one failing closed
⏳ Finish line: a checklist, and a clean day

**Next time:** the checklist resets every time we ship a fix, my phone won't stop buzzing, the agents spend days doing almost nothing, and at 3 AM I merge something I shouldn't have.

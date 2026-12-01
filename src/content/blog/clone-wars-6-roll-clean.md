---
title: 'Roll Clean'
description: 'Thirteen restarts of the clock, a phone that wouldn''t stop buzzing, a 3 AM merge past a reject, and the clean day at last.'
pubDate: '2026-12-01T13:00:00-06:00'
---
*The Clone Wars of My Closet, part 6 of 6*

**Status:** Kamino passed its warranty. For twenty-four hours nobody touched it. It started 58 pieces of work and merged 68 pull requests on its own, twice as many as I did.
**Bad news first:** getting to those twenty-four hours took three days and thirteen restarts of the clock. Along the way my phone turned into a very expensive `ls`, a "read-only" rule turned out to be anything but, and at 3 AM I merged something I shouldn't have.

**Previously:** the cutover happened, and the night found bugs that six days of testing couldn't. Kamino was in charge but under warranty: everything except the lowest-risk tier still needed me, and the finish line was a checklist plus one clean day.

---

### Every fix resets the clock, again

You'd think I'd have learned. The finish line had the same catch as the six-hour test in part 5: **any restart of the brain restarts the clock.** And the day after a cutover is exactly the day you most want to ship fixes.

From the unpause to Monday afternoon, the clock started fourteen times. Thirteen resets. Sunday alone had eight fixes merged one after another, each one rebuilding and restarting everything, each one waited out before the next went in. One start was thrown out entirely, because a merge landed in the middle of the previous restart, so the "build we were testing" was never the build that was actually running.

Some of what those fixes fixed was the kind of thing only real use finds:

- **The disk filled up.** Every agent gets a scratch disk for its work. In-cluster Kamino never cleaned them up. By Sunday morning the allowance was full and nothing could start for about ten hours. Nobody noticed, because "nothing started" looks exactly like "nothing was ready". In people words: the dishwasher was full of clean dishes, so nobody could cook, and everyone assumed nobody was hungry.
- **Kamino's own bug reports never got picked up.** When the merge controller finds a problem, it files an issue. Those issues weren't on the list of things Kamino considers starting. Six sat waiting.
- **My change requests did nothing.** When I asked for changes on an agent's pull request, nothing happened. Only Ackbar's rejections turned into a round of fixes.

By Sunday night I'd had enough of whack-a-mole and went back to the rule that had worked before the cutover: **batch the fixes.** On Monday morning I accepted one last reset, six fixes went in together, and at 12:56 PM the restart came clean. That was the clock that stuck.

The checklist filled within ninety minutes, because the batch had unblocked a queue of work. From there it was just waiting: twenty-four hours, ending no earlier than 12:56 PM Tuesday.

The same restart switched on one more thing. I'd half forgotten it was on the list.

---

### The phone that wouldn't stop

At 12:58 PM Monday, **Mothma** went live. If you've forgotten Mothma from part 4: when an agent wants to run a command no rule covers, my phone buzzes with three buttons, and silence means no. Until Monday she'd only been pretending. Now every question was real.

It turned out almost everything was a question.

The rules had been written back when agents worked in three repositories. They now worked in thirteen. Reading a file in any of the other ten, listing a folder, searching for a word: no rule, so it buzzed my phone. In the first afternoon Mothma asked me 33 times. When we replayed every command from her pretend phase against the live rules, 2,249 of 3,784 would have asked me. My phone had become a very expensive `ls`.

So that evening I approved a change: an agent can read, list and search inside its own copy of the code without asking. Writing, installing, reaching the internet, or touching anything outside its own folder still asks.

Then the review of that change did what reviews are for. To write the new rules, we had to look hard at an *old* one: the rule for read-only `git` commands, allowed since the very beginning. It turned out to allow anything that *started* like a read-only command. In people words: a sign that says "visitors may look around" doesn't mean "visitors may look around and also rearrange the furniture", but that's how this rule read it. A few of git's options write a file wherever you point them, and a few quietly read files outside the project. All of them went through a rule called "read-only".

It was closed within half an hour, by writing the rule properly, as a short list of exactly what each word of the command is allowed to be.

What I took from it:

- **An allow rule is a promise about everything it matches.** "`git log` followed by anything" is a promise about *anything*, and nobody had read anything.
- **Asking too much is a security bug too.** Thirty-three buzzes in an afternoon trains you to tap "allow" without reading. The fix for the noise and the fix for the hole were the same afternoon's work, and I don't think that's a coincidence. You only look closely at a rule when it annoys you.
- **The old rule was the dangerous one.** The new rules got a careful review because they were new. The hole was in the rule everyone had stopped looking at.

---

### Where did the work go?

With the checklist done, I looked at the other number I care about: how busy the clones actually were. My dashboard's answer was rude. Kamino has six slots for agents working at once. On a typical day, the median number in use had been **zero.** I'd built a clone factory, and the clones were mostly standing around in the hangar.

My guess was that grooming (turning a rough issue into a job an agent can finish) was too slow. So I asked a session to measure the whole pipeline before I changed anything. Good thing, because my guess was wrong:

1. **There was no work.** Sixteen of seventeen issues waiting to be groomed were blocked on other unfinished work.
2. **The work there was sat waiting on my phone.** Most recent starts went to agents that ask Mothma before every command. Every one of them hit a question within two minutes and then sat holding a slot while my phone buzzed. Five of the six slots were taken by agents doing nothing but waiting for me.
3. Grooming speed came last, and only mattered on nights when lots of new issues showed up at once.

So it was the phone problem again, seen from the other side: **an unanswered question isn't free. It holds a seat.** The real fixes were code, and code restarts the clock, so they had to wait for the warranty. What I could do that night was the small one: let grooming run right away when there's new work and an empty slot, instead of waiting up to two hours.

Then I made sure there'd be new work. Overnight, a set of sessions swept the whole homelab for problems worth fixing and filed ~60 issues. Starts picked up.

Then Kamino hit GitHub's rate limit and stayed there for two hours. I'd love to tell you it was my grooming change, because that's a tidy story. But nobody has read which calls burned the allowance, and the biggest batch of starts came *after* it recovered, not before. So: cause unknown, and by this series' own rules I don't get to guess. A rate-limited Kamino can't do anything, which is the failing-closed behaviour I'd been praising all week. But "nothing bad happened" and "everything is healthy" are different sentences.

---

### Merged past a reject

At two in the morning I was awake anyway, so I worked through the approval queue: eleven pull requests, all reviewed clean. Then two more turned up, both stuck behind an Ackbar rejection. His reasons weren't visible anywhere. The suggestion was to merge past him, and at 3:03 AM I did.

His reasons existed. They just never arrived. When Ackbar rejects something, Kamino posts his reasons as a comment on the pull request, and since the cutover that comment had been failing: Kamino's new keys could comment on issues but not on pull requests. We'd known since Sunday and filed it as "fix after the warranty". Nobody had connected "the comment doesn't post" with "so nobody can read why Ackbar said no". An unexplained rejection had quietly started to look like a weak one.

Shortly after I merged, someone read his verdicts straight from the database. One was **high severity**: a preview feature in my smart-home tooling undercounted how many devices a command would touch, which is the one number a preview exists to get right. The other had two medium findings.

Both were fixed properly, through the normal gate, about fourteen minutes after I'd merged the originals. No harm done. But it's the whole series in one morning: **a bug that looked cosmetic, a comment that didn't post, was actually a blindfold on a safety check.** And the human at the merge button, the guardrail I'd kept for exactly this, was the one who merged it, at 3 AM, on a suggestion.

The rule now: if Ackbar's reasons can't be read, they get read before anyone suggests going around him.

---

### Two last knobs

**The runaway alarm.** One of the warranty's conditions was "no runaway": an alarm fires if any single piece of work reaches six rounds. Overnight one piece hit five, and I started to worry. Then the numbers said something better. Ackbar can send any piece of work back at most twice, ever, so automation alone tops out at three rounds. Everything above three was *me*, restarting or resuming things by hand. The only way to set off the runaway alarm was for me to touch it. So the fix was one line in my Ops lead's notes: hands off those pieces until the watch ends. An alarm only you can trip is a useful thing to know about your system.

**The impossible condition.** The clean day was also supposed to include a usage-limit reset, to prove Kamino survives one. My plan only resets weekly. No weekly reset can be guaranteed to fall inside a twenty-four-hour window. I dropped the condition at 4:42 AM and wrote down why. A condition the system can't meet isn't strict. It's broken.

---

### Roll clean

At 12:57 PM Tuesday, the result posted: **ROLL CLEAN.**

For twenty-four hours, across midnight so the nightly jobs ran inside it, nobody touched the brain. No restarts. Kill switch off, nothing paused, backups ran, no alarms. The highest round count on any piece of work was five, and you know whose five those were.

What it did in that day:

```
58 starts
37 revision rounds
25 parks
36 refused starts
68 merges by the merge controller, 32 by me
```

Two of those numbers matter more than the rest. **68 to 32:** the machine merged twice as much as I did, on a day I was watching it closely. And **36 refusals plus 25 parks:** sixty-one times in one day, Kamino said no, or stopped and waited for me. That's not a failure count. That's the design working where I can see it.

"Clean" has footnotes, and one is too good to skip. At 10:13 PM Monday, an agent's install command kept retrying a website it isn't allowed to reach. The firewall logged every refusal faithfully: 546,000 lines in four minutes. The logging system choked, and one computer's logs went dark for about twelve hours. In people words: a kid jiggled a locked door handle half a million times. The lock held. The doorbell camera filled its memory card recording the jiggling. The warranty watch didn't notice, because it never read the logs in the first place. The fix is in, and two more are on the list.

The other footnote: the runaway alarm's gauge had gaps for ~16% of the day, because its measurements kept timing out. The condition still held. The alarm just couldn't see all of it, which by now should sound familiar.

---

### What the shadow couldn't see

Before the cutover I wrote that a test only measures what it can see, and I meant the fourteen-day soak. It turned out to be true of the watched shadow as well. Forty-seven hours of agreement proved the two brains made the same *decisions*. It proved nothing about what a shadow is built never to do: hold a real key, start a real job, merge under its own name, ask a human a real question, comment on a pull request. Those ran for the first time on cutover night and the days after, and that's where every bug in this post lived.

What made those days survivable was two things. Kamino failed closed nearly everywhere: its worst bug was a platform that did nothing, and its worst night was a rate limit that made it do nothing for two hours. And where it didn't fail closed, the warranty had already put me back in the loop.

Mostly. **The human at the merge button cut both ways.** The cutover-night fixes went in past the gate they were fixing, on my say-so, and that was right. Three nights later the same say-so merged two pull requests past a rejection nobody could read. Same hands, same button. The difference was whether I had evidence.

And **every guard reads something.** The soak read a calendar. The shadow read decisions. Mothma's old rule read the first word of a command. My 3 AM self read a suggestion without its reasons. Each one was exactly as good as what it could see, and each one felt like safety until someone asked what it was actually reading.

---

### What I'd tell you

**The human belongs at intake, not at the merge button.** I said it in part 4 and I'll say it again. I decide what work is worth doing. Machinery I can read decides whether each change is safe to land.

**Decide how it fails before it does something for real.** No rehearsal covers the real side effects. They're the part a rehearsal is built not to do.

**A question to a human is a side effect too.** It costs attention. It holds a seat. Ask too often and it stops being a question and becomes a reflex.

---

### Epilogue: the evenings

This series started with cameras, because I needed to know who was at the gate. The homelab existed because of a real need, and it got built because AI made it possible to build in the time I actually had: evenings, around a day job and two little kids.

Then it grew until it ate those evenings. Not with emergencies, mostly. With upkeep: updates, approvals, fixes for whatever the last alert was about. I'd become the repairman and the merge button, and the ideas sat in a list I never got to.

Kamino was never really about clones. It was about the evenings. On its first clean day it merged 68 things I didn't have to, refused 36 it shouldn't start, and asked me only when it needed my hands. Whether that gives the evenings back is the next experiment, and I'll measure it the way this series measured everything else: with data, and a ~ on anything I'm guessing.

---

### Current state (Tuesday, December 1)

✅ Warranty passed: ROLL CLEAN
✅ 68 merges by the merge controller in a day, 32 by me
✅ A phone that buzzes when it should, not when an agent wants to read a file
⚠️ Fixes that waited on the warranty can ship now: the slots held by waiting agents, Ackbar's missing comments
⚠️ The log flood: fixed once, two follow-ups open
⏳ Next: the last "needs me for everything" rules come off once three trust-boundary rules land; then the shadow is uninstalled, and a few days later the old bootstrap key is deleted
❓ Did I get my evenings back? Ask me in a month.

*That's the series. Thanks for reading, and may your clones fail closed.*

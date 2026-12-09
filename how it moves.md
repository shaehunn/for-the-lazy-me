*A companion to [the foundation](readme.md)*

# How it moves

*An illustration, not instruction, of what can grow from the foundation.*

From the outside, the work looks like one long conversation: you say what you want, and you say yes or no. This page shows what can be moving on the inside, one short scene at a time. Most of the work needs no question at all. The scenes show the moments that do. Each part also names the idea behind it.

Each part answers a specific problem. A part is worth building when its problem shows up, and worth retiring when it's gone.

Most of these parts are there because of how AI works today. It forgets between chats. It tends to treat whatever is written down as an instruction. Rereading costs something every time. It doesn't think the same way twice: the same model, given the same question, can reach a different conclusion, and a smarter model isn't automatically closer to your judgment. And it gets replaced by a better model every few months. When any of that changes, the parts that answer it can go.

## Contents

**Everyday work**

1. [The first day](#1-follow-the-first-day)
2. [A piece of work](#2-follow-a-piece-of-work)
3. [A question](#3-follow-a-question)
4. [A remark](#4-follow-a-remark)
5. [A chat](#5-follow-a-chat)
6. [A mistake](#6-follow-a-mistake)
7. [A matter of taste](#7-follow-a-matter-of-taste)

**Getting better**

8. [A suggestion](#8-follow-a-suggestion)
9. [A disagreement](#9-follow-a-disagreement)
10. [Two kinds of notes](#10-follow-two-kinds-of-notes)
11. [A lesson going the other way](#11-follow-a-lesson-going-the-other-way)
12. [A cost](#12-follow-a-cost)

**Checks and balances**

13. [A page as it grows](#13-follow-a-page-as-it-grows)
14. [A check](#14-follow-a-check)
15. [A second opinion](#15-follow-a-second-opinion)
16. [An escalation](#16-follow-an-escalation)

**Change over time**

17. [A change to the setup itself](#17-follow-a-change-to-the-setup-itself)
18. [A clear-out](#18-follow-a-clear-out)
19. [A new model](#19-follow-a-new-model)

---

## Everyday work

### 1. Follow the first day

`bootstrapping · minimal setup`

| What you see | What happens inside |
|---|---|
| You hand your AI the foundation and say the starting sentence. | It reads the page, then looks at what it has to work with here: where it can keep files, what it can remember, what it can automate. |
| AI: "Done. Here's the smallest version that fits: a place for records, a note of where we are, and your own words kept as we go. I'll move us to a fresh chat when it's time. If you ever start one yourself, just say 'continue.'" | Your starting sentence already asked for this, so it doesn't ask again. Three things are set up and nothing else. No checks, no schedules. Those wait for a problem that calls for them. |
| You start on what you came to do. | Your first remarks are already being kept, with what they were about. |

What the first day can leave behind, where the AI can save files:

```
records/
  foundation.md - the foundation, as you handed it over
  handoff.md    - two steps back, where we are, two steps ahead
  your-words.md - your words, word for word, with the date and what they were about
```

Where it can't, the same things fit in one note you paste into each new chat. Either way, the first handoff can be this short:

```
Two steps back: you asked for the smallest setup, then I made a place for your words and this note.
Where we are: nothing built yet. Next job: a cover page.
Two steps ahead: draft two cover versions, then ask you which one.
Why: the work should shape the setup, so nothing else is set up yet.
First review: after the first few pieces of work.
```

*Its problem: a setup that asks for a week of configuration never gets started.*

### 2. Follow a piece of work

`plan–approve–build–verify · human in the loop`

| What you see | What happens inside |
|---|---|
| You: "i want a cover for this" | The AI looks at what's already there before proposing anything. |
| AI: "Here's a rough version and what I'd build. A few choices are still open, and here's what I'd pick." <br>You: "yes build it" | This piece isn't built before your yes. The yes is recorded with what it covered. |
| AI: "Built and checked. Have a look." | It saved a way back first, built, then checked its own work against what was agreed. |
| You: "good, but title is too small" <br>It fixes that. <br>You: "yes" | The work is saved. The record is updated: what was done, what changed on your word, what's next. One line notes what it learned. |

*Its problem: work that starts before you agreed what it is.*

### 3. Follow a question

`closed and open questions · recognition over recall · choice architecture`

| What you see | What happens inside |
|---|---|
| AI: "Here are five small fixes. Pick the ones you want." <br>You leave out the fourth. | Each one says what it does and why, so nothing needs explaining first. Five decisions take one reply. When you're asked to pick, what you leave out counts as a no. |
| AI: "Which cover?" Two versions side by side, with the AI's pick marked. <br>You choose neither and say: "first with the second's colours" | Ready-made answers are a shortcut, not a fence. Anything outside the choices counts in full, and it's kept as your words. |
| AI: "This one needs your own words: what should the back page say about you?" | Some answers have to be yours: what only you know, direction, anything new. For those it asks openly, and keeps the question short. |
| Months later, you: "what did i pick for the cover back then?" | Each answer was kept with its question and what it was picked from. A click reads as clearly a year later as a sentence would. |

*Its problem: every question costs you a reply, and one that needs explaining first costs two.*

### 4. Follow a remark

`feedback triage · conflict detection · rule supersession`

| What you see | What happens inside |
|---|---|
| You: "hmm, is that too bright?" | A question gets an answer, not a change. The AI says what it thinks and leaves the work alone until you decide. |
| You: "not like that, i asked for the simple version" | The AI redoes it, then sorts the remark. This one says something lasting, so it's written down in your words, with the date and what it was about. |
| Weeks later, you: "make it more complex" | That goes against the written preference. Your words win on the spot, and one line goes into the friction note, where clashes like this are counted. |
| Later, you: "why so plain? i want full complexity" | Same rule, again. Twice could still be coincidence. |
| Later still, you: "don't keep it simple this time..." | Three times is a pattern. |
| AI: "This rule keeps getting in your way. Keep it, change it or drop it?" <br>You: "change it, simple by default unless i say" | The rule is rewritten in your new words. The old wording is recorded as retired, with the reason, so a stale copy can't bring it back. |

*Its problem: rules pile up, and some stop matching you.*

### 5. Follow a chat

`session abstraction · persistent state · recovery · portability · fork–join · concurrency control`

*From your side there are no sessions to manage, only the work. Chats become pages the conversation is written on.*

| What you see | What happens inside |
|---|---|
| The work reaches a natural break. AI: "Move to a fresh chat?" <br>You: "ok" | The handoff is brought up to date. A new chat opens, reads it, and checks it against the real state of the work before doing anything. The old chat is archived. |
| The conversation simply continues. | Where the handoff and the work disagree, the work wins, and the handoff is corrected. |
| You: "what was that idea from last week about the colours?" | The AI looks where it's cheapest first: the handoff, then the summaries beneath it. Neither has it. That doesn't mean it never happened. Summaries keep what seemed important at the time, and a passing idea can fall out of one. |
| AI: "It wasn't in my notes, so I went back to the chat itself. Here it is." | You remember it, and that is reason enough to go down to the originals. The AI finds the idea in the record of that chat and writes it down this time. If the originals weren't kept, it says so instead of guessing. |
| You're deep in a long discussion, thinking something through. | No move is offered. Here the conversation itself is the work, and breaking it would lose more than it saves. The AI keeps the handoff current and waits for a real break, unless a limit gets close. |
| One day the automatic move isn't available. You open a new chat yourself and type "continue" | Same result. Every automatic step has a manual one that needs only the records. |
| A chat ends without warning mid-task. You open a new one: "continue" | The handoff was kept current along the way, so it's only a little behind. The new chat finds the last safe point and picks up from there. |
| You: "i'm switching to my other account" <br>Then, you over there: "continue" | The AI stops at a safe point, saves the work, and marks the handoff "in progress": done, left, next. A different account reads the same records and carries on. |
| You: "can you find out why the old version was faster?" <br>AI: "I'll open a side chat for that, so we can keep going here." | The AI opens it itself, so the two are linked: the side chat knows what it's for, and reports back here. Only one chat at a time changes the work and the records. A side chat only adds its report, where the main chat will read it. |
| You go over to the side chat and dig into the problem with it for an hour. When you come back, the main chat already knows what you decided. | A side chat can take on any size of job. What you decide there comes back with its results, so it all stays one conversation, and the side chat is put away. A chat you open yourself while the main one is still going is treated the same way, unless you say "continue" there. Then the work moves to it, and the old chat sees this in the records and stops. |
| You have two projects going at once, each in its own chat. | In each project, one chat at a time still changes the work. But what's learned about you is shared by both, so either could change it. A shared page is never rewritten from an old copy. A chat reads it again just before changing it, and changes only what needs changing. That keeps one project from quietly undoing the other's changes. |

*Its problem: every chat ends, and so does every account, app and model. And chats running at once can drift apart, or write over each other.*

### 6. Follow a mistake

`rollback · postcondition verification · bounded retries`

| What you see | What happens inside |
|---|---|
| You: "go ahead with the change" | Before touching anything, the AI saves a way back. |
| AI: "It didn't pass the check. I think I see why. Trying once more." | It works out what failed and whether one more try is worth it. |
| AI: "Still failing, and I'm not getting closer. Here's what's wrong, what I tried, and how to go back to where we were. What would you like?" | Correction has a stopping point. It stops digging and brings you the problem, the evidence and the way back. |
| You: "go back, we'll do it differently" | The work is restored and the lesson sorted. The cause is clear, so the method changes and the reason is kept. A guess would wait in the notes, with what to watch for. |

*Its problem: the same mistake twice, or one mistake dug deeper.*

### 7. Follow a matter of taste

`contextual preference learning · hypothesis validation`

| What you see | What happens inside |
|---|---|
| You, looking at three versions: "the second one. first is too busy and not feeling the third" | Each reaction is kept with what you were looking at. Alone, "not feeling it" can't be acted on. Next to the thing itself, it can. |
| The same, many times, over many weeks. | The pairs pile up: what you were shown, and what you said. |
| AI: "I think I see a pattern. You pick the calmer version nearly every time, as long as one detail stands out. Is that right?" <br>You: "mostly. calm, yes, but never flat" | The guess is brought to you instead of being quietly applied. Your correction is written down in your words. |
| The next versions you're shown are already closer. | Before showing you anything, the AI checks its own work against that description. It stays a reading of you, open to correction. |

*Its problem: taste is real, and hard to put into words up front.*

---

## Getting better

### 8. Follow a suggestion

`proactive optimization · goal reassessment`

| What you see | What happens inside |
|---|---|
| Nothing is wrong. The work runs smoothly. | The AI notices that a job you do by hand every week is something your tool can do in one step. You never asked, because you didn't know the feature existed. |
| AI: "Your tool has a built-in feature that does the weekly job in one step. Want me to switch to it?" <br>You: "not now, ask me again after this project" | The answer is written down with the idea, and with when to bring it back. It isn't raised again before then. |
| AI, at a later review: "One question about direction. Everything runs well, but is this still the shortest way to what you're after?" | It has stepped back from the process to look at the goal. A workflow can run flawlessly and still be pointed at the wrong thing. |

*Its problem: you can't ask for what you don't know exists.*

### 9. Follow a disagreement

`disagree and commit · human final authority`

| What you see | What happens inside |
|---|---|
| You: "add another check so that never happens again" | The AI looks at what already guards against it. There are two checks on the same thing. |
| AI: "I'd advise against a third. The first one should have caught this and didn't, so I'd rather fix that one. Here's why. It's your call." | It disagrees openly, with reasons, before doing anything. It doesn't quietly comply, and it doesn't quietly do something else. |
| You: "fine, fix the first" or "no, add it anyway" | Either way it does what you decided. The disagreement is noted with the outcome, so a later review can see who turned out to be right. |

*Its problem: an assistant that only agrees is no check at all.*

### 10. Follow two kinds of notes

`separation of modification privileges`

| What you see | What happens inside |
|---|---|
| Nothing. | During the work the AI learns that a certain tool gives stale results unless it's refreshed first. That's craft, so it goes straight into its own methods, with the reason. No permission needed. |
| AI, at the close: "Two things I added to my own notes today." and lists them. | Its own notes change freely, but never silently. You can always see what was added. |
| AI: "One more thing. Your rule says always show two options. Today that slowed us down more than once. Do you want to keep it?" | This lesson touches one of your rules. Those change only on your word, so it asks. |
| You: "keep it" | The rule stays exactly as it was. Your answer is noted beside it. |

*Its problem: either the AI rewrites your rules, or it can't learn anything without asking.*

### 11. Follow a lesson going the other way

`coevolve`

| What you see | What happens inside |
|---|---|
| You: "can you make the room feel bigger?" | There's a known technique for exactly this, and you haven't come across it. |
| AI: "There's an old stage trick for that, called forced perspective: things get smaller toward the back, so the space reads deeper. I'd use it here." <br>You: "oh yes, do that" | It names and explains the technique before using it, instead of quietly producing a result you couldn't ask for again. |
| Weeks later, you: "use forced perspective here too, but softer" | You now direct with a bigger vocabulary. The setup learns you, and you learn the craft. |

*Its problem: only one side of the pair is learning.*

### 12. Follow a cost

`cost telemetry · amortization (solve once, reuse)`

| What you see | What happens inside |
|---|---|
| Nothing. | Every finished piece of work leaves one line about what it took: time, computation, and how often you had to step in. |
| AI, at a review: "One habit costs more than it gives. I reread all our notes at the start of every chat and rarely need most of them. I'd read the handoff first and go deeper only when needed." <br>You: "yes" | The lines made the cost visible. Your attention counts as a cost too, and it's usually the most expensive one. |
| AI: "The export problem eats an hour every time. I'd like to spend one long session with the strongest reasoning to solve it properly." <br>You: "go ahead" | Expensive once. A hard problem is worked through fully and written down as a method, with the reasons. |
| The next time, it takes minutes. | Cheap from then on. A lighter model can follow the method without redoing the thinking. |

*Its problem: nobody can see where the effort goes, so nobody can decide where it's worth spending.*

---

## Checks and balances

### 13. Follow a page as it grows

`context budgeting · knowledge compression`

| What you see | What happens inside |
|---|---|
| Nothing. You're working. | The AI adds a note to a page that every chat reads at the start. The page passes its limit, and a simple guard says so at once. |
| Still nothing. | The AI trims its own additions first, never your words. Detail moves down a layer, where it can still be found. |
| AI: "The preferences page is full, and everything left on it is yours. I can't shorten it sensibly. Raise the limit, or go through it together?" | When a limit can't be met honestly, it says so instead of squeezing. |

*Its problem: notes get too long to read, so they stop being read.*

### 14. Follow a check

`defense in depth · multi-timescale review`

*The redundancy works like a gear train. Each check turns slower than the one beneath it and catches what that one can't.*

| What you see | What happens inside |
|---|---|
| Nothing. | **Every edit:** a fast, simple guard. It knows only limits and a short list of key lines, like your core rules, that must never disappear. Today it passes. |
| AI: "That's done and closed out." | **Every finished piece of work:** a close-out. Records updated, handoff current, the guard run once more. It passes again. |
| AI, some time later: "One of the limits has gone hollow. It counts lines, and the lines have been getting longer, so it kept passing while the page kept growing. I'd change what it measures." <br>You: "yes" | **Every so often:** a review. It asks what the fast gears can't. Are lessons reaching the methods? Which rule keeps causing friction? Has a check gone hollow? What can go? |
| AI, after a model change: "I've been through the whole approach, the reviews included. Here's what I checked, what I didn't, and what I'd change." | **Every new model, or a big change in tools:** a full audit is suggested. |
| You: "yes to the first two but wait on the third" | **Over all of it: you.** Every proposal gets a yes, a no or a "wait," and a "wait" is kept with when to ask again. One you haven't answered yet stays open, isn't taken as a yes, and comes up again when the work needs it or at the next review. |

The fast gears are cheap and simple on purpose. The slow ones are thoughtful and rare, which is where better reasoning belongs. The chain ends with a person.

Checks differ in strength. A few can stop a change. Most only report, and rely on the AI to act. Some rules have no check at all. They hold only because the AI follows them, and they matter just the same. A rule earns a check when it keeps being missed, or when one miss can't be undone. A review says which is which. And changing a check that guards one of your rules counts as changing the rule: it needs your yes. Some mistakes still slip past every check, and are found only later, often by you.

*Its problem: checks fail too.*

### 15. Follow a second opinion

`independent reasoning · confirmation-bias reduction`

| What you see | What happens inside |
|---|---|
| AI: "This is a big decision. I'd like a second opinion before you choose." <br>You: "ok" | The same model can answer the same question differently on another day. Here that's put to use. |
| Nothing for a while. | A fresh chat, on a different model if you have one, gets the question, the facts and your words, but not the first answer. It reasons from scratch. |
| AI: "We agree on the main point and disagree on one. Here are both views and what each rests on." | Agreement adds confidence. Disagreement isn't smoothed over. It's brought to you whole. |
| You: "the second view matches what i meant" | Your choice is recorded with both views, so a later review can see what was weighed. |

*Its problem: a single run can be confidently wrong, and it can't tell from the inside.*

### 16. Follow an escalation

`hierarchical, event-driven review policies`

*Reviews don't only run on a clock. Anything can set one off, at any level, and a small one can call a bigger one.*

| What you see | What happens inside |
|---|---|
| Nothing. A routine review comes round on schedule. | It finds two notes that disagree about the same rule. Fixing the notes is routine. Asking why they drifted apart is not. |
| AI: "Two of my notes contradict each other, and this area keeps needing patches. I'd like to look at the whole area. OK?" <br>You: "ok" | The routine review has called a bigger one. It covers that whole area: its rules, its checks, and whether the approach still fits. |
| AI: "The approach is fine. Several rules were doing one job. I'd merge them and drop a check another one already covers." <br>You: "yes" | Done, and written down with the reasons. A bigger review doesn't have to end in bigger changes. |
| A different day, out of nowhere, <br>you: "the way we work feels clunky lately, and you keep missing things, check everything" | That goes straight to the top. |
| A new model arrives, or a tool changes how it works. | Also suggested to the top: a full audit, because the ground has moved. |

*Its problem: a clock alone reviews too late, or too often.*

---

## Change over time

### 17. Follow a change to the setup itself

`decision records · provenance · outcome tracking`

*The setup keeps a history of itself, separate from the history of the work.*

| What you see | What happens inside |
|---|---|
| AI: "This check hasn't caught anything in a long time, and it slows every close. I'd switch it off for the next few pieces of work and see if anything gets worse." <br>You: "yes" | The check is switched off as a trial, not removed. One entry goes into the setup's own history: what changed, why, on whose word, and what to watch for. |
| AI, a few pieces of work later: "Nothing got worse without it. I'd retire it for good." <br>You: "yes" | The check is removed, and the entry gets a second line on what actually happened during the trial. A check against a rare disaster isn't judged this way, since a short trial can't show what it prevents. |
| Months later, a new model: "There's no check on this. Should there be?" | Before proposing anything, it looks in the history and finds the entry: there was one, and here is why it went. |
| AI: "It was retired because the problem had stopped. The tools have changed since, and it could return. I'd bring it back in a lighter form." <br>You: "wait, ask me after the next big job" | Your "wait" is recorded with the proposal and with when to ask again. Nothing is built, nothing is lost, and it isn't raised before then. |

*Its problem: without the reasons, a later model either repeats old mistakes or is afraid to touch anything.*

### 18. Follow a clear-out

`dependency-aware retention · authorized deletion`

| What you see | What happens inside |
|---|---|
| You: "this is taking up too much space. clear out what we don't need" | Nothing is removed yet. The AI makes a dry run, listing exactly what would go, what would stay, and why. The only way back to an earlier state stays unless you say otherwise, and so does anything a kept item depends on. |
| AI: "Here's the list. This much would go. These I'd keep, for these reasons." <br>You: "yes, keep the two early ones as well" | Exactly that list is removed, and nothing that isn't on it. |
| AI: "Done. Here's what went and what's left." | A short note records what was removed, when, and on whose word, but not the things themselves. A removal has no way back, so your yes on the exact list stands in for one. |
| You: "leave the rest, done here" | That's recorded too. It won't ask again about what you chose to leave, unless something changes. |

*Its problem: keeping everything forever isn't free, and careless removal can't be undone.*

### 19. Follow a new model

`model succession · second-order adaptation (double-loop learning)`

| What you see | What happens inside |
|---|---|
| You switch to a newer model and say "continue" | It arrives knowing nothing of the past months. It reads the foundation, then the records. In one sitting it has everything its predecessor wrote down, without having been there. |
| AI: "Before we carry on, I'd like to audit the setup. It was built for an older model." <br>You: "go ahead" | It investigates independently. The foundation tells it what to care about. The existing rules are only evidence of what was decided before. |
| Nothing for a while. | It asks its own questions. Which methods were written for a weaker model and now hold it back? Which jobs do the tools now do by themselves? Did an earlier model misread something you said? For that one it goes back to your original words and checks. |
| AI: "Here's what I checked, didn't, and would change. Two methods can go. One rule came from a misreading of something you said last spring." <br>You: "show me that one" | It rewrites methods freely, because methods are only directions. It keeps the reasons and your words, because those are the source. Your rules, and anything that loosens its own limits, still need your yes. |

*Its problem: every model is temporary. A better one shouldn't have to start from zero, or be held back by its predecessor.*

---

## What none of this can replace

A capable model could rebuild all of this machinery in an afternoon. It could not rebuild years of working together if they were never kept. However smart it is, it can only know you like an old friend if the history is there to read.

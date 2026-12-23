---
name: full-plan
description: 'The whole marketing plan for a founder, from positioning to attention, leads, and offers. The main command in Fix My Marketing. Use when someone says "use Fix My Marketing", "fix my marketing", "do my whole plan", or "where do I start with marketing", describes several problems at once, or is not sure which one they have. Works step by step with questions or all in one go, and checks that the pieces agree. For one job, use positioning, attention, leads, offers, or trust.'
license: MIT
metadata:
  version: "1.0.0"
---

# Fix My Marketing

A founder has something worth buying and it isn't selling the way it should. The cause is nearly always one of four things: people can't place it, don't notice it, notice and drift off, or get close and don't say yes. This journey takes those in order across four phases: a position, an opening that earns attention, a first step worth taking, and an offer that's easy to accept. It is interactive — the agent asks before every decision — and resumable, because every decision is recorded in `docs/`. Each phase uses the book that handles that problem best.

## Core Principle

**Each phase hands the next one its raw material: the position decides what the ad says, the ad decides who arrives, the first step decides who's ready, and the offer decides who buys.** A weak answer early on gets more expensive later. A brilliant hook for a business nobody can place brings the wrong people faster.

This skill sequences the phases, asks the decision questions, and checks that the four answers agree. The five book skills carry the method — open them rather than working from memory of the books.

Plan in this order, but don't spend on ads until Phase 4 is done. Paid traffic to an unfinished offer is the most expensive way to find out what's wrong with it.

## Journey Map

| Phase | Skill | Question it answers | Artifact |
|---|---|---|---|
| 1 | positioning | What are people comparing us with, and why us? | Creates docs/POSITIONING.md |
| 2 | attention | What would make the right person stop? | Creates docs/MARKETING.md |
| 3 | leads | What's worth having before they pay? | Extends docs/MARKETING.md |
| 4 | offers + trust | What's still making it hard to say yes? | Creates docs/OFFER.md |

Phase 4 uses two books in turn. `offers` builds what they get. `trust` makes it believable and comfortable to accept.

## The Books

Each book is its own skill in this plugin, so people can also run one directly. Each has a `SKILL.md` with the full method and a `references/` folder with more detail. Open the `SKILL.md` first. It says when each reference is worth reading.

| Book | Skill | Use it for |
|---|---|---|
| *Obviously Awesome* | [positioning](../positioning/SKILL.md) | What you're compared with, who cares most, what to call yourself |
| *Breakthrough Advertising* | [attention](../attention/SKILL.md) | Angles, hooks, headlines, ads, scripts |
| *Scientific Advertising* | [leads](../leads/SKILL.md) | Free first steps, exact claims, follow-up, testing |
| *$100M Offers* | [offers](../offers/SKILL.md) | What's included, price, guarantee, name |
| *Influence* | [trust](../trust/SKILL.md) | Doubts, reviews, proof, "I'll think about it" |

**One job, not the whole plan?** If the user wants a single ad, hook, script, page, or offer, skip the journey. Open the one skill that fits, do the job, and mention at most one thing from another phase that would hold it back. Of the Operating Rules, only 8 (nothing invented), 10, and 11 apply. If the user can't answer questions, make the call and list your guesses in a line or two at the end.

**Which book for a script or ad?** Go by who's watching. People who don't know the business: *Breakthrough Advertising*. People who need something useful before they'll get in touch: *Scientific Advertising*. People who already know the business and are hesitating: *Influence*. Each has a `content-scripts.md` and a `client-ads.md`.

The tracker `docs/FOUNDER-GROWTH-PLAN.md` is private to this journey and is the resume point that carries state across sessions.

## Find the Constraint

Most founders name the symptom. Use what they say to decide where to look first, then check it with the test.

| They say | Likely phase | Quick test |
|---|:---:|---|
| "Nobody gets what we do" | 1 | Ask three customers what it is. Do the answers match? |
| "We're always compared on price" | 1 | Could a rival put their name on the homepage? |
| "Our posts and ads get ignored" | 2 | Does the first line work for someone who's never heard of you? |
| "People watch, but nobody gets in touch" | 3 | Is there anything to do short of buying or booking a call? |
| "We get leads, but they're rubbish" | 1 or 3 | Does the first step suit people who'd never buy? |
| "They love it, then go quiet" | 4 | Do you know what nearly stopped the last five buyers? |
| "They say it's too expensive" | 4, then 1 | Too expensive next to what? |

If the constraint sits in a later phase, still take ten minutes to confirm the earlier ones. "Too expensive" is often a positioning problem that turns up at the till.

## Operating Rules

1. **Resume first.** Before anything else, read `docs/FOUNDER-GROWTH-PLAN.md` and every artifact in the Journey Map. If the tracker exists, summarize the journey state in 3-5 lines and ask which phase to enter. A journey with a tracker is resumed, never restarted.
2. **Intake on first run only.** No tracker: run the Intake below, then create `docs/FOUNDER-GROWTH-PLAN.md` with every phase statused `pending | in-progress | awaiting-evidence | done | deferred: reason | skipped: reason`. Done when the tracker exists and the user has confirmed the phase plan. In a plain chat with nowhere to save files, keep the plan and decisions in the conversation instead, and work through the phases in the same way.
3. **Phase entry.** Announce what the phase does, the decision it forces, and what it produces. Offer proceed / skip / defer. Done when the user chose.
4. **Open the skill.** Read the phase's `SKILL.md` before doing the work, and any reference it points to for this job. The Brief is a summary for when time is short. State which you used only if the user asks.
5. **In-phase decisions.** Ask every question under "Decide with the user" — with concrete options and your recommendation. Record the choice in Key Decisions. A decision made silently is a defect.
6. **Phase exit.** Present the draft for sign-off before writing. On approval, write or extend the docs/ files and update the tracker.
7. **Artifact discipline.** Read before writing; extend rather than overwrite, and preserve everyone else's sections. See [references/artifact-templates.md](references/artifact-templates.md) when creating a docs/ file for the first time — it has the full skeletons and the one-page summary to hand a client.
8. **Nothing invented.** Every claim, review, number, limit, and guarantee must be true. Where one is missing, write `[FACT NEEDED: …]`, `[REAL REVIEW NEEDED: …]`, or `[PROOF NEEDED: …]`, and say who to ask.
9. **All in one go.** If the user asks for everything at once, or can't answer questions, this rule replaces 2, 3, 5, and 6. Make the decisions yourself and list the ones you guessed under "Assumptions to check". Put the one-page summary first, then the finished pieces under it: replies, posts or script, the free first step, and the offer. Keep the whole answer under about 1,500 words, and offer the extras instead of adding them. Lead with the finished work, and keep framework names out of anything a customer or client will read. Finished means usable today: write the free thing, the replies, and the script, not descriptions of them.
10. **Fit the founder's week.** The person doing the marketing is usually also doing the work. Prefer things made once and sent many times. Say roughly how long each weekly task takes, and cut until it fits.
11. **Clearance before publishing.** If a title, health or money claim, or permission needs checking, make that the first action and hold everything that depends on it.

## Intake

Ask only what isn't already answered. Four or five of these usually do it:

1. What do you sell, to whom, and for how much?
2. Think of your best three customers. What were they using or doing before you?
3. What nearly stopped them buying?
4. Where do people hear about you now, and what do they see first?
5. What can someone do today if they're interested but not ready to buy?
6. What happens to the ones who don't buy? What's the last thing they say?
7. What proof exists: reviews, results, numbers, credentials? What can you truthfully promise?
8. Which of the four hurts most right now?

Skip heuristics: shorten Phase 1 when customers already describe the business the same way without help; skip Phase 3 when people buy on the first visit and the price is low; run Phase 4 first when there are plenty of good conversations and few sales.

Then create the tracker from the template and confirm the plan.

## Phases

Run the phases in order unless intake reordered them. Each phase reads what earlier ones wrote. If an earlier phase was skipped, use the intake facts and flag the gap.

### Phase 1 — Decide what you're next to (positioning)

**Purpose:** Choose the comparison customers make, so the thing only this business has is the thing that matters.

**Brief (fallback):** Work out what customers would do if the business vanished: a rival, a spreadsheet, a relative, or nothing at all. List what it has that those don't, and keep only what passes "only we". Ask "so what?" of each until it reaches something a customer would pay for. Describe the people who care most, in terms you could spot from outside. Pick a category that makes the value obvious: compete in a known one, take a slice of it, or, rarely, name a new one.

**Invoke:** Open `../positioning/SKILL.md` and work from it, starting with the intake facts, above all what the best customers did before. Work out (a) the real alternatives grouped by type, (b) attributes that survive "only we", each taken through to its value, (c) best-fit and not-a-fit customers, and (d) two or three category options with a recommendation.

**Decide with the user:** Which alternative are we really up against? Which one value leads? Who are we *not* for? What do we call ourselves?

**Artifact:** Create docs/POSITIONING.md with `## Real Alternatives`, `## Only We`, `## Lead Value`, `## Best-Fit Customer`, `## Category`, and `## Position in One Line`. Update the tracker.

**Done when:** the one-line position would be untrue or odd if a rival used it, and somebody outside the business can repeat it after hearing it once.

### Phase 2 — Earn the right person's attention (attention)

**Purpose:** Turn the position into openings that stop the best-fit customer, starting from what they already know.

**Brief (fallback):** Choose the one desire that's most urgent, lasting, and widely felt. Place the audience in a stage: knows the product and wants it, knows it but isn't sure, wants the result, feels the problem, or doesn't see one. Open there. Then count the similar promises they've heard: first in, make the claim; a crowd, show *how* it works; worn out, show who it's for. The first line only has to earn the second.

**Invoke:** Open `../attention/SKILL.md` and work from it, starting with the lead value, best-fit customer, and real alternative from POSITIONING.md. Work out (a) the desire, stage, and market maturity, each with a reason, (b) one idea a rival couldn't run, (c) three to five hooks that open from different places, and (d) one full ad or script.

**Decide with the user:** Which audience first: people who know the problem or people who don't? Which hook to lead with? Who's on camera?

**Artifact:** Create docs/MARKETING.md with `## Audience Stage`, `## The Idea`, `## Hooks to Test`, and `## Ads & Scripts`. Update the tracker.

**Done when:** the lead hook fits the stage, carries the position from Phase 1, and would be odd coming from a rival, and one full ad or script exists.

### Phase 3 — Give them a first step worth taking (leads)

**Purpose:** Turn attention into a name and a conversation by offering something useful before asking for money, and find out what each lead costs.

**Brief (fallback):** Sell the way a good salesperson would: offer a service, not a request. The first step should be complete in itself, cheap to give, attractive to best-fit customers, and dull to everyone else. It should naturally raise the question the paid thing answers. State exactly what they get, how long it takes, what it costs, and what happens next. Give every ad its own link, code, or question, so a *sale* can be traced and not just a click. Test small and compare the cost of a customer.

**Invoke:** Open `../leads/SKILL.md` and work from it, starting with the lead hook from MARKETING.md and the best-fit customer from POSITIONING.md. Work out (a) three first-step options scored on usefulness, cost to deliver, and who they'd attract, favoring one written once over one made to order, (b) the page or message copy with exact terms, (c) the follow-up, and (d) a tracking method and a first test that suits the budget.

**Decide with the user:** Which first step can you deliver well every week at ten times the number? What do you need to know about them, and what can wait? What's the most a customer can cost you?

**Artifact:** Extend docs/MARKETING.md with `## First Step`, `## Follow-Up`, and `## Numbers` (cost per lead, per customer, and the ceiling). Update the tracker.

**Done when:** the first step is written with its terms, someone who never buys would still be glad they took it, and the business can tell which ad a sale came from.

### Phase 4 — Make yes easy (offers + trust)

**Purpose:** Build an offer that removes what's stopping people, then make it believable enough to accept.

**Brief (fallback):** *Build it:* value rises with the result and how likely it seems, and falls with the wait and the work. Score all four from the buyer's side and fix the worst first. List every problem between buying and the result, solve each, cut what's costly and unloved, and add a guarantee aimed at the biggest fear. *Make it believable:* find the doubt in the buyer's own words and answer it with one lead principle, such as proof from someone like them, an honest drawback, or a fair comparison. Use a limit only when it's real.

**Invoke:** First open `../offers/SKILL.md` and work from it, starting with the first step from Phase 3, the price, and what nearly stopped past buyers. Work out (a) the four value levers scored with the weakest named, (b) problems matched to solutions, (c) a guarantee the business can afford, and (d) a plain name. That skill's examples are mostly high-priced US offers, so scale them to the business. Only put a price on an extra if it has really been sold for that, and skip the 10x value stack. Then open `../trust/SKILL.md` and apply it to that offer. Work out (a) the main doubt and one lead principle, (b) an audit of existing proof and what to collect, (c) where each piece goes, (d) a message for people who've already said "I'll think about it", and (e) the honest-use test on every element.

**Decide with the user:** Is "too expensive" about price, or about doubt, wait, or work? Which guarantee would you honor without arguing? What are you willing to stop including?

**Artifact:** Create docs/OFFER.md with `## The Offer`, `## Value Levers`, `## Problems Solved`, `## Guarantee`, `## Proof & Placement`, and `## I'll Think About It`. Update the tracker.

**Done when:** the offer can be said in two sentences, the main doubt is answered next to where it comes up, and every claim, limit, and guarantee is true.

See [references/methods.md](references/methods.md) when you want a phase as a short checklist, or when the four answers pull against each other — it has the step-by-step method for each phase and a table for settling conflicts between the books.

## Check the Four Agree

Run this before anything goes live. Read the position, hook, first step, and offer out loud, one after another.

| Question | If No | Action |
|---|---|---|
| Is it the same customer in all four? | Each phase drifted | Rewrite the odd one out for the best-fit customer |
| Does the hook lead toward what only this business has? | Attention, wasted | Tie the hook to the lead value |
| Does every reply and follow-up say who it's for and why us, not just the price? | They judge on price again | Put the position in the price reply and the win-back message |
| Would only a likely buyer want the first step? | Plenty of leads, few sales | Make it more specific to the paid problem |
| Does the first step raise the question the offer answers? | A dead end | Change where the free part stops |
| Is the offer compared with the alternative from Phase 1? | Judged on price alone | Put the real alternative beside the price |
| Does the guarantee answer the fear they actually have? | Risk is still theirs | Go back to what nearly stopped buyers |
| Is every claim, review, and limit true today? | Legal and trust risk | Replace with a fact, or a labeled gap |
| Can you trace a sale back to its ad? | Guesswork | Add a link, code, or question |
| Can the founder say all four without notes? | Too complicated | Cut until they can |

**Scoring:** `score = number of rows passed`. Report the score, the rows that failed, and what would fix each. Anything invented and presented as fact caps it at 3. A labeled assumption doesn't. In an all-in-one answer, mention the score only in a closing line, if at all.

## Turning the Plan into Content

Each phase is a video, and the four together are a series. Use the client's own answers, not the theory.

| Phase | Video | What viewers see |
|---|---|---|
| **Positioning** | What you're really up against | The old way of coping, on camera |
| **Attention** | The moment they recognize | A scene from the customer's day |
| **Leads** | Something finished, for free | One real problem solved from start to end |
| **Offers** | The doubt, answered | A customer who nearly said no |

For scripts, follow the `content-scripts.md` reference in Breakthrough Advertising, Scientific Advertising, or Influence, whichever leads. Get to the action by the second line, keep one main prop, and let the last line speak to the viewer. Say what the business sells at some point, even in a helpful video. Never leave a blank in a spoken line the script depends on: write a version that's true from the facts you have, and put the better version you'd like in the notes.

## Common Mistakes

| Mistake | Fix |
|---|---|
| Starting with hooks because it's the fun part | Do Phase 1 first (`positioning`). A hook can only point at a position that exists |
| Answering "who's it for?" with "everyone" | Describe the last three customers you'd happily clone |
| Giving away something everybody wants | Phase 3 (`leads`): make it useful only to someone with the paid problem |
| Cutting the price when people hesitate | Phase 4: find out whether it's doubt, wait, or work first |
| Adding bonuses nobody asked for | Each one must solve a named problem. Otherwise it's clutter |
| Fake countdowns, invented reviews, inflated values | Use the true version, or leave it out (Operating Rule 8) |
| Four good answers that don't match | Run Check the Four Agree before going live |

## Completing the Journey

Exit checklist:

- [ ] POSITIONING.md: a one-line position a rival couldn't use
- [ ] MARKETING.md: an idea, three to five hooks, one full ad or script, a first step, and a way to trace sales
- [ ] OFFER.md: a two-sentence offer, a guarantee, proof placed where doubt peaks, and an "I'll think about it" message
- [ ] Check the Four Agree: scored, with failures fixed or assigned
- [ ] FOUNDER-GROWTH-PLAN.md: every phase `done` or `skipped: reason`, with Key Decisions logged

Hand over the one-page summary from [references/artifact-templates.md](references/artifact-templates.md). Then start with whichever costs least and could teach most, which is often the message to people who already went quiet.

Come back when the numbers do: if the ad gets attention and no leads, reopen Phase 3; if there are leads and no sales, reopen Phase 4; if the wrong people keep arriving, reopen Phase 1.

## Sources

Built on April Dunford's *Obviously Awesome*, Eugene Schwartz's *Breakthrough Advertising*, Claude Hopkins' *Scientific Advertising*, Alex Hormozi's *$100M Offers*, and Robert Cialdini's *Influence*. This is an independent project. The authors and publishers haven't endorsed it, and it doesn't replace reading the books.

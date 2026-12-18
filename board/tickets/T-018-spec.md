---
title: "T-018 Spec — the Book of Contsu in Vector's world"
ticket: T-018
date: 2026-12-18
status: spec — nothing applied until the author decides
---

# Contsu integration spec

**Decision taken 2026-12-18:** the origin of powers stays exactly as `arc-00.md` has it. No real religion in this world. The Book of Contsu fills that space.

This spec covers **how Contsu appears in Vector** — the integration surface. It does not define Contsu's doctrine; that belongs in the Book of Contsu's own repo. Era 1 never explains the framework, so Vector needs a name and a handful of surface details, not a theology.

---

## 1. What this actually is: naming, not adding

`story-bible/moral-framework.md` already describes Contsu in everything but name. Its own status line says **"shape decided, name and specific text still open."** The body already specifies:

- *"not a monotheistic religion with a single God or a reward/punishment afterlife, but something closer to an **ethics of cause-and-effect**: what you put out returns to you, presence/gratitude/non-attachment as practiced disciplines, compassion because everyone and everything is understood as connected"*
- *"**Texture, not doctrine.** It shows up in how people talk (a phrase used in passing, the way someone marks a loss or a decision), in small worn symbols or gestures... never in a scene that stops to explain or justify any of it"*
- *"**Never rationalized.** No character argues for it, defends it, or has their faith in it tested on the page during Era 1"*
- *"**Ambient, not universal.** Not every character practices it... It's part of the cultural water, not a plot point"*

So the work here is small: lock the name, resolve the coupling, fix two lines, and make one register split deliberate.

**It also already anticipated the other repo**, and told us to keep our distance:

> *"A separate creative property, developed in its own repo, explores a full non-theistic moral/spiritual framework (a code of cause-and-effect ethics, practiced through small ritual rather than doctrine) in complete detail. Vector's world borrows the shape of that idea — that something like this exists and is practiced, unremarked-on, in the background of Eli's Earth — **without necessarily matching that other project's specific text, name, or branding. Don't import that project's content wholesale**."*

That instruction is the subject of decision 1. The recommendation is to keep its substance and override only the name.

---

## 2. Reference audit — the full result

Searched `story-bible/`, `stories/`, `writing-guide/` and `themes/` for: priest, parish, church, Catholic, Christian, mass, rosary, pray, God, faith, religion, baptism, confession, saint, chapel, psalm, scripture, amen, Jesus, virgin, novena.

| Finding | Count | Action |
|---|---|---|
| Real-religion references in prose | **1** | Decision 4 |
| Real-religion references in canon | **0** | — |
| "Playing god ceiling" (metaphor, not belief) | 11 | **None.** Idiom, not doctrine. Safe in a non-theistic world the way "godsend" is. |
| Angel/devil/god **visual** coding | 3 | Decision 5 |
| "Religious and religious-adjacent people" as a public-perception group | 1 | Decision 6 |

**The single prose hit**, `stories/vector/arc-05/the-name-first.md` line 18:

> *"We ate at the kitchen table with the good plates, the ones with the gold rim that only came out for birthdays and the one time the parish priest visited."*

That is the entire footprint of real religion in this project. The change is cheap.

---

## 3. Why the priest cannot become a Contsu priest

The framework is *"practiced through small ritual rather than doctrine."* A practice of that shape has **no clergy** — no priest, no congregation, no building, no service, nobody whose visit is an occasion.

So the line cannot be fixed by swapping a noun. The *occasion* has to change. Proposed:

> *"...the good plates, the ones with the gold rim that only came out for birthdays and **the week after his grandfather died**."*

This is better than the original regardless of Contsu:

- It is Contsu-shaped. `moral-framework.md` has the framework showing in *"the way someone marks a loss or a decision"* — bringing out the good plates for a week after a death is exactly that, and it needs no explanation.
- It is more intimate. An institutional visitor becomes a family grief.
- It plants backstory already in play: the grandfather, and his shop, which sit under Héctor's want (T-010 #7) and the family's Dominican line (T-010 #1).
- It costs nothing. That draft is `eval_status: flagged`, `canon_status: draft`, and already slated for rewrite under T-012.

---

## 4. The public-perception reframe

`characters/eli-reyes.md` currently has a standing in-world objection to Vector from *"religious and religious-adjacent people"* who read him as *"the devil, a monster, a vigilante with no right to judge anyone."*

Under Contsu there is no one to make that objection in that form. But the replacement is a stronger piece of writing, because Contsu is **cause-and-effect ethics** and Vector's entire arc is about a man deciding, daily, not to reshape reality.

Proposed replacement text:

> **How the world reads him — the debt.** People who keep Contsu read a man intervening at this scale as someone accumulating a debt he cannot see, interfering in a chain of consequence that was never his to touch. The objection is not that he is evil. It is that he is **owed** — that nothing taken from the order of things is ever actually free, and that a man who stops a building from falling has not cancelled anything, only moved it. It is a real, standing public perception, not a one-off insult, and it is never argued on the page in Era 1. He never kills an unpowered person over it, whatever they say about him.

**Why this is an upgrade:**

- It is **unanswerable**, where "vigilante with no right to judge" is answerable by pointing at the people he saved.
- It is **fused to the playing-god ceiling** — the thing he refuses daily is precisely the thing they accuse him of already doing in miniature.
- It is **thematically paid off in Era 2**: `moral-framework.md` has Arc 8's planet strip away Earth's scaffolding. If the objection he grew up hearing was *you are running up a bill*, then arriving somewhere with no bill and no ledger lands differently.
- It can sit in the background for seven arcs without anyone explaining it, which Era 1's rule requires.

---

## 5. The angel/god register split

Three files code Vector visually as angelic or god-like (`suit-evolution.md` — *"Color arc — angel/god coding"*; `eli-reyes.md` — *"coded like an angel or a god walking among people"*; and the matching devil coding on Vinny).

In a non-theistic world, **no character has those words.** The reader supplies them from real-world visual literacy; the characters cannot.

This is workable and costs nothing, but it must be deliberate, because a writer who hasn't been told will eventually put "he looked like an angel" in a character's mouth. The rule:

> **Angel and devil coding is the reader's, never the world's.** Bible and craft notes may say "angel-coded" and "devil-coded" as shorthand. No character in Era 1 ever uses those words, because this world has no angels and no devils to compare anyone to. Write the shapes — white, tan, gold, deliberately humble; black with hints of red — and let the reader do the naming the characters cannot.

This is quietly better than the current version: the reader sees a figure the characters have no name for, which is exactly the gap this story likes to live in.

**One thing it does not touch:** the devil in Vinny's arc. That is a real entity in this world, not a religious metaphor — the influence, the ring, *"becoming a door rather than a person."* It never needed religion to exist and it still doesn't. Vinny's magic stays outside the power system and outside Contsu, unexplained.

---

## 6. Files this ticket would touch

Nothing is applied until the decisions land.

| File | Change |
|---|---|
| `story-bible/moral-framework.md` | Name it Contsu. Replace the status line. Rewrite the italic preamble per decision 1. Add the no-clergy note and the Era 1 silence rule. |
| `story-bible/characters/eli-reyes.md` | Replace the religious-objector paragraph with the debt framing (§4). |
| `story-bible/suit-evolution.md` | Add the reader-only coding rule (§5). |
| `story-bible/characters/héctor-reyes.md` *(new, from T-010)* | Keeps Contsu enrolled and unexamined; the ledger is his real practice. |
| `stories/vector/arc-05/the-name-first.md` | The one line (§3). |
| `writing-guide/style-guide.md` | One line: no character names angels, devils or gods; no real religion anywhere. |
| `CLAUDE.md` | One line under "Before writing any prose" pointing at the framework. |

---

## 7. What this spec deliberately does not do

- **It does not define Contsu's doctrine.** No tenets, no cosmology, no text. That is the Book of Contsu's repo, which is currently empty.
- **It does not explain the powers.** `arc-00.md` stands untouched — a maintenance worker called in sick, a replacement who didn't know, a propped door, a bumped barrier. Contsu is what some people in this world *believe about* a world where that can happen. It is never the cause.
- **It does not put the framework on the page as a subject.** Era 1's rule holds: texture, never doctrine; never rationalized; never tested.

---
title: "T-018 Decisions — naming the framework Contsu"
ticket: T-018
gate: G6 (canon change)
status: awaiting author
---

# T-018 — six decisions

Origin of powers: **unchanged.** `arc-00.md` stands. Real religion is out, the Book of Contsu is in.

Reasoning, the full reference audit and the proposed text are in `T-018-spec.md`.

**★ = blocks the others.** Decision 1 decides how much of this Vector owns versus borrows.

---

## The good news first

**Exactly one real-religion reference exists in all of canon and all prose.** I audited `story-bible/`, `stories/`, `writing-guide/` and `themes/` for priest, parish, church, Catholic, mass, prayer, God, faith, saint, scripture and twenty other terms. The only live hit is one clause in `the-name-first.md`:

> *"the good plates, the ones with the gold rim that only came out for birthdays and the one time the parish priest visited"*

Everything else that matched is **"the playing god ceiling"** (a metaphor, not a belief) or the **angel/devil visual coding** (see decision 5). So this is a small change, not a rework.

**And `moral-framework.md` is already describing Contsu.** It reads: *"A separate creative property, developed in its own repo, explores a full non-theistic moral/spiritual framework (a code of cause-and-effect ethics, practiced through small ritual rather than doctrine) in complete detail."* Its status line says *"shape decided, name and specific text still open."* You are not adding a religion. You are **naming the one that has been in the bible all along.**

---

## 1 ★ How tightly is Vector coupled to the Book of Contsu?

Your own instruction in `moral-framework.md` currently says the opposite of importing it:

> *"Vector's world borrows the shape of that idea... **without necessarily matching that other project's specific text, name, or branding. Don't import that project's content wholesale**; treat this file as Vector's own (looser, unnamed) version of the idea, and update it independently as it develops."*

Naming it Contsu overrides that. The question is how far.

| | What it means | Risk |
|---|---|---|
| **(a) Shared name, loose content** | Vector calls it Contsu. Vector's canon defines only what appears on the page — a phrase, a gesture, a symbol. Doctrine lives in the other repo and Vector never quotes it. | None. Vector can be written today. |
| **(b) Shared canon** | The Book of Contsu is authoritative. Vector quotes it and conforms to it. | **Vector can't be drafted past a Contsu reference until that book is written.** The repo is currently empty. |
| **(c) Full merge** | One continuity. Contsu's cosmology explains things in Vector. | Large. And it starts explaining things the story refuses to explain. |

**Recommended: (a).** It gives you the name, costs nothing, and keeps your original instinct intact — that instinct was right. Era 1 never explains the framework anyway, so Vector needs the *name* and a handful of surface details, not the doctrine. (b) becomes available later for free; (c) never does, because it would make the framework an explanation.

**Author's call:**

---

## 2 ★ What fills the space where real religions were?

A Jersey City with no Catholicism, Islam or Judaism is a real alternate-world choice, and it has one visible cost worth naming: **a Dominican and Cuban family with no Catholic texture at all.** No Altagracia (the Dominican patroness — which is why that name died), no Caridad, no quinceañera mass, no Ash Wednesday.

(a) **Contsu is the world's dominant tradition** — it occupies the cultural slot religion occupies here, worldwide
(b) **Contsu is one of several invented traditions**; the others exist and go unnamed
(c) **The world is broadly secular** and Contsu is a text and a practice rather than a religion

**Recommended: (c), shading into (a).** `moral-framework.md` already calls it *"ambient, not universal"* and *"part of the cultural water, not a plot point."* A practice rather than a religion is the lightest thing to write and the hardest to get wrong, and it keeps the framework non-theistic without you having to build a world religion you did not ask for.

**Author's call:**

---

## 3 Practitioner vocabulary — and one consequence

Because the framework is *"practiced through small ritual rather than doctrine,"* **there is no clergy.** Which means the parish priest cannot simply become a Contsu priest — there is nobody to visit the house. The line has to change in kind, not swap a noun.

Minimum set, so three different writers don't invent three versions:

- The text: **the Book of Contsu**
- The practice: **keeping Contsu** / a **Contsu household**
- A practitioner: no special word — people just keep it or they don't
- **No clergy, no building, no congregation, no service**

**Recommended:** adopt as written, and add nothing else until a story actually needs it. Every term invented in advance is one a writer has to honour later.

**Author's call:**

---

## 4 The one line that changes

Current:

> *"...the good plates, the ones with the gold rim that only came out for birthdays and **the one time the parish priest visited**."*

With no clergy, the occasion has to change. Proposed:

> *"...the good plates, the ones with the gold rim that only came out for birthdays and **the week after his grandfather died**."*

Better than a swap: it's more intimate, it plants family history, it's a Contsu-shaped beat (`moral-framework.md` has the framework showing in *"the way someone marks a loss or a decision"*), and it quietly sets up the grandfather's shop — which is already in Héctor's backstory.

**Recommended: as proposed.** That draft is flagged and slated for rewrite anyway, so the edit is nearly free.

**Author's call:**

---

## 5 The angel/devil coding — a register split to make deliberate

`suit-evolution.md` has *"Color arc — angel/god coding."* `eli-reyes.md` has Vector *"coded like an angel or a god walking among people."* In a non-theistic world, **no character would use those words.** The reader reads white-and-gold as angelic because of our visual literacy; in-world nobody has that vocabulary.

Workable, but it needs to be deliberate:

(a) **Reader-only coding.** The angel/devil read is the reader's, never spoken in-world. Bible notes say "angel-coded"; no character ever does.
(b) **Give the world its own words** for the same shapes.
(c) **Drop the coding.**

**Recommended: (a).** It costs nothing and is quietly better — the reader sees a figure the characters have no name for.

**Author's call:**

---

## 6 The public-perception line — this one gets *better*

`eli-reyes.md` currently says:

> *"Some **religious and religious-adjacent people** in-world take this literally and read Vector as the devil, a monster, a vigilante with no right to judge anyone — a real, standing public perception."*

Under Contsu there are no religious objectors in that sense. But the replacement is sharper than the original. Contsu is **cause-and-effect ethics** — what you put out returns. So the objection becomes:

> People who keep Contsu read a man who intervenes at this scale as someone accumulating a debt he cannot see, and interfering in a chain of consequence that was never his to touch. Not a monster. A man running up a bill. The objection is not that he is evil; it is that he is **owed**.

That is a far better criticism of Vector than "vigilante with no right to judge." It's unanswerable, it's thematically fused to the playing-god ceiling, and it can sit in the background for seven arcs without anyone arguing it on the page.

**Recommended: as proposed.**

**Author's call:**

---

## Unparked by this ticket

**T-010 #2 and #9** (whether real religion exists; Héctor's faith) resolve once decisions 1 and 2 land. Proposed for #9: **Héctor keeps Contsu the way he keeps everything — enrolled, unexamined, and not a topic.** The ledger is his real practice. Emely keeps it more actually.

**T-017** unparks too. It stays open for your review; no new work started on it.

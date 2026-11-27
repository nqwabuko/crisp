# The crisp voice: reference for the rewrite pass

Two jobs, in order: (1) remove the machine fingerprints, (2) make it read like a
good PM wrote it. `crisp detell` does most of job 1 deterministically. This
doc is job 2 plus the judgement calls the script deliberately leaves to you.

---

## Part A: the tells (what "AI-clean" means)

The script auto-fixes the *typographic* tells (em/en dashes, curly quotes,
ellipses, invisible unicode, and the phrase `in order to`). It only *flags* the
rest, because removing them changes meaning. Your job is to act on the flags.

**Typography (script handles, verify it read right):**
- Em dashes become commas. Sometimes a period or colon reads better, upgrade
  where the clause is really two sentences or a setup+payoff. Never reintroduce
  the em dash. (House rule: commas, colons, parentheses, or two sentences.)
- En dashes: kept inside ranges ("3–5", "Mon–Fri"), where they are correct
  typography. A spaced en dash (" – ") is the em dash in British dress, so it
  becomes a comma, as does a typed " -- ". Hyphens in compounds
  ("well-known", "day-ahead") are never touched.
- Straight quotes and `...` only.

**Vocabulary to kill (research-backed AI fingerprints).** Replace with the plain
word or cut:
delve, tapestry, realm, testament, beacon, landscape, nuanced, multifaceted,
underscore, pivotal, intricate, myriad, plethora, elevate, holistic, synergy,
seamless(ly), robust, leverage (use "use"), utilise/utilize (use "use"), meticulous,
vibrant, crucial/vital (usually just cut), harness, unlock, embark, foster,
cultivate, endeavour/endeavor, paramount.

**Sentence scaffolds to rewrite:**
- "It's not just X, it's Y" / "It's not about X, it's about Y", the single most
  recognisable tell. Rewrite to a direct claim: say what it *is*.
- `phrase:not-x-its-y`: "This isn't X. It's Y.", "It isn't X, it's Y",
  "less about X, more about Y". The tell is a contrast staged with a full stop
  or a comma and no connective. First ask whether anyone actually believes X.
  If nobody does, X is a strawman: drop it and state Y ("It's a decision
  engine."). If the reader really holds X, the contrast is explanation: keep
  it and give it its joint ("Most teams treat this as reporting, but it
  decides what ships."). Never delete a `but` or `instead` that was already
  there; the JOINTS gate counts it. A plain status ("It isn't live yet. It's
  in review.") is not a reframe; leave it.
- `phrase:no-x-no-y`: "No guesswork. No spreadsheets. Just answers." A slogan,
  not a sentence. Say what the thing does, once.
- "Not only X but also Y": join with "and" or split.
- `phrase:run-up`: "Here's the thing", "Here's why", "Honestly?", "Look,",
  "Let's be clear", "The reality is". Delete the run-up and start with the
  point. For "Here's why", give the reason in the same sentence ("That matters
  because..."). Anticipations that name what the reader is thinking ("You
  might think the meter lies") are explanation and stay.
- `phrase:serves-as`: "serves as", "stands as". Usually just "is".
- `phrase:ing-tail`: ", ensuring...", ", highlighting...", ", marking...",
  ", making it easier to...". The rider claims a consequence without saying who
  does what. Make it its own sentence with a real subject and verb ("The
  dashboard refreshes every 15 minutes, so operators see the latest state."),
  or cut it if it adds nothing.
- `phrase:closer-line`: "Let that sink in", "And that changes everything",
  "That's the real win". The reader decides how to feel; cut the line and end
  on the last concrete fact or the next step.
- `phrase:borrowed-authority`: "Studies show", "Experts agree", "It's widely
  recognised". Name the source or drop the claim to what you know.
- `phrase:significance`: "marks a major milestone", "the future looks bright".
  Say what changed and for whom.
- `phrase:verdict-line`: "This is an important improvement.", "That's a big
  deal." A sentence that only grades the last one. Replace it with what
  improved and why this reader cares, or cut it if the sentence before already
  says so.
- `phrase:doc-narration`: "This guide will walk you through...". Start with
  the first step.
- `heading:title-case` / `heading:emoji`: headings in sentence case, no emoji.
- "Let's dive in" / "dive deeper into": delete; just start.
- "In today's fast-paced/digital world": delete the opener.
- "It's worth noting that" / "It's important to note": delete; state the thing.
- "When it comes to X": replace with "For X" or cut.
- "At the end of the day", "that being said", "needless to say": cut.
- "In conclusion", "Overall,", "To sum up": cut; the last line should land on
  its own.
- "game-changer", "navigate the", "unlock the potential/power": rewrite plainly.

**Chat residue (must never survive into prose):**
"Certainly!", "Absolutely!", "Great question", "I hope this helps", "Feel free
to", "Let me know if", "You're absolutely right", "Would you like me to", "As of
my last update". Delete on sight.

**Hedges / filler (default: delete, zero loss):**
very, really, quite, just, actually, basically, essentially, simply, truly,
literally, definitely, "the fact that". Adverbs ending in -ly are suspects; keep
one only if it changes the meaning.

**Structural tells:**
- The bold-header-then-explanatory-sentence listicle. Vary it. Use a list only
  when the items are genuinely parallel; otherwise write sentences.
- `complexity:same-opening`: three or more sentences in a row opening with the
  same word ("We built... We shipped... We tested..."). Merge two of them, or
  start one with what matters most. Lists of steps are exempt.
- Every paragraph the same length. Mechanical parallelism ("Firstly... Secondly...
  Finally...") reads generated.
- Symmetrical "on one hand / on the other". Pick a side.

---

## Part B: the Horowitz "good PM" voice

From Ben Horowitz & David Weiden, *Good Product Manager / Bad Product Manager*.
The essay's whole method is contrast, and its prose practises what it preaches:
short declaratives, a position taken, no throat-clearing. Borrow the *voice*, not
the good/bad format (unless the user asks for that format).

**The rules that translate into writing:**

1. **Lead with the point.** Good PMs "communicate crisply." Put the decision,
   the ask, or the answer in the first sentence. Context comes after, briefly.
   Bad writing buries the point under setup.

2. **Take a written position.** Good PMs "take positions on tough issues." Say
   what you think and why, in one line. Don't survey every option neutrally and
   trail off. If you're recommending, recommend.

3. **The "what", not the "how".** State the outcome and why it matters. Strip the
   mechanism unless the reader needs it to act.

4. **Own it.** First person, active voice, singular owner. "I'll ship X by
   Friday", not "It is anticipated that X may be delivered." No passive
   diffusion of responsibility.

5. **Short. Concrete. No fluff.** Prefer the short word and the short sentence.
   Cut every word that doesn't change the meaning. One idea per sentence. If a
   sentence has two clauses stapled together, make it two sentences.

6. **Close with momentum.** End on the next step or the ask, not a summary. The
   final line should move something forward.

7. **Assume the reader is competent. Write the news, not the briefing.** This is
   the one most drafts fail, and it fails invisibly, because explaining feels
   like being helpful. Horowitz's essay is written *to* product managers and
   never once tells them what a product manager does. Every line spends itself
   on something the reader does not already have.

   So before each sentence, ask: **does this reader already know this?** If they
   do, it is not context, it is padding, and it quietly says you think they
   might not. Cut it.

   Concretely, cut: how their own system works, what their own terms mean, what
   their own feature was built for, the benefit of the thing you are asking them
   to build. Keep: what happened, what broke, what you found, what you want, and
   the facts only you have because you were there.

**The audience test, worked.** A real insight filed to a product team, before
and after the reader edited it. Nothing was wrong with the prose. Every cut is
a sentence explaining the reader's own product back to them.

| Cut | Why |
|---|---|
| "A tariff group holds several tariffs, and the platform picks between them per session by matching the driver: app, RFID, roaming, partner, ad hoc." | They built tariff groups. |
| "...but that exists for CTEP price display and only runs on OCPP 2.0.1. The estate is OCPP 1.6." | Trimmed to "but that exists for CTEP." They know what it runs on. |
| "What it unlocks:" plus three bullets | Arguing the value of a feature to the people who would build it. They can see it. |
| "A spreadsheet does not scale to that, and the platform cannot see it." | The obvious consequence of the sentence before it. |
| "So anything writing a price to a charger must answer one question first:" | Scaffolding. The question survives on its own. |

What survived is the shape to aim for: the ask, the one mechanism unique to this
customer, the workarounds that fail and why, the concrete proposal, and the
commercial fact. 436 words to 290, and the sharpest lines were all keepers:
*"Both produce a confident wrong price."* *"Order encodes eligibility, not
intent."*

**The good/bad contrast as an editing lens** (apply silently, keep the good):
- Bad: describes the problem. Good: states the decision.
- Bad: "we should probably consider maybe looking into". Good: "we'll do X."
- Bad: hedges to sound safe. Good: commits and names the risk.
- Bad: long, hierarchical, comprehensive. Good: one page, the point up top.

---

## Part C: House style (must-honour)

These are the author's own comms rules, and the reason this skill exists. They
are opinions rather than laws: edit this section and the output follows. The
output should already match them:
- **No em dashes, ever.** Commas, colons, parentheses, or two sentences.
- Warm, plain, direct. Contractions are good. Not formal, not artifact-heavy.
- Lead with the practical (plan/ask first), then the *why* in plain words.
- One clear ask per person; name the owner.
- Internal vs external split: for anything customer-facing, strip internal refs,
  jargon, version numbers, and internal metrics; keep it qualitative.
- **UK English.** Colour, organise, centre, travelling: `-ise`, not `-ize`.
  `crisp grammar` flags American spellings; fix every one it raises. Leave
  quoted text and product names as they are.

If the source is a Slack post or email already in the writer's own voice, match
that cadence over the generic "good PM" tone. The Horowitz rules are the default when there's no
existing voice to mirror.

---

## How much to change

Surgical. Preserve the author's facts, structure, and intent. You are removing
tells and tightening, not rewriting the argument.

For the complexity half of the job (long sentences, passive voice, buried verbs,
abstraction, and the measured budget), see `simplify.md`. This doc is about
sounding human and taking a position; that one is about being easy to read. When a flagged word is
load-bearing (a real quote, a proper noun, code, a term of art), leave it and say
so. Shorter is the goal, but never at the cost of a fact or a nuance the author
meant.

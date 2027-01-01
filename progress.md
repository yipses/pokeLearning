# Progress Log — Poké Learning

How the project got from a basic spelling/math quiz to where it is now, and the decisions worth not re-litigating. `Overview.md` is the spec for what it does *today*; this file is the journey and the open threads.

---

## Where things stand

Everything speced is built and published on GitHub Pages: eleven Lesson Trails promoting, My progress, the Pokédex with detail, tabs and legendary call-outs, Battle, and every piece of content and every ladder in editable CSVs.

**Maths is eight tracks over 68 levels** — add, subtract, multiply, divide and a skip-counting pattern track for each — with prerequisites and promotion gates authored in the spreadsheet. Tracks open on each other's progress rather than in sequence, so the ladder widens as it is climbed. Home and My progress collapse the eight into two families, `+ / −` and `× / ÷`.

The Spelling and Reading trails share one graded vocabulary — all **807 distinct item words** and **819 item names** — climbed by **25 spelling levels** and **10 reading levels**, all authored in a spreadsheet and read at boot. **No ladder, word list or promotion gate remains in code**, maths included.

**A round ends after ten questions answered well enough, not ten shown** — and the progress bar measures those credits, so guessing does not move it. Maths, reading and alphabet spend that credit on wrong taps (`Mistakes allowed`, default 1); **spelling spends it on letters told**, `blanks ÷ 3` free per word. Promotion is a stricter bar and unchanged in every mode: still spotless only.

## Open threads

Roughly by how much they'd bite.

### 1. A round can fail to end — known, accepted for now

A round finishes after N questions answered with at most `Mistakes allowed` slips (default 1). A child who averages **more** slips than that earns no credits at all and plays forever: simulated to a 400-question guard without finishing. **There is no cap.**

It lands hardest on exactly the child the change was built for — spam hard enough and the app never lets you out — so it is a real risk, not a theoretical one. Shipped knowingly, to see whether a progress bar that visibly refuses to move is enough on its own before adding machinery.

Two shapes a fix could take, neither built:

- **A ceiling.** The round ends after some number of questions regardless — a hard stop, or a soft one where the tail draws from the Review band so the last few get easier until they clear.
- **Scale the allowance to the question.** The allowance is per question, but questions are not the same size: a maths question takes one answer, a pattern set four, a Full Spelling word one placement per chunk, and Missing Letters up to eighteen blanks at the top of the ladder. One slip is a far harder bar on a nine-chunk word than on a single sum, which makes Spelling quietly the strictest mode.

Demotion on repeated failure was discussed alongside this and deliberately **not** built: "wrong many times in a row" is the spam signature as much as the too-hard signature, and tuning a demotion rule against that noise would mean tuning it against the very behaviour this change is meant to remove. Worth revisiting once the behaviour settles.

### 2. The maths sheet's remaining tight spots — closed

Both tight rows are gone, at source. The Phase 66 retune gave every `pattern_sub` level a **single** step matching its level number (level 4 steps by 4), against anchor ranges that clear four rows of it, so the clamp no longer eats anchors anywhere: measured, **every pattern step in all four pattern tracks can use its whole anchor range**, where `pattern_sub` level 2 step 3 used to lose 2 of 10 and level 3 step 5 lost 1 of 11.

What made the old rows tight is worth keeping in mind for the next edit: a pattern shows `PATTERN_TERMS` rows, so a step of *k* needs its anchor to survive *k* × that. Pairing a large step with a low anchor range silently drops the step rather than failing. (The row count dropped to three in Phase 69, which loosened this further.)

The tallest visual question left is **`div` level 5** — 25 ÷ 5 draws 25 icons over five groups, 919px on a 390×844 phone. It reads fine and does not overflow sideways; it is 75px below the fold, which the old 19 + 9 case beat at 956px.

### 3. The phoneme respellings still have not been heard

A first pass written on paper turned out to be 30% unspeakable; the rewrite measures at 1%, but *measured* only against a rough test for whether a string can be said at all — not whether it says the **right** sound. `tools/phonemes.html` plays every row and takes about five minutes. `ee` is the one to listen to first.

### 4. Smaller, and each self-contained

- **46 unverified pronunciations**, all Gen 8–9, each with a stated reason for existing. They surface as the collection reaches them; `tools/pronounce.html` filters to exactly this set.
- **`fonts/OFL.txt` is missing.** The Open Font Licence requires its text to travel with the font files; `fonts/README.md` says where to get it. A licence obligation, not a runtime one.
- **Settings overflows horizontally at 360px wide** — measured 115px, from the level `<select>` elements taking their width from the longest option text. The culprit is now Reading's *"Level 10 — Words to level 9 + 9-word, 5 to choose from"* at 352px, not the maths option it used to be. A `max-width` and text-overflow would settle it.
- **The word grading is a first pass.** `tools/classify_words.py` reproduces 91 of the 100 originally hand-graded words; the rest are flagged `differs`. Several words match three patterns at once. `word_levels.csv` is the file to correct — item levels follow from it.
- **~820 un-eyeballed Pokopia items**, for name/image mismatches. Shared artwork is caught automatically now, but an item whose picture is *unique and still wrong* is not.
- **The answer's position leans early on three of the four operations.** Re-measured against the CSV ladder, 3,000 questions per level:

  | track | 1st | 2nd | 3rd | 4th | 5th | 6th |
  |---|---|---|---|---|---|---|
  | `add` | 19.7% | 18.3% | 17.2% | 16.0% | 14.5% | 14.2% |
  | `sub` | 29.0% | 22.5% | 16.0% | 12.9% | 10.5% | 9.1% |
  | `mul` | 23.3% | 22.0% | 19.3% | 14.4% | 12.4% | 8.6% |
  | `div` | 30.1% | 29.6% | 19.0% | 11.2% | 6.8% | 3.2% |

  The cause is the same everywhere: small answers have no room for five wrong options below them. `add` is near-flat because its answers get large; `div` is worst because its quotients run 1–5 on most rows. This was previously recorded as division-only, which the new ladder's smaller `mul` and `sub` answers made untrue. Flattening it means offering negatives, which is not a mistake a five-year-old makes.
- **Three-operand questions are unbuilt.** `num3_min`/`num3_max` are carried through the CSV and are null on every row; nothing reads them yet.
- **`APP_BUILD` is bumped by hand.** No build step stamps it. The `This file` timestamp beside it is automatic and cannot go stale.

Parked, not scheduled: a service worker for genuine offline install; moving the type chart to CSV if it ever needs editing; recorded phoneme audio instead of synthesised respellings; and two deferred Reading modes — **Rhyme Match**, which needs a real-word list and now has one in `word_levels.csv`, and **Clue Words**, which needs per-item colour/size/material data that does not exist.

---

## Lessons this codebase keeps teaching

Each of these cost real time at least once.

**One file, one namespace — grep before you name.** Three collisions so far, every one silent. A `.tiles` rule reflowed the spelling letter bank into three columns. A second `placeChunk` meant every tap in one mode reached the other mode's function and returned with no sound, no error and nothing on screen. `.count-badge` was nearly deleted as dead when it was still the Battle screen's win/loss record. `grep -o "^function [a-zA-Z0-9_]*" index.html | sort | uniq -d` catches the second kind in a second, and it has since caught a splice that duplicated 160 lines.

**Centring is not reflowing.** A layout that looks fine on a phone and is merely *centred* at every larger size is width-blind, not responsive. The home trophy card read as mostly empty on a tablet because it was a 360px stack sitting in the middle of a 724px card, using 27% of it. Nothing was stretched and nothing was broken, which is why it survived so long.

**Measure before designing, and measure the thing that actually matters.** The pity timer was fixed by simulation rather than reasoning. Six answer choices only worked once the answer *space* per level was counted — four division levels have fewer than six possible answers. And sorting those choices was verified by measuring where the answer *landed*, which turned up an exploit the change itself would never have shown: sorted alone, the answer sat 3rd or 4th in 75% of questions.

**Scope a measurement to the thing being measured.** `.hud-item` matches the results screen's HUD as well as the home one, and hidden copies measure at zero width while still contributing flex gaps. That reported 41px of free space on the home row when the real figure was 60px, and it nearly settled a layout decision on a number that was measuring the wrong element. A measurement is a query, and a query with a loose selector lies confidently.

**Structural assertions are not enough — look at it.** Several bugs passed every DOM assertion while being visibly broken. The reverse happens too: reported misaligned HUD icons measured *correct* on every number available, and the real cause — different ink inside identical boxes — was obvious the moment the row was rendered at 4×.

**Prefer the rule with no floor to the rule that runs out.** Distractors drawn from "other answers at this level" cannot work where a level has four of them; distractors drawn from *the mistakes the operation invites* always can. Same shape of reasoning as excluding items by shared artwork rather than by eyeballing 922 of them.

**A persisted object rebuilt from a whitelist drops whatever is not on the list.** `loadProgress()` reassembled `progress` from `TRACK_IDS`, so the `ladderVersion` stamp was written, saved, and thrown away on read — and the migration it guarded re-ran on its own output at every load, inflating a level the parent had just set. No amount of reading the migration would have shown it; the hole was in the loader.

**One value cannot serve both a decision and a display.** `pctOf` returned `null` for a partial window, which is correct for a promotion gate and nonsense for a chart, where `?? 0` turned *not enough data yet* into *scored zero*. The two wanted different answers to the same question and got one. Splitting them was the whole fix.

**Fix on the way in, not at each caller.** The home levels panel showed a stale level after a Settings change; the same hole existed for quitting a round after a promotion. Rebuilding on entry to the screen fixed both and any third.

**A wrong sound teaches a wrong thing; silence teaches nothing.** Anything with no row in `data/phonemes.csv` stays silent rather than guessing. The same instinct killed the "You earned Mewtwo!" reward that granted nothing.

**Never write a long sentence.** One to four words per line. A five-year-old cannot read "Play a round to catch it!" — the mystery shape is the invitation.

---

## How it got here

### Phases 1–22 — the road here

Condensed. Where a later phase replaced one of these outright — the Phase A/B spelling ladder, the old promotion gates, the first pity timer — only the lesson is kept, not the mechanism.

**Building out (1–8).** Two challenge types over 40 Pokémon grew into the full National Dex: **1,021 species**, Gen 1–9, minus the four whose names don't fit a plain-letter mechanic (Nidoran♀/♂, Farfetch'd, Mr. Mime). Data from PokéAPI, verified by hashing an existing file against a fresh download before trusting a bulk fetch. Added Math Patterns, Visual Math, Battle (a stat- and type-weighted roll off real base stats, not a coin flip), the Play Streak, grass encounters and the Pokédex. **Catching is generation-gated** — only the lowest incomplete generation appears, so the collection moves through the Dex in order, and the Pokémon side of both word pools respects the same gate. Item catalogue pulled to **922** after dropping 121 near-duplicate variants. All artwork cached locally; nothing is fetched from a fan site at runtime.

**Lesson Trails (9–12).** Ad-hoc difficulty settings became four independent progressive tracks on one engine. The durable decisions: a **daily blend rather than one difficulty at a time** — Review 20% / Current 60% / Stretch 20% around each frontier, because interleaved practice beats blocked practice for retention even though blocked feels easier; **promotion on clean answers only** (right first try, no hints) with **no demotion**, since a rough patch is absorbed by the Review band; and progressions validated against Common Core K–3 and Wilson Fundations / Words Their Way rather than invented. **Match Challenge was removed** rather than kept — it was guessable by elimination as pairs cleared. A "stuck on level 1" report turned out not to be a bug: a session splits across four tracks and only 60% of a track's questions are frontier-eligible, so promotion is slow by design.

**The read-aloud rule (13).** Code and docs had disagreed; settled as **pictures may be named aloud, words never are**. Read & Choose prompts with a picture, so a speaker names it for a child who can't identify the artwork; Reverse Read & Choose prompts with the written word and gets no speaker at all, because speaking the prompt hands over the answer. A picture speaker does **not** break a clean answer — identifying artwork isn't the skill being tested, so it's accessibility, not a hint. Docs were split by role in the same pass, after `Overview.md` had grown its own progress log and gone stale.

**Pokédex detail (14, 18, 19, 21).** Entries are tappable, reusing the catch modal rather than duplicating it; new catches carry a **NEW** badge until opened. `rarity` from PokéAPI marks **71 legendary and 23 mythical**, and the marker shows on **uncaught** slots too — it reveals nothing about which Pokémon lives there, and flagging the slot is the point. An `evolves_from` column (479 links) drives the family strip: National Dex order already puts 83% of families side by side, but Pichu is #172 while Pikachu is #25, and Eevee's spans #133 to #700. Four rows are deliberately blank, because their real parent is one of the four excluded species and a link that can't be followed is worse than none. A broken tile on the live site never reproduced locally, but the mechanism was clear: **1,021 image requests at once**, throttled by a real network, and an `<img>` never retries. Lazy loading cut it to 39 on open, with one retry each — a fix for the probable cause, not a confirmed diagnosis.

**Build identity (15).** Settings shows `Build`, `Published`, and `This file` (`document.lastModified`). The last is the one that catches a stale cache — a cached page reports the *old* file's date — and it needs no maintenance. Added after a merged fix appeared broken because the deploy finished ~80s after the merge.

**Pronunciations (16).** `speechSynthesis` reads invented names as English and mangles many, and no usable source of spoken names exists — PokéAPI's "cries" are sound effects, and every wiki with a guide is blocked by this environment's egress proxy (web *search* reaches their content; `raw.githubusercontent.com` is fetchable). So respellings live in `data/pronunciations.csv`, speech-only, with a `source` column recording `checked` or `unverified`. `u.lang = "en-US"` is set explicitly, or the OS voice applies another language's phonetics. Values stay lowercase — some engines read an all-caps syllable as an initialism and spell it out. **The lesson, from a real ear-audit:** the failure mode was *over-syllabification* — "toe geh pee", "ar kuh nine" — chopping up names the engine already said correctly. The map peaked at 251 entries and was pruned to **184**. An override is a liability unless it earns its place, and **if a respelling sounds wrong, drop it rather than re-guess** — the plain spelling is a known state.

**Data out of the file (17).** `index.html` was 236KB, roughly half data literals. Moving it all to `data/*.csv` roughly halved the file and made the content editable in a spreadsheet. The trade-off: `fetch` is blocked on `file://`, so **the app must be served**, not double-clicked. A missing CSV shows a legible error rather than booting with silently empty pools.

**The hint allowance was off by one (20).** Reported as "the UI says 3 hints but you only get 2." The bail-out fired when you *spent* your last hint rather than when you *asked for one you didn't have*, so the final hint revealed a letter and the same click locked the board. A 1-hint level gave none at all. Fixed in the guard — and the word-swap escape hatch was **removed** rather than rebound: it existed to stop a stuck child stalling, but the tile rack holds exactly the word's letters and wrong ones are rejected, so any word can always be finished unaided.

**An honest results screen (22).** The score could never be anything but 100% — every mode retries until correct — so "Perfect! You're a Champion!" fired every round and three tiers were unreachable code. The perfect-run reward was worse: it announced "You earned Mewtwo!" and granted nothing, a broken promise every round. Replaced with the three status tiles and the Pokémon actually caught. The Play Streak card became those tiles in the same pass, taking ~90px where seven rows of "Not played yet" took ~420 and pushed Start Playing below the fold. **The streak holds until the day ends**, counting days ending today *or yesterday*, rather than resetting at midnight before the child has played.

### Phases 23–29 — CSV ladders, and four bugs found by looking

The Spelling and Reading trails moved wholesale into `data/*.csv`: word levels, item levels, both ladders, and the promotion gates. Nothing about difficulty remains in code. The old Phase A/B ladder had a broken seam — the phonics half ended on *Refrigerator* (12 letters) and the fluency half began on a 3-letter cap — and grading items by their **hardest component word** brought all 909 usable names into play instead of 100.

Four bugs in the same stretch, each reported from a screenshot: a `.tiles` class collision reflowed the letter bank; filled Missing Letters boxes rendered lowercase; **21 Pokémon names were graded as ordinary vocabulary** and had to be excluded from Spelling, since an invented name is memorised rather than decoded; and the pity timer overwrote the drop rate — 50% produced an encounter every single time. That last one is now calibrated so the setting *is* the measured outcome, pity included.

### Phases 30–36 — one way to answer, and sounds attached to it

Both spelling tasks answer the same way: tap a tile holding a **chunk**. `torch` is `T` `OR` `CH` in both. A correct placement says the sound of what was completed, and the whole word is blended back afterwards — the round now waits for the voice to finish rather than talking over it.

**A third of all spoken sounds were unpronounceable.** Respellings with no vowel (`ch`, `th`) or repeated letters (`lll`) get spelled out by a synthesiser: 2,799 of 9,302 events broken. Rewritten as syllables, measured at 1%.

Then four context rules — `c`, `y` (twice) and `ow` reading the word around them, 395 chunk instances changed — and a bug found while building them: context was measured against the whole *name*, not the word, so no vowel in a multi-word item was ever at an end and `Ice cream` came out "ih-kuh-eh".

**97 items share byte-identical artwork**, found by hashing all 922 files. One generic building icon serves ten place names, which is why one screen offered both `Boutique` and `Snowbelle City` for the same picture. Ninety leave both trails: a picture that names two things names neither.

Missing Letters' bank held exactly the missing chunks, so a one-blank word offered **one tile** — 9% of all such questions, 45% of level 2. It is padded with same-phonics-class decoys to a floor of four.

### Phases 37–41 — self-hosted type, spoken names, and the week

(Phase 37 was an investigation that deliberately changed no code; its findings are Open thread 1 above.)

The webfont was never loading in the dev sandbox, which meant **every screenshot taken over several days rendered in a fallback face**. Self-hosting was the better answer anyway for an app aimed at a child on a tablet: latin subset, four weights, 87 KB, and the page now makes no external requests at all.

Opening any Pokémon entry says its name aloud — one rule covering the catch popup, a Pokédex tap, an evolution tap and the results screen, hung off *opening* rather than *rendering* so walking back is silent. The timing was traced with a stubbed 900ms voice: the blend-back ends at 3464ms and the name starts at 4267ms.

**My progress** leads with rounds per day over the last 7 days. No new storage was needed — the streak record has always kept `{date: rounds}` uncapped, so the chart was correct from the day it shipped.

### Phases 42–48 — the home screen, and maths by choice

The home screen was laid out against what comparable apps do rather than from taste: **HUD → wordmark → levels → Pokémon → buttons**, and all of it above the fold down to 360×640. Everything there is a fixed cost except the Pokémon, so that is the part that gives way — its frame is sized from viewport *height* and shrinks from 196px to 86px.

The three stat cards became a **HUD**: icon and number, no cards, no labels. Its icons are drawn as inline SVG rather than typed as emoji, because emoji ink differs inside identical boxes and the metrics belong to whichever font the device has — there is no offset that is right everywhere. The four level tiles followed, with `123` on both maths rows and the operation in the label.

Maths answers became **six numbers in order** instead of a keypad. The wrong five are built from the mistakes each operation invites, not sampled from the level's range. Two things had to be measured to get it right: the range could not be the source at all, because four division levels have fewer than six possible answers; and sorting the six centred the answer until the *split* — how many sit below it — was chosen first.

The trade, on the record: a blind guess now lands 1 in 6, and a round can be brute-forced in about three taps. Promotion resists it, since every wrong tap marks the attempt unclean, but the practice is weaker than composing the number was.

### Phases 49–52 — the Pokédex family, the maths ladder, and a bug eating progress

**The evolution strip showed two of three (49–50).** It walked one hop each way, which is the whole family only if you happen to be standing in the middle of a three-stage line. **269 of 1,021 species saw a family missing at least one member** — measured, because "it only shows 2" could have been one bad row rather than a structural fault. It climbs to the root and walks down breadth-first now; the count is zero. A follow-up report, *"the base Pokémon doesn't show evos anymore"*, was a different case from the one I first reproduced: mine had the species caught and the strip was there, theirs was **uncaught**, where the strip had never rendered at all. The screenshot settled in seconds what the description could not. **Back went with it** — the trail existed because following a line was once a one-way trip, and with the whole family on screen every relative is one tap away.

**The maths ladder moved into CSV (51).** The last hardcoded one. Two tracks of 8 and 12 levels became **eight tracks over 57 levels**, with prerequisites and promotion gates authored in the spreadsheet. Tracks open on each other's progress rather than in sequence, so the ladder widens as it is climbed. Four things were found by generating rather than reasoning: modelling the sheet first caught three rows it could not satisfy; **114,000 generated questions** caught every addition returning `ans: null`; liveness was not transitive, so a locked track's stored frontier could open its dependent; and `19 + 9` drawn as pictures was 956px tall. The sheet was then **corrected at source** rather than worked around. A round is split in thirds — eight maths tracks against one each for spelling and reading would have made a round 80% maths without anyone choosing it.

**Setting a level made it climb (52).** Set spelling to 5, back out, read 8; refresh, 14, then 25. `migrateFrontiers()` stamps `progress.ladderVersion` so its one-off rescale runs once — but `loadProgress()` rebuilds the object from `TRACK_IDS` alone, and the stamp is not a track. Every load looked unstamped and the migration re-ran on its own output. Modelled before fixing: 5 → 8 → 14 → 25, exactly as reported. The same line was silently wiping the new maths frontiers on every load; nobody would have called that a bug, maths simply never seemed to stick.

### Phases 53–57 — one way to advance, My progress rebuilt, and the trophy band

**No Next button (53).** Spelling and Reading advanced on their own; maths waited for a tap. What settled it was what the screen actually held — `.choices.done` hides the grid the moment an answer is right, so a solved question was `7 + 5 = ?`, a checkmark, and a button with one possible action. The word trails can afford their pause because it carries something: the word is spoken aloud while the round is held open. Maths had no such payload. All three maths modes route through `lockAndAdvance()` now, which also disabled every control during the beat and took a tap out of the catch reveal. Given up, on the record: self-pacing — the beat is fixed at 850ms whether or not the child is done looking.

**My progress split maths into its two families (54).** One card per live track was fine at one track and unreadable at eight. Two group cards now, `+ / −` and `× / ÷`, each headed with the summed level the home tile shows, then a slim row per track that opens into the detail. Locked tracks are listed greyed with what opens them — the **immediate** prerequisite, since that is the one a reader can act on. Two layout bugs came out of rendering at 4× rather than from the assertions, which passed: `:last-of-type` counts per *element type*, so a live row being a `<button>` and a locked one a `<div>` stripped the separator from the wrong row; and a `nowrap` unlock note won a squeeze against the track name at 360px, breaking the wrong half.

**The trend charts came out (56).** Two cards reported a minute apart were one bug: `pctOf` returns `null` until a window is full — right for promotion, since 3 clean out of a gate of 5 must not promote — but the same value fed the chart, where `?? 0` turned *not enough data yet* into *scored zero*. Spelling showed bars of 3/3 beside a chart of 0%; Reading showed four fake zeros beside the one real 100% that earned its star. Fixed by splitting the two. Then the charts went entirely, because simulating a real learner showed what they were drawing: rolling accuracy **resets at every promotion** and a level lasts 5–10 attempts, so the line was a sawtooth of fixed period and the gate lines were crossed once per tooth. If a chart returns it should plot **level over time** — a staircase that accumulates, where a flat stretch means stuck. That is the journey; rolling accuracy never was. The level at any point can be reconstructed from the stored `promoted` flags, verified against a real sequence, so nothing was lost.

**Hint caps and the trophy band (55, 57).** `max_hints` came down from the sheet to a cap of 3 from level 11 — nine cells, the only column that had moved. The showcase gained `GENERATION 1` over `3 / 147`: a caught Pokémon shown big says *you have this one*, not *and here is the set it belongs to*. It names the generation of the Pokémon **on screen**, since that differs from the hunted one whenever a freshly opened generation is still empty. It cost 44px on a screen with none spare, and the documented trade applied rather than being renegotiated — the frame gives way, 115px to 86px on the shortest supported screen.

**"Missing Letter" was reported as wrong, and it was — but not the way it looked (57).** The screenshot showed Doduo with four blanks and one letter given, which reads like over-blanking. It is correct: 25%-shown is what eight of the levels ask for. Measuring the mode settled which half was wrong — **96% of its questions have more than one blank**, so the singular was wrong almost always. Renamed in the app and in every doc and comment, since a mode called one thing on screen and another in its own source is the drift this repo keeps paying for.

### Phases 58–60 — the home screen earns its width

**The trophy card was a phone layout centred in a wide box.** Reported as *"a lot of white space"* from a tablet screenshot, and the measurement said where: the card used **32% of its own width at 360px and 27% at 768** — 264px dead on each side. The card was never the problem; a centred vertical stack is a 360px layout no matter how wide the box grows. Centring is not reflowing.

**Four candidates were measured and the obvious one lost.** Growing the disc — the emptiest thing on the card — *cost* 41px of height at 360×640 and still reached only 28% at 768, because the frame clamps against viewport height and a tall screen has none to spare. What shipped is two columns: **88–93% of card width used at every supported size**, verified at six of them, with no breakpoint. And the trophy got *bigger*, which was the objection to a left-hand thumbnail and turned out backwards — moving the text out from under the frame frees more height than a larger frame spends, so the circle went 86px → 122px at 360 while the card still *shortened*, buying Start Playing 58px of clearance.

One prototype detail was dropped on measurement: the mock raised the image cap inside the circle from 68% to 78%. A square image centred in a circle keeps its corners inside only up to **1/√2 = 70.7%**, so 78% would have clipped any zero-padding sprite. 68% was already at the geometric limit.

**The wordmark moved into the HUD row**, and the first measurement of the free space was wrong in a way that nearly decided the design. `.hud-item` matches the results screen's HUD as well as home's, and hidden copies counted as zero width while still contributing gaps — reporting **41px free at 360** and making the wordmark look impossible at every width. Scoped to `#homeTiles` the real figure is 60px at 360 and 460px at 768: the words were never impossible, only impossible *on a phone*. Below the sheet's existing 480px breakpoint the words go and the ball stands alone. Another 46px of clearance, putting Start at 456 of 640 where it had been 560.

**Then the card was named and reordered.** Both home cards took headings — `YOUR PROGRESS` and `YOUR POKÉMON`, set through `text-transform` so the accent survives. Inside the second: the **number above the name** (the number is the slot, the name is what fills it), **"Welcome back!" gone** once the card had a heading of its own, **type badges shown whether or not it is caught**, and the generation count moved into the right-hand column under the Pokémon it describes rather than spanning the card as a footer.

### Phases 61–63 — one chrome, one HUD, and zoom off

**The Pokédex opened onto a card, not the collection.** A full card headed *"My Pokédex"* with a `60 / 1021 caught` pill pushed the first grid row most of a screen down, to state a total nobody works toward — the generation is the unit being filled, and its own header already said where it stood. The card went; the grid now starts about **240px** down at every width. In its place: a ✕ matching the round screen, the HUD, and a bar under each generation header — the same `.level-bar` the home card uses, replacing the dashed rule the header carried. The rule separated header from grid; the bar does that *and* says how full the generation is.

**The chrome became one thing.** Settings, Battle, the Pokédex and My progress each had a hand-written top bar: three said "← Back", one said ✕, one carried a badge, none carried the HUD. They now share two rows — the HUD, then a ✕ beside the screen's name — declared once in a `SCREEN_CHROME` map and rendered by `show()`. Four sections dropped from five-to-nine lines of markup each to a single `<div class="chrome"></div>`, and four separately-bound back buttons went with them.

Two things that shook out: **Battle's record was written before the chrome existed** (`newBattle()` calls `updateBattleRecord()` and only then `show()`), fixed by making the extra slot part of the map — a function the chrome calls on every render — rather than by reordering two calls. And **My progress said its own name twice**, once in the chrome and once in a card, so that card went the way the Pokédex's had.

**The collection counter was removed from the HUD and then put back**, which is worth recording as a misread rather than a redesign: *"the HUD should stay persistent and the same"* meant *leave it alone*, and was taken as *make it uniform across screens*. It is three counters everywhere again, and the Pokémon card keeps its own count — the HUD's is chrome with a fixed route to the Pokédex, the card's names the generation it counts.

**Putting the two side by side immediately exposed a bug.** The HUD read `58/147` and the card `60/147` on the same screen: the card counted stored ids inside the generation's number range, the HUD counted roster members, and two ids in the test collection (Nidoran♀ and ♂) are excluded from the roster. Real play cannot store them, which is why nothing had caught it. The duplication the change introduced is what surfaced it.

**Pinch and double-tap zoom are off.** Three mechanisms, because no single one covers every browser: `user-scalable=no` (ignored by iOS Safari, which treats pinch-zoom as an accessibility guarantee), `touch-action: pan-x pan-y`, and `preventDefault` on Safari's non-standard `gesture*` events. A fourth was written and deleted before it shipped — cancelling any `touchend` within 300ms of the last also cancels the click that follows, and this game is played by tapping tiles in quick succession, so it would have eaten real taps. Switching off an accessibility guarantee is right for a game a child holds and cannot undo a gesture on; it would be wrong for a page of text.

### Phase 64 — A round is ten answered, not ten shown

Reported as a child spamming answers until he could move on. Tracing it first changed what the fix had to be: **every mode already retries until the answer is right**, verified in all six — a wrong tap never advances anything. So a round already ended after ten *correct* answers, and spamming never skipped a question, it only resolved one faster. The Lesson Trails were **already immune** too, since `recordAttempt` counts only spotless questions. What was actually being farmed was the round ending and the Pokémon being caught.

A round now ends after **N questions answered with at most `Mistakes allowed` slips** — a Settings value, default 1, counting wrong taps and hints alike, because hinting through a word to reach the end is the same loophole in a different costume. The queue tops up a batch at a time rather than being built once, keeping `buildQueue`'s thirds and no-repeat rule. **The progress bar measures credits**, which is the honest number and also the lesson: guessing leaves the bar where it was.

**Two definitions of clean, deliberately separate.** `spotless()` — nothing wrong at all — still gates promotion, unchanged. `countsForRound()` — at most the allowance — gates only the round. Conflating them would have quietly loosened the ladder while nobody was looking at it.

The risk this shipped with is open thread #1.

### Phase 65 — Prerequisites re-pointed, and the docs stop restating the sheet

Two cells changed in the tuning sheet and nothing else: `pattern_sub` now opens at **subtract 3** rather than subtract 6, and `pattern_div` at **divide 3** rather than multiply-pattern 5. Everything else in it — all 57 maths levels, both word ladders, the promotion gates — already matched, checked cell by cell rather than by eye.

The second change is the interesting one: it re-points a dependency at a **different track**, not just a different level. The graph is symmetric now — the four operations chain, and each pattern track hangs off its own operation at level 3 — where `pattern_div` used to wait on `pattern_mul`, a sibling rather than its own subject.

The unlock order moves with it:

```
was:  add → pattern_add → sub → mul → pattern_mul → pattern_sub → div → pattern_div
now:  add → pattern_add → sub → pattern_sub → mul → pattern_mul → div → pattern_div
```

Skip-counting backwards now arrives with subtraction instead of trailing three tracks behind it. Re-verified after the change: no cycles, no prerequisite pointing past its track's last level, all eight reachable, and the audit still clean at 114,000 questions with 0 violations.

**Then the docs stopped restating the sheet.** Updating those two cells meant editing the unlock order in two files, and it had been wrong in both since the previous sheet change — the second time this has happened. `Overview.md` and `LessonTrails.md` now describe the *mechanism* and link to the sheet instead of listing the values: the prerequisite chain, the eight-row table of level counts and ranges, the promotion percentages and the Settings dropdown example are all gone. The sheet URL was nowhere in the repo at all; it now sits in `data/README.md` for whoever is editing, and in Overview §13.

The rule that fell out of it: **a tunable value written in prose is a value with somewhere to drift.** Overview describes what the app does with a number, never what the number is.

### Phase 66 — The maths sheet retuned, and an alphabet mode

**Twenty-three cells changed in the tuning sheet**, all of them in `add`, `pattern_add`, `sub` and `pattern_sub`; multiply, divide, both their pattern tracks, all eight prerequisites and the promotion gates were already identical. Checked cell by cell against a transcription of the sheet rather than by eye, which is how the count is exact.

Subtraction is the substantial one. It used to jump to two-digit work at level 3 and spend its top five levels there; it now spends four levels inside 0–9 before crossing ten, and its ceiling comes down from 20–29 minus 20–29 to 10–20 minus 0–20. Addition shifts the same way one rung at a time. `pattern_sub` drops its step *pairs* for a single step per level — level 4 steps by 4 — which is what closed open thread 2 above.

Re-verified after the change: 114,000 questions, **0 violations**; no cycles, no prerequisite past its track's last level, all eight tracks reachable; and every pattern step now uses its whole anchor range.

**Then a third Reading mode: Alphabet.** A run of consecutive letters, each shown as a Pokémon whose name starts with it, some of them gaps. The child works out which letter a gap is and picks the Pokémon for it. Three new columns in `data/reading_levels.csv` drive it — `alpha_length`, `alpha_blanks`, `alpha_blank_position` — and the ten rows walk the gaps from the end of the run to the start and then anywhere.

Three decisions worth not re-litigating:

- **The run prints its letters; the options do not.** That split *is* the exercise — the run says what is being asked for, and the only way to answer is to read an option's name and see what it starts with. Printing the letter on the options too would leave nothing to read.
- **Whole roster, not the caught generations.** Measured before designing: the full roster covers **every** run — 23 of 23 at four letters, 22 of 22 at five — where a single generation covers only **7–13**. Gating this the way the word pools are gated would leave most of the alphabet unreachable.
- **Nothing is spoken.** Every name on screen is a first letter, so a speaker anywhere would hand over the sort.

Two things the screenshots caught that the assertions did not, both about the run: it **wrapped to a second line** at 360px, which reads as a new sequence rather than the end of this one — the cards share the width now and never wrap, whatever the row's length; and a long name **broke mid-word** ("Houndston/e"), so the run's names clip with an ellipsis instead. The letter above them is what's being read; the name is context.

One defect the audit caught only after it was extended: distractors excluded the letters *given* in the run, but not the ones the child had **just filled in** — so at `G H _ _` the gap for I could offer a G, dead on arrival. The exclusion is now recomputed per gap rather than per question.

Verified at 30,000 questions across all ten rows: 0 violations against slot count, gap count, consecutive letters, the position rule, answer-in-options, distinct initials, the per-gap exclusion and the nearest-letter rule; all 26 letters reachable; every level reaching all 23 runs. Load-time guards reject the five ways a row can be unanswerable.

**Then the distractor rule was measured, argued, and replaced.** Two things were measured, and they are different questions about the same four tiles. *On-screen position* — which tile the answer physically sits in — was flat at ~25% each on every level, so the shuffle was fine. Its *alphabetical rank* — where the answer sits when you sort the four options' letters — was not: on the `last` levels the answer was the alphabetically-lowest option **87%** of the time, and on the `first` levels the highest 87%. That fell straight out of the rule: nearest letters, minus the visible ones, means that when the visible letters are all below the gap the nearest available ones are all above it.

The defence of near distractors was that they test precision — with M N O P you have to know M comes *immediately* after L, where random distractors would let "somewhere around M" win. **That defence is wrong, and it is worth writing down why**, because it is an easy thing to talk yourself into:

> It only describes a child answering by comparing the options against the run — elimination. Elimination needs the alphabet you are still teaching. A learner recites from the song, derives "M", and then goes looking for it; the distractors take no part in deriving the answer.

So crowding them around the answer doesn't harden the step being taught. It bolts on a second, unrelated one — telling M from N, O and P in a lineup, which is letter-shape recognition — and a child who derives M correctly and then taps Noivern has failed at something the mode isn't about, with no way to tell from the result which step broke. Worse than generic: **M N O P is the slurred stretch of the alphabet song**, the one a five-year-old is least likely to have pulled apart, so a gap right after L was building its options out of exactly the letters still fused together in the recall being used to answer it.

The rule now is **spacing**: every option at least four letters from every other, the answer included, drawn from anywhere not already on screen. A correctly derived answer is unambiguously findable, a guess is unlikely to land, and what decides right or wrong is the derivation. Difficulty rides on the three sheet columns, which is where it belongs.

Re-measured after the change: the closest any two options ever come is **4 letters** — the spacing never has to ease — and the 87% rank lean is gone, the four ranks now running roughly 14 / 29 / 29 / 28. The residual is geometric, not a rule: `last` gaps sit high in the alphabet on average, so there is more room below them than above, and `first` gaps mirror it. At its worst that is a 3-point edge over chance, against 62 before.

**The reading ladder was then rebuilt in the sheet**, and the guard earned its keep on the first try. The new shape is a grid: gap counts 1, 2 and 3, each walked across `last` → `middle` → `first`, then `mixed` last. The first cut of it put all ten rows at `alpha_length 4`, and level 8 — `middle` with 3 gaps — **has no valid shape there**. A run of 4 has exactly two interior slots, so `middle` caps at two gaps; a third has to touch an end, and then it *is* `first` (`___x`) or `last` (`x___`). Measured across the whole grid, it was the only empty cell of the twelve. The load guard rejected the row by name rather than letting the app start and fail at play time, and the fix was in the sheet: levels 7–10 moved to `alpha_length 5`, the shortest run where `middle`/3 exists at all (`x___x`).

That bought variety as a side effect: `mixed`/3 goes from 2 shapes at length 4 to **8** at length 5, so the top rung stops repeating itself. Runs of 5 have 22 windows rather than 23, and the roster fills all of them. The strip holds five cards on one row down to 360px — measured at 51px a card, worst case being the longest name under every letter, which clips to an ellipsis under a letter that stays legible.

**The lesson, which is the one this repo keeps relearning.** The lean was found by measuring, but measuring only said the distribution was skewed — it could not say the rule was wrong. What did that was asking who the question is actually for and how they answer it. Numbers rule things out; they don't tell you what the exercise is.

### Phase 67 — Failure gets a floor

The dead end this closes was watched, not theorised: a question resting on something he has never been taught, and spamming every option because **that is all he CAN do**. Not gaming, not frustration — the only input the screen accepts. Every mode blocks until correct, there is no skip, and only Spelling has hints.

Now, after `Show the answer after` wrong taps on a step, the right answer lights in an amber pulse and he still has to tap it himself.

**Two rejected designs, both worth not revisiting.** An "I don't know" button was the obvious move and is wrong twice over: it becomes the fast path out of every question, and being told the answer costs the productive struggle that makes it stick. A *reveal after failing* has neither problem, because it is not chosen — there is nothing to press early, so it cannot be spammed.

**Why it can never pay to fail on purpose.** The reveal is held at least one mistake past `Mistakes allowed`, so by the time it appears the credit is already gone. Verified across all 36 allowance × threshold combinations: a revealed answer never counts toward the round and never counts as spotless, and the floor never over-corrects — a question at exactly the allowance still counts in all six cases.

**It counts the step, not the question.** A Pattern row and an Alphabet gap are each their own challenge; two slips spread across two rows must not light the second one. Verified in both modes.

**Where it teaches, and where it only rescues.** In Alphabet the run of letters is on screen, so a lit answer has a visible reason; the same in Reading, where the pairing is the lesson. Bare arithmetic is the weak case — lighting `5` for `14 − 9` shows the fact, not the borrowing. Switching those to their visual form on reveal is the obvious fix, `toVisual()` already exists, and it is deliberately **not** built yet.

Wired once for Maths, Visual Math and Pattern by giving `wireMathChoices` the answer, and inline for Reading and Alphabet, which build their own options.

**Then spelling, where the obvious wiring would have been wrong.** The instinct was to light the tiles once `max_hints` runs out — he has failed by then, so the credit is gone. It isn't: `max_hints` is **1** at spelling levels 1, 2 and 5, and with `Mistakes allowed` at its default 1, spending that single hint leaves the question *still counting clean*. Wiring the light to hint-exhaustion would have handed out free credits at the three easiest levels — the exploit the whole floor exists to prevent. Caught by reading `data/spelling_levels.csv` rather than trusting the premise, and confirmed in the app: `after spending the only hint: mistakes=1 counts=true lit=dark`.

So spelling gets no special case. Hints already call `bumpMistake`, so they feed the same per-step counter as wrong taps and the same threshold applies, with the same guarantee. The cap stops being a dead end without being lifted: a hint is chosen, rationed, and *places* the chunk; the light is automatic, uncapped, and only *shows* the tile while the child still taps it. The stronger help stays rationed.

The spelling banks can't just have a class stuck on the right tile, either — which chunk is "next" moves as chunks go down and come back off, including via Backspace and Clear — so `syncSpellLight` / `syncMissingLight` relight the bank from scratch after every board change.

Every mode in the app now has a floor under failure. There is nowhere left to get stuck with no way through.

**What it does to the ladder work.** It bounds the cost of a cliff, so a too-big step becomes survivable rather than a wall, and the ladder can tolerate coarser granularity than it otherwise would. It also produces the signal the difficulty modelling wanted: "needed the reveal" is an unambiguous *couldn't do this at all*, distinct from an ordinary unclean answer — no response-time heuristics, no guessing at intent.

### Phase 68 — Tens and ones, so two-digit questions can be drawn

Visual Math could not reach the levels that most needed it. Measured: the picture support switches off exactly where the hard concept arrives. For addition it survives single-digit carrying (9+9 is 18 icons, drawable) and dies at level 4 where operands go two-digit — which is where carrying becomes *columnar* carrying. For subtraction it is worse: `visual` is already off at level 3 and borrowing does not appear until level 5, so the pictures are gone two levels before the concept that needs them.

The cause is that one icon per unit scales with **magnitude**. `add` L8 is 48 icons. Drawing a ten as one framed object scales with **digits** instead:

| worst case | icons | tens-and-ones |
|---|---|---|
| `add` L8, 29+19 | 48 | **21** |
| `add` L6, 19+19 | 38 | 20 |
| `sub` L7, 19−19 | 20 | 10 |
| `sub` L6, 15−9 | 15 | **6** |

The count is the lesser point: twenty-five identical icons must be *counted*, where "two full boxes and nine" is *read*.

**Rejected: `[icon] ×10`.** Compact, and it solved the theming question, but `×` is gated behind `add` level 7 in `math_tracks.csv` — so at `add` L4, where this first matters, he has never seen a multiplication sign. It would explain carrying with a symbol from a locked ladder, and the ten would still be a numeral. A visible box of ten can be checked rather than taken on trust.

**They are the same Pokémon, not squares.** "One box and four Pokémon" is only fourteen Pokémon if the box contains Pokémon — and when a box opens for a borrow, the ten that spill out must have been there all along. At 20px they read as texture, which is fine: the frame carries the meaning. The size is not a new low either, since the `grouped` layout already draws Pokémon at 20px for × and ÷.

Three things the screenshots caught that the numbers did not:

- **The operator was marooned.** A flex row put `+` beside the first operand while the second wrapped underneath, reading as "29 +" then a stray 19. Operands stack now, operator between them, like a column sum.
- **A box inside a box.** The ten-box and the operand container had the same blue frame, so the outer one read as a bigger ten. The operand's frame is dropped in this layout — with ten-boxes on screen a frame must mean exactly one thing.
- **Nine wrapped as eight-then-one**, which reads as "eight and one". Nine-versus-ten is the comparison the layout exists to make visible, so the loose row is sized to hold nine on one line.

Two CSS traps on the way: sizing keyed to the layout class instead of the row missed `.visual-icon-wrap`, leaving subtraction's crossed-out ones at full size; and a bare `.ones-row .visual-icon` loses on specificity to `.visual-groups.dense .visual-icon`, so the density rule silently won and the nines wrapped again.

**Then the borrow fell out for free, once the box stopped being treated as an atom.** The plan was a tappable box that animates open into ten loose ones. It wasn't needed: a box is ten *visible icons in a frame*, so a subtraction needing more than the loose ones can supply just crosses into the box. `15 − 9` is one box with four crossed inside it and five crossed loose, leaving six — and the old fallback, which drew fifteen loose icons and handed the HARDER question the less structured picture, is gone entirely. No special case for borrowing at all.

The ordering took one correction mid-build. Crossing **boxes first** was tried and is wrong: it breaks a box open even when the loose ones would have covered the subtraction, so `19 − 9` stops reading as "one full box left" and has to be counted. Spending the **loose ones first** keeps a whole box meaning ten, and only a real borrow ever breaks one. Survivors are drawn before casualties so the answer gathers at the start, and boxes are spent from the right so whole ones stay on the left.

Verified across every subtraction pair from 0−0 to 40−40: **861 renders, 0 violations** — exactly `b` crossed, exactly `a` drawn, the right number of boxes, no fallbacks, and a box broken into only when the loose ones cannot cover it.

It shows the borrow as a *fact* rather than an *action* — you see the ten was dipped into, not the trade of one ten for ten ones. The tappable version is still available later and nothing here rules it out.

**Deliberately incomplete.** No level pairs `visual` with two-digit operands yet, so nothing draws a box in normal play — verified, 1560 questions across every reachable level and zero ten-boxes. Flipping those flags is a ladder decision.

One defect fixed on the way, caught only by looking: the cross is a fixed-thickness stroke sized for a 56px icon, so at the smaller ones-row and in-box sizes it swamped the Pokémon underneath and nine crossed ones read as nine red X marks with nothing beneath them.

### Phase 69 — The add and subtract ladders rebuilt, and Math Pattern shortened

**Add and subtract went from 8 and 7 levels to 13 each**, with much finer steps — `add` now walks `0–2`, `1–3`, `2–4`, `3–5` before it reaches `4–7`, where it used to jump `0–9` straight to `10–15`. The ladder is 57 levels no longer; it is **68**.

The part that matters more: **every level of both ladders is now `visual`.** That was the whole point of the tens-and-ones work in Phases 68 and the one after — the ten-box made two-digit questions drawable, and the sheet has now said so. Verified: of 4080 visual questions generated across every reachable level, **1211 use a ten-box**, where the number was zero before. The picture support no longer switches off exactly where the hard concept arrives.

It costs nothing in height. The tallest question that draws a ten-box is **227px** (`add` L10, `13 + 9`) — comfortably under the 390px tallest overall, which is still a grouped `mul` L3. Boxing a number makes it *shorter*, not taller.

**Math Pattern dropped from four rows to three.** Four made a single question four answers long, disproportionate to every other kind and a long time to hold one child on one screen. Three still shows a sequence: two steps is a pattern, one is a coincidence. It is one constant, `PATTERN_TERMS`, which also drives the subtraction anchor floor (`step × PATTERN_TERMS`) — so the floor relaxed automatically and every `pattern_sub` step keeps its full anchor range.

Re-verified after both changes: **136,000 maths questions, 0 violations** (up from 114,000 with the extra levels); no cycles and all eight tracks reachable, with every prerequisite still inside its track's range now that add has 13 rungs; 861 subtraction pairs still crossing correctly; 30,000 alphabet questions clean; a full round still playing to 10 credits.

One thing worth noting about `sub` L13 — `10–19` minus `1–12` — where the subtrahend range reaches above the minuend's floor, so `10 − 12` is drawable from the ranges alone. The generator already handles it and the audit's negative check confirms it, but it is the first row in the sheet where those ranges overlap that way.

### Phase 70 — Hinted letters becomes a count, and hints flatten to one

**`hinted_pct` is now `hinted_letters`, a count rather than a share.** The column was renamed as well as retyped: a column whose name says *pct* while holding a count is exactly the drift this repo keeps paying for.

The change is real, not cosmetic. As a percentage the help *scaled with the word*, so a twelve-letter name at 50% still handed over six letters and the hardest words stayed the most supported. Two letters is two letters, so length now bites.

Measured across 12,500 generated questions, in taps the child actually makes — the honest unit, since whole chunks are blanked until the letter target is met, so `CH` costs one tap and hides two letters:

| | first rung of a tier | last rung of a tier |
|---|---|---|
| effect | **+0.3 to +1.0 taps** | **−1.0 to −1.6 taps** |

The ladder **compressed**. Every level now sits between about 2 and 7 taps, where a tier used to swing from 2.2 up to 8.7 across its three rungs. The easy rung got harder and the hard rung easier, which is what finer granularity looks like.

**Full Spelling has disappeared from play.** `0` was the switch from Missing Letters to the empty-tile task, and the new sheet's smallest count is 1 — so in 15,000 generated questions, **zero** Full Spelling tasks. The mechanism is kept and a `0` anywhere in the column brings it back, but as authored the app no longer contains the mode. Flagged rather than fixed: that is a sheet decision.

**`max_hints` flattened to 1** — three hints on a long word was enough to hint most of the way through it, the same loophole the round rules close, in a different costume.

That is only safe because of the bounded-failure floor from Phase 67. Verified at both ends of the ladder: one hint, then the button disables; the question still counts after it (one mistake, at the allowance); two further misses light the tile, by which point it does not. The rationed help got stricter and the unrationed help caught the slack.

Two guards worth knowing, since the count can now exceed the word: `blanksFor` clamps to `letters − 1` so at least one blank always remains, and `pickBlankChunks` independently caps at `candidates − 1` so at least one chunk always stays showing. The worst case is 17 taps at level 25.

### Phase 71 — The reading ladder regrouped by gap position

The alphabet ramp was a grid of gap-count × position; it is now **grouped by position**, which is the axis that actually orders difficulty: `last` (levels 1–3), `middle` (4–6), `first` (7–10). Continuing a sequence forward is what the alphabet song practises; asking what comes *before* has no song to lean on.

Run length moves with it — four letters through level 5, five from level 6 — and the gap count climbs inside each group.

**The top rung is now the hardest thing the mode can pose.** Level 10 is `first`/4 at length 5: only the final letter is shown, and because gaps fill left to right the first question asked is the letter *four before* the only one on screen. Rendered: `? ? ? ? M`, first gap asking for I.

Two values are now unused but still legal, the same shape of thing as Full Spelling in Phase 70:

- **`mixed`** — no level asks for it.
- Levels **1 and 2 are identical on the alphabet axis** (`last`/1 at length 4, one shape each). Their word pools differ, so the Reading modes still separate them; the alphabet question does not.

Verified: 30,000 questions, 0 violations; all ten levels build; every window filled at both run lengths (23/23 at four letters, 22/22 at five); all 26 letters reachable; options still spread with the closest pair 4 letters apart, and the alphabetical lean still flat at 13–31% against the 87% it started at.

### Phase 72 — The spelling floor counts the word, not the letter

The bounded-failure light was firing far less often in Spelling than it looked like it should, and the reason was a choice made in Phase 67 that seemed consistent and wasn't.

`stepMisses` counted the current *step*, and for Spelling a step was one blank. So a seven-blank word needed **two wrong taps on the same letter** before anything lit. A child scattering one wrong tap across five different blanks was five mistakes deep, had long since lost the credit, and had been offered no help at all — precisely the flailing the mechanism exists to catch. Measured before changing anything:

```
one wrong on blank 1  ->  dark
one wrong on blank 2  ->  dark      (2 wrong in the word, nothing lights)
```

A spelling word is now **one challenge in its entirety**. Two slips anywhere in it light the tile for whatever comes next, and it stays lit for the rest of the word. Same shape as before:

```
one wrong on blank 1  ->  dark
one wrong on blank 2  ->  LIT
```

**The unit is deliberately not uniform across modes, and that is the point.** A Pattern row and an Alphabet gap are each a single answer — like a maths question — so they stay per-step and two misses spread across two rows still must not light the second. A spelling word is many answers to one question. Treating those the same was the error; the modes are different shapes.

Nothing to game: by the time the light appears the question counts for neither the round nor promotion, and it cost real wrong taps to get there. Verified 36/36 settings combinations still safe, both ends of the spelling ladder still lighting the correct tile, and Pattern and Alphabet unchanged.

One stale test found on the way, worth noting because it hung rather than failed: it searched for an alphabet level with two or more gaps at row index 3, which the Phase 71 regroup changed to `middle`/1 — an unsatisfiable loop inside `page.evaluate`.

## Phase 73 — the light stopped walking him through the word

Reported from real play, three times: `_I__` for `sink`, `_O__` for `moss`, then `soft mat`. Each time the answer lit up and the word "passed". Two wrong diagnoses came first, and both are worth recording because each was a real finding that was not the reported bug.

**First wrong diagnosis: the Pokémon is ungated.** True, and still true. `maybeStartGrassEncounter()` rolls in `renderProblem()` — *before* the question is answered — and `next()` awards the catch unconditionally. So a revealed answer withholds round credit and promotion credit, and hands over a Pikachu anyway. The only consequence a child can perceive is a bar that does not move. **Still open.**

**Second wrong diagnosis: the cursor and the reveal are the same colour.** Also true. `.mw-slot.current` and `.slot.active` paint `--sun-deep` with an `rgba(255,214,107,.5)` glow; `.answer-lit` paints `--sun-deep` with `rgba(255,171,107,.55)`, pulsing. Forty-three points apart on one channel. So every spelling question shows an amber ring on the blank being filled, from the moment it loads, with nothing wrong — which is exactly what was being reported as "I got the hint". **Still open.**

**The actual bug.** `revealDue()` stayed true for the remainder of the word once the threshold was crossed. Measured by taking only the lit tile and never guessing again:

```
soft mat, 6 blanks, 2 wrong taps
  -> o lights -> tap o -> f lights -> tap f -> t lights -> ... -> done
  six letters, none of them spelled
```

The Phase 72 comment defended this on scoring grounds — the question counts for neither the round nor promotion. That was the wrong test. Scoring was never the point; the damage was to the teaching, and it was worst on the longest words.

**The fix, and a rule change that came with it.** The light is now **spent when it pays out**: taking a lit tile re-arms the counter. And spelling stopped being scored on wrong taps at all. It is scored on **letters told**, with a budget of `blanks ÷ 3`:

| Blanks | Free | Share of spelling questions |
| --- | --- | --- |
| 1–2 | 0 | 30% |
| 3–5 | 1 | 47% |
| 6+ | 2, up to 6 at 18 blanks | 23% |

Measured across all 25 levels, 600 generated questions each. The mix shifts on its own — levels 1–2 are 100% short words, level 25 is 70% long — so the rule gets more generous exactly where words get harder, with nothing to tune per level. The flip side, and it was flagged before building: levels 1 and 2 have **zero** tolerance, so at the bottom of the ladder two wrong taps cost the round credit. The cost is only ever that the round runs one question longer.

Wrong taps had to stop spending round credit for any of this to work. Earning two lights costs about four misses, and credit would have died at one — the budget would never have bound. Spam is still caught indirectly: spam earns lights, lights spend the budget, which lands at roughly **one free wrong tap per blank**.

**The 💡 Hint button went with it.** Two helps were doing one job, and the button was the stronger and the more gameable: *chosen* rather than earned, and it **placed** the chunk rather than showing it — the give-up affordance an "I don't know" button had already been rejected for being. `max_hints` left the CSV and the sheet with it. The accepted cost is that tapping wrong is now the only route to help.

Verified: 2,160 driven questions across all 36 settings combinations, zero violations — credit always equal to `told <= free`, never more than one tile lit, **zero consecutive lit taps**, never told without paying a wrong tap first, and never told while still spotless. Maths, reading and alphabet unchanged, including the `mistakeAllowance + 1` interlock, which spelling is now deliberately exempt from.

## Phase 74 — the two things Phase 73 left open

Both were found while chasing the Phase 73 bug and both were real, so they were written down rather than fixed in the same breath. Closed now.

**The Pokémon was ungated.** `maybeStartGrassEncounter()` rolls in `renderProblem()` — before the question is attempted — and `next()` paid out unconditionally. Every rule above it was decorative: a child shown the answer lost the round credit and the promotion credit, and caught a Pikachu anyway. The only consequence he could perceive was a bar that did not move.

A question that doesn't count for the round now doesn't pay one out. The encounter is **kept rather than spent**, which is the part that matters beyond kindness: `sinceEncounter` resets when an encounter is *rolled*, not when one is caught, so discarding an unclaimed one would have quietly pushed the real catch rate below the rate the pity timer guarantees — the drought cap would have been counting encounters offered rather than Pokémon caught. Simulated at 20,000 questions per setting:

```
drop  fail    rolled  caught  rate    worst drought
10%    0%       2008    2008   10.0%   11  (= pity cap, unchanged)
10%   30%       1901    1901    9.5%   17
10%   60%       1734    1734    8.7%   25
```

`rolled == caught` in every run: nothing is lost, only delayed. What a struggling child gives up is timing, not Pokémon. One honest caveat at high settings: a pending encounter blocks the next roll, so 50% drop against 50% failure lands at 33% rather than 50% — the field becomes a ceiling rather than a rate once failures outpace the roll. At the default 10% the cost is small.

**The cursor and the reveal were the same amber.** `.mw-slot.current` / `.slot.active` paint `--sun-deep` with an `rgba(255,214,107,.5)` glow; `.answer-lit` paints `--sun-deep` with `rgba(255,171,107,.55)`. Forty-three points apart on one channel — indistinguishable in play, and the reason "I got the hint, still got progress" was reported on a question where nothing had gone wrong at all.

Spelling now lights **green** (`#4e9d63` border, filled face, pulsing halo), scoped to `#tiles` and `#missingTiles` only. Maths, Reading and Alphabet keep amber, because green already means "you got it" in Reading and this must not. Green is free in the spelling bank for the mirror-image reason: a correct chunk turns the **slot** green and fades its tile out, so no tile ever wears green to mean "right". A resting tile is already leaf-bordered, so the lit state has to out-shout it — hence the deeper border and filled face rather than a ring alone, which vanished against the tile's own border in the first attempt.

Verified end to end: failed question pays nothing, encounter stays pending with the grass still rustling, and the *same* Pokémon is claimed by the next clean answer. Lit tile measures `rgb(78,157,99)` against a cursor at `rgb(242,176,61)`.

## Phase 75 — Alphabet becomes its own trail

Alphabet was one of three modes inside Reading, reading its shape off the reading row. The sheet's new **Alpha Level** table made that impossible rather than merely untidy:

- **Seven levels against Reading's ten.** A track indexes its levels by its own frontier, so at Reading 8, 9 and 10 there was no alphabet row to read.
- **Its own promotion percentages.** A borrowed ladder would never have consulted them.

Two arithmetic reasons. The original argument for sharing — that alphabet is the same skill one rung earlier, so it gives the Reading frontier something to do at the bottom of the ladder — still explains why the mode exists, but it never justified sharing a ladder once the two ladders had different lengths. Separate frontiers are what Spelling and Reading already get, for the same reason.

`data/alphabet_levels.csv` is new; the three `alpha_*` columns left `reading_levels.csv`.

| Level | Run | Blanks | Where |
| --- | --- | --- | --- |
| 1 | 2 | 1 | last |
| 2 | 2 | 1 | first |
| 3 | 3 | 1 | middle |
| 4 | 3 | 2 | last |
| 5 | 3 | 2 | first |
| 6 | 4 | 3 | first |
| 7 | 4 | 3 | last |

The ladder mostly holds "one anchor letter given" steady while the blanks grow 1 → 2 → 3, alternating first/last so direction is drilled both ways. That is a cleaner ramp than the one buried in `reading_levels.csv`, which grew run length and blanks together. One small non-monotonicity worth knowing rather than fixing: **level 3 (`x_x`) is arguably easier than 1 and 2**, since it brackets the answer on both sides where they give one anchor.

**The round share changed, and this is the part to watch.** Alphabet was one third of Reading's third — about **11%** of a round. As a mode of its own it is a **quarter**. Measured on a 40-question queue with all four modes on: 13 spelling, 13 reading, 13 alphabet, 10 maths. That is more than double the alphabet a round used to carry, and `#alphaOn` is how to turn it back down.

Verified: 1,400 generated alphabet questions across all 7 levels, zero bad — run length, blank count, option count, answer present, at least one letter always shown. Reading now generates `reading` kind only (3,000 samples, no `alpha`). Frontier independence checked both ways — Reading at 10 with Alphabet at 1, and Alphabet at its own top 7. Promotion gates read from the new CSV. A full 12-question round with all four modes finished at 12 credits with every track appearing, no console errors.

Two test artifacts cost time and are worth recording: the home screen's section id is `setup`, not `home`, so `show("home")` silently hid the panel being screenshotted; and a play-loop that never awaits will spin out its whole guard budget during `lockAndAdvance`'s ~1s hold, which reads exactly like a stall.

## Phase 76 — `random` gaps, and a rebuilt alphabet ladder

The sheet's Alpha Level table changed shape as well as gaining a value. It is now **11 levels on runs of 4 and 5**, where it was 7 on runs of 2, 3 and 4:

| | run 4 | run 5 |
| --- | --- | --- |
| 1 blank | last, middle, first | — |
| 2 blanks | last, middle, first, **random** | — |
| 3 blanks | — | last, middle, first, **random** |

Two tiers, each walking `last` → `middle` → `first` → `random`. That closing rung is the point of the new value: the first three all tell the child in advance which way the question runs, and `random` withholds it.

**`random` is every shape with nothing filtered out.** It is deliberately wider than the existing `mixed`, which excludes the two solid end blocks — measured at a run of 4 with 2 blanks, `random` allows **6** shapes against `mixed`'s 4. It is also the only position that produces **non-contiguous gaps**: `_x_x_` had never been reachable before, because every other setting keeps the blanks in one block.

Measured over 3,000 generated questions per level, every allowed shape appears and the distribution is flat:

```
level  7  (run 4, 2 blanks, random)  6 of 6 shapes    478-537 each   (expect 500)
level 11  (run 5, 3 blanks, random) 10 of 10 shapes   279-333 each   (expect 300)
```

33,000 generated questions across all 11 levels, zero bad — run length, blank count, option count, answer present, at least one letter always shown. Split-blank rendering checked on screen at 360px and 420px: five slots stay on one line, and the per-gap distractor exclusion still holds with the gaps apart.

**The ladder got gentler, not harder**, which is worth knowing because the row numbers stayed small. `alpha_length` is *shorter is harder*, so the old level 1 (run of 2, 1 blank — one letter to count from) was harder than the new level 1 (run of 4, 1 blank — three letters). The old top rung gave 1 letter of 4; the new top gives 2 of 5. More rungs, lower at both ends.

One consequence not migrated: a stored `progress.alphabet.frontier` now points at a different question than it did, since the ladder was rebuilt rather than extended. Alphabet had shipped roughly an hour earlier, so any real frontier is 0 or 1 and a migration would cost more than it saves.

## Phase 77 — the Settings dropdowns were frozen at page load

Reported from play: "I just got to level 2 of alphabet, but my settings still say level 1." The screenshot said *Level 1 — A run of 4, 1 blank at the end* while a second screenshot showed him answering `A B _ _`, which is the **level 4** shape and reachable from no frontier below 3.

`renderTrailSettings()` ran **once, at boot**. `show()` rebuilt the home tiles and the chrome on the way into a screen but never the Settings panel, so every trail dropdown and hint kept whatever it read when the page loaded. Promote mid-round, open Settings, and it still showed the old level until a reload.

**Not an alphabet bug — every trail did it.** Verified after a promotion on all four kinds:

```
              Settings said   actually on
spelling      Level 1         Level 2
reading       Level 1         Level 2
alphabet      Level 1         Level 2
add           Level 1         Level 2
```

The comment inside `show()` had already predicted this and only guarded two of the three cases:

> *Home is rebuilt on the way in rather than by whoever changed something... Both are the same bug, and patching each caller invites a third.*

This was the third. One line, in the same place and the same style:

```js
if(which === "settings" && window.__dataReady) renderTrailSettings();
```

Driven to the reported state and back: Settings now tracks the frontier through promotions (1 → 2 → 4, matching the home tile), a manual set still takes and survives leaving and returning, twenty rebuilds leave no duplicated handlers (one change still moves exactly one step), the maths panel still renders 8 rows with 7 locked, and the other Settings fields — round length, the mode switches, the reveal threshold — are untouched by the rebuild.

Worth noting beyond the display: changing a level in Settings calls `setFrontier`, which **wipes that trail's promotion history**. A stale reading made a corrective edit more likely, so this was not purely cosmetic.

**Found while verifying, not fixed:** the three word-trail dropdowns overflow their card and scroll the whole Settings page sideways — reading by 115px at 390px wide, spelling by 97, alphabet by 71. Only the maths selects fit, because their labels are short. Measured against the deployed build 93 as well, so it predates all of this; the level labels have simply always been longer than the card. Still open.

## Phase 78 — one box shape for single-digit add and subtract

Asked for after a screenshot of `4 + 5`: the two operand boxes were visibly different sizes. They shrink-wrapped their contents, so measured across every visual level the same kind of sum ranged **76px to 220px wide**, and the two operands of a single question rarely matched.

The rule, as specified: **always five columns wide, one row up to five, two rows from six.**

Measured first, which changed the design. Two things came out of it:

**Nothing ever needs more than ten.** Across every visual level and thousands of draws, the most a framed box ever holds is **9** — add and subtract switch to the ten-box layout the moment an operand reaches ten. So a ten-capacity box can never overflow.

**Two five-wide boxes do not fit side by side on a phone.** 177px each against 280px of card. They were already wrapping, which left the "+" stranded beside the first box with the second underneath — the very problem the ten-box layout had been stacked to fix, reached by accident on ordinary single-digit questions. Verified identical on the deployed build, so it was not new. Below 560px the pair now stacks deliberately with the operator between.

Contents sit flush left rather than centred: four icons centred in a five-wide box float with a half gap either side and read as a different arrangement, not as *one short*.

Two implementation notes worth keeping, both caught by measuring rather than by reading:

- `.visual-box` carries `min-height:76px` so a one-icon box is not a sliver. It silently overrode the one-row height, and **every** box came out at the two-row height until it was cleared.
- `dense` trims box padding to squeeze icons in, which made a dense question's box 194px against a plain one's 200px. Six pixels, but the entire point is that a box is the same object every time, so `.slot5` now carries its own padding token. The width is derived from the icon and gap tokens rather than hardcoded, and the tokens follow the icons down at the phone breakpoint — without that, a full row of five stopped short of the right edge, which is the one thing a full box must not do.

Verified over 1,020 questions per width at 360px and 900px: exactly two box sizes per breakpoint, `slot5` never applied to multiplication, division or the ten-box layout and never missing from single-digit add/sub, never more than five per row, never more than two rows, always flush left, answer buttons never below the fold, no horizontal scroll, no console errors.

**Found while verifying, not fixed:** nine loose ones in the ten-box layout wrap as **8+1** at phone width, which the code comment beside them explicitly forbids — "wrapped as eight-then-one they read as eight and one, and nine-versus-ten is the comparison this whole layout exists to make visible". Nine icons need 275px against 276px available, so it loses on rounding. Confirmed identical on the deployed build, so it predates this. Still open.

## Phase 79 — one length cap for every name

Reported from play: spelling level 7 served `Pink hut kit`. Ten letters, eight blanks, in a pool whose median item was five.

**The cause was a grading rule, not a data error.** A compound item takes the level of its *hardest component word* and never counts how many words there are. `pink`, `hut` and `kit` are all level-1 short-vowel CVC, so the phrase grades as level 1 — the same level as `Mug`. Measured: it was 2.2% of level-7 questions, about one in forty-five, and the level-7 pool had a cliff at the top, 24 of 34 items at 3–5 letters and then three at ten.

`word_level` answers *has he been taught this pattern*. It cannot answer *how much is there to hold in your head*, and measuring the word list showed why the two can never substitute:

```
level 3  Consonant blends  3-10 letters  median 6
level 4  Digraphs          3-11 letters  median 6
level 5  Silent-e          3-6  letters  median 4   <- shorter than level 4
```

Four-letter words appear at eight of the nine phonics levels. The ladder is a decoding sequence, not a length sequence.

So `pokemon_letters` became **`name_letters`** and now caps items as well as Pokémon, in both Spelling and Reading. Verified: **`longest item == cap` at every level of both ladders** — the cliff is closed end to end, no name exceeds its cap anywhere, no pool is empty, and every reading level still clears its option count. `Pink hut kit` moves from level 5 to **level 14**.

**What the review of the sheet turned up**, measured as expected blanks per question against each level's real pool:

- **Spelling 6 and 7 were identical rows** — same word level, compound level, cap and hint. Promoting between them changed nothing. Fixed by moving level 7 to a cap of 7.
- **Nine of 24 promotions did not increase difficulty.** Most are tier boundaries where `hinted_letters` resets upward, which is defensible scaffolding — new phonics pattern, more support. But the tier *floors* ran 3.27, 4.01, 3.37, 4.21, 3.49, 3.83, 5.43, so **level 17 asked for less work than level 8**, nine levels earlier. That is harder to defend, and the cause was the tier-start hint *rising* as tiers climbed.
- **Spelling levels 5 and reading level 3 switched `compound_level` on with a cap of 5**, while the shortest compound is `Log bed` at six. The column was on and inert.

A strictly monotonic 25-level ladder was searched for and is **not worth having**: it needs 13 cap bumps, flattens `hinted_letters` to 1 almost everywhere, still fails at level 10, and leaves middle steps of +0.05 that no child could feel. The tier sawtooth is the better design; it only needed its floors ordered.

After the sheet pass the floors run 3.29, 4.03, 3.44, 4.28, 4.48, 4.74, 6.35 — one dip left, at level 11.

One rejected suggestion worth recording: to remove the level-1-to-2 inversion I proposed raising level 2's cap to 5, which would have made the `name_letters` column read 3, 5, 4, 5 — up then down. Caught immediately, and rightly: a column that goes backwards reads as a typo and invites being "corrected" later.

## Phase 80 — the redesign: "crafted storybook"

The whole app was restyled and several screens re-laid out, from a design system and a set of mockups of every screen agreed beforehand (the design system artifact holds the tokens, components and the mockups).

**How it was decided.** A first pass only re-skinned the existing layout — flat colours, accessible contrast, no gradients — and read as the same app. Two directions were then mocked as phone screens: *bold and app-like* (full-screen trail colour, answers in a thumb tray) and *crafted storybook* (a drawn meadow as the stage). Storybook was chosen. Its first home screen confused — trails drawn as a path with "Next up" implied an order the round does not have, Battle and the maths trails were missing, the name floated in the sky — and was redrawn. All 30 screens were then mocked and checked twice by an independent review against this file and the code; the first pass found missing states (four visual-maths layouts, the uncaught Pokédex card, the catch's family strip), demo numbers that contradicted each other, layouts that broke on long names and runs of five, a progress bar at 1.1:1 contrast and 30px speakers. All were fixed in the mockups before any code changed.

**What changed in the app.**

- A **meadow** (sky, hills; the grass strip as its own grass) behind home, every question, results, the catch and the battle arena; cream paper everywhere else. Flat fills, one token set, every text colour at 4.5:1 or better.
- **Home**: counters with words (`1 of 2 today`, `4 days`), today neutral until met; the Pokédex counter moved off the home HUD onto the name card as a full-width button; the Pokémon stands on the hill; five trail tiles including Alphabet; maths families named *Add & take away* and *Times & share*.
- **Questions**: continuous progress bar on a white track; "!" over the grass when a Pokémon hides; **Alphabet and Pattern now light their answer green**, like Spelling, because all three already wear an amber cursor; Reverse Read & Choose speakers moved below each picture, out of its tap area.
- **Catch** is a full-screen moment with its evolution family; gold ribbon for legendary and mythical. **Results** show catches three to a row with NEW badges. **Battle** speakers sit on the pictures.
- Every emoji in the UI replaced by drawn icons. Type badges carry dark text on the light type colours (white was 2.0–3.4:1); grass and flying lifted a shade.
- The "every mode off" `alert()` is an in-app notice with a button to Settings. The load-failure screen keeps its words in the new look.

**Measured.** Home fits without scrolling at 360×640, 390×844, 414×736, 768×1024 and 360×780 — no vertical or horizontal scroll at any of them. The fix that made 360×640 work was giving the meadow a zero flex basis: with an `auto` basis the home column grew to the Pokémon's full height and pushed Start to 663 of 640. Now the meadow takes only what is left, the Pokémon is 169px there (inside the old 122–225 range) and Start ends at 622. Every question type a new profile reaches — Missing Letters, both reading formats, Alphabet, visual maths — has zero scroll at 360×640 and 390×844. The catch screen fits 360×640 even for Eevee's eight-member family (Okay at 625 of 640), after its sky and artwork were made to shrink first on short screens.

**Checked after building.** An independent review drove every interaction at seven sizes and found no broken behaviour; it did find the full-width grass letting the page scroll 3px sideways while it shook, the "!" hidden under the progress bar on short screens, Okay pushed off 780–812px-tall phones by Eevee's eight-member family, Reverse Read & Choose dropping to two columns at 360px, and the level dropdowns too wide for a phone. All fixed and re-measured: no sideways scroll, Okay on screen at 360×640 through 375×812 and 1280×800, zero vertical scroll on both reading formats and on spelling at 360×640, home still fitting at all five sizes and at 320×568. Below 520px the level dropdowns now sit full-width under their label, which also closes the Settings overflow left open in Phase 77.

**Still open.**

- The design system artifact's tokens and README describe this design, but its component previews still show the first, flat pass rather than the storybook screens.
- The new styles sit as one labelled layer at the end of the stylesheet, over the rules they replace. Folding them into the rules underneath and deleting what is now dead is a cleanup still to do — grep each name before deleting, as ever.
- Plain maths, Pattern and visual add/subtract/divide were driven in the real app with the maths tracks unlocked: zero scroll at 390×844, and at 360×640 once the card's top spacing tightened on short screens — except grouped division, where a sampled `15 ÷ 5` still overshoots by 8px. Big divisions scrolled before this change too (`25 ÷ 5` was 919px tall); the tallest one was not re-measured in the new layout.

## Phase 81 — home fills its screen; the question card ends with its question

Two things looked sparse on real screens once the redesign shipped: the question card stretched to the bottom of any screen taller than a phone, mostly empty, and the home screen on a desktop window was a phone layout spread across a lot of sky.

**The question card** now ends where its question ends. Centring the question in the space was considered and rejected: questions differ in height, so the picture and answers would have sat at a different height every time, and moved again when "Try again!" or the ✓ appeared. Ending the card keeps the prompt in one place; feedback grows the card downward, so nothing above it moves. A first mock reserved space under the answers for that feedback — unnecessary for the same reason, and it put the empty band back inside the card. Where there is room, the question scales up instead (CSS `zoom`, 1.15× from 440×820, 1.35× from 700×960). Measured: no scroll for any question type at 360×640, 390×844, 470×830, 820×1180 or 1280×800, and real taps land through the zoom. The 1.15× step started at 800px tall at first; that left Pattern 7px over at 1280×800, so it starts at 820.

**Home** got a drawn scene instead of two hills (trees, bushes, flowers, clouds, a mound), trail cards, buttons directly under the trails with any spare height going to the meadow, and a two-column layout from 900px wide. On a short phone the cards made the Pokémon 89px tall, so at 700px tall or less the tiles stay plain (165px at 360×640). The sun first landed behind the HUD's gear on phones and was moved down and inward. Measured at ten sizes from 360×640 to 1440×900: no scroll, Start on screen; at 320×568 the Pokémon is 95px, below the old 122px floor, on a size smaller than any the spec lists.

## Phase 82 — Pattern rows draw what the pattern adds

The Pattern screen spent its best spot on a decorative Pokémon. It now draws each row, on the rungs the sheet marks `visual`: add patterns 1–4 and multiply patterns 1–3, set in `data/math_levels.csv` directly at the owner's request (the sheet needs the same change).

**How it was decided.** Drawing only the open sum, as Visual Maths does, was rejected: a child could count to the answer and never see the pattern, which is the point of the mode. Every row is drawn instead. The first mock showed the open row's step as dashed blanks; that read as "missing" rather than "new", and the first row had none — there was no previous row to compare with. The step is now highlighted on every row, the first included. Multiply groups side by side wrapped and stranded a "+" at a line end, so `×` is an array, one line per group.

**Measured.** Every marked level at 360×640, 390×844 and 820×1180: no scroll, highlight counts exactly the step per row, all three rows answer through to the ✓; unmarked levels keep the decorative Pokémon. Multiply at 360×640 first overshot by 11px, fixed by smaller array icons on short screens. The widest add row (`9 + 12`, 21 Pokémon) wrapped mid-highlight; the growing part now moves under the fixed number as one piece.

## Phase 83 — the catch says "Caught!" on its button; Visual Maths draws its empty places

**Catch screen.** Two things read as confusing on a real catch. The "Caught!" ribbon floated high in the sky with the raised edge that means "tap me", and did nothing; the word is now on the one button (**✓ Caught!**, gold for a legendary or mythical catch), and the Pokémon stands on the hill. And the evolution strip showed the whole family, which for Vaporeon meant Eevee alone on a line with an arrow pointing at nothing, then eight relatives wrapped into a grid. A catch now shows only its own line — the forms before it and everything after — with a split stacked in one column; a stage too wide to draw, which only Eevee's is, becomes one grey shape with "8" on it.

**Pokédex card.** Still the whole family, but a split stacks in a column after its arrow instead of wrapping, and Eevee's family runs downward with the eight in a 4×2 grid. Counted from `pokemon.csv`: 338 families, 266 of them straight lines unaffected by any of this; 19 Pokémon branch at their next step, all into two or three except Eevee. The taller columns first put the Eevee card 11px over a 360×640 screen (Tyrogue 3px), fixed by 34px strip pictures under 700px tall.

**Visual Maths.** A box holding two of five looked too wide. It is the right width — five icons, gaps and padding — and cropping the artwork wouldn't help, since the Pokémon already fill a median 91% of their canvas. What was small was the icons, 27–30px. The empty places now show the same Pokémon as a faint solid shape, and on phones, where the boxes stack anyway, the icons are 40px (box 250px). Dashed blanks were not tried, for the reason Phase 82 dropped them: they read as missing, not as room.

**Measured.** Catch and Pokédex cards for Vaporeon, Eevee, Tyrogue, Mewtwo, Bulbasaur and Wurmple, and visual `2+4`, `4+7`, `7−3`, `0+5`, `13+4`, `15−9`, at 360×640, 390×844, 470×830, 820×1180 and 1280×800: no scroll, the button on screen, no console errors. Tapping a relative from a catch turns the button back to Okay and shows the whole family.

## Phase 84 — the catch stands in the meadow

With "Caught!" moved to the button, a catch on a desktop window was 851px of plain sky with a 250px Pokémon at the bottom — about 570px empty — over a narrow column of loose text. Three changes: the home screen's meadow drawing behind it (cloned from the home markup at start-up, not duplicated); the Pokémon sized to the sky, up to 440px; and the number, name, type and evolutions on one white card raised onto the hill, as on home.

A family that splits stacks its evolutions in a column, and in the mock that pushed Tyrogue's picture to 23px from the top of a 390×844 phone; such a catch now uses a smaller picture (273px there). The card first scaled up from 900px tall, which put Tyrogue's picture at the very top of a 1440×900 window; it now scales from 1000px. The catch burst had been drawn on the card, under the sky's opaque background, so it never showed on the full-screen catch; it now sits behind the picture inside the sky.

**Measured.** Staryu, Eevee, Mewtwo, Tyrogue and Gloom at 360×640, 390×844, 470×830, 820×1180, 1280×800, 1440×900 and 2000×1160: no scroll, the button on screen, the picture below the top edge. The Pokédex sheet is unchanged — the meadow and card are catch-only — and still fits at 360×640.

## Phase 85 — three small reads

- **Add-pattern rows lose the blue frame** around the fixed number. In Visual Maths addition a blue box is always five wide, so a seven-wide one beside it read as a five that had overflowed. The "+" already separates the fixed number from the growing part, and the frame's border and padding were 18px a row. Multiply patterns keep the frame around their array. Every marked add and multiply level re-run at 360×640, 390×844 and 820×1180: no scroll, highlight counts unchanged, all rows answer through.
- **The ✕ is the drawn cross**, 28px, on the round's bar and beside every screen name. The ✕ character was about 9px across in a 44px circle.
- **Rarity is a five-point star.** The four-point sparkle on legendary and mythical badges, chips and the dex tally read as a "+", a call to action.

## Phase 86 — the bar counts steps; two things that meant nothing go

- **The round bar is segmented**, as the Direction B mockups drew it and the build missed: one segment per question up to 20, green done, amber current, white to come. Above 20 the continuous bar stays — 50 segments are 3px on a phone. Measured at 360, 390 and 1280 wide for 2, 10, 20, 21 and 50: 20 segments are 9.5px at 360, no horizontal scroll, and a finished round fills every segment.
- **The Pokédex generation header drops its legendary tally** (`★ 3/5`). Its owner could not tell what it meant, and the gold cells in the grid already say it.
- **The Pokéball mark beside the gear is gone.** It looked like a button in a row of buttons and did nothing; the heading text stays for screen readers.

## Phase 87 — every Pokémon the same size, standing on the ground

**Sized by what is drawn.** In the same square box Geodude (91% × 34% of its canvas) looked half Bulbasaur's size (about 90% × 90%). Measured over all 1,021 artworks, √(w × h) has a median of 0.81 and 13% fall below 0.7. The home and catch Pokémon are now scaled so their drawn area matches the median, capped at 1.5×, the scene's width and 1.1× the box's height; they stand by their lowest drawn pixel and are centred by what is drawn. A soft shadow as wide as the Pokémon sits under it. Measured at 2000×1140: Geodude drawn 710×269 (was about 310×115), Bulbasaur 453×422.

**Home layout.** On wide windows the name card moved from the right column onto the mound under the Pokémon, and the ground and Pokémon scale with the window's height; the first version at a fixed 132px above the bottom left the Pokémon tight against the card on a desktop. On phones the Pokémon was lifted off the card (68px above the bottom of the meadow) so the shadow has ground to sit on, which costs some size on the smallest screens (Bulbasaur about 104px tall at 360×640). The Pokémon is now placed by position rather than a flex row; an off-centre report on a desktop browser could not be reproduced in Chromium, and positioning removes the browser's say in it.

**Pokédex link.** The home card's Pokédex row opens the shown Pokémon's generation, scrolls its cell to the middle and rings it for 2.4s; it used to open on the last tab viewed.

**Measured.** Home (Geodude, Bulbasaur, Charizard, Starmie) and catch (Geodude, Bulbasaur, Mewtwo) at 2000×1140, 1440×900, 1280×800, 1024×768, 820×1180, 470×830, 390×844 and 360×640: drawn Pokémon centred on the scene to the pixel, below the HUD, no scroll, Start and the catch button on screen, no console errors. The Pokédex sheet keeps the plain square (its inline sizing is cleared). The link was checked from Gen 1 and Gen 2 Pokémon with another generation last viewed.

## Phase 88 — answer tiles and speakers get rules

Reverse Read & Choose "functionally fine, but rough". A first pass (square green tiles, centred last row) was judged still amateur, so an agent briefed as a senior UI designer critiqued it. Its diagnosis, worst first: ten loud speaker buttons that did not group with their pictures (6px to their own tile, 12px to the next row's); small mismatched art in empty boxes; every tile green before answering, though green means correct; an upside-down header (a big mode tag, an unanchored word); a card whose height changed with the option count.

**Shipped:** neutral answer tiles everywhere, maths included, with a ✓ badge and pop when right and dim-and-sink when wrong; a quieter mode tag; the word on a plate, shrinking to fit; Read & Choose matched (180px frame, 56px word buttons, odd last centred). Rejected along the way, by the owner: a cream disc inside each tile (a frame inside a frame), a speaker detached below the tile (awkward), and a speaker sized as 30% of its tile (30px on a phone — too small, and a different size per screen).

**The rules that came out of it** (Overview §14.0): drawn size = tap size; fixed control sizes (48px speaker); fixed tile shapes; layout chosen per question by trying every column count and keeping the biggest tiles that fit both ways; pictures clear of the speaker; text gives way before tiles; green only for correct. **Every speaker in the app** now follows the same rule — 48px on the bottom-right of the picture it names — where it had been 42, 44 or 52px at per-screen offsets, floating on the grass on the catch screen.

**Measured.** Reverse with 3, 4 and 5 options and Read & Choose at 360×640, 390×844, 470×830, 820×1180, 1024×768, 1280×800 and 1440×900: no scroll, no artwork under a speaker, speakers 48px (zoomed with the question where the screen zooms), the catch speaker centred on its frame's edge, no console errors. Layouts: 2+2+1 on phones, 3+2 from 1024 wide. The help light still shows on the new tiles, animated and under reduced motion.

## Phase 89 — one type scale; the spelled word as one row of cells

Missing Letters was the example: a 12px mode tag, a 20px speaker mark in a 48px circle, 46×52 tiles filling 44px-tall slots beside 28px-wide given letters, green letter tiles. Measured across every question screen at 390 wide there were eight unrelated text sizes, 11 to 40.

**Shipped:** four type roles — label 14, word 20, answer 28, prompt 40 (34/30 on short screens) — applied to the mode tag, maths and visual equations, Pattern rows (28, 24 on phones), choices, reading words and Alphabet; the speaker mark at 24px; Alphabet's picture options and Spelling's letter tiles neutral; the spelled word as matching cells sized to keep each word on one line (Overview 7.1-word, 14.0).

**Measured.** Missing Letters with Mew, Pikachu, Kangaskhan, Crabominable, Garbage Bin, Mr. Mime and Ho-Oh at 360×640, 390×844, 820×1180, 1280×800 and 1440×900: no word split across lines, no scroll; Crabominable is the floor case at 17px on a 360 phone. Plain maths, Visual Maths, every marked Pattern level (all rows answered through), Alphabet and both reading modes: no scroll at the same sizes. No console errors.

**Still open:** full Spelling (build the whole word from tiles) scrolls on a 360×640 phone — 73–133px before this change, 12–84px after — because every letter is a tile. No level asks for it today.

## Phase 90 — the speaker redrawn, pictures centred, catches stand in the meadow; DESIGN.md

- **Speaker.** Measured at 4×: the old mark was 12px of ink in a 48px circle, 1.8px left of centre. Redrawn (cone and two waves, centred), drawn 22px in a 40px circle with a 44px tap area. Every speaker in the app.
- **Tile pictures always centred**; the speaker sits inside the tile's corner, and a picture shrinks only if its drawn pixels would sit under the speaker (a 64px alpha mask). On a 360 phone about two-thirds shrink a little (0.76× at worst); none do on tablets. Rejected on the way: art nudged off-centre (owner), the speaker straddling the tile's corner (owner wanted it inside).
- **Prompt role 32px** (28/26 on short screens), down from 40 — "Machop" read as shouting.
- **Results**: catches stand in the meadow sized by count; "Round finished!" on the paper.
- **Home**: the Pokémon's name at word size, levels raised to it, labels at 14.
- **Pattern**: answered rows fade (pale equation, 40% pictures, 70% green), pushed further at the owner's ask after a first, softer pass.
- **Read & Choose** frame 148px under 900px tall: zoomed at 470×830 with two-line word buttons it scrolled 24–58px, on the live site too.
- **`DESIGN.md`** collects the rules from Phases 80–90 in one short file; Overview §14.0 points to it.

**Measured.** At 360×640, 390×844, 470×830, 820×1180, 1280×800 and 1440×900: reverse tiles with art centred to 0.0px and no ink under a speaker (25 tiles each), every speaker 40px, no scroll on any question screen, results with 0–4 catches (heads clear of the HUD, buttons on screen), home with Start on screen. No console errors.

## Phase 91 — catches seated in the meadow; Pattern rows breathe

- **Results.** On a tall phone (577×985) two catches were capped at 190px and stood under 428px of empty sky. They are now sized to the free height and width (2 catches: 240px there) and seated a little below the middle, the meadow drawing ending at their feet and the front hill's green carrying on to the paper; the sky above their heads is 235px. Sizing alone was tried first and left 300–600px of sky, because the drawing's hill is at its bottom. NEW badges dropped — every catch here is new.
- **Pattern.** The open slot's amber ring touched the yellow highlight below it (0px). Add rows get ~10px between equation and pictures (13–19px measured); multiply rows, whose array frame already separates them, get less, because the full gap made them scroll 14–21px on phones.
- A second `fitCatchArt` was nearly added — the name the catch screen already uses — and caught by the duplicate-function check; the new one is `fitResultArt`.

**Measured.** Results with 0–4 catches at 360×640, 390×844, 470×830, 577×985, 820×1180, 1280×800, 1440×900: name tags inside the meadow, buttons on screen, no scroll, tapping a catch opens it. Every marked Pattern level at 360×640, 390×844, 820×1180, answered through: no scroll. No console errors.

## Phase 92 — the Sentences trail

A new trail, the twelfth: a Pokémon's picture and a sentence about it with words missing — *Pikachu is ___* — built by tapping word tiles into the blanks. Designed with the owner over several rounds before any code (the full brief is in Overview §7.2b, LessonTrails and `data/README.md`).

**How it was decided.**

- The owner's first example — *Pikachu ___* with *are, am, is, blue, yellow* — tests grammar and the picture at once, and every wrong tile is wrong for a nameable reason. That became the rule for every spare.
- **All four kinds of fact** (colour, size, action, type), knowingly accepting that size, type and action spares need Pokémon knowledge rather than the picture. A design review had flagged that only colour is visible; the owner kept all four.
- **Longer sentences to pass**, each longer length introduced with a word given — the owner's idea (*Onix ___ very ___* before *Onix ___ ___ ___*). Three-word sentences were thin (only *very big/small*), so *can fly high* and *is not* were added; *not* got a level of its own before it mixes.
- **Reward, don't punish, edge cases.** A judgement-call or marking colour counts as right when picked and is never offered as wrong; borderline sizes and debatable actions are left out of the facts. Eyes don't count ("he can always say black").
- **Words held to the Reading level** plus a per-level stretch; words the phonics list doesn't grade got their own small list.
- **One speaker.** The agreed "hear the words" button met DESIGN.md's one-speaker rule, so the picture's speaker does it: on spoken levels it names the Pokémon, then reads the bank, lifting each tile as it is said. Tapping a tile only places it.
- The facts for 147 Pokémon were drafted, put in the design sheet as three tabs, and pulled from there unchanged.

**How it works.** Right is decided by truth: one function says whether a whole sentence is true of a Pokémon, and a tap is accepted if the sentence can still be finished true with the tiles left. The generator, every tap and the help light all use it. Scoring is Spelling's (words shown, not wrong taps). A level with nothing to ask at the child's Reading level serves the nearest level that has a question, which does not count toward promotion.

**Measured.**

- **Generator**: 27,000 questions — every level × Reading levels 1–10, 300 each. Zero problems: every target true, every word within the gate, every bank holding at least one true arrangement, every *not* bank exactly one false colour. Multiple true arrangements only where an *also* colour was deliberately added (up to ~16%).
- **Reach**: at Reading 1, levels 6–7 (type) have no question, because `type` is graded 5, so they fall back. The *not* level reaches 22 Pokémon at Reading 1, 110 at Reading 4, and 121–135 from Reading 5 on. Pikachu first appears at Reading 4.
- **Answering**: 1,350 questions answered by tapping the intended words — all finished, none counted a mistake. Also driven:
  - a wrong tap is silent and counts;
  - the light comes on green after two misses, and taking it costs a told word;
  - an *also* colour is accepted;
  - the own colour is wrong in a *not* question;
  - "is" in the name slot is wrong;
  - a question over the told budget gives no round credit and no catch;
  - a full Sentences-only round reaches the results screen and the dashboard.
- **Speaker**: on a spoken level it says the name and then each tile, lifting each in turn. On a silent level it says only the name. A tap stops it.
- **Fit**: every level's longest question, with the blanks filled and "try again" showing, has no scroll at 360×640, 390×844, 470×830, 820×1180, 1024×768, 1280×800 and 1440×900. Level 9 at 360×640 was checked over its 600 longest banks.
  - Getting there took a picture of 120px on short phones under 860px tall and 96px under 700, 52/48px cells, and a smaller feedback reserve on short phones.
  - The first build overflowed 360×640 by 116px on level 9's nine tiles.
- **Home**: six progress cards with Start on screen at 320×568 through 1440×900. Mixed rounds render every mode with no console errors, and spelling and maths scoring are unchanged.

**Changed on the way.** Blanks were first sized to their answer tile, as Missing Letters does. That gave the answer away — a long blank next to *fire* and *fighting* — so every blank is now one width and grows when filled.

**After first play.**

- *Flareon is red* was asked. My draft gave 24 Pokémon two main colours, and any main colour can be the one a question is built around. Now each has **one** main colour, the one a child would name, and the other moved to `also` (still right if picked, never the question). Only Voltorb, Electrode (red/white) and Porygon (pink/blue) keep two.
- Levels 2 and 3 swapped: *not* (one blank) is now level 2 and two blanks level 3. A level-1 child gets one question in five from the level above, and a two-blank sentence looked like it had arrived too early.

**Still open.**

- Sentences is a fifth of a round with every mode on; each other mode's share drops from a quarter.
- The type levels wait for Reading 3 unless `type` is regraded.
- The facts are a first draft for the owner to tune in the sheet.

## Phase 93 — the way out stays on screen

Reported from play: in the Pokédex the ✕ was "all the way at the top". Measured: Gen 1 is 6,487px on a 390 phone (7.7 screens) and 3,484px on a desktop; Settings 4,367 / 3,343. Two bars were mocked in the browser — the ✕ row alone (52px) and the ✕ row with the generation tabs (114px) — and the owner chose the second, and to apply the ✕ row to every screen that has one.

The ✕ row used to live inside `.chrome` with the counters, and sticky only holds inside its parent, so it moved into its own `.screen-bar` beside `.chrome`; the Pokédex tabs move into the same bar. A shadow appears once the page has scrolled under it. DESIGN.md gains the rule.

**Measured** at 360×640, 390×844, 470×830, 820×1180, 1024×768, 1280×800, 1440×900, on Pokédex, Settings, My progress and Battle: scrolled to the bottom, the bar sits at 0 and the ✕ is the element under its own centre; ✕ from the bottom of the Pokédex returns home; the Gen 2 tab is on screen from the bottom of Gen 1 and switches generation; Battle's record still shows; no sideways scroll, no console errors. Bars: Pokédex 112px, the others 60px.

## Phase 94 — clouds that don't look like buttons

Reported: the clouds "look too much like a button" beside the gear. They were white rounded bars — the shape and colour of the HUD pills — and on phones several sat right under the counters, reading as a second pill. Mocked in the browser first, then redrawn in the meadow drawing (which home, the catch and the results all share): a flat base with four bumps, at 85% opacity, and moved down the sky and staggered in height.

**Measured** — the gap from each visible cloud to the nearest HUD control: 10–63px at 360×640, 390×844 and 470×830, 160px or more on tablets and desktops (they were 0px — under the counters — at 360, 390 and 470). Still touching at 320×568, a size the fit list doesn't include. Home, results with three catches, no console errors.

## Phase 95 — a speaker on each word; grass that grows

**Sentences.** Reported: the picture's speaker "will speak not only the Pokémon but also the choices". That was the agreed behaviour on `spoken_tiles` levels — it read the whole bank after the name — and it read the answer out with everything else. The owner chose a speaker on **each tile** instead, hidden on `no` levels. The picture's speaker now says only the name. Each tile's speaker is a sibling of the tile (a button can't hold a button), inside its right end; it speaks that word and nothing else, and goes when the tile is placed. The bank-reading chain and its lifting style were removed.

**Grass.** The strip was one 22px tile of two identical blades, which read as a comb. Mocked twice in the browser (the first was patchy and spiky), then built as two seeded SVG layers: 24 lighter blades behind at 241px, 17 darker ones and an 8px ground band in front at 173px, varied in height, width, lean and shade, spaced evenly with jitter. The widths only realign every 41,693px. Same height, flat colours and shake.

**Measured.** Spoken level: one speaker per tile; tapping one spoke only its word, with `_mistakes` 0, no step miss, the slot still empty and the tile unplaced; the picture's speaker said only the name; a wrong tap said nothing; a placed tile's speaker and, at the finish, every speaker hidden; the help light still lands. Silent level: no tile speakers. Levels 1–5 (the spoken ones, tiles now ~44px wider), worst 40 banks each at 360×640, 390×844, 470×830, 820×1180, 1024×768, 1280×800, 1440×900: no scroll. Grass at 360, 390 and 2000 wide, shaking: no sideways scroll. The 1,350-question answer loop still finishes every question with 0 mistakes; mixed-mode smoke clean; no console errors.

## Phase 96 — Riddles, and two-Pokémon sentences

Brainstormed with the owner as modules that grow out of Sentences; four were chosen and placed: a new **Riddles** trail (Yes or No → Who am I? → Fix it) and three new **Sentences** levels for two Pokémon (*and/are*, *bigger/smaller than*, *grows into*). Comparisons use only the size column, two or more steps apart; reading aloud is per level. Samples were agreed before building (Overview §7.2b–c).

**How it works.** Riddles reuses the Sentences facts, reading gate and fallback. One function, `riddleTruth`, says whether a fact is true, false or *unknown* of a Pokémon; unknowns (also colours, unlisted actions, blank sizes) are never asked, clued or used to rule a picture out. Who am I? prefers wrong pictures that fail exactly one clue. Fix it is two steps — find the wrong word, then fix it from tiles — and accepts any word that makes the sentence true. Two-Pokémon sentences carry their own truth test; the sentence renderer now takes one or two pictures and treats every Pokémon name as ungraded.

**Measured.**

- **Generators**: Riddles 8 levels × Reading 1–10 × 150 = 12,000 questions, and Sentences 10–12 × Reading 1–10 × 150 = 4,500 — 0 problems: every yes/no answer matches the facts, every clue is true of its Pokémon, every wrong picture fails a clue, every Fix it shows a false sentence with exactly one fixing tile, every word within the gate, every two-Pokémon bank with exactly one true tile.
- **Reach**: Riddles has questions at every level from Reading 1 (Fix it level 5 reaches 20 Pokémon there, 64 at Reading 3). Sentences 10–12 wait on harder words: *bigger* (7) opens level 11 at Reading 5, *into* (8) and *and* (9 in `word_levels.csv`) open 12 and 10 at Reading 6–7.
- **Answers driven**:
  - a clean Yes or No records a clean attempt;
  - a wrong one is silent, counts and greys out;
  - Who am I? lights the right picture after two misses and stops counting for the round;
  - Fix it charges a mistake for tapping a correct word, opens the blank on the wrong one, charges a wrong tile, lights the right tile green, and finishes on the fix;
  - spoken levels read the question; the picture's speaker says only the name.
- **Fit**: every Riddles level (Fix it in both steps) and Sentences 10–12, with "try again" showing, has no scroll at 360×640, 390×844, 470×830, 820×1180, 1024×768, 1280×800, 1440×900. No console errors.

**Still open — home.** A seventh progress card adds a row. Nothing scrolls at the seven sizes, but the meadow gives way: the home Pokémon goes from 191 to 108px tall at 390×844 and from 107 to 51px at 360×640; at 320×568 the page now scrolls 35px. The layout needs a decision.

## Phase 97 — smoother changes between questions

Asked for polish on the move from one question to the next. A real round was recorded frame by frame at 390×844 first. That run showed four things:
- **A hard cut.** The answered card was swapped for the next in a single frame.
- **A blank picture.** The new picture was not loaded when its card appeared, so an empty circle showed for 5–265ms even from localhost. The art averages 126KB.
- **A jumping card.** Card height changes by up to 100px between modes.
- **A late reward.** The round step filled only at the cut.

The owner chose the slide, no blank pictures and the reward landing first. The card's size change was left as it is.

**How it works.**
- `lockAndAdvance`, the one place every mode reports a right answer, fills the step at once when the question counts (`updateProgress(false, true)`, `.step-pop`).
- `enterQuestion` replaces the bare `renderProblem` between questions. The contents slide out (`#stage.q-out`). The next question renders hidden (`q-wait`) until its pictures are complete, capped at 400ms, and then slides in (`q-in`).
- `questionPictures` finds a question's pictures by walking it rather than from a list per mode. Read & Choose's word options are the one exclusion. `preloadNext` fetches the next question's pictures as soon as the current one is shown.
- The slide out is taken from the beat before it: 850 → 690ms, and 450 → 290ms after a spoken word.

**Measured.**
- **Pace.** The time from a right answer to the next question is unchanged: 852–867ms for maths, riddles, visual and alphabet (was 851–854), and 1,543–1,555ms for reading and spelling (was 1,542–1,550).
- **Coverage.** Every mode was rendered at random levels, about 1,500 questions. `questionPictures` found every picture each question showed. The only extras are Alphabet's option pictures for later gaps, which that question shows anyway.
- **Blank pictures.** Unthrottled, 0 pictures were pending at reveal (was 1–10 per question). On an emulated slow line (300ms latency, 200KB/s, 3s thinking per question) every question after the first arrived with its pictures in. A first-of-round question waited ≤404ms. Preloading only during the 0.85s beat was tried first and failed on that line, which is why it starts when the question appears.
- **Behaviour.** A counting answer fills its step at once. One that won't count fills nothing. A catch modal opens over the answered card with no slide, and the slide follows its OK. Quitting mid-slide and starting again shows the first question normally. Reduced motion: no transform, a fade only.
- **Regressions.** Mixed-mode smoke clean. The answer loop: 1,800 questions, 0 mistakes. Riddles and tile-speaker drives pass. The duplicate-function grep is empty, and there are no console errors. The old Sentences drive script is stale: it still expects the picture's bank-reading speaker removed in Phase 95.

## Phase 98 — English or Maths; Word Pairs and Maths Pairs

The owner asked for a new reading exercise. Three ideas were turned down, two of them for being easier versions of Sentences, and Duolingo was researched instead. Its "tap the pairs" was chosen for both subjects, as **two trails** with their own ladders, in the calm version: no timer, and matched pairs stay where they are.

Then the home screen changed shape:
- he chooses **English or Maths**, and a round is one subject; the mixed round is gone;
- **Your levels** shows each subject as the **sum** of its trails' levels, chosen over an average because a sum never falls when a trail opens;
- a level opens the subject's **own page** (a list, chosen over a pop-up after a pass on best practice);
- the daily goal is **per subject**, and the **streak is shared** — met by either.

**Changed from the plan.** The look-alike Word Pairs levels (cat / cap / car) could not work. Reading's pool is words with pictures, and an edit-distance search found at most three near-spellings at any level, all from Reading 8. They became **one-first-letter** boards. Measured: a few letters have enough words for a five-pair board from Reading 3, nine letters at Reading 5, and 22 by Reading 10.

**Measured.**
- **Word boards:** 3,000 across every Reading level × Word Pairs level. Every word and picture was distinct, every one-first-letter board was one letter, and no board had fewer than 3 pairs.
- **Maths boards:** 7,600 across every single-sum maths track at every level × Maths Pairs level. Every answer was distinct and correct, and no board had fewer than 3 pairs.
- **Drives:**
  - a clean board records a clean attempt and speaks each word;
  - switching or dropping a pick costs nothing;
  - two wrong pairs count two mistakes and light one right pair green;
  - matching it spends the light.
- **Rounds:** an English round only ever builds English kinds, and Maths only maths, visual and Maths Pairs. Real rounds were played through for each subject. Play again keeps the subject. The Maths button read `2 of 2 today` after two Maths rounds while English stayed at 0. A streak of two old-format days became 3 with today's goal met.
- **Fit:** home, both subject pages and the worst boards (five longest Reading 10 words; two-digit sums) have no scroll at all 7 sizes. Words drop to 17px under 700px tall. The home Pokémon is back to 194px at 360×640 (it was 51px with seven cards) and about 240px at 390×844 (was 108). That closes Phase 96's open home question.
- **Regressions:** smoke clean (pairs now among the kinds); answer loop 1,800 / 0 mistakes; riddles, tile-speaker, transition and quit-mid-slide checks pass; duplicate-function grep empty; no console errors.

## Phase 99 — one set of corners, a real press edge, a "!" that moves

**Corners.** The owner found the corner radii inconsistent. Measured: rectangles used nine radii (30, 24, 22, 20, 18, 16, 14, 12, 11) with no rule, and the home screen put 18px level tiles directly above full-pill play buttons of the same size. Now there are three sizes, one per role: 24 for a container, 20 for a button, 16 for anything tapped inside a container. Pills stay only on small labels and counters, and circles on round icon buttons and frames. Re-measured: every container is 24, every button 20, every tile 16.

**Buttons.** The owner found the button style strange: "looks 3D but not". The big buttons drew a 3px white outline and then a second shadow 7px down and 3px wider, so the dark edge appeared below a white line, detached from the face. The outline's rule also outranked the pressed state: held down, the whole button slid 3px and its edge never collapsed. Measured before: `white 0 0 0 3px, edge 0 7px 0 3px`, the same while pressed. Now: `edge 0 4px 0` at rest, and `edge 0 1px 0` with a 3px drop when pressed, the same model the tiles already used.

**The "!".** The grass's "!" now ducks into the grass and pops up elsewhere every 2.4s, chosen at least 22% of the strip away from the last spot. With reduced motion it stands still. Measured: over 9.6s it moved 43% → 14.5% → 48.1% → 25.7%, one move per hop.

**Checks.** No scroll at the 7 sizes on home, both subject pages and the worst pairs boards. Smoke clean; answer loop 1,800 / 0 mistakes; riddles, pairs, transition and quit checks pass; no console errors. Build 116.

## Phase 100 — the audit's fixes

The owner had two audits run on build 116, one by me and one by an agent briefed as a mobile app designer. The combined list had 35 items. The owner picked 1–21 and 24–29, 31, 33, 34, and dropped 35's decoration; 21 became a confirm sheet shown only when something is at stake, and 10 became real landscape layouts rather than a "turn your phone" card. DESIGN.md took the new rules first: green is correct or the one forward action, amber is "you are here", wrong taps are silent, leaving asks first, word buttons carry an icon, and landscape phones get their own layouts.

**Fit.**
- **Results with four catches:** clipped on phones. It now goes 2×2 under 420px wide, with name tags counted in the fit. Larger caps apply from 700px wide (440 / 340 / 260 / 220), and the mound seam on tablets is gone.
- **Visual × and ÷:** each lot is a dashed group in its own shape, and the icons shrink before anything else moves.
- **Spelling level 25 at 360×640:** "Simple square tiling" (14 slots, 13 tiles) was 222px over. It now fits: the frame goes first to 96px, then the answers together to 0.8 (56px tiles stay at 44px), then the frame to 72px.
- **A bug found while checking that:** the new fit function read `scrollHeight`, which is never less than the screen. Every question therefore looked a reserve's height "over", and every picture was shrunk to the minimum: a Fix it frame on a 1280×800 desktop was 72px. Both fitters now measure the card's bottom edge, and the 34px reserve is gone, because the feedback line already keeps its height while empty. Measured after the fix: that frame is back to 180px, and Visual 6 + 6 icons at 360×640 are back from 22px to 30px.
- **Pairs tiles:** they grow into the free height (5:4 down to 3:2, 62px minimum).
- **Tall phones:** a 1.08 step at 380–439 × 800+, and the Read & Choose frame's 148px step moved from 900 to 780 tall.
- **Tablet home:** the Pokémon is sized from the free height, 482px at 820×1180.
- **Landscape phones (844×390, 780×360, 640×360):**
  - home splits as on a desktop, and a round's meadow strip shrinks to 74px;
  - questions sit side by side, with the picture, tag and ✓ in one cell spanning every row, so the answers' rows can't push the picture down. A first try put the tag in row 1 and Read & Choose overflowed by 58px;
  - Reverse Read & Choose and Who am I? put the word or clues on the left, with square picture tiles on the right. Their art had been about 30px; it is now 121–164px;
  - Alphabet's answers go 2×2, since four in a row split names a letter per line at 640;
  - Battle's arena takes the whole width until the fight, and its result goes beside it. The result was 89px over;
  - the "!" fits the band of grass between the bar and the card;
  - results and catch go side by side, and results is full-bleed. Its scene had been pushed off to the right by the scene's own negative margins.
- **Measured:** no vertical scroll for any question type at its longest, home, catch, results with 1–4 catches, or Battle before and after the fight, at 360×640, 390×844, 390×780, 470×830, 820×1180, 1024×768, 1280×800, 1440×900 and the three landscape sizes. Subject pages scroll in landscape under their pinned ✕, as Settings does.

**Behaviour.**
- **Help light:** the light is cleared when the answer is taken, so a right answer is green alone.
- **Pairs light:** now a green ring on a white tile, so it can't be mistaken for a matched pair. A picked lit tile shows amber.
- **Wrong taps:** they no longer show captions, and DESIGN now states which tiles fade and which stay live.
- **The ✕:** it asks first when something is at stake. Driven:
  - with nothing at stake it leaves at once;
  - with a credit, or a Pokémon in the grass, the sheet opens with Keep playing focused;
  - Keep playing and a tap outside both keep playing, and Stop leaves.
- **Battle:** you tap the Pokémon, and a health bar under each one drops over four blows. Driven: two picks and no "Pick" buttons; health went 100 → 55/79 → 0/50; the verdict and Battle again appeared.
- **Fix it:** the sentence sits on a paper strip with dotted words, which wiggle after 6s. A tap scan found "a" and "is" at 26px wide, so the words have a 44px minimum.
- **Word Pairs at Reading 1:** it borrows the next level's words below eight.
- **Plain Maths and Pattern:** they lose the decorative Pokémon.
- **Speakers:** art in round frames steps aside from the speaker.

**Unclear pictures.** A measured score (drawn area, colour count, edge detail) flagged too many clear pictures to use on its own. A contact sheet of all 55 level 1–3 pictures, judged by eye, picked four instead: Glass, Gravel, Fluff and Moss. They are listed in `data/unclear_pictures.csv` and the sheet's *Unclear Pictures* tab, and they leave levels 1–3 while a pool keeps eight words. Pools before → after:

| Pool | Before | After |
|---|---|---|
| Reading 1 | 4 | 4 |
| Reading 2 | 11 | 10 |
| Reading 3 | 55 | 51 |
| Spelling 1 | 4 | 4 |
| Spelling 2 | 11 | 10 |
| Spelling 3 | 11 | 10 |

**For the grown-up.**
- **Settings:** in plain words, grouped as English and Maths, with every input labelled and the paths and build under Advanced.
- **My progress:** one card format ("Level 3 of 25", a bar, and "4 of the last 5 right first time"), with headings at 4.5:1 or better and 44px rows.
- **The week chart:** per-subject bars, with a ✓ under each day decided by `dayMet`, the streak's own rule. Driven with a mixed week: 3 ticks for 3 met days, a streak of 1, and old-format days drawn grey. The goal label had sat on the goal line and collided with a bar's count, so it moved into a key under the chart.

**Checks.**
- duplicate-function grep empty;
- smoke clean;
- answer loop 1,800 / 0 mistakes;
- riddles, pairs, tile-speaker and quit checks pass;
- the transition check passes, updated to tap Stop on the new sheet;
- the contrast and tap-target scan leaves only the 40px speakers, which reach 44 with their hit ring;
- no console errors.

Build 117.

## Phase 101 — one daily goal; a step that sweeps; a board that ends with the card

**Yes and No icons.** The owner saw the ✓ and ✗ sitting high. The tile was a plain button, so its `gap` did nothing and the icon sat on the text's baseline, above the word's middle. It is a centred flex row now. Measured at 390×844, 1280×800 and 844×390: icon, word and tile centres agree to 0.1px.

**One daily goal, his choice.** The owner wanted the day's goal to be one number, any mix of subjects, shown as its own bar. It is a **GOAL** row above "Your levels", and the play buttons carry only their names. The rule: a day is met when its total reaches the goal (Settings, default 2). The old per-subject rule implied that total, so no day that counted before stops counting. Driven with a mixed week: 4 met days, a 3-day streak, and a day of 1 English + 1 Maths now counts. The week chart stacks English and Maths into one bar, so a bar reaching the goal line is a met day. The results counter is the day's total. Home still fits at every size; the home Pokémon at 360×640 is 149px.

**The earned step sweeps.** The owner found the round bar's step "just pops on": a 0.25s colour fade on a 9px pill. Green now sweeps in from the left over 0.35s, then the step bounces once. Sampled: background 29% at 60ms, 66% at 150ms, full at 250ms, scaled ×1.08/×1.32 at 400ms, settled by 520ms. With reduced motion it turns green with no sweep.

**Word Pairs ends with the card.** The owner saw an empty band under the board, about 85px on a tablet: the feedback line's 34px reserve (×1.35 zoom), its 14px margin and the card padding. A board now keeps no line for the ✓; the "✓ Yes!" arrives as a white pill over the finished board. The space under the board is now just the card padding (20px; 12px on a landscape phone), and the tiles take the reclaimed height.

**Also.** The Pokédex row's small bar is hidden on every landscape phone; at 844×390 it ran into "3 of 147".

**Checks.**
- no scroll at the 7 sizes, 390×780 or the three landscape sizes;
- smoke clean, answer loop 1,800 / 0 mistakes;
- transition, quit and pairs checks pass;
- duplicate-function grep empty, no console errors.

Build 118.

## Phase 102 — a step that blinks, one "✓ Yes!", a chime that climbs

**Blink, not fill.** The owner: the sweep implied progress within a step, but a step is binary. It now blinks on: bright with a glow, off, on again, settled by 0.5s. Sampled at 20/120/200/300/420/560ms: on, off, on, on, settling, settled. No background fill is involved. With reduced motion it simply turns green.

**One "✓ Yes!".** Three styles had grown up:
- "Yes! It's Pikachu!" in Spelling;
- "✓ Yes!" in Sentences, Riddles and Pairs;
- a big green tick in Maths, Reading, Patterns and Alphabet.

Reading Choose often showed nothing. Every mode now calls one `showYes()`, and the pill sits over the card. Two things went with the old line:
- **The empty band under every question.** It existed only to keep room for the line, and it was most of the owner's "poor spacing" in Sentences. A card now ends with its answers plus padding.
- **Maths, Visual, Pattern and Alphabet banks vanishing on a right answer.** That was only to lift the old ✓ into view, and it made a 390×844 maths card jump from 440px to 308px. The bank now stays, with the right number green and the rest greyed.

Fit is unchanged at every size.

**The chime.** The owner wanted a feel-good sound on every right answer.
- **Choosing it:** listened to on a test page of 7 candidates (3 bells, 4 inspired by Japanese station chimes). The owner picked the marimba and asked for it to climb through the round.
- **What it does:**
  - one chime per counted question, on the same moment as the step's blink;
  - questions 1–9 of a 10-question round each play a two-note rise one pentatonic step higher (C5 → G6), and the 10th plays a G6–A6–C7 flourish;
  - other round lengths spread over the same nine steps, so the last question is always the flourish.
- **Logged with a stubbed AudioContext:**
  - a 10-question round climbs nine distinct steps, then the flourish;
  - a counted right answer schedules 6 oscillators (two notes × three partials);
  - a helped question, the switch off, and a wrong tap schedule 0.
- **Real audio:** loads with no console errors.
- **Settings:** "Chime on right answers" (on), saved like the other settings.

**Checks.** No scroll at 360×640, 390×844, 1280×800 or 640×360. Smoke, the 1,800-question answer loop, and the reading, pairs and transition checks pass. Duplicate-function grep is empty. Build 119.

## Phase 103 — a catch that sings

**The ask.** The owner wanted a fanfare when a Pokémon is caught. Mallet fanfares (marimba, vibraphone, glockenspiel) were "not great". The owner asked for something angelic, a "WOOOOAH".

**Choosing it.** Three synthesized choir candidates were rendered to MP3 so they could be heard on a phone; the HTML test page's audio didn't play in the chat viewer. The owner picked **B**: detuned sawtooth voices through "ah" vowel formants (800 / 1150 / 2900 Hz), gliding up a fourth into C major, with a hall-like echo and three bells.

**The legendary version.**
- A first try (L2) lifted to a brighter chord and came back down, and it "felt like a mistake".
- The chosen **grand lift** only rises. The choir goes from C3 to E5, then lifts a whole step to D major at 1s. A5 and D6 join on top, a soft low drum swells under the lift, and four bells cascade.

**In the app.**
- `catchSoundGraph()` is the same design in Web Audio, played from `celebrateCatch()`, so it fires on real catches only, like the confetti.
- The name now waits for the choir: 1.6s on a normal catch and 2.7s on a grand one, instead of 0.35s.
- The **Sounds** switch (was "Chime on right answers") covers both the chime and the choir.

**Measured** by rendering both offline:

| Sound | Length | Peak | RMS |
|---|---|---|---|
| Normal catch | 2.4s | 0.31 | 0.050 |
| Grand catch | 3.6s | 0.37 | 0.043 |
| Answer chime (for comparison) | — | 0.27 | — |

**Driven with a logging AudioContext:**

| Case | Voices | Name spoken at |
|---|---|---|
| Normal catch | 15 | 1.6s |
| Legendary catch | 27 | 2.7s |
| Pokédex open | 0 | 0.35s |
| Sounds off | 0 | 0.35s |

**Checks.** Smoke, the transition check, the answer loop (1,800 / 0) and the pairs check pass. No scroll at 360×640 or 1280×800. Duplicate-function grep empty; no console errors. Build 120.

## Phase 104 — one blink, then the next step

**The ask.** The owner on the bar: the blink was too fast ("almost like a glitch"), it blinked twice, and the next step was already amber, so there was no story.

**Now.**
- The earned step switches on once: bright with a glow for about 0.5s, settled by 0.8s.
- The next step stays white until then, and fades to amber from 0.8s to 1.2s.

**The catch.** A maths question arrives about 0.85s in, and its re-render used to reset the bar mid-story. `updateProgress` now keeps the story classes for 1.3s (`stepStoryAt`).

**Sampled on a real answer:**

| Time | Earned step | Next step |
|---|---|---|
| 100 / 300 / 450ms | glow | white |
| 700ms | green | white |
| 850ms | green | white (next question shown) |
| 1000ms | green | fading to amber |
| 1150ms | green | fading to amber |
| 1300ms | green | amber |

**Checks.** Transition check, smoke and the answer loop pass; duplicate-function grep empty. Build 121.

## Phase 105 — a Writing trail

**The ask.** The owner wanted a trail where Tanner writes letters on the screen, leading to words: brainstorm and mock the screens first.
- **Decided:** capitals first, then lowercase; the shape is checked, with stroke order guided only when tracing; finger on a tablet.
- **The mocks:** first drawn in the app's own look, then approved ("all good, build it!").
- **Changed from the mocks:** a word went from three small pads to one big pad plus progress tiles, because the small pads were too small for a finger on a phone.

**Built.**
- **Data:**
  - `data/writing_levels.csv` (10 levels: trace capitals → start dots only → from memory → small letters → words, with "first letter of a picture" in between);
  - `data/letter_strokes.csv` (all 52 letters as ordered SVG strokes on a 100 grid);
  - sheet tabs *Writing Level* and *Letter Strokes*.
- **App:** a pad with pointer input, a per-stroke tracing check, and a whole-letter point-cloud match for writing from memory. The help path comes back after `Show the answer after` misses (and the question then no longer counts). Words are written letter by letter.
- **Plumbing:** Settings card, home and subject rows, My progress, the quit reset, and landscape rules.

**Tuning the free-writing check.** Measured on 2,080 deliberately messy letters (scale ±20%, slant, rotation, wobble, random stroke order and direction):

| Version | Capitals accepted | Small letters accepted | Wrong letter accepted |
|---|---|---|---|
| Shape only | 96.7% | 91.9% | 0.6–0.9% |
| + where it sits on the lines | 99.0% | 96.7% | 0.52% / 0.64% |

- Shape alone let *a* pass for *o*, *u* for *w*, and *s* for *o*; adding where the letter sits on the lines fixed most of that.
- Random scribbles then passed 3–8% of the time, taps included. An ink-length check (between 0.45× and 2.4× the letter's own length) brought taps and zigzags to 0%, a single line to 0.3–2.7% (as *l* or *I*), and random walks to 3–4%, with letters still accepted as above.
- Hardest letter: messy small *a*, at 13 of 20.

**Driven with real pointer input:**
- exact and wobbly traces accepted;
- a stroke drawn backwards and a scribble rejected, one mistake each, with nothing advancing;
- B from memory in a random stroke order accepted; O written for B rejected;
- three misses bring the path back, and the question stops counting;
- traced and free words go letter by letter;
- the dot on the i works;
- the clear button resets the letter at no cost.

**Fit.**
- Traced capital, traced small letter and free word: no scroll at all 11 sizes.
- The seventh English trail made the English subject page scroll 16–36px at 360×640, 390×780 and 1024×768. Its rows now tighten in two steps (under 860 and under 700 tall), and it fits again.

**Checks.** Smoke (now with Writing questions in English rounds), transition, quit, answer loop (1,800 / 0) and pairs checks pass; duplicate-function grep empty; no console errors. Build 122.

## Phase 106 — start dots and the arrow stay readable

Two reports from tracing, both fixed in build 123:
- **Ink hid the numbers.** In a traced E, the green ink of strokes 1–2 covered the 3 and 4 dots, because the dots were drawn under the ink. Now the path stays under the ink and the dots and arrow sit over it, each dot with a white ring so it reads on green.
- **The arrow looked like it belonged to the next dot.** In I, the arrow for stroke 1 was green, like the waiting dots, and it sat to the left of the stroke, directly under the 2. It is now amber like the current dot. It goes on whichever side of the stroke has no other dot within 18 units along its length, and stays on the left when there's a tie. That moves it right in I, and leaves it in place for E, H and m. T is a tie, because its 2 is equally close on both sides, so the colour alone has to carry it there.

**Checks.** Screenshots of traced E and I, H, T and m; the writing drive (traces, misses, help path, words) gives the same results as build 122; smoke and transition pass; duplicate-function grep empty; no console errors.

## Phase 107 — h, n, m, r, b and p in one stroke, the school way

The owner said h's stroke order "feels wrong". It was two strokes: down the stem, then lift and start halfway up it. Schools teach it as one stroke: down, back up the same line, over and down. b, m, n, p and r were split the same way, and all six are now one stroke each (`letter_strokes.csv` 101 → 94 rows; the sheet tab matches).

- **Arrow at the turn.** `pathTurns` finds a real U-turn, where the path doubles back within a few points. V, W and Z turn sharply but never go back, so they don't count. Each U-turn gets a second amber arrow up the stem. Measured over all 52 letters: b, h, n, p and r get 2 arrows, m gets 3, and every other letter is unchanged.
- **The trace must reach the turn.** At first an n drawn from halfway up the stem, and a p with no tail, still passed, because they covered 75% of the longer path. Now the ink has to come within reach of every turn. Driven with a real pointer, for each of the six letters:
  - one stroke going back up the stem: accepted, 0 mistakes;
  - the stem and then a lift: a miss;
  - backwards: rejected.
- **Free writing waited for the wrong number of strokes.** The quick judge (0.35s) fired once his ink had as many strokes as the letter. With h now one stroke, an h written as stem-then-arch was judged on the stem alone. Measured with a 0.6s pause between strokes: h and n got 2 misses each and no "Yes!". It now waits for the letter's pieces (`letterPieces`: one per stroke, plus one per turn), and all six letters pass written either way. The first version of this made a one-stroke m wait the full 1.1s, which the writing drive caught: the next letter of "mug" was drawn while the pad was still moving on. So a letter is also judged at 0.35s once it has as many strokes as its path has and already matches.
- **Recognizer** (520 messy small letters per run):
  - before the change: 96.7% accepted, 0.64% wrong letters accepted;
  - now, hands written the old two-stroke way: 97.5% and 0.75%;
  - now, hands written in one stroke: 97.3% and 0.55%.
  - The doubled-up stem in the templates needed no special handling.

**Checks.** The writing drive, smoke and transition checks pass; duplicate-function grep empty; no console errors. Build 124.

## Phase 108 — a later dot waits off the stroke being traced

The owner's "h feels wrong" was about the **capital** H. Phase 107 changed the small h by mistake, and the owner kept that change. H's order is the usual one (down, down, across). The problem was its 3: it starts halfway down stroke 1, so a big green 3 sat in the middle of the line he was tracing and read as a place to stop. Now a later dot within 8 units of the current stroke waits until that stroke is done. A dot within 10 units of the stroke's end stays, because that is where the next stroke picks up (E's 4, L's 2, the 2s in M and N, Y's 3). Measured over all 52 letters, this changes A, B, E, F, H, T (stroke 1), K, R and k (stroke 2). Dots keep their positions, so a held-back dot appears where it would have been.

**Checks.** H and E screenshots; the writing drive, the one-stroke drive and smoke pass; duplicate-function grep empty; no console errors. Build 125.

## Phase 109 — pinch-zoom no longer traps the iPad

The owner reported that on the iPad (a Safari tab), a two-finger pinch still zoomed the page, and then it couldn't be zoomed back out. The zoom block from Phases 61–63 relied on Safari's own `gesture*` events for iOS, but a pinch can get past them. Once the page was zoomed, the same handler cancelled every later pinch, **including the one that zooms back out**. So the blocker itself left him stuck.

Now:
- A `touchmove` with two or more fingers is cancelled at normal scale. That is the earliest point a page can stop Safari starting a pinch. Taps, scrolling and the writing pad all use one finger, so they are unaffected.
- If the page is zoomed anyway (`visualViewport.scale` > 1), neither blocker cancels anything, so a pinch out works.
- `unzoomPage` rewrites the viewport tag after the viewport changes size, which makes Safari re-apply `maximum-scale=1`. This is best effort; letting the pinch out through is the guarantee.

**Measured** (Chromium with touch):
- At scale 1, a two-finger touchmove and a gesture event are cancelled; a one-finger touchmove is not.
- With the scale stubbed to 2, nothing is cancelled.
- Tapping English starts a round.

Smoke, writing drive and transition checks pass; duplicate-function grep empty; no console errors. Safari's pinch can't be reproduced here, so the real test is on the iPad. Build 126.

## Phase 110 — the path fades in steps, and help shows on the dots level

The owner wanted Writing to grow into words. The real problem was earlier: Tanner was stuck on the low levels because he struggled once the faint path disappeared, so he never reached the word levels. The code showed two causes.

- **The fades were big jumps.** Capitals went from the full path straight to start dots only. Small letters went from the full path straight to nothing, with no dots step at all.
- **On the dots level, help never appeared.** After 2 misses on a stroke, `writeMiss` marked the letter helped (so it no longer counted), but `drawWriteGuide` only drew the path for `guide === "path"`, so nothing came back on the pad. Struggling there lost the question and gave no help.

Now:
- A new `faint` guide: the same path, much paler, with no dotted centre line, plus the dots and arrows. The ladder is 14 levels: capitals path → path → faint → dots → free; small letters path → faint → dots → free; words path → faint, then first letters and free words as before.
- When help is due on the faint or dots step, the full path comes back lit for that letter, as on free writing. He finishes the letter traced; the question still doesn't count.
- His saved level moves with the new ladder (`migrateWriting`, own `writingLadder` stamp, so the maths reset under `LADDER_VERSION` doesn't re-run). Old level 3 (dots only), where he was stuck, lands on the new faint step. Every other level keeps its place: 4→5, 5→6, 6→9, 7→10, 8→12, 9→13, 10→14. History and trend are kept.

**Staging.** The owner can only try a build once it is live, so builds now go to a staging copy first. `main` is published at `/staging/`, and a new `production` branch is published at the top. One GitHub Action (`pages.yml`) publishes both, each as a full copy. Both sites share the yipses.github.io origin, so staging prefixes every saved key with `staging:` and shows a red STAGING tag. Measured locally with the same layout: staging starts with its own empty save, writing there leaves the real save untouched, and the real site shows no tag. This build is the first to go through staging. CLAUDE.md has the new rule: agreed and given a go, a change ships to staging; production waits for "ship to prod".

**Measured.**
- Old saves at every level 1–10 land as the table says; maths is untouched; a second load changes nothing.
- On the path, faint and dots steps, 2 misses bring the lit full path back; he finishes the letter ("Yes!"); the question doesn't count. A clean trace on the faint step counts.
- Every level of every trail renders (smoke, 3 questions per level); the writing drive passes on traced, faint, dots, free, one-stroke h, the i dot, traced and faint words and a free word; no console errors. Build 127.

## Phase 111 — the home Pokémon becomes his target

On staging, with an empty save, the owner saw the home Pokémon drawn as a see-through outline. The outline was 22% opaque, so a bush and the hill line showed through its legs. It was never seen on the real site because Tanner has catches, and home showed one of those. Instead of just making the outline solid, the owner turned home into a goal.

- **The target.** Home shows a Pokémon from his current generation that he hasn't caught, in full colour, with its name, number and type, under a blue "Find me!" sticker. Tapping it picks another, any rarity, as often as he likes. It is saved (`TARGET_KEY`, prefixed on staging).
- **It always shows up.** The round's first wild encounter is the target. If the grass hasn't rustled by the halfway question, it comes then (`targetMet`, `maybeStartGrassEncounter`). He still earns the catch. A missed target stays; a caught one is replaced.
- **The sticker** went through several mockups with the owner:
  - a chip inside the card was "too far from the Pokémon";
  - a speech bubble didn't fit, because "Pokémon don't speak English";
  - a tilted sticker on the art's top-right corner was too small on a big view, and on staging it "feels ugly" stuck over the art;
  - a flat sticker in the meadow's top-right corner (option A) was tried and not chosen.

  It is now a flat sticker standing on the grass under the Pokémon (option B). The Pokémon is raised by `--lift`, about the sticker's height, in all three layouts: phone, wide and landscape. The sticker scales with the screen (15–30px). Placement is CSS only, so the earlier `placeFindChip` is gone.
- **His catches leave home.** The trophy-shelf code stays for when every generation is caught, and as the base for a catches row later.

**Measured.**
- 2,000 simulated 10-question rounds: the target was the first encounter and appeared by the halfway question in all 2,000.
- After a catch, a new target is picked. A re-render keeps the target; a tap changes it. It survives a reload.
- With everything caught, there is no sticker and the Pokémon is in full colour.
- The sticker stays inside the meadow, under the Pokémon and above the name card, for Primeape, Onix, Gyarados and Voltorb at 390×844, 360×640, 820×1180, 1280×800 and 844×390, with no page scroll (build 129).
- Smoke and the writing drive pass; staging and the real site still keep separate saves; no console errors. Build 128.

## Phase 112 — words written side by side

The owner wanted Tanner to learn to write 3–4 letter words with the letters next to each other, which means learning letter spacing. Until now a word went one letter at a time on the single pad, so he never saw his letters together.

**What was decided, from mockups on an iPad:**
- On a tablet or laptop (600px wide and up), a word goes on **one wide pad**. Phones keep one letter at a time.
- The model gap between letters is 22 units, about two-thirds of a small letter's height. The first mockup used 10, and the owner found it "too tight, almost none".
- Four steps on levels 10, 11, 13 and 14:
  - trace the word;
  - **letter boxes** as a worksheet-style grid of equal boxes, edge to edge; the owner showed a school worksheet, and fitted boxes were tried first;
  - start marks;
  - free.
- **Spacing is shown, never judged:** a soft green box round each letter once the word is right.

**How it works:**
- The pad works in word units, and each letter's slot has an x offset (`wordSlots`).
- Ink is shifted back into the letter's own 100-grid, so `checkTrace` and `checkFree` are unchanged.
- On the start-marks and free steps the whole word is written, then split into letters (`splitWord`) at the widest gaps between a stroke and everything left of it. A dot or crossbar over its own letter has a negative gap, so it is never cut off.
- A whole word that misses twice turns into tracing it.
- On a phone, boxes falls back to dots and marks to free.

**Bugs found while building:**
- The pad overflowed the card on an iPad. The pad's own CSS zoom (1.35) makes 624px draw as 842px. The card width is now divided by the pad's zoom, as the height already was.
- A child writing wider than the model ran off the pad, so the whole-word steps get 25% more pad on the right.

**Measured:**
- Driven with a real pointer at 820×1180:
  - all four steps accept a correct word;
  - a wrong letter in a box is a miss;
  - whole words are accepted at gaps of 8 and 34 units, and "kit" in reverse stroke order with its i dot;
  - help switches to tracing after two misses;
  - ↻ keeps the finished letters.
- Phones fall back as designed.
- Synthetic messy words (24 words × 15 hands × 3 spacing bands, any stroke order within a letter):

| Spacing | Right word accepted | One wrong letter accepted |
|---|---|---|
| tight (4–10) | 90.0% | 0.3% |
| model-ish (15–30) | 89.2% | 0.3% |
| wide (30–45) | 89.7% | 0.6% |

  That matches the single-letter rate (about 97%) over 3–4 letters, so splitting the word costs almost nothing.
- Fit: no scroll at 820×1180, 1180×820, 1024×768, 1280×800, 1440×900 and 600×960. On an iPad that's about 206px a letter for 3 letters and 155px for 4.
- Smoke and the writing drive pass; no console errors. Build 130.

## Phase 113 — the stroke he is on stands out

The owner asked whether a letter with several strokes should highlight only the stroke being traced and fade the rest. Before this, every stroke was the same pale path with a dotted centre line, so only the amber dot and arrow said which stroke was current.

- **The stroke being traced** (`.w-track.now`) is a little darker (`#e8dcc2`) and keeps its dotted centre line.
- **Strokes still to come** (`.later`) drop to 45% with no centre line. Their numbered dots stay, because they show the order.
- **Done strokes** are unchanged: under his green ink.
- **The faint level** gets the same split.
- **On the wide word pad**, each later letter is faded as one group. Faded per stroke, overlapping strokes inside "u" and "g" showed darker seams.
- **The word's left edge** grew from 10 to 18 units, so the first letter's arrow isn't clipped.
- **A trap caught on the way:** `.w-track.now:not(.faint)` outranked `.w-track.lit`, so the green help light would have been lost. The rule now also excludes `.lit`, and the light was checked to still render green.

**Checks.**
- Track classes and computed opacity were checked for I (stroke 1), E (stroke 3), faint E, and "mug" on the wide pad.
- Smoke, the writing drive and the word drive pass.
- The duplicate-function grep is empty, and there are no console errors.

Build 131.

## Phase 114 — printable worksheets

From Derek's spec ("PokeLearning Printable Worksheets Spec"), milestones 1–4: five sheets, the answer key and set codes. The owner's answers changed four things from the spec:
- **Entry:** a **Sheets** button under Battle on home, not behind a gate. The app has no grown-up gate; the spec assumed one.
- **Content:** "written live" means built in the app from patterns and word banks, new on every visit. There is no API. The stories and sentences are CSVs (`data/print_stories.csv`, `data/print_sentences.csv`) and sheet tabs, not lists in `index.html`, keeping the rule that `index.html` holds no copy of any content.
- **Tracing:** names are traced in the Writing trail's school letters, not an outlined font. Capitals are scaled from their own 12–88 grid to the small letters' ascender height, so a name stands on one baseline.
- **Tokens:** `ink-muted` is not a token here; `ink-soft` is used.

Left for a later build: match my child's level, the recent-repeats memory and the picture slots (milestones 5 and 6), and the spec's open question of a reward code.

**What it took to get right.**
- **The first render** had "0 + 20" in the hard rows. Zeros now sit only in the easy rows.
- **It also had stories saying "1 stars" and "1 more times".** Every story number is now 2 or more.
- **Name rows measured as overflowing:** their SVGs had visible overflow, so the measure counted outside the box. They are now clipped; a 3× zoom showed no descender is cut.
- **The key's take-away grid** was 10px too wide at "20 − 13 = 7". It is tighter now.

**Measured.**
- **Rules:** 800 sets (200 codes × 4 mixes of settings, all five sheets) break no rule. Nothing overflows its card (sampled 80 sets rendered). No sheet ever needed its rule relaxed.
- **Codes:** every code rebuilds its set exactly, and switching Taking away off leaves the other four sheets unchanged in all 800.
- **Story length:** the longest story drawn was 81 characters.
- **Print:** a PDF printed through Chrome's print path, with Letter page size, has 6 pages for 5 sheets plus the key, with no blank page. The grayscale pages read fully.
- **Home:** home still fits without scrolling at every size in DESIGN.md. On phones the second quiet button costs the home Pokémon room: 94 → 55px at 360×640 and 274 → 179px at 390×844. On the iPad (820×1180), the size he uses, it stays 472px. Landscape phones are unchanged.
- **Regressions:** smoke, the writing drive and the word drive pass. The duplicate-function grep is empty, and there are no console errors.

Safari's print can only be checked on the owner's iPad.

Build 132.

## Phase 115 — Safari printed a blank page after every sheet

The owner printed build 132 from Safari on a Mac and got 12 pages for 6. Each sheet was cut inside its last row, and the next page held only that sheet's footer.
- **Cause:** the sheets were a full 11 in on `@page { margin:0 }`. Safari keeps room for its own header and footer ("Print headers and footers", on by default), so the last inch spilled over.
- **Fix:** the page margin is now an ordinary 0.5 in. The sheet is the 7.5 × 10 in inside it, with no padding of its own, so its content area is the same size as before and nothing inside moved. In print the sheet is 9.8 in tall, leaving a gap for a browser that takes a little more. A sheet can't break inside itself. On screen, the preview draws the margin as the page's own white border, so it looks as it did.

**Checks.**
- Chrome's print to PDF gives 6 pages, each with its own footer.
- At the 9.8 in height, 800 sets break no rule and nothing overflows.
- **Not reproduced here:** Chrome printed build 132 as 6 pages too, under every smaller-page simulation tried, so it can't stand in for Safari. The fix is reasoned from the owner's screenshot, and only a real Safari print confirms it.

Build 133.

## Phase 116 — sheets print at 88%, so Safari's header and footer fit

Build 133's half-inch margin made things worse in Safari, which was still 12 pages. Safari draws its own header (date, page title) and footer (address, page count) inside our margin and beyond it.
- **Measured from the owner's Safari preview:** the sheet started about 1.2 in down and was cut at about 10.1 in, so about 8.9 in of height was left for a 9.8 in sheet.
- **Cause confirmed:** with "Print headers and footers" unticked, the owner got 6 pages. That box is on by default.
- **Owner's choice:** shrink in print rather than rely on the box being unticked.

**Fix.** In print only, the sheet takes `zoom:.88`, centred. `zoom` scales the whole box, so nothing inside reflows, and the preview is unchanged.

**Checks.**
- In Chrome's PDF, each page's footer ends at 9.13 in from the top, making the sheet about 8.6 in tall. The side margins are equal at 0.95 in. There are 6 pages, each with its own footer.
- 800 sets still break no rule and nothing overflows.
- Safari with the box ticked is for the owner to confirm.

Build 134.

## Phase 117 — three phone fixes from the owner's screenshots

**Home: Battle and Sheets share a row.**
- **Problem:** the full-width Sheets row (build 132) took 56px from the meadow. On a phone in Safari the home Pokémon shrank to nearly nothing; one test size measured 5px.
- **Fix:** Battle and Sheets now sit side by side.
- **Result:** the meadow is back to exactly its pre-Sheets height: 223px at 360×640, 184px at 375×600, 246px at 390×664 and 280px at 430×740. Home still fits without scrolling at every size in DESIGN.md.

**Question card: the picture grows into spare room on phones.**
- **Problem:** `fitQuestionFrame` only ever shrank the picture. A Read & Choose card on a phone stopped halfway down the screen.
- **Fix:** under 600px wide, the picture now also grows into the room below, up to 260px. Writing is excluded, and tablets and landscape phones keep their own sizes.
- **Result:** every question kind was driven at 390×664, 360×640, 375×600, 390×844, 430×740, 820×1180 and 844×390. Nothing scrolls, and phone pictures reach 244–260px where there is room.

**Catch: looking at an evolution no longer ends the catch.**
- **Problem:** tapping a relative turned the catch into the Pokédex's small card. Its only button, Okay, moved to where the finger was (they overlapped by about 50px), and Okay still ran the "carry on with the round" step. So one look at Ivysaur skipped to the next question.
- **Fix:** a relative now opens inside the catch screen, with no glow and a solid grey shape if it isn't caught. Its button is a white "‹ Back" to the Pokémon just caught, which comes back without a second burst. Only "✓ Caught!" moves on.
- **Tested:** catch Bulbasaur, tap Ivysaur, then Back, then Caught!. The round moved on once, at Caught!.
- **Unchanged:** the Pokédex still opens a relative in its own popup, with Okay.

**Checks.** Smoke, the writing drive and the word drive pass. The duplicate-function grep is empty, and there are no console errors.

Build 135.

## Phase 118 — 197 Missing words sentences, all Gen 1 Pokémon

The owner asked why some sentences weren't about Pokémon, and wants many more ready, since the family prints a sheet a day.
- **Why they weren't:** the first 40 were written around the sight words. Only 15 named a Pokémon, two of them not from Gen 1.
- **Now:** there are 197 sentences across 51 answer words, and every one names a Gen 1 Pokémon.
- **Keeping one answer per blank at this size:** the answer words are grouped by the job they do (helpers, actions, describing words, place words, my/your/the/this, we/they/you, is/was/are, numbers, and singles). Each sentence is written so only its own group fits its blank. The script fills `also_fits` with the rest of the group, plus hand-noted words from other groups that would also fit (e.g. "Krabby has ___ claws" also takes "two").
- **Checks:** the script checks every sentence's length and that it names a Gen 1 Pokémon. 800 sets break no rule and nothing overflows. A Missing words page was read by eye.

Build 136.

## Phase 119 — everyday sentences mixed in, 60/40

The owner changed their mind: Missing words should be about 60% Pokémon and 40% everyday. 126 everyday sentences were added ("The soup is so ___.", "Close ___ door."), in the same word groups, next to the 197 Pokémon ones, making 323 in all. A sheet draws from the whole list, so the mix follows the counts (61% Pokémon).
- **New ambiguity caught from a printed page:** "Come ___, Pikachu!" also takes "eat". A blank right after "come" now also lists every action word in `also_fits`, and one after "be" lists every place word ("Do not be here").
- **Checks:** all 323 pass length, and the Pokémon or everyday checks. 800 sets break no rule and nothing overflows.

Build 137.

## Phase 120 — 100 story problems

At a sheet a day, the 20 story templates came round within about 5 days. There are now 100: 50 adding, 50 taking away, 60 with Pokémon and 40 everyday ("Mom buys {a} eggs…"), lasting about 25 days. Every template fits 90 characters with the longest names and two-digit numbers, and reads right with any numbers from 2 to 20. 800 sets break no rule; the longest story drawn was 84 characters.

Build 138.

## Phase 121 — the answer key is gone

The owner doesn't need the answer key, so it was removed: the switch on the Sheets screen, the key page, the key layouts for each sheet, and their styles. A full set is now 5 pages, one per sheet ("Page 5 of 5"). 800 sets still break no rule, and Chrome's print gives 5 pages.

Build 139.

## Phase 122 — Missing words sentences that didn't fit their Pokémon

The owner saw "Cubone is very sad" and found it didn't fit the character and was confusing. The describing-word sentences were re-read against their Pokémon, and four were replaced:
- "Cubone is very ___" became "Eevee misses Ash. It is ___."
- "Psyduck looks so ___" became "Pikachu cries. It is so ___."
- "Lapras is not ___ (cold)" became "Seel lives where it is ___." Lapras is an Ice type.
- "Look at the ___ (green) Oddish!" became "… Bulbasaur!" Oddish is blue.

A first draft, "Jigglypuff is ___ when we nap.", was 33 characters; the length check caught it before shipping. The sheet tab was updated, and 800 sets still pass.

Build 140.

## Phase 123 — four pages, and a teacher's review of the wording

- **Combined maths page.** Adding and Taking away are now one page: 12 of each, in 3 × 4 grids, each half easy to hard. A set is 4 pages (Maths, Story problems, Pokémon names, Missing words). On the Sheets screen it is one switch carrying both halves' choices.
- **Teacher review.** At the owner's request, an independent reviewer, briefed as a grade 1 teacher, read all 323 Missing words sentences and 100 stories. It flagged 47 sentences and 14 stories, and their rewrites were applied:
  - **Wrong about the Pokémon:** "Oddish and Gloom are green".
  - **Vague:** "Is ___ Mew?", "Count to ___", "I am ___ years old".
  - **Two right answers in a box:** "I love ___ mom" also takes "you". Several identical sentences had different answers (e.g. "Pikachu is so ___" for both little and happy).
  - **Colour and feeling blanks with no clue:** "I have a ___ hat" became "A fire truck is ___".
  - **Missing `also_fits` words:** "said" in "Mom ___ make lunch", "not" in "Ditto will ___ like you".
  - **Stories:** two named Pokémon could be the same one; "sees stars" was added up; nobody now eats 20 apples; buried bones and dropped apples no longer count as "left"; plainer words.
- **New `also_fits` rule:** a sentence ending "is ___." or "are ___." also takes a place word.
- **Checks:** 800 sets pass the rules with nothing overflowing, and a set prints as 4 pages. Both sheet tabs are updated.

Build 141.

## Phase 124 — Missing words version 2, no repeats, and harder maths

- **The repeats.** The owner's son was seeing the same sentences again. The list had been said to last 40 days, which was wrong: the picker was random with no memory. Simulated at a sheet a day, the first repeat came on about day 4, and by day 28 half of each sheet was old.
- **Memory.** Printed sentences are now recorded (`plPrintRemember`, key `pokeLearningPrintHistory`), and the picker takes the least recently printed first. In 30 simulated runs the first repeat came on day 37 to 41. Reprinting by code reads the record, since picking again would skip those sentences.
- **Version 2.** 334 new sentences replace the 323 old ones, which stay in the CSV as version 1. Slightly harder: words like *because*, *almost* and *between*, and up to 38 characters (the widest is 632px of 720). His own idea, "XXX makes a joke about YYY", became a small family of joke lines.
- **Teacher review** by a separate agent: 127 rows gained `also_fits` words, mostly ones that do two jobs ("clean" as a verb, "leaves" as "he leaves"), and 14 were rewritten (near-repeats, and Primeape, which isn't red).
- **Maths, a notch harder**, at the owner's request ("grade 1.25"). With a top of 20, each half has 3 easy facts instead of 6, and 9 above ten, five of them always crossing ten.
- **Checks:** 800 sets over four maths settings break no rule, every sentence fits its line, and a set prints as 4 pages.

Build 142.

## Doc roles

- `Overview.md` — what the app does today. No history, no status, no plans.
- `CLAUDE.md` — the working agreement, and where everything lives. Loaded automatically at the start of a session.
- `progress.md` — this file: how it got here, and what's open.
- `LessonTrails.md` — curriculum design rationale.
- `data/README.md` — CSV columns and the editing traps that aren't obvious.

## Tooling note

Real browser testing works in web sessions: Node, Playwright and Chromium are preinstalled. Serve the folder and drive it rather than opening a `file://` URL — which the CSV loading now requires anyway.

```js
// The preinstalled build is older than a fresh `npm i playwright` expects, so
// launch with an explicit path and do NOT run `npx playwright install`.
chromium.launch({ executablePath: '/opt/pw-browsers/chromium-1194/chrome-linux/chrome' })
```

Calling the app's own functions via `page.evaluate()` — `mkReading()`, `renderPokedex()`, then asserting on the DOM — reaches any mode or level directly without playing to it. But check screenshots too, and zoom in: several bugs here passed every structural assertion while being visibly broken, and one — misaligned HUD icons — measured *correct* on every number available and was obvious the moment the row was rendered at 4×.

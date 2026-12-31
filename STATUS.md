# CA PE Civil Surveying CBT — Project Status

Last updated: December 31, 2026 (Conceptual-B addendum Q382-Q416)

## Session: Dec 31, 2026 — Conceptual-B addendum (Q382-Q416)

- **Added 35 questions to source `Conceptual-B`**, ids 90382-90416 (= 90000 +
  the printed question number). Source: "Exam B Conceptual Addendum Q382-Q415"
  (34 questions: measurements and errors, contours, earthwork, control and
  traverse, construction staking definitions, spirals) plus **Q416**, a
  one-line cubic feet to cubic yards conversion that the owner cut from the
  printed addendum to save a page and asked to keep in the simulator only
  (stem written fresh; `orig` says so). Printed numbering stays Q1-Q415.
- Same record format as the Dec 11 import (`qtype` theory; Q416 quick),
  Why text becomes the solution. Topic/cat/chP/chE assigned by hand, not by
  keyword: theory 382,384-386; equip 383; topo 387-388; earth 389-392 and
  416; trav 393-394; gis 395; intro 396-397; constr 398-413; spiral 414-415.
- **Duplicate check against the whole bank (stem similarity >= .72 and choice
  overlap >= .45): none found**, so no `duplicate_of` tags. Nearest misses
  were 387 vs 90134 and 403 vs 90280 (different questions).
- **15 of the 35 have five choices (A-E).** The code only knew A-D
  (`CBT_LETTERS`), so a fifth choice showed as "undefined)" and its answer
  could not be graded. `CBT_LETTERS` now includes 'E'. This also fixes the
  existing five-choice question Chelapati-17 id 20055.
- Landing subtitle: Conceptual Exam B (416); total 2,315 combined (was 2,281,
  which was one more than the questions actually in the file: CPESR-Exam6
  holds 54 of its 55 questions; not touched this session, logged here).
- Validation: JSON parses, 2,315 unique ids, `node --check` passes on the main
  script, headless-browser run: session starts with no page errors, Q384
  (answer E) grades correctly with letters A-E, Q388 and Q416 render and grade.
- Existing progress history is unaffected (no existing ids changed).
- Not done on purpose: attempted/total display next to the progress percent
  (planned for the combined update, see the project's findings log).

## Session: Dec 11, 2026 — Conceptual Exam B import

- **Conceptual-B added** (381 questions, ids 90001–90381 = 90000 + the Word
  file's question number; source tag `Conceptual-B`). Source: owner's Word
  file "PE Surveying Exam B Conceptual with Solutions Q1-381" (conceptual
  questions compiled from CPESR 1-5/Timed/Untimed, PassPE 497, Chelapati
  Test 1, "written for test plan" items, and Q229-381 from "1001 Solved
  Surveying Fundamental Problems", California rules where they differ).
  Correct answer = bold-italic choice in the file; each question has a
  "Why:" explanation (becomes the solution; "Note:" sentences become
  `.user-note`). `qtype` theory (58-62 and 114 = read). 17 figures embedded
  as small base64 PNG/JPEG (`qimg`), each viewed before embedding. Extra
  field `orig` keeps the Word file's per-question source line.
- **156 of the 381 are repeats of questions already in the simulator** (stem
  similarity >= .72 AND choice overlap >= .45) and are tagged
  `duplicate_of` (hidden by default, shown with "Include duplicate
  questions"). 225 are active/new (114 PLSS/boundary law, 28 GPS/datums,
  20 photogrammetry, 16 state plane, ...). Topic/cat for the new ones are
  keyword-assigned from the file's 16 headings — review if any look off.
- **Answer conflicts left untagged (both versions kept, owner to decide):**
  90042 vs Chelapati-17 id 20024 (GPS measures time vs distance); 90080 vs
  20032 (photogrammetric survey vs photo enlargement); 90177 vs 20008 (grid
  north: "both A and B" vs "parallel to central meridian"). Chelapati-17's
  answers were derived (source had no key), so the Word file's checked
  answers may be the better ones. 90003 and 90156 looked like matches but
  are different questions (reworded statements / horizontal vs vertical
  datum), so they are also untagged.
- Source flag: 90059 (transit scale) prints choices A and D identically in
  the source; flagged in-solution.
- Landing subtitle updated to 1,887 questions combined.
- Validation: JSON parses, 1,887 unique ids, 381/381 four choices + valid
  answer, div-balanced solutions, no dangling `duplicate_of`, page loads
  with the new `Conceptual-B (381)` chip (225 active / 381 with dups),
  figure and multi-line-choice questions render correctly.

## Session: Nov 8, 2026 — PassPE 497 + progress tracking

- **PassPE-497 added** (497 questions, ids 50001–50497, source tag `PassPE-497`).
  Source: "500 Surveying CBT Practice Problems and Solutions" (Dr. Shahin A.
  Mansour, PE, passpe.com), scanned PDFs (Problems part 1/2 + Solutions).
  Different handling from the transcribed tracks: each question is a cropped
  image of the original page (`passpe497/qNNN.jpg`, stored as separate files,
  NOT base64 — keeps the HTML at ~42 MB). The worked solution is the
  matching solutions-table page (`passpe497/sNN.jpg`; the next page is added
  when the row may continue). Answer key (all 497) was read row-by-row from
  the solutions table and spot-checked by calculation (Q5, 8, 13, 33, 44,
  262, 295, 371, 374). Topics were auto-tagged from OCR then hand-corrected.
  11 same-source duplicates tagged `duplicate_of` (e.g. 147/471→97).
  Known limitation: a few scanned problem pages carry the owner's handwritten
  working/circled answers (e.g. Q255, 295–298); those show in the question image.
- **CPESR CBT 1–6 zips re-supplied by owner** — confirmed identical to the
  existing CPESR-Exam1–6 tracks; nothing added.
- **BPELSG category filled for all questions** — 330 questions (Exam6–9,
  Timed1, Chelapati-17) had no `cat`; filled from topic (ang split II/III by
  measurement wording).
- **New topic `earth`** (Earthwork, cut/fill & mass diagrams, cat V): 57
  existing area/constr questions with volume/borrow/excavation/mass-diagram
  wording moved there. `meas` folded into `dist`. Topic labels renamed for
  clarity (constr → "Construction staking & layout", pls → "PLSS &
  professional practice", etc.).
- **Progress tracking + drills** (localStorage `cesHistory_v1`,
  `cesFocus_v1`): per-question attempts/last result recorded on submit (exam
  mode) or reveal/quit (study mode); progress panel by BPELSG area and topic;
  "Drill weak areas" (★ focus topics + any topic <70% after ≥5 attempts;
  ~40% previously-missed, rest fresh round-robin), "Retry missed", "Mock exam
  55 Q by BPELSG weights", export/import/reset of history. Default focus set
  per owner: PLSS, Earthwork, Photogrammetry, Topography, Construction staking.
- **Missing question diagrams restored (follow-up, same day)** — owner caught
  6008 (borrow pit) with no figure. Audit of CPESR Exams 3–6 against the
  original screenshots found 64 questions whose diagram/table was missing
  from the question view (Exam 6 had none at all; several had the figure only
  inside the solution). Each was cropped from the original question
  screenshot, viewed before embedding, and set as `qimg`. 3025 and 4025 were
  skipped (data already transcribed in the stem). Exams 1–2 were audited in an
  earlier session; 7–9/Timed1 have no source screenshots on hand — a stem-text
  scan found no further obvious gaps there.
- **Rebuild 2 (Nov 9, 2026)** — PassPE-497 rewrite batch 1: 201 problems
  converted from scanned images to typed stems/choices + step-by-step worked
  solutions (KaTeX, every computation re-run in Python and checked against
  the book key) + "Shortcut / trap" box. Source scripts: build/batches/bNNN.py
  → build/ppsol/NNN.json; figures re-cropped and verified → passpe497/f*.png.
  Done: all Earthwork, Construction staking, PLSS, Photogrammetry, Topography
  (user's weak areas) + Q5–Q31. Remaining ~285 still show the scanned page
  (to be rewritten next, rebuild every ~200). Book errors flagged in-solution
  (e.g. #404 choices don't contain the computed 1″≈1,494 ft; #118 book's
  triangle width). New dups tagged: 148→106, 154→111.
- PassPE-2026-1 Q1–5 and Q13: restored the question line that followed the
  figure/table (was missing from the stem).
- Figure sizing: diagrams now render at natural size (flex-stretch bug made
  small images like the slope stake fill the column); max-height 460 px,
  click to enlarge.
- Review mode after Submit: results page has "Review answers & solutions" and
  "Review wrong / skipped only"; every question shows correct/your answer +
  full solution, answers locked, nav grid colored green/red/gray, "Wrong /
  skipped only" toggle for Back/Next, "Back to results".
- **Rebuild 3 (Nov 9, 2026)** — PassPE-497 rewrite: 407 of 486 unique problems
  now typed with worked solutions (adds Q32–Q367 range: traverse, leveling,
  taping corrections, errors/precision, curves, VCs, areas, DMD). More
  same-source duplicates tagged (149→76, 150→101, 151→108, 155→61, 156→29,
  159→31, 162→43, 163→44, 164→52, 242→12, 268→108, 299→493). Book issues
  flagged in-solution: #139 (computed 2086.43 vs keyed 2086.57), #194 (book
  uses horizontal coefficient for leveling), #209 (book's working ≠ its key),
  #278 (easting digits transposed in choices), #296 (computed 4,492 vs keyed
  4,690). Remaining ~79 still show the scanned page.
- Totals: 1,332 questions (1,321 excluding known duplicates).

---


Read this first, before touching anything. It exists so a new chat session
doesn't have to reconstruct project history from scratch or accidentally
duplicate/undo work another session already did.

---

## Process rules (read before doing anything else)

1. **Only one active working session on this repo at a time.** Multiple
   parallel Claude chats editing and pushing independently is the single
   cause of every major bug this project has hit so far (mis-tagged
   questions, a vanished CSS fix, a duplicate Exam4 build). If you're
   starting a new session, treat any other open chat on this project as
   dead — don't return to it later and push from it.
2. **Pull before you start.** First action in any session: pull
   `zanzibarpirate/zanzi` from GitHub. Never assume an attached or
   remembered copy of `unified_simulator.html` is current — it's a large
   file and easy to accidentally work from a stale copy.
3. **Push before you stop**, even if the work feels incomplete. A session's
   changes sitting unpushed on someone's machine is exactly how the
   divergence problems happened before.
4. **Update this file before you stop**, if anything below changed. Keep it
   short — a few lines is enough for the next session to orient.
5. **Stay scoped to what the owner asked for.** If a pre-existing backlog
   item (e.g. a bug noted in an earlier session) is discovered while doing
   unrelated work, log it in this file rather than pivoting to fix it
   mid-session unless the owner explicitly asks. Silently chasing side
   issues instead of delivering the requested work is a process failure,
   not initiative — see the "KaTeX renderer gap" item below, which was
   flagged but deliberately NOT touched this session for exactly this
   reason.

---

## Current state (as of last push)

**`unified_simulator.html`** — 835 questions total (FS-AM 85, FS-PM 85,
CPESR-Exam1 55, CPESR-Exam2 55, CPESR-Exam3 55, CPESR-Exam4 55,
CPESR-Exam5 55, CPESR-Exam6 55, CPESR-Exam7 55, CPESR-Exam8 55,
CPESR-Exam9 55, Chelapati-17 55, CPESR-Timed1 55, PassPE-2026-1 60). Zero
duplicate ids confirmed across the full set; max id 40060. **CPESR
Exams 1–9, Chelapati-17, and CPESR-Timed1 remain complete; a new source
track (PassPE-2026-1) was added this session — see below. CPESR-Untimed1
is still the next planned workstream (unaffected by this session — see
"Not yet started" and the kickoff prompt at the end of this file).**

- ✅ **PassPE-2026-1: new source track, transcribed from scratch and
  merged** (60/60 questions, new ids 40001–40060). Source: two
  owner-provided PDFs from passpe.com (Dr. Shahin A. Mansour, PE),
  "Challenging Surveying Exam #1" (PassPE 2026 edition) — a clean
  problem-only PDF (machine text layer, used for verbatim stem/choice
  transcription and diagram cropping) and a handwritten worked-solutions
  PDF. This is the project's first source from passpe.com (distinct from
  both the CivilPESurveyingReview.com/CPESR track and the Chelapati book
  track). Chosen `source` tag: `PassPE-2026-1`; id range 40001–40060,
  deliberately a separate block from CPESR (1–30055) and Chelapati
  (20001–20055) so a future PassPE exam could get its own 41001+, etc.
  without colliding — also clear of the CPESR-Untimed1 block already
  reserved at 31001–31055.
  Notable characteristics of this session's work:
  - Stems and choices transcribed verbatim from the clean problem PDF's
    text layer (not OCR'd from images), giving high transcription
    confidence for that part.
  - 12 diagrams cropped from the clean problem PDF's page rasters (slope-
    stake notation tables ×2 variants shared across Q1–5/Q31–32 and
    Q49–50, a triangle-parcel figure, a sewer profile, two contour maps,
    a traverse diagram, a typical roadway section, a parcel diagram, and
    two solid-figure earthwork diagrams) — each viewed and verified before
    embedding per §6. One additional derivation-only sketch (the dimensioned
    cross-section used to work Q1–5/Q31–32) was cropped from the
    **handwritten solutions PDF** (not the clean problem PDF) since the
    source's own solution key relies on it and it isn't repeated on every
    question page — embedded as a solution-only diagram, not duplicated
    into the question diagram, per §6's "never duplicate a question's
    diagram into its solution" rule (this is the reverse case: a solution
    diagram not present on the question page).
  - Genuine data tables (traverse coordinates, stadia readings, level
    notes) transcribed as real `<table>` markup, not images, per §6.
  - Every answer independently verified by calculation before
    transcription. All 60 match the source's own marked/circled choice
    **except** where flagged below.
  - **4 questions had no worked solution in the source PDF — only a
    circled answer choice** (Q34 curve-arc-length, Q57 parcel-course
    length, Q59 solid-figure volume, and implicitly Q60 which *was*
    worked and was used to back-solve Q59). Treated per the established
    Exam4 Q11/Q23 and Chelapati precedent: independently derived,
    verified against the marked answer, and disclosed with a `Flagged
    item:` note in each. Q34's independent derivation (~214.5 ft) doesn't
    land exactly on the source's marked choice (C, 214.92 ft) — this
    discrepancy is disclosed explicitly rather than silently reconciled,
    same treatment as the Exam9 Q2 and Exam7 Q23 precedents.
  - **Q51** or (ditch offset/slope-stake question) is solved in the
    source by trial-and-error/back-substitution against the answer
    choices rather than a forward derivation — that method is reproduced
    faithfully rather than substituted with a cleaner derivation the
    source didn't use.
  - Standard validation suite all passed clean: 60 questions/60 answers,
    div-balance (per-question and after full merge), 105 KaTeX
    expressions, zero render failures (validated with the real `katex`
    npm package), zero `\'` apostrophe-trap hits, zero `\"` arcsecond-trap
    hits, zero `\dfrac` blind-spot hits (manual scan), zero stray Unicode
    whitespace, zero duplicate ids post-merge (835 total, max id 40060).
  - A **new failure mode was caught and fixed this session**: several
    plain-language conceptual answers (e.g. "infrared light has a longer
    wavelength than visible light") were initially wrapped in KaTeX math
    delimiters along with the real formulas, which both mis-renders prose
    as math and, in one case, caused a literal `%` character to be parsed
    as a LaTeX comment. Fixed by introducing a plain-text (non-KaTeX)
    variant of the solution-step span for non-formula conclusion lines —
    worth adding to the formatting standard as a new item to watch for
    (see suggested §3 addition below).
  - **Also caught and fixed**: the `qimg` vs `qhtml` JSON field
    distinction. `qimg` is expected to hold a bare base64 data-URI (the
    render code wraps its own `<img>` tag around it); a full `<img
    class="diagram" ...>` tag string belongs in `qhtml` instead. Several
    "given data" diagrams (the slope-stake tables, stadia/level/
    coordinate tables) were initially placed only inside the *solution*
    HTML, which would have hidden essential problem data from the person
    until after they answered — moved to `qhtml` so they display with the
    question itself, and removed the resulting duplication from the
    solution.
  - Numeric-fingerprint duplicate scan against the (then) 775-question
    baseline found only weak, generic round-number coincidences (100,
    200, 1000, 1910, etc. — the multiplying-constant/typical-station
    values common across many stadia and construction problems), none
    investigated further, consistent with established policy.
  - Built `PassPE2026-1_Compiled_Review.html`, the standalone review file
    for this source, using the same head/CSS structure as
    `Chelapati17_Compiled_Review.html`. Validated: 60/60 questions
    present, div-balanced.
  - Updated the one hardcoded string that needed it: landing subtitle
    (now "FS (170) + CPESR Exam 1, 2, 3, 4, 5, 6, 7, 8 & 9 (495) +
    Chelapati Ch.17 (55) + CPESR Timed 1 (55) + PassPE 2026 Challenging
    Exam 1 (60) — 835 questions combined"). The "not loaded" placeholder
    chip was not touched — unrelated to this source.
- ✅ Exam1–9, Chelapati-17, and CPESR-Timed1: complete, no changes this
  session — see prior versions of this file / git log for full detail.
- ✅ Data-integrity: 775-question baseline (pre-PassPE-2026-1) previously
  verified duplicate-free and gap-free; this session's merge preserved
  that (835 total, zero duplicate ids, all div-balanced, all KaTeX clean).

- ✅ **CPESR-Timed1: new source track, transcribed from scratch and
  merged** (55/55 questions, new ids 30001–30055). Source was an
  owner-provided PDF (`CPESR_TIMED_Test_1.pdf`, 84 pages) capturing the
  live CivilPESurveyingReview.com "Timed Test #1" — stem, choices, full
  worked "ANSWER EXPLANATION" solution, and (for most questions) a
  student/instructor Q&A comment thread, all in the same format as
  Exam1–9. Chosen `source` tag: `CPESR-Timed1`; id range 30001–30055,
  deliberately spaced apart from the CPESR-Exam1–9 range (1001–9055) and
  the Chelapati-17 range (20001–20055) so a same-format "Timed Test #2"
  or "Untimed Test 1/2" could get their own blocks (31001+, 32001+, ...)
  without colliding. **CPESR-Untimed1 is next — see "Not yet started"
  below and the ready-to-paste kickoff prompt at the end of this file.**
  Notable characteristics of this session's work:
  - Standard verbatim-transcription treatment throughout (not
    independently-derived like Chelapati-17) — every solution came
    straight from the source's own "ANSWER EXPLANATION" text.
  - 24 diagrams embedded (mix of question-stem and solution diagrams,
    cropped from the 200-DPI PDF page rasters, each individually viewed
    before embedding per §6 of the formatting standard); optimized to
    1-bit B&W PNGs for line art, small adaptive-palette PNGs kept in color
    for two diagrams where color was load-bearing (Q13's NGVD29→NAVD88
    datum-shift map, Q18's GIS raster/vector illustration).
  - 5 real HTML `<table>` transcriptions for source data tables (Q14
    road-centerline field notes with a stacked side-shot NOTES row, Q24
    Roundhill Road profile-leveling notes — **same dataset already in the
    bank at Exam3 id 3038/Exam5 id 5020**, Q31 OG/FG elevation table, Q37
    differential-leveling BS/FS notes, Q39's project-parameter table, Q40
    BS/FS points table, Q54 elevation/area contour table).
  - Roughly two dozen Q&A threads transcribed verbatim, ranging from
    single comments to a 6-sub-thread/14-comment discussion on Q15
    (roadway cross-slope ambiguity) — largest thread encountered in the
    project to date. Several threads had no visible author/timestamp
    metadata in the source; per the established Exam9 Q33 precedent, these
    got a blank `qa-author` for the student comment and generic
    `"Instructor"` for the reply rather than a fabricated name.
  - **20 cross-exam fingerprint matches found (tightened filter: ≥2
    numeric tokens in the stem AND ≥90% stem-word overlap, to cut down
    false positives from generic short stems), none excluded** — per
    established policy, cross-exam question reuse is expected and normal
    for this course. Two matches are worth flagging specifically:
    - Q14 and Q24 both reuse the "Roundhill Road" profile-leveling
      dataset already seen at Exam3 id 3038/Exam5 id 5020 — same table,
      different specific question asked each time (a recurring dataset
      across this course's question bank, now confirmed in a fourth
      place).
    - Q24 is a near-exact duplicate of Exam3 id 3038 (identical stem,
      identical table, choices reordered) — logged, not excluded,
      consistent with cross-exam policy.
    - Other matches (Q7↔8053, Q8↔3010, Q9↔3054, Q40↔3013, etc.) are
      exact-stem reuses with reordered choices, same treatment.
  - Standard validation suite all passed clean: 55 questions/55 answers,
    div-balance (per-batch and after full merge), 208 KaTeX expressions
    across the full standalone review file, zero render failures, zero
    `\'` apostrophe-trap hits, zero `\"` arcsecond-trap hits (checked
    carefully given heavy DMS/bearing notation in Q22/Q30/Q34/Q36/Q52),
    zero duplicate ids post-merge (775 total, max id 30055).
  - `\dfrac` blind-spot manual scan (per §3 of the formatting standard)
    caught **6 unit-label violations across the batch** that the
    automated KaTeX render check did not catch (bare `ft`/`cy`/`m³`/
    `hectare`/`Photo Scale` text inside `\dfrac{}` instead of wrapped in
    `\text{}`) — all fixed: Q4 (`1cy/27ft³`), Q6 (`30ft/1176ft`), Q13
    (`1ft/304mm`), Q25 (`ft²/acre`), Q31 (`ft/ft` ratio), Q39
    (`Photo Scale` label), Q47 (`1cy/27ft³`), Q54 (`m³`/`ft³`/`hectare`
    conversion factors). This confirms the blind-spot is a recurring
    pattern specifically around compound unit-conversion fractions and is
    worth extra attention in future batches, not a one-off.
  - Built `CPESR-Timed1_Compiled_Review.html`, the standalone review file
    for this source (same role as the `ExamN_Compiled_Review.html` files),
    using the exact head/CSS/KaTeX-script block copied from
    `Exam5_Compiled_Review.html` (a known-good file — confirmed to include
    both `katex.min.js` and the `auto-render` script, not just the CSS).
    Validated: 55/55 questions present, div-balanced, KaTeX renderer
    (CSS + JS + auto-render) all present.
  - Updated the one hardcoded string that needed it: landing subtitle
    (now "FS (170) + CPESR Exam 1, 2, 3, 4, 5, 6, 7, 8 & 9 (495) +
    Chelapati Ch.17 (55) + CPESR Timed 1 (55) — 775 questions combined").
    The "not loaded" placeholder chip was not touched this session — it
    still refers to a different, unrelated planned source.
- ✅ Exam9, Exam8, Exam7, Chelapati-17, and earlier exams: complete, no
  changes this session — see prior versions of this file / git log for
  full detail on those sessions if needed.
- ✅ Data-integrity: 720-question baseline (pre-Timed1) previously verified
  duplicate-free and gap-free; Timed1's merge preserved that (775 total,
  zero duplicate ids, all div-balanced, all KaTeX clean).

**Not yet started:**
- **CPESR-Untimed1 is still the next workstream** (unaffected by this
  session). Owner-provided source: `CPESR_UNTIMED_Test_1.pdf` (73 pages,
  same CivilPESurveyingReview.com format as Timed1 — full worked
  solutions + Q&A threads). Planned id block: 31001–31055 (leaving
  30001–30055 for Timed1 and 40001–40060 for PassPE-2026-1, both already
  taken — matching the spacing convention). A ready-to-paste kickoff
  prompt for this session is included at the end of this file (baseline
  numbers in it have been updated to reflect PassPE-2026-1's merge).
- **KaTeX JS-renderer gap — flagged, NOT fixed this session (see process
  rule 5 above).** While building the Timed1 standalone review file, it
  was noticed that `Exam6_Compiled_Review.html`, `Exam7_Compiled_Review.html`,
  and `Chelapati17_Compiled_Review.html` link `katex.min.css` but appear to
  be missing the `katex.min.js` and `auto-render.min.js` script tags —
  equations would display as raw LaTeX instead of rendering in those three
  standalone files. `Exam6_Compiled_Review.html` additionally appeared to
  be missing its `</head>`/`<body>` tags entirely, which is a bigger
  structural issue than the other two. **This was not touched or fixed —
  it needs its own dedicated session/task, explicitly scoped by the owner,
  rather than being folded into exam-transcription work.** Confirm still
  reproducible before fixing, since this note is based on a single grep
  pass, not a full audit.
- **No further CPESR-ExamN source material is known to exist** beyond
  Exam1–9. If the owner provides additional exams, treat it as a new
  track and confirm scope/numbering with them before starting.
- **Chelapati Volume IX likely has other chapter-based practice exams**
  beyond Chapter 17 — if the owner supplies another chapter, treat it as
  its own new source (e.g. `Chelapati-<N>`) with its own id block
  (21001+, 22001+, ...), don't assume it continues Chelapati-17's range.
- Chelapati-17 Q28/30/44/49/50 reconstructed diagrams are placeholders
  standing in for a source that was genuinely blank in the original 2001
  printing — if the owner ever obtains a different printing/edition of
  the book with the figures intact, replace these five with the real
  content and drop the `.recon-note` flags.
- Systematic per-exam audit (line structure, comment format, broader
  topic-tag check beyond `vc`) — same treatment Exam1–3 already got —
  is still outstanding for **Exam4 through Exam9**. This is a long-running
  quality-assurance backlog item, not new this session.
- **Watch for the `\'` and `\"` KaTeX traps**: always use plain `'` and
  `"` characters for minute/second marks in formulas, never `\'`/`\"`
  (LaTeX accent commands that mostly "succeed" with wrong visual output
  rather than throwing an error).
- **Watch for the `\dfrac` unit-label blind spot**: bare unit/label text
  inside `\dfrac{}{}` (not wrapped in `\text{}`) passes automated KaTeX
  validation but renders wrong. This hit 6 times in the Timed1 batch alone
  (see above) — always do the manual eyeball scan per §3 of the
  formatting standard, don't rely on the automated render check alone.
- **Cross-exam duplicate policy** (confirmed across multiple sessions):
  cross-exam question reuse is normal and expected in this course's
  mock-exam bank. Only genuine *same-exam* duplicates should ever get a
  `duplicate_of` tag; cross-exam fingerprint matches are logged for
  awareness only and left untagged/included.
- Open owner-facing items, not yet resolved (carried forward from earlier
  sessions, unrelated to Timed1):
  1. No real source for Exam7 Q43 or Exam8 Q23 was ever located — the
     substitutes (Exam1 id 1001 for Q43; FS-AM id 33 for Q23) are
     placeholders, not fixes.
  2. Exam9 Q2's ∠B stem/solution discrepancy (53" vs 55") — worth a quick
     owner confirmation the established resolution was the right call.
  3. `CBT_Formatting_Standard.md` §10's file list and status notes are
     stale (references Exam1–4 only) — worth a cleanup pass.
  4. Chelapati-17 Q28/30/44/49/50 reconstructed diagrams — worth a quick
     owner confirmation the reconstructed figures/assumed data are an
     acceptable stand-in.
  5. Chelapati-17 Q39 and Q13 — field-practice-convention questions with
     no way to verify by calculation, flagged as lower-confidence.
  6. PassPE-2026-1 Q34 (curve arc length) — the source shows no worked
     steps, only a circled answer (C, 214.92 ft); an independent
     derivation lands closer to ~214.5 ft. The source's marked answer was
     used, with the discrepancy disclosed in the question's `Flagged
     item:` note — worth owner review if they have access to the
     official solution method.
  7. PassPE-2026-1 Q57 and Q59 — also had circled-only answers with no
     worked steps; independently derived and verified to land on the
     marked choice, flagged the same way as item 6.

---

## Files in this repo relevant to the simulator

- `unified_simulator.html` — the live combined simulator (large; mostly
  base64 image data, don't put this in Project Knowledge — attach directly
  to a chat or have Claude pull it from GitHub instead)
- `Exam1_Compiled_Review.html` through `Exam9_Compiled_Review.html` —
  standalone formatted review docs per exam, source of truth for their
  respective exam's content in the simulator
- `Chelapati17_Compiled_Review.html` — standalone formatted review doc for
  the Chelapati-17 source (55/55 questions)
- `CPESR-Timed1_Compiled_Review.html` — standalone formatted review doc
  for CPESR-Timed1 (55/55 questions), same role as the ExamN review docs
  above. Confirmed to include the full KaTeX renderer (CSS + JS +
  auto-render script).
- `PassPE2026-1_Compiled_Review.html` — **new this session** — standalone
  formatted review doc for PassPE-2026-1 (60/60 questions), same role as
  the other review docs. Built with the known-good KaTeX head (CSS + JS +
  auto-render script + init call, copied from `Exam5_Compiled_Review.html`
  after confirming `Chelapati17_Compiled_Review.html` — the file this
  file's CSS block was otherwise based on — is one of the files missing
  the JS renderer per the still-open "KaTeX JS-renderer gap" item below;
  that gap was NOT fixed in the older files this session, only avoided in
  the new one).
- All raw CPESR-ExamN source material (Exams 1–9) has been consumed.
  `CPESR_UNTIMED_Test_1.pdf` is the next unprocessed raw source, supplied
  by the owner outside the repo (see kickoff prompt below for path).

## Where the formatting rules live

See the separate formatting-standard doc (in Project Knowledge) for the
detailed rules: line-by-line solution structure, KaTeX/`\dfrac`
conventions, CSS sizing values, comment format (`.user-note` vs
`.qa-thread`), diagram-handling rules, and the checklist for adding new
questions. This file is status/history; that one is the rulebook.

---

## Ready-to-paste kickoff prompt for the next session (CPESR-Untimed1)

Copy everything below into a **fresh chat session** (not this one) along
with the project's Project Knowledge (this file + `CBT_Formatting_Standard.md`)
attached, plus the `CPESR_UNTIMED_Test_1.pdf` source file.

```
Continue the CA PE Civil Surveying CBT simulator project. Read
STATUS.md and CBT_Formatting_Standard.md first — STATUS.md is
authoritative over anything you remember from before.

This session's task: transcribe CPESR-Untimed1 from the attached
CPESR_UNTIMED_Test_1.pdf (73 pages) into the simulator, following the
exact same workflow used for CPESR-Timed1 (see STATUS.md's Timed1
section for the reference case, including the \dfrac unit-label
blind-spot pattern to watch for, and the PassPE-2026-1 section for two
more recently-caught gotchas: keep plain-language conceptual answers out
of \( \) KaTeX delimiters, and remember qimg wants a bare data-URI while
a full <img> tag belongs in qhtml).

Scope for this session:
1. Pull zanzibarpirate/zanzi fresh from GitHub first.
2. Confirm baseline: unified_simulator.html should have 835 questions,
   zero duplicate ids, max id 40060.
3. Transcribe all 55 questions from CPESR_UNTIMED_Test_1.pdf verbatim
   (stems, solutions, diagrams, and any Q&A threads), using id block
   31001–31055 and source tag "CPESR-Untimed1".
4. Work in batches of ~10 questions: transcribe, validate (KaTeX render
   check + manual \dfrac blind-spot eyeball scan + \\'/\\" trap scan +
   div-balance), checkpoint, then continue.
5. Run the numeric-fingerprint duplicate scan against the (by then)
   835-question baseline once all 55 are built; log cross-exam matches,
   don't exclude them, per established policy.
6. Merge into unified_simulator.html, update the landing-page subtitle
   (the only hardcoded string that needs it), and re-validate the merged
   file (890 questions expected, zero duplicate ids).
7. Build CPESR-Untimed1_Compiled_Review.html as a standalone review file,
   copying the head/CSS/KaTeX-script block from a known-good file (e.g.
   Exam5_Compiled_Review.html or the new CPESR-Timed1_Compiled_Review.html)
   — confirm it includes katex.min.js AND auto-render.min.js, not just
   the CSS.
8. Update STATUS.md with this session's results, following the same
   level of detail as the Timed1 entry.
9. Do NOT touch the KaTeX-renderer-gap issue noted in STATUS.md for
   Exam6/Exam7/Chelapati17 — that's an explicitly separate, not-yet
   scoped task. Stay focused on Untimed1 only unless I ask otherwise.
10. Push to GitHub before stopping (I'll provide a fresh token when
    you're ready to push), and confirm the push via a fresh clone.

Work through this systematically and check in with the compiled
CPESR-Untimed1_Compiled_Review.html and the updated unified_simulator.html
as the two deliverables at the end.
```

## Dec 13, 2026 — Exam A, full Exam B, Practice Bank, tags, study calendar
- unified_simulator.html now 2,281 questions: + Exam A (367, ids 91001-91367), + Practice-Bank (27, ids 92001-92027; book's 5 options cut to 4, dropped option named in a "Flagged item" note on each solution).
- Images for both live in examA/ (1,108 PNGs, 21 MB). Upload examA/ next to unified_simulator.html. Practice-Bank images are examA/pb_*.png.
- Every question has chE (EET chapter) and chP (PassPE chapter). Exam A has aclass (Class Index), Conceptual-B has bclass. Filters: EET chapter chips, PassPE chapter chips, class text box.
- Single-source sessions show every question, repeats included (fix for Conceptual-B 156 hidden repeats).
- Study calendar (Dec 13 - Feb 25, 75 days): Sun mocks 2:40/question, Mon-Thu 28 timed (150 s soft timer), Fri/Sat repair (untimed, hints), Feb 21-24 review. Plan store cesPlan_v1, completions cesPlanDone_v1.
- Weekly plan file import (one button, replaces days by date, archives replaced undone days). Format: {"plan_id":"...","days":[{"date":"YYYY-MM-DD","type":"weekday|repair|mock|review","title":"...","ids":[...],"mode":"exam|study","pace":150}]}
- Miss reasons asked only at end of exam in review: radio buttons + free-text note. Weekly report (copy / download JSON) covers 14 days plus full history.
- Hint ladder (3 levels) in Study mode. Exam A answer key fix: sentinel bug found and fixed; all 184 Q1-184 answers match the CPESR originals.
- Known: Word colour coding lost (kept only inside images); Q185+ equations are images; Exam A page references not yet shown; area mapping of curves/earthwork (V in simulator vs III/IV in Crosswalk) pending decision. EXAM_DATE = 2027-02-25.

## Dec 13, 2026 (evening)
- Guessed/lucky mark on correct answers (results table + review panel); counted as not known in assessment, weekly report, plan chips. Plan file may carry optional `guessed_ids`.
- Watermark (c CivilPESurveyingReview.com) whited out: 144 embedded figures + 17 examA PNGs. Re-scan clean.
- Q6034/Q6039: compound-curve sketch added to question figure. Q6023 key verified (62.1 deg). Q6040 needs original Exam 6 PDF; Q6055 question figure unrecoverable.
- Area remap (Crosswalk): hc, vc -> III; earthwork -> IV. Construction stays V. Plan rebuilt so weekdays are 8/4/8/2/6 under the new areas. Past history keeps working (areas are looked up from the question).
- Q6039 removed (duplicate of 6034). Q6040: source question has no extra wording; worked note added to its solution (PT = 20+01.08, key C verified).
- Weekly report: by question type, avg seconds, likely guesses (per area/type/chapter).

## Dec 14, 2026
- Reference sheets v1 (Surveying_Exam_Reference_Sheets_v1.docx, 22 pages, native Word equations): 19 one-page sheets by problem type (HC-1, HC-2, HC-4, HC-6, HC-10, HC-15, CS-1, CS-3, CS-5, PH-1, PH-4, PH-3, MS-1, MS-2, MS-3, EW-1, EW-2, EW-4, EW-5), index with page numbers, gap-log page. Not yet covered: vertical curves, leveling, traverse/area, PLSS, datums/GPS, stadia, concept questions.
- Reference rating in review (every question, right or wrong): Didn't use / Found and helped / Found but unclear or slow / Looked, not there / No sheet for this type, plus a page-used box. Stored in QA store (ref, refpg, refver) and the log (rf).
- Weekly report: REFERENCE SHEETS section (counts, gaps by problem class, EET chapter and PassPE chapter, gap question list, wrong-without-using count). JSON key: reference.

# Study Hub: rebuild spec (paste into a new chat)

**Fastest way to use this:** attach one of the v3 HTML files along with this spec, then say "Use this engine; replace only the COURSE DATA block with course X." The engine is already inside the file. Use the spec below to rebuild it from scratch or to check that nothing is missing.

## What it is
This is one self-contained HTML file per course (BIOL 1103, BIOL 1203). It has no server and no installs, and progress is saved in the browser's localStorage under `COURSE.key + name` (for example `biol1203hist`). Both courses share an identical layout and identical features. Only the COURSE DATA block differs.

## Look
- Dark "study desk at night" theme: near-black background (#0a0b0d), charcoal cards (#15171b), and a warm orange accent (#e07a4f). Fonts are Red Hat Display for headings and Red Hat Text for body text.
- Header: "<CODE> Study Hub" with a one-line blurb, plus a single pill-shaped nav bar (Home, Dashboard, Review mistakes, Study next, Cram sheet, Settings) that scrolls sideways on phones.
- Home, top to bottom: "Pick up where you left off" (paused sessions), 3 compact stat cards (missed questions waiting, weakest weeks, attempts and dashboard), search plus "What should I study next?", then the modes in 3 labelled groups:
  - **Practice:** Full quiz · Quick-fire 5 min · Long answer · Mock exam
  - **Lab:** Lab practical · Lab mock final · Lab flashcards · Calculation trainer
  - **Review:** Written exam flashcards · Compare cards
  - The mode buttons show an icon and name only. The selected mode's description appears in one hint box below the settings.
- The home screen shows only the settings the chosen mode uses: Difficulty (Easy/Medium/Hard, Full quiz only), Weeks chips (Select all / My weakest weeks), Length, and a collapsed **More options** box (bring back missed questions, confidence check, explain-it-back, include 4x/10x/40x questions, timed stations). After those come Start and Teach me.
- Quiz card: progress line and tags, a **← Back / Forward →** row, the step tracker for multi-step stations ("Station 3 of 30: connected parts", with chips "**Step 1** · Identify → **Step 2** · Explain" in done, current or upcoming states), the progress bar, the question, the figure, and the answers. Feedback appears in one tinted panel (result, explanation, memory trick, Why? · Source with the slide image, Compare card, Teach me the process). A bottom row holds small Quit, Pause, ⚑ Flag and Skip buttons on the left and the main Next button on the right.
- Label-the-diagram: the original labels are masked and each mask shows **only its number**. After answering, the correct box turns green and the wrong pick turns red, and the name appears as a small tag outside the box (flipped left, right or up near the edges so it never gets cut off).

## Features (all must exist)
- **Full quiz:** mixes MC, true/false, fill-in, typed, ordering, label and picture questions by difficulty and week. Avoids repeats (questions you've seen less often come first), and missed questions come back. Optional confidence check ("I'm sure" / "guessing"): lucky guesses come back and confident mistakes are listed first. Optional explain-it-back after a miss. Follow-up question after a miss. Memory tricks. A source slide for every question. Results show the score, stats by difficulty and type, mistake types, a per-week study plan (Study again <60%, Review 60–79%, Strong 80%+), missed questions, "your own words", Retry missed, Study weak weeks, and Copy summary for Claude.
- **Lab practical:** stations built from label diagrams (pig or other), microscope and picture stations, procedure-order and calculation questions. Multi-step stations (`MICRO.fu` as an array, plus `PIGFU` follow-ups). Optional 60 s station timer.
- **Lab mock final:** 30 timed stations in the `COURSE.labFinal` mix, no feedback until the end.
- **Calculation trainer:** step-by-step problems from `GEN`, with new numbers each time, a hint on a wrong step and the full working after a second try.
- **Quick-fire 5 min:** only your shakiest questions, auto-advance.
- **Flashcards (Lab / Written):** flip cards, rated Not yet / Almost / Got it (keys: space, 1, 2, 3). Not-yet cards come back. Optional image on the front.
- **Compare cards:** tables of commonly confused pairs, with "Quiz me" blur-to-reveal.
- **Long answer:** typed answers marked by key points (with loose stem matching for objectives), self-mark, and "Teach me" step by step.
- **Mock exam:** a one-page exam with 40 MC questions in Part A and 50 marks of typed questions in Part B (90 marks). 2:30 timer, pause, "Unanswered only" filter, a numbered **jump bar**, auto-saved draft and resume. Part B is self-marked, with "Copy Part B for Claude to mark".
- **Back / Forward:** in feedback modes, Back opens earlier answered questions read-only (your answer, the correct one and the explanation), and Forward returns to the live question. In no-feedback runs (Lab mock final), Back reopens an earlier station so you can change the answer, and Forward re-saves it. The station timer doesn't restart on revisited stations.
- **Pause** any quiz or flashcard session and resume it from Home. **Quit** saves the answers so far as a partial attempt.
- **Dashboard:** combined stats, an all-weeks table, score charts per mode, weak weeks, topics and mistake types (with mode tabs), history by mode, and reset (type RESET to confirm). It keeps up to 1000 attempts.
- **Review mistakes:** every wrong or flagged item by mode, with teach-me, "Got it", and retry.
- **Study next:** picks your weakest topic (or searches a topic) and shows a must-know list, the compare card, the slide, a 2-question mini-check, and "Now quiz me on this". It also has a formula cheat sheet.
- **Weekly cram sheet:** one page per week with weak topics first, printable and copyable.
- **Settings:** mini-check, 4x/10x/40x questions, confidence check, auto-flag guesses, animations, mascot, station timer length, and text size.
- Small mascot and confetti on a new best score (both can be switched off). Respects reduced motion.

## File structure
1. `<style>`
2. HTML: header, `#setup` (home), `#quiz`, `#calc`, `#cards`, `#flash`, `#dashp`, `#histp`, `#exam`, `#mres`, `#res`, `#setp`, `#revp`, `#studyp`, `#cramp`
3. `<script>` builder helpers: `MC, TFQ, FILL, TY, OR, FU`, plus the `TYPES` and `MT` maps
4. `<script>` **COURSE DATA** (format below)
5. `<script>{ engine }</script>`, which reads only the COURSE DATA globals

Images are embedded as WebP data URIs (convert them with `webp.py`).

## COURSE DATA format
```js
const COURSE={code:'BIOL 1103',title:'Human Anatomy and Physiology I',key:'biol1103',
  blurb:'One line under the title',
  mockSrcA:'A&P 1 Mock Final Exam, answer key', mockSrcB:'A&P 1 Mock Final Exam, marking guide',
  labFinal:[['pig',10],['micro',6],['diag',2],['proc',3],['calc',3]]}; // lab mock final mix (30 stations); missing kinds back-fill
const W=['Week 1: Topic', ...];        // weeks, 0-based index everywhere EXCEPT helper first args (1-based)
```
**Questions** (helper `w` is 1-based; `d` is 'e'/'m'/'h'; `src` is `[week,slide]` → SLIDES['w-slide'], or a string):
- `MC(w,d,topic,q,[correct,...wrong],expl,src,mt)`
- `TFQ(w,d,topic,q,true|false,expl,src,mt)`
- `FILL(w,d,topic,q,[accepted,...],expl,src,mt)`
- `TY(w,d,topic,q,[[alt,alt],...keys],need,model,src,mt)`
- `OR(w,d,topic,q,[items in correct order],expl,src,mt)`
- `mt`: swap, tf, calc, order, class, func, id (see the MT map)
- `OLDQ=[...]` lecture questions. `LABQ=[...]` lab questions. A `src` string that starts with 'Lab' or 'Pig Manual' marks it as lab material, used by stations and lab flashcards.
- `OLDFU=[FU('exact parent question text', MC(...)), ...]` adds a follow-up question after a miss.
- `LONGA=[{w:0based,d,topic,q,keys,need,e,src,mt,t:'typed'}]`
- `OBJLA=[{w:0based,q,keys,need,marks,e}]` learning-objective long answers (loose stem matching)
- `MOCKA=[[w0,q,[correct,...],e]]` mock Part A. `MOCKB=[[n,part,w0,topic,q,marks,need,keys,model]]` mock Part B. If these are empty, the mock exam is built from the bank.

**Images** are data-URI maps: `IMG{key:'data:image/webp;base64,...'}`, `LABIMG{key:...}`, `SLIDES{'w-slide':...}`.

**Label diagrams**: `LABELS{key:{ph:true,W,H,w:week1based,title,cap,src,img:'IMGkey'(optional, defaults to key),labels:[[name,[x,y,w,h]],...]}}`. A name of `''` is a mask only. A key starting with `pig` counts as a 'pig' station, and any other key as 'diag'.
`PIGFU{'diagKey:Label name':[MC(...),...]}` adds follow-up steps to that label station.

**Picture stations**: `MICRO=[{k:LABIMGkey,w:1based,d,topic,q,o:[correct,...],e,src,fu:STEP | [STEP,...]}]`
- STEP is one of: MC `{q,o:[correct,...],e,src}`, fill `{q,a:[accepted],e,src}`, or typed `{q,keys,need,e,src}`
- When `fu` is an array, the station is multi-step, shown as "Step 1 · Identify → Step 2 · …"

**Flashcards**: `FCARDS=[[w0,front,back,'L'|'',imageKey?]]`. 'L' puts the card in the Lab deck. The image key is looked up in LABIMG, then IMG, and shown on the front.

**Compare cards**: `CMP=[{t,w:1based,src,topics:[...],cols:[...],rows:[[label,...cells]]}]`. **Mnemonics**: `MNEM={topic:'trick'}`.

**Calculation trainer**: `CALCTYPES=[[key,'Label'],...]`, `GEN={key(){return{q,src,steps:[{l,v,h,w,rel?,sel?}]}}}`, `FORMULAS=[[what,formula,example]]`. If CALCTYPES is empty, the mode shows "No calculations for this course yet."

`MAGRE` is a regex for basic 4x/10x/40x questions, which are hidden by default (use `/$^/` for none).
`D=[]`, `PIC=[]` are legacy and stay empty.

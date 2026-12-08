# OPEN ITEMS — Synchronoptic Lanes

Companion to `DESIGN_Synchronoptic_Lanes.md` and `RESEARCH_Synchronoptic_Lanes_Sourcing.md`.
Everything here is **unresolved or needs tightening before publication**. Items are struck
out, with what settled them, rather than deleted — a resolved question is worth as much as an
open one when the next person asks why a date on the chart is the date it is.

Last reviewed 2026-12-04.

---

## PUBLISHED — 2026-12-04, THE VIALOU CITATION AND THE MEASURED DISTANCES

**Founder-ruled**, twice in one day: the first ruling ordered a figure removed, the
removal was held because the evidence did not support it, and the second ruling cited
the paper instead and ordered publication. Live at
https://shawngreene1981-cmyk.github.io/the-long-walk/

| | |
|---|---|
| merge commit | **`404aff9`** — `--no-ff`, parents `da52e5f` and `10913d0` |
| rollback point | **`da52e5f`**, the tip of `main` before this merge |
| published `index.html` | sha256 `f4ba7d30fd466d35…`, 1,514,188 bytes |
| hash check | committed blob and live page **identical**, **75 seconds** after the push |
| checks at the gate | **26 arithmetic suites and 18 browser suites**, nothing red |
| live checks | **11 named checks on the four anchors**, plus `check_live_batch.py`'s five |

**What went live.** sa19 cites Vialou *et al.* 2017 (doi:10.15184/aqy.2017.101), the
82nd citation: its lithic counts and its whole lab-code series now name the paper that
publishes them, which Pansani does not restate. The three Nefud distances are measured
figures, each sentence saying which distance it is. h06 carries its DOI. The
`demographic` tier draws a filled hexagon instead of colliding with `solid`.

**THE NEW LIVE CHECK, AND WHY IT IS NOT THE HASH AGAIN.**
`geowork/americas/shot_anchors.py --live` opens sa19, h01, h06 and h07 by their `?a=`
deep links on the published site and reads the text the browser laid out. Byte-identity
proves the HTML is the same; it does not prove the popup opens.

**A defect that only a picture could show, and it is a check now.** The first frames
came back 708 css px tall, cutting sa19 off mid-sentence two paragraphs before one of
the changes they were taken to show — Leaflet scrolls a tall note, and the capture
inherited its height. All four anchors were clipped. The capture undoes it, and sa19
measures 1,611 px.

---

## PUBLISHED AGAIN — 2026-11-29, SIDE BY SIDE AND THE 760 px MAP

**Founder-ruled**, on the frames. The Meanwhile panel sits beside the map on desktop,
the map is 760 px, and six of the nine regions are readable before scrolling. Live at
https://shawngreene1981-cmyk.github.io/the-long-walk/

| | |
|---|---|
| merge commit | **`42c1a28`** — `--no-ff`, parents `fc616ca` and `1bb7c2b` |
| rollback point | **`fc616ca`**, the tip of `main` before this merge |
| published `index.html` | sha256 `0e9c3548dea8d226…`, 1,380,989 bytes on disk |
| hash check | committed blob and live page **identical**, about 40 seconds after the push |
| checks at the gate | **181** — 98 desktop, 22 phone, 40 story, 21 moment |
| live checks | **28, all passed**, including **L27: 11 of 11 flights arrived, 2 Pacific, the slowest in 500 ms** |

**L27 is why this publication is worth recording twice.** Run against the OLD page
minutes before the merge, with the browser drawing 125–247 frames a flight, five of the
eleven took **2.1 to 4.1 seconds**. Against the new page the same eleven took **368–500
ms**. The difference is one line: the flight's 1.6-second re-assert is now cancelled
when a new flight starts, so a second Meanwhile row clicked within that window no longer
drags the reader back to the first.

**The branch rule returned with this push.** `side-by-side` is the working branch and
nothing is pushed without a new ruling.

---

## PUBLISHED AGAIN — 2026-11-27, STORY MODE

**Founder-ruled.** The guided sequence leads and the panel is Explore. Live at
https://shawngreene1981-cmyk.github.io/the-long-walk/

| | |
|---|---|
| merge commit | **`5ee117e`** — `--no-ff`, parents `a06f755` and `75e0887` |
| rollback point | **`a06f755`**, the tip of `main` before this merge |
| published `index.html` | sha256 `de05cbbe3c54d7c5…`, 1,343,185 bytes |
| checks at the gate | 155 — 96 desktop, 19 phone, 40 story |

**The branch rule returned with that push.** `lanes-story` is the working branch and
nothing is pushed without a new ruling. The checklist below was run in full again, with
its corrected hash line, and the live checks (`geowork/lanes/shot_live.py`) now cover
story mode as well as the panel.

---

## PUBLISHED — 2026-11-26

**Founder-ruled, and done.** The panel is live at https://shawngreene1981-cmyk.github.io/the-long-walk/

| | |
|---|---|
| merge commit | **`a06f755`** — `--no-ff`, parents `19875a4` and `6f604ce` |
| rollback point | **`19875a4`**, the tip of `main` before the merge |
| published `index.html` | sha256 `38ff426a3a2b6c78…`, 1,300,506 bytes |
| deploy | `git push origin main`; GitHub Pages served the new page about 20 seconds later |

**The branch rule returned with that push.** `synchronoptic-lanes` is the working
branch again and **nothing is pushed without a new ruling.** The checklist below was
run in full before the merge and is kept, not struck out: it is the procedure for the
next publication as much as the record of this one.

The one item that had blocked — the Fara sourcing behind the Sumerian Flood anchor
— was researched, the anchor was widened to a range, and the item was released
before any of this.

---

## THE PUBLICATION CHECKLIST

**Written 2026-11-26, and RUN IN FULL the same day** on the founder’s publication
ruling. It is kept here as the procedure for the next one. **`19875a4` is the
pre-publication tip of `main`** — the number to quote in any rollback.

**What the run produced**, for the next person who follows it:

- pre-flight §A: a full rebuild left the tree clean at `index.html` **1,300,506
  bytes**; 95 desktop and 19 phone checks passed; `origin/main..main` was empty;
- §B: merge `a06f755`, pushed `19875a4..a06f755`;
- §C: the live page was still the old one on the first look and the new one about
  **20 seconds** later. It was not re-pushed;
- **one line of §C was wrong and is corrected below.** See the note on `autocrlf`.

The live site is classic GitHub Pages off `main`’s root: there is no workflow in
`.github/`, so pushing `main` IS the deploy. It usually rebuilds in under a minute.

### A. Before the merge — pre-flight, on `synchronoptic-lanes`

1. **Prove the page is reproducible and was not hand-edited.** Rebuild it from the two
   base commits and the patch chain, then look at the tree:

   ```sh
   cd /c/Users/shawn/geowork && sh build_page.sh
   cd /c/Users/shawn/Before-Us/tlw-repo && git --no-optional-locks status --short
   ```

   **The status must come back EMPTY.** A dirty tree after a rebuild means the committed
   page is not the page the build produces, and the rule that the page is built and never
   hand-edited has already been broken somewhere. *Run at `189422b` on 2026-11-26: clean,
   `index.html` 1,300,506 bytes.*

2. **Both check suites, against the rebuilt page**, from `/c/Users/shawn/geowork/lanes`
   with the venv Python (`/c/Users/shawn/geowork/.venv/Scripts/python.exe -I`):

   ```sh
   python -I check_lanes.py     # expect: all lanes checks passed   (95 desktop)
   python -I check_phone.py     # expect: all phone checks passed   (19 at 390 px)
   ```

   Both end with a clean-console check. Neither can test the LIVE page: each serves this
   working copy over a local port. They prove what is about to be published, not what is.

3. **Read what publication would actually put on the site**, rather than assuming:

   ```sh
   git --no-optional-locks log --oneline main..synchronoptic-lanes
   git fetch origin && git --no-optional-locks log --oneline origin/main..main
   ```

   The second must be empty. If `main` has anything of its own, that lands on the live
   page too, and it has not been looked at as part of this work.

### B. The merge and the push — only on the founder’s publication ruling

```sh
cd /c/Users/shawn/Before-Us/tlw-repo
git checkout main
git merge --no-ff synchronoptic-lanes -m "Publish the synchronoptic lanes panel"
git push origin main
git checkout synchronoptic-lanes        # so later work cannot land on main by accident
```

**`--no-ff` is not cosmetic.** It makes ONE merge commit, and that single commit is what
makes the rollback in §D a single revert. A fast-forward leaves no one thing to undo,
and the only way back is rewriting published history.

**Push `main` only.** Pushing `synchronoptic-lanes` itself is a separate decision and is
not needed to publish. Do not delete the branch: §D needs it.

### C. What to check on the live page afterwards

Live URL: `https://shawngreene1981-cmyk.github.io/the-long-walk/`

**First, that the deploy landed at all** — the one part of this a command settles:

```sh
git show main:index.html | sha256sum                      # NOT sha256sum index.html
curl -s https://shawngreene1981-cmyk.github.io/the-long-walk/ | sha256sum
curl -sI https://shawngreene1981-cmyk.github.io/the-long-walk/data/lanes/lanes.json
curl -sI https://shawngreene1981-cmyk.github.io/the-long-walk/img/lanes/adams-panorama.webp
```

**Hash the COMMITTED BLOB, not the working file.** This repo is checked out with
`core.autocrlf=true`, so the `index.html` on disk is CRLF and **1,309,001 bytes** while
the blob git stores — and GitHub serves — is LF and **1,300,506 bytes**. Their
hashes can never match, and `sha256sum index.html` therefore reports a failed deploy on
a deploy that worked perfectly. The first version of this checklist said exactly that,
and running it is what found the mistake.

The two hashes must match, and both `curl -sI` must give **200**. If the live hash is
still the old one, Pages has not finished rebuilding — **wait and look again; do not
re-push.** A second push does not make a build go faster and it muddies §D.

**Then run the live checks:** `python -I geowork/lanes/shot_live.py` (written
2026-11-26). Thirteen render-level checks against the published URL in headless Edge,
and the frames to go with them. Every other check in this project serves a local copy,
so none of them can say anything about the live site: byte-identity proves the HTML is
the same, not that it renders when the assets come over https from Pages. It measures
the anchor band, the beat-5 chip and its three caps, the Roman Republic bar, the five
images arriving from the live origin, the phone sheet and tap-to-read. The human list
below is still worth doing — but it is no longer the only thing standing between a
broken deploy and nobody noticing.

**Desktop, in a real browser** (the checks only ever used headless Edge):

- the panel is under the map, the six clocks open, the dynasty and state group collapsed;
- scrub the slider end to end: the reveal follows it, the now line tracks, the tick strip
  stays aligned to the thumb;
- **BEAT 5** — the dashed bracket in the gutter joining the Biblical clock to the
  Sumerian one. The chip must read **552–652 YEARS**. Hover the run: the tooltip
  names Ussher’s **2348 BCE** and the anchor as **3000 BCE to 2900 BCE**;
- **the Sumerian Flood anchor is a BRACKETED BAND** with an upright at each limit and the
  ≈ mark — not a rule with a diamond. Hover it: this project’s placement,
  Schmidt’s own mid-fourth-millennium date, the incomplete culture break, the absent
  victims, the different-dated deposits, and the tier **contested**;
- spans have real width. **The Roman Republic bar in the dynasty group is the one that
  exposed the 1.3 px bug** — look at it specifically;
- each tradition lane’s inked band carries its period image, and the Hindu lane has
  none, as ruled;
- the browser console is clean.

**390 px phone.** Device emulation is fine, but **load AT 390 px — do not resize a
desktop page down into it.** The page reads the breakpoint while it builds, and resizing
afterwards is not the same thing.

- the panel is a bottom sheet; its head is sticky and paints ABOVE the chart, not under
  it; the hint is visible;
- **the tap-to-read box**: tap a span, an anchor and a connector. Each opens the box with
  the same text the desktop tooltip gives. The ✕ closes it, and **the hint comes back
  when it does** — both have been bugs here;
- no alignment label is sliced at the panel edge (“…BESIDE AUGUSTUS AND TH”
  was the one that got through);
- widen back past 760 px: the page unlocks, the body scrolls again, the desktop layout
  returns and the track refits to the thumb.

**The image credits**, which are the part with a licence behind it:

- every inked band’s tooltip carries its own image credit — five rights holders on
  four different bases, and a reader checking one should not have to unpick a paragraph;
- the credits roll (presentation mode, `?present=1`) lists the lanes data entry and all
  five image entries;
- **the Adams entry must say third edition, 1878, and that the file was downscaled and
  re-encoded.** Faithful reproduction is the basis on which that one is free to use at
  all, so a credit that omits the re-encoding is the credit that matters most here.

### D. How to roll back

**Route 1, preferred — one commit, no rewritten history:**

```sh
cd /c/Users/shawn/Before-Us/tlw-repo
git checkout main
git revert -m 1 <the merge sha from §B>
git push origin main
```

That undoes the whole merge and Pages rebuilds to the previous page. The work stays on
`synchronoptic-lanes` untouched, so it can be fixed and re-merged.

**If only the page is wrong and the merge should stand**, restore the one file the site
actually serves:

```sh
git checkout main
git checkout 19875a4 -- index.html
git commit -m "Restore the pre-publication page while the panel is fixed"
git push origin main
```

The panel lives entirely inside `index.html`. `data/lanes/lanes.json` and `img/lanes/`
left behind are then unreferenced and harmless.

**Route 2, only on an explicit ruling:** `git reset --hard 19875a4` and
`git push --force-with-lease origin main`. It rewrites published history, and it restores
the live page **no faster than route 1**, so there is no reason to reach for it in a
hurry.

Whichever route: **do not delete the branch**, and **do not rerun `build_page.sh` while
the live page is broken.** A rebuild changes this working copy, never what is already
deployed, and it costs the one clean comparison — committed against live — that
tells you what actually went out.

---

### 1. ~~Tighten the Fara sourcing for the Sumerian Flood anchor~~ — RESOLVED,
no longer blocking

**Resolved 2026-11-26.** The anchor is now **c. 3000–2900 BCE, a range and not a
date**: the Jemdet Nasr / Early Dynastic I boundary, where the flood deposit at Shuruppak
(Tell Fara) lies. Its tier stays **contested**.

#### What the sourcing pass found

**Schmidt 1931 was found and read in full.** Erich F. Schmidt, “Excavations at Fara,
1931”, *The Museum Journal* XXII.3–4 (September 1931), 193–217, University of
Pennsylvania — free HTML at `penn.museum/sites/journal/9356/`. The Journal prints its
own warning at the head that it is a **preliminary field report**.

In plots DE 38/39, at **4–5 m below the mound surface**, the soil turns nearly sterile
— yellow clay and sand. Beneath it: charcoal, ash, dark culture refuse and the first
complete polychrome vessel, the Jemdet Nasr stratum. Above it: Early Sumerian. He calls it
alluvial soil and an inundation layer. **The stratigraphy our tooltip described was
accurate.** Four other things were not:

1. **Schmidt did not date it to 2900 BCE.** On the chronology of 1931 he put the Jemdet
   Nasr period in the first half of the fourth millennium and the inundation at about its
   **middle** — some six hundred years earlier than our figure.
2. **The figure came from elsewhere**: the modern radiocarbon dating of Jemdet Nasr
   (c. 3100–2900 BCE), which places the JN / ED I boundary where his deposit sits, and
   **Mallowan, “Noah’s Flood Reconsidered”, *Iraq* 26 (1964)**. A legitimate
   inference, **but ours**, and now labelled as ours in the tooltip.
3. **The old tooltip’s range, which ran on to the end of ED I, did not survive.**
   Nothing in the pass supported it. It has been removed everywhere it appeared.
4. **Two caveats in Schmidt’s own report were missing from our tooltip**, and both
   weaken the anchor. The culture break across the layer is **not complete** — Early
   Sumerian bowls at the same level as the Jemdet Nasr vessels beneath it, and sherds
   below it he could not tell apart from those above. And there were **no victims**, from
   which he concluded that either the people were warned and fled, or the end of the
   Jemdet Nasr settlement merely *coincided* with the inundation. He declined to call it
   one event at all.

And the objection that survives all of it: **the deposits are of different dates and
cannot be one flood** — Ur c. 3500 BCE, Kish three (two c. 2900, one c. 2600),
Shuruppak at this boundary. That is on top of the King List putting Ziusudra’s
kingship *before* the flood.

**All five points are now in the anchor’s own tooltip**, and a check asserts each of
them by name, so none can quietly fall out again.

#### Follow-up reading — does NOT block

- **Harriet P. Martin, *Fara: A Reconstruction of the Ancient Mesopotamian City of
  Shuruppak* (Birmingham, 1988)**, the standard synthesis, freely downloadable from Stony
  Brook’s Archive of Mesopotamian Archaeological Reports (`hdl.handle.net/11401/89085`,
  309 pp., a 560 MB scan).
- **The German–Iraqi excavations**, Otto (LMU Munich) with al-Hussainy (Al-Qadisiyah):
  Otto, Fink, Herbst, Seabrook & Einwag, *MDOG* **156** (2024) and **157** (2025),
  “Neue Feldforschungen in Fāra / Šuruppak”, covering the 2022 and 2024
  seasons. Their published summary makes no flood-deposit claim and dates the Fara period
  proper to c. 2600–2475 BCE. They also record that the main hill is **massively
  damaged by illegal excavation**, so Schmidt’s section is now much harder to
  re-check in the field.

---
## OPEN — NEVER COLOUR ALONE (noted 2026-12-03, for a later pass)

**Founder heads-up, 2026-12-03: the Long Walk game is adding colourblind support, and
Shawn is colourblind. The map needs the same treatment.** The rule to hold the map to is
**never colour alone**: nothing on this page may be distinguishable only by hue.

This is noted, not built, and it is not a ruling to build it. What follows is what was
MEASURED on the live page the day it was noted, so the pass that does it starts from facts
rather than from an audit it has to repeat.

**The anchor layer is already better than it looks, and that was a surprise.** Markers are
drawn by `SHAPE_OF`, not only by `TIER_COLOR`, and every status in use carries its own
shape:

| status | in use | shape | second cue besides hue? |
|---|---|---|---|
| `solid` | 427 (398 without a leader) | filled circle | — the plain case |
| `contested` | 120 | diamond | yes |
| `nonsapiens` | 30 | triangle | yes |
| `tradition` | 6 | pentagon (hollow) | yes |
| `hoax` | 2 | square (hollow) | yes |
| `approx` | 1 | circle, **hollow** | yes |
| `demographic` | **0** | **filled hexagon** | yes — fixed 2026-12-04 |
| any anchor with a `leader` | 34 | star | yes |

And the popup names the tier in words, in capitals, at the top: `g07` reads
**APPROXIMATE — THE FIGURE IS NOT SOURCED**. So a reader who cannot tell the hues apart
can still get every tier from the shape and the words.

**THE ONE COLLISION WAS LATENT, AND IS NOW FIXED (ruled and done 2026-12-04).**
`demographic` had no branch in `SHAPE_OF`, so it fell through to a filled circle — the
same mark as `solid`, told apart by `#b06a7a` against `#e5a75f` and nothing else. It had
no anchors, which is the only reason it was not already a defect, and the first anchor
given `demographic` would have made it one silently.

It now draws a **filled hexagon**, and `SHAPE_LABEL` calls it a contested-scale site. The
capability markers draw a hexagon too, but a **hollow** one, in their own colours and on
their own layer; filled against hollow is the same channel that already separates `solid`
from `approx`, and `markers/check_shapes.py` k5 holds the two apart.

**The check is the part that generalises.** `markers/check_shapes.py` asserts that no two
of the seven tiers share a (shape, filled-or-hollow) signature — **all seven, including
the ones with no anchors**, because a latent collision is the only kind that gets
published. It goes red on the page as it stood before this fix.

**Where hue is still doing work alone, and these were NOT measured** — each needs looking
at in the pass, not assuming:

- **the lanes panel** — lane and group colours across nine regions and the dynasty group;
- **the borders and polity palette** — dozens of simultaneous polities, where shape is not
  available and two slots were already recoloured by measurement for contrast;
- **the route lines** — some carry a `dashArray` and some do not, so the second channel
  exists but is not applied consistently;
- **the ice, shoreline and flood-age layers** — area fills, where hue and opacity are the
  only channels in use.

**What a pass should produce, beyond recolouring:** a render-level check that fails when a
category is distinguishable by hue alone, in the same shape as the existing render checks.
Recolouring without that check is a thing the next six categories undo.
`markers/check_shapes.py` is that check for the anchor layer, and the model for the rest.

### WHAT THE GAME USES, asked for and answered 2026-12-04

Founder ruling 2026-12-04: the map's pass happens **after the Long Walk's Part A
playtest**, and uses **the same palette approach** as the game. Shawn picked "panel 2" in
the game's simulation. The Long Walk paper-design session was asked which deficiency that
is, and answered from its own files (the-long-walk-game at commit `318801b`):

- **Panel 2 is DEUTERANOPIA**, simulated at full severity. The sheet is a 2x2 grid in the
  order normal, deuteranopia, protanopia, tritanopia, and each panel is labelled in the
  image. Its own caveat: at full severity this is a lead, not a diagnosis — Shawn may
  be milder (deuteranomaly). **Newer game frames put deuteranopia FIRST**, so "panel 2"
  must not be read off those.
- **Simulation**: Machado, Oliveira & Fernandes 2009 (IEEE TVCG 15(6)), Table 1, severity
  1.0, applied in linear RGB.
- **Distance**: CIEDE2000 (Sharma, Wu & Dalal 2005), on CIELAB from sRGB at D65.
- **Measured as drawn**, alpha-composited over the base colour, not as raw swatches.
- **Thresholds** (the game's own design numbers, not a standard): every pair at least
  **12** apart in all four views, dimmed pairs at least **9**, each ramp step at least
  **6 L\*** in order in every view.
- **Colour encodes ONE ordered quantity**, on a single lightness ramp, because lightness
  survives every dichromacy and greyscale. Everything categorical gets a non-colour
  channel and the colour is redundant on top.
- **Its checker** (`tools/check_access.py`) fails if a meaning has no channel besides hue,
  if the thresholds fail in any view, or if the rendered swatches reduced to lightness
  only differ by under 2 L\* mean. Its first run caught a real fault.

**The map's numbers are also measured, and the two floors already agree.** `README.md`
records the border palette retuned from a worst pair of 4.8 ΔE under deuteranopia to
14.2, and 5.4 to 13.8 under protanopia, with **"pairs under ΔE 12, any vision" taken
from 6 to 0**. So the bar the palette ruling set for this map is **ΔE 12** — the
same number the game uses. (A 10.1 ΔE figure also appears in the README and is NOT a
floor: it is the best a one-colour-per-nation hill-climb reached for the Native nations
layer, which FAILED the bar of 12 and was replaced by a two-colour scheme at 13.8.)

Both sides are measured, so neither is "by eye", and the floor is not in dispute. What
remains to share is the **method** and the rule that nothing is distinguished by hue
alone. The map's borders are **categorical** and the game's food ramp is **ordinal**, so
the palettes themselves need not match and probably should not.

**Not yet established:** whether the map's 4.8 → 14.2 figures were computed with the
same simulation (Machado) and the same metric (CIEDE2000) as the game's. Until that is
confirmed the two sets of numbers are not directly comparable, and that comparison is the
first task of the pass, not the retuning.

---

## OPEN — THE BORDERS LAYER'S LATE-ERA COST (measured 2026-12-07, ruled NOT NOW 2026-12-08)

The frame-rate pass is **closed**: the founder watched the live `065cdbc` and called it
"smooth now". What follows is kept because it was measured, not because it is wanted.

**The layer is the late frame.** `render()` with the borders layer switched OFF costs
**2.3–3.0 ms at every date measured**; with it on, **29.9–32.8 ms at 52 years ago** and
14.0–15.9 ms at 501 — ranges, not single figures, because this machine's noise floor is
wide (see `geowork/INSTRUMENT_LIMITS.md` §3). The measurement was taken twice, a day
apart, on the published page; **the pixel counts below reproduced to the pixel** while the
milliseconds moved. Two instruments: `geowork/borders/profile_borders.py` (the entry point timed
a-b-b-a, every run printed, plus the layer switched off) and the CDP sampling profiler at
100 µs over the same loop — which is also the only way to see inside the module, whose
functions sit in index.html's one top-level `try {` and are invisible to
`Runtime.evaluate`. `draw()` and `drawInsignia()` together are **0.4%**: the flags and the
glyphs are not the cost.

**Where it goes at 52 years ago:** `putImageData` 19.3% of samples, the garbage collector
16.2%, `paintSeam` 14.1%, `applyGroup` 12.5%, `drawImage` 12.3%, `upload` 10.8%,
`paintFill` 4.2%. At 501 years ago `putImageData` alone is **65.2%**.

### What was built, then dropped

`upload()` grows **one bounding box over every change in the world** and uploads it twice
a frame. `geowork/borders/probe_seam_waste.py` — the canvas prototype wrapped from outside
the page, so no rebuild is needed to measure it — counted the area handed over against the
pixels that had actually changed since the call before:

| date | uploaded | actually changed | waste |
|---|---|---|---|
| 52 years ago | 86,309,772 px | 2,533,718 | **97.1%** |
| 501 years ago | 36,092,874 px | 222,418 | **99.4%** |

A dirty-row upload was built, proved pixel-identical three ways, and sent 41–71% fewer
pixels — and bought only **0.95 ms at 501 years ago** (against a within-path spread of
0.10) and nothing distinguishable from noise at 52 in one of two sittings. **`putImageData`
on this canvas is per-call bound, not per-pixel.** It also made about **26 calls a frame
where the old path made one**, which on a GPU-composited canvas could cost more rather than
less — and cannot be measured in headless Edge, which runs `--disable-gpu` with a software
canvas.

**Ruled 2026-12-08: dropped from `main`.** It lives on the branch **`borders-dirty-rows`**
(tlw-repo `5784823`, geowork `dee898c`) with its own 8-check browser suite, its
frame-diffing shots script, and `measure_spans.py`, which alternates both paths in ONE
renderer because this machine's noise floor is wider than the saving. The build step was
**removed** from `geowork/build_page.sh` rather than commented out, and the rebuild on
`main` was verified to produce the published blob `94f41e3c` exactly, so no later build can
ship it by accident. To revisit it, a measurement on a GPU canvas is the whole question.

### What was NOT built, and the risk if it ever is

**Bucket the seams by their pair-first quantum.** Every active seam's alpha is recomputed
on every frame through `seamAlpha` → `seamPairQ` → `differ` (which does `indexOf` over the
owner sets), although the alpha is **quantised to 1/40** and so almost never changes —
`paintSeam` already declines to write it, but the computing is what costs. Seams sharing a
`q` share an alpha exactly, and there are far fewer distinct `q` values than seams, so each
bucket's alpha could be computed once and the whole bucket skipped when it has not moved.

On the shares above that is worth **roughly a fifth of the late frame** — the largest piece
left, and more than the upload change was.

**The risk, which is why it was not built:** the buckets must stay in step with ground
changing hands. A cell's `q` changes when either neighbour's owner changes, so every
`applyGroup` would have to move cells between buckets, and a bucket left holding a cell
whose pair has changed would draw a frontier at the wrong age — a silent, dated error of
exactly the kind this map exists to avoid, and one no current check would catch. Any
attempt needs a check that compares every active seam's alpha against a from-scratch
recomputation at a sample of dates, written **before** the buckets.

**Ruled 2026-12-08: not now.** Recorded here, with the measurement and the risk.

## OPEN, DOES NOT BLOCK v1

These are the eight the sourcing pass listed. Five touch only the dynasty group (v2, to be
built from RESEARCH Part B); three touch tradition lanes and were scoped around rather than
resolved.

| # | item | touches | state |
|---|---|---|---|
| 2 | Erlitou radiocarbon range | Part B, China | **resolved as contested** |
| 3 | 1900 BCE Mature Harappan end | Part B, Indus | **resolved — against Part B** |
| 4 | Roman Empire 27 BCE / 476 CE | Part B, Rome | **resolved** |
| 5 | Chavín revised phasing | Part B, Andes | **resolved as contested** |
| 6 | Minoan sequence start | Part B, Aegean | **resolved** |
| 7 | Does the Turin King List open with divine rulers? | Egyptian lane | **scoped around** |
| 8 | Three Sovereigns dates | Chinese lane | **scoped around** |
| 9 | A larger free scan of the Weld-Blundell Prism | Sumerian lane image | open — see below |
| 10 | Persia lane: one bar, Achaemenid only | Part B, Persia | open — see below |

**7 — Turin.** The Egyptian lane's divine reigns are sourced to Manetho via Eusebius, which is
independent of the Turin question, and §4a offered "the Turin **or** Abydos list" as the
period image. Abydos is used (76 kings from Menes, sourced), so Turin does not block anything.
Still worth resolving before the image goes in, in case Turin is the better plate.

**8 — Three Sovereigns.** The Chinese lane begins at the Yellow Emperor (2698/2697 BCE,
sourced, and flagged in the tooltip as a god later historicised). Anything earlier waits on
this item.

---

### 9. Replace the Weld-Blundell Prism image with a larger free scan
**Founder-ruled 2026-11-26: use the 320 px file for now. This does NOT block
publication.**

The period image behind the Sumerian lane is `File:Sumeriankinglist.jpg` on Wikimedia
Commons — the only photograph of the prism released into the public domain outright.
At **320 × 589** it is the smallest source on the panel: the strip behind that lane is
enlarged from a 212 × 35 crop and is visibly softer than the other four.

**What would settle it.** A larger scan of Ashmolean AN1923.444 under a licence with no
share-alike condition. The better-resolution photographs now on Commons are CC BY-SA 4.0,
which is why they were passed over — see `IMAGE_TERMS_Synchronoptic_Lanes.md`. The
Ashmolean's own collections site is the obvious place to ask.

---

### 10. Persia lane: one bar. Achaemenid, Parthian and Sasanian unsourced
**Founder-ruled 2026-11-26: not now. This does NOT block publication, and the lane’s own “no source checked” note stays exactly as it is.**

RESEARCH Part B sources the Achaemenid empire (550–330 BCE) and nothing else for Persia, so the lane draws one bar across a span the rest of the panel fills with four or more. The Seleucid, Parthian and Sasanian states are absent **because they were not in the sourcing pass, not because they were judged unimportant**.

**The lane says this itself**, in its own tooltip, and that wording is the point of the item: *an empty stretch of lane here means no source was checked, which is a different thing from an empty stretch meaning nothing was happening.* Any panel that draws some regions densely and others thinly owes the reader that distinction.

**What would settle it.** A sourcing pass for post-Achaemenid Iran on the same footing as Part B: Seleucid, Parthian/Arsacid and Sasanian, with the chronology convention stated, as the other lanes do.

---


## RESOLVED IN v2 — the five Part B items

All five were closed on 2026-11-26 while the dynasty group was typed. **Three of them
resolve to “contested”, which is a result and not a failure**: the literature does
not agree, the lane says so in its own tooltip, and the mark carries the contested tier.

- ~~**2. Erlitou radiocarbon range.**~~ **Resolved as CONTESTED.** The
  Xia–Shang–Zhou Chronology Project’s 2000 chart begins the Xia at 2070 BCE;
  a larger series of radiocarbon samples from Erlitou’s lower layers moved the
  site’s own start to about **1750 BCE** (Wu Xiaohong, Peking University, reported in
  *Science*), and Erlitou’s excavation director has publicly called the project
  political. The lane draws **1750–1520** and **does not label Erlitou “Xia”**,
  because whether the site is the dynasty the texts describe IS the dispute. The
  traditional Xia date stays on the Chinese tradition lane, where it belongs.
- ~~**3. 1900 BCE Mature Harappan end.**~~ **Resolved AGAINST Part B.** Part B gave
  Mature c. 2600–2000 and Late to c. 1700. Kenoyer’s table (2008), and
  Shaffer’s Integration / Localisation eras behind it, give **2600–1900** and
  **1900–1300**, and the 1900 boundary is common to nearly every published scheme.
  Part B’s figures are superseded on the lane and the lane note says so. What is
  still disputed is the Mature start (2600 or 2800) and the Late end (1300 or 1500).
- ~~**4. Roman Empire 27 BCE / 476 CE.**~~ **Resolved.** 27 BCE is a constitutional
  moment; **476 CE is a modern convention**, the deposition of Romulus Augustulus, and
  it ends only the WESTERN empire. The eastern empire ran to 1453, **which this
  map’s axis reaches**, so it is drawn rather than left off. The two bars overlap
  from the division of 395, and that overlap is declared in `build_lanes.py`.
- ~~**5. Chavín revised phasing.**~~ **Resolved as CONTESTED.** Part B’s
  c. 900–200 BCE is Burger’s OLD chronology. His own later AMS sequence has the
  site founded **c. 950 cal BC** and abandoned **by c. 400 cal BC**; Kembel’s
  architectural sequence instead puts five construction phases at **1100–550 BC**,
  moving the Janabarriu phase some four centuries earlier than the old scheme. The bar
  follows the radiocarbon sequence and the architectural one is in its tooltip.
- ~~**6. Minoan sequence start.**~~ **Resolved.** Part B’s “palaces from c.
  1900” is the date of the FIRST PALACES, not of the Minoan sequence, which begins
  at Early Minoan I, **c. 3100 BCE**. The lane draws 3100–1100 with the
  Protopalatial palaces (c. 1900–1700) named in the note. **The Late Minoan end
  moves by about a century** depending on the Aegean chronology — radiocarbon puts
  the Thera eruption near 1600 BCE, Egyptian synchronism about a hundred years later
  — and that argument is not settled, so the bar is contested.

---

## RESOLVED

- ~~**Kalpa: 1,000 or 2,000 mahāyugas?**~~ **Resolved 2026-11-25, and the two figures were
  never rival claims.** A kalpa is 1,000 mahāyugas, 4.32 billion years, one *day* of Brahma.
  The 2,000 sometimes quoted is a day *and night* together, 8.64 billion. Both are now in the
  Hindu lane's off-scale note.
- ~~**Manetho's 24,900 lunar years in solar.**~~ **Resolved 2026-11-25: 2,206 solar**, which
  is the figure the texts themselves give (Waddell's Loeb; the Armenian Eusebius). An earlier
  working note of "≈2,014" was wrong — that is roughly what dividing by a synodic year gives,
  but it is not what the source says. The lane draws the 24,900 as written and records 2,206
  in the tooltip.

---

## FOUND WHILE BUILDING, NOT IN THE ORIGINAL LIST

- **`data/borders/coverage.json` lists Europe twice and Inner Asia twice**, each with a
  different set of boxes. The region lanes deduplicate by key. Nothing else in the map
  aggregates those entries, so nothing else is affected — but anyone else reading that file
  should know.
- **Cliopatria v0.2.1: 171 of 1,413 Wikidata ids (12%) carry more than one polity name**
  (`Q1068371` is Han Dynasty, Chauhan Dynasty and a Han–Xiongnu alliance at once). This is why
  the dynasty group will be built from RESEARCH Part B and not from the acts. Full list:
  `TLW_FINDING_Cliopatria_QID_collisions_2026-11-25.txt`.
- **EVERY SPAN ON THE PANEL WAS DRAWN 1.3 px WIDE, from step 5 to 2026-11-26.** The
  drawing code took a span’s left edge from the RIGHT of its pair and its width from
  a subtraction that is negative for every span there is, so the minimum-width floor
  fired every time. It survived five steps and ninety checks because every span on the
  panel was short — Abram’s seventy-five years, Solomon’s eight — and at
  this zoom 1.3 px is roughly what a correct one would look like. The state lanes, where
  the Roman Republic is 482 years, showed it in one frame. **No check had asserted that
  a span’s width matched its own dates**; one does now.
- **The page's tick strip was up to 11.3 px out from its own scrubber thumb.** Fixed
  2026-11-25; the strip and the lanes now share one measurement.

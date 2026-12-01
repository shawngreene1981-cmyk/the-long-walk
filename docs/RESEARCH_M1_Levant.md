# THE M1 SOURCING PASS — THE LEVANT AND ARABIA, 120,000–40,000 YEARS AGO

Researched 2026-11-30 for the Long Walk game session, against the papers rather than
against the requesting session's leads. Founder-ruled the same day. **Nothing in this
document was typed from memory**; every figure is either quoted from a source named
beside it, or marked UNSOURCED.

The machine-readable form of all of it is `geowork/m1/dated.json`, and the page is
written from that file by `geowork/m1/patch_m1_ruling.py` and `geowork/m1/patch_dated.py`.

---

## 1. WHAT A `dated` BLOCK IS

Until the ruling of 2026-11-29 every anchor's age was free text — `~88,000 ya`,
`AMS dates 54,400–36,750 cal BP`. A human can read that; nothing can score it. Nineteen
anchors now carry:

```
dated: {from, to, best, method, holds, source, tier, [gap], [alt], [unsourced]}
```

| field | what it holds |
|---|---|
| `from` / `to` | years ago, `from` is the OLDER bound; `null` where nothing numerical can be shown |
| `best` | the single number the map draws at, inside that range |
| `method` | the technique **and what it dated** — "OSL on aeolian sands correlated with the burial, NOT on the skeleton" is the kind of thing a scoring game has to know |
| `holds` | *sapiens* remains / Neanderthal remains / archaic *Homo* remains / industry only |
| `source` | author(s), year, journal volume:pages, **doi** |
| `tier` | the tier the **evidence** earns, which is not the anchor's species tier — a Neanderthal site is `nonsapiens` on the map and its date can still be solid |
| `alt` | **a second published chronology that disagrees**, with its own source and its own reason |
| `gap` | what the anchor's own text says that this record deliberately does NOT carry |
| `unsourced` | a figure the map keeps and cannot show |

---

## 2. THE EIGHT THAT AGREED WITH THEIR SOURCES

Written on 2026-11-29, unchanged by this ruling.

`eg13` Taramsa Hill · `ye10` Shi'bat Dihya · `z11` Manot · `z13` Kaldar · `ir10` Mirak ·
`ae12` Jebel Barakah · `iq12` Shanidar · `a07` Jebel Faya

Two are marked **partial** in the data itself: Shanidar's "Layer D >45,000" and the
Gulf's young end are not sourced by this pass and are deliberately not carried.

---

## 3. MISLIYA — RULED CONTESTED

The anchor carried `g05` as **solid**, labelled it **"the first exit"**, and the game
shows it at the start of every run.

| | |
|---|---|
| published | **177,000–194,000 ya**, on three independent numerical methods — U-Th on the adhering carbonate crusts, ESR on a tooth, TL on burnt flint from the same unit. Hershkovitz *et al.* 2018, *Science* 359:456–459, doi:10.1126/science.aap8369 |
| disputed | **~60,000–70,000 ya.** Sharp & Paces argue in a published Comment that the uranium-series data support a minimum age of no more than that, the crusts being in open-system behaviour. *Science* 362:eaat6598, doi:10.1126/science.aat6598 |
| answered | the authors reply in print that the ~185,000 age rests on the three methods together and is little affected by discounting the U-series crusts. *Science* 362:eaat8964, doi:10.1126/science.aat8964 |

**The gap between the two readings is more than a hundred thousand years, and it decides
what the site means.** The ruling: contested, both readings on the page with all three
citations, and **"the first exit" retired for "the earliest claimed exit" wherever the
page or the story said it** — the anchor's own label, the ERA entry at 210,000 ya, and
route `r92`. Four notes that leaned on Misliya as settled fact — `h04` Skhul, `z11`
Manot, `o17` Ksar Akil, `g06` Apidima — now say *the claim*.

Check `n4` asserts the phrase is gone from the anchors, the routes, the era strip, the
connectors **and** the rendered text.

---

## 4. THE THREE CLEAR ERRORS

| anchor | was | is | why |
|---|---|---|---|
| `h01` Khall Amayshan 4 | fourth lake phase `~100` ka | **130–75 ka** | Groucutt *et al.* 2021, *Nature* 597:376–380, doi:10.1038/s41586-021-03863-y — **which is what this map's own Arabian wet window already said.** The anchor was wrong and the window was right. The citation now also carries the paper's **Author Correction**, *Nature* 602:E15, doi:10.1038/s41586-021-04289-2 |
| `h04` Skhul | `~120,000–90,000 ya` | **135,000–100,000 ya** | Grün *et al.* 2005, *J. Hum. Evol.* 49:316–334, doi:10.1016/j.jhevol.2005.04.006. The 90,000 end is not supported by the dating paper, whose range is older at **both** ends |
| `h02` Al Wusta | `~88,000 ya` | **95,000–86,000 ya** | Groucutt *et al.* 2018, *Nat. Ecol. Evol.* 2:800–809, doi:10.1038/s41559-018-0518-2. The paper publishes a modelled range; 88,000 sits inside it, so nothing was wrong — but the range is the published result |

---

## 5. THE DISPUTES — BOTH DATES, EACH WITH ITS OWN SOURCE

### `o17` Ksar Akil — two chronologies that reach opposite conclusions

- **Douka *et al.* 2013**, AMS on marine shell ornaments: Egbert 40,800–39,200 cal BP,
  Ethelruda 42,400–41,700 cal BP. doi:10.1371/journal.pone.0072931
- **Bosch *et al.* 2015**, AMS on *Phorcus turbinatus*: Egbert 43,200–42,900 cal BP,
  Ethelruda before ~45,900 cal BP. doi:10.1073/pnas.1501529112

About three thousand years apart on the same skeleton — and on Douka's dates the
Levantine Initial Upper Palaeolithic arrives **later** than Europe's first Upper
Palaeolithic, while on Bosch's it **predates every modern human fossil in Europe.** The
map carries the union, 45,900–39,200, and says so.

### `g08` Sodmein Cave — thirty thousand years between two studies of the same chert

- **Mercier *et al.* 1999**, six TL ages on heated chert from layer J, overall mean
  **118 ± 8 ka**. doi:10.1006/jasc.1998.0369
- **Schmidt *et al.* 2015**, multi-emission luminescence on the same material, with the
  determinations the authors judge accurate at **87–89 ka**. doi:10.1016/j.jas.2015.08.016

What is *not* in doubt is the sequence: occupation from at least MIS 5 to the Holocene.
The word "onward" was sound; the number in front of it was the contested part.

### `g07` Bir Tarfawi — the 175,000 end is UNSOURCED, and kept

The humid-phase occupation is not in doubt. The figure is. The TL dating of these
deposits **is** published — Bluszcz 1993, *Thermoluminescence Dating of Deposits from the
Area of Bir Sahara East and Bir Tarfawi*, doi:10.1007/978-1-4615-2908-8_13, a chapter in
Wendorf, Schild & Close, *Egypt During the Last Interglacial* (Plenum) — but it is a
book, its tables are not online, and nothing this pass could read shows 175,000.
Founder-ruled: **mark it, do not drop it.** It is marked in the data (`unsourced: true`)
and in the age line the page shows, and check `d3` fails if either stops saying so.

---

## 6. FOUR NEW LEVANT ANCHORS

Approved-set change, founder-ruled 2026-11-30 after the list came back for a ruling. All
four are `nonsapiens` by this map's convention, so none takes a route connection.

| id | site | drawn at | dated | tier |
|---|---|---|---|---|
| `il12` | **Tabun Cave**, Nahal Me'arot | 135,000 | Layer C **204,000–104,000** across four methods; Tabun C1 at **122 ± 16 ka** (Grün & Stringer 2000) or **170 ± 44 ka** (Grün & Stringer 2023), and possibly intrusive from Layer B | contested |
| `il13` | **Kebara Cave, Middle Palaeolithic** | 60,000 | **64,000–48,000**; TL on 38 burnt flints ~60–48 ka, the burial 60 ± 4 ka, ESR 64–60 ka | solid |
| `il14` | **Amud Cave** | 60,000 | **70,000–50,000**; TL on 19 burnt flints, sub-unit B4 at 68.5–70 ka, B1–B2 at ~55–56 ka | solid |
| `il15` | **Nesher Ramla** | 126,000 | **140,000–120,000**; ESR-US weighted mean 125.8 ± 5.9 ka on Unit VI | contested |

**Tabun's chronology figures are quoted verbatim** from the open-access summary in Amos,
Yeshurun, Weinstein-Evron & Shimelmitz 2025, *Archaeological and Anthropological
Sciences* 17:90, doi:10.1007/s12520-025-02197-4, which cites Grün & Stringer 2000
(doi:10.1006/jhev.2000.0443), Mercier & Valladas 2003 (doi:10.1016/j.jhevol.2003.09.004),
Richard *et al.* 2024 and Grün & Stringer 2023
(doi:10.1016/j.quascirev.2023.108379).

**Nesher Ramla is contested for its interpretation, not its date** — there is a published
Comment against the taxonomy, Marom & Rak 2021, *Science* 374:eabl4336,
doi:10.1126/science.abl4336. The chronology itself is strong.

**`il13` is the same cave as `il10`**, which carries Kebara's *Epipalaeolithic* at
~23,000–15,000 BP. One cave, two anchors, forty thousand years apart, deliberately at the
**same coordinates** so they cannot drift apart. Check `d9` asserts that.

### Where the coordinates came from

The papers publish none for these sites, which is normal and is recorded rather than
papered over. Each coordinate is taken from **OpenStreetMap, the basemap source this map
already uses** (ODbL; © OpenStreetMap contributors), and the element is named on the
anchor in a `coordSource` field:

- `il12` way 1562953714, `historic=archaeological_site` inside the Nahal Me'arot caves
- `il14` node 278478144, `natural=cave_entrance`
- `il15` way 90212093, `landuse=quarry` — the quarry whose working exposed the sinkhole.
  Hershkovitz *et al.* 2021 describe the site only as "central Israel".
- `il13` the map's own `il10`

**One disagreement is recorded and NOT acted on:** OpenStreetMap puts Kebara Cave's
entrance at 32.5582, 34.9369 — **3.3 km west of `il10`'s 32.57, 34.97**. `il10` is an
approved anchor and moving it needs a ruling of its own.

### The two that are not here

- **Dederiyeh, Syria** — named optional and not researched in either pass. It stays out
  until it is sourced.
- **Sinai — none found.** Two targeted searches found no absolutely-dated Middle
  Palaeolithic site in Sinai inside 120,000–40,000 ya; the standard monograph for
  northern Sinai prehistory, Bar-Yosef & Phillips on Gebel Maghara, is Epipalaeolithic
  and later. **The honest limit: two searches, not an exhaustive review.**

Both are written into the page as `M1_NOT_ADDED`, so the hole is visible rather than
silent.

---

## 7. BACKGROUND

### 7a. The sea-level curve had no source. Now it has one.

What was there was eighteen points, typed, found nowhere in any source in this
repository — and carrying a **single straight segment from +5 m at 120,000 ya to −70 m at
70,000 ya: fifty thousand years drawn as one line**, through the whole of MIS 5.

Replaced by **Grant *et al.* 2012**, *Nature* 491:744–747, doi:10.1038/nature11593 — the
Red Sea relative sea-level record, 1 kyr Gaussian-smoothed column, obtained from
NOAA/WDS Paleoclimatology study 13685. **791 points, 153,004 to 69 years ago, and the
longest stretch with no point in it is 1,395 years.**

This record and not a global stack because *the game reads this curve for the width of
Bab-el-Mandeb*, and Grant's is a **Red Sea** record — the right water.

What it changes:

| years ago | typed | Grant | |
|---|---|---|---|
| 128,000 | — | **+10.1 m** | the Last Interglacial highstand, which the typed curve put at 120,000 and +5 m |
| 120,000 | +5.0 | **−17.0** | 22 m out |
| 110,000 | −10.0 | **−55.8** | **46 m out** |
| 88,000 | −43.0 | **−71.7** | 29 m out |
| 65,000 | −71.9 | **−98.6** | 27 m out |
| 23,085 | — | **−115.7** | the record's own lowest point |
| 21,000 | −125.0 | **−105.1** | |

Two consequences, both acted on:

- The page's **own apology for its curve** — which listed its points and named its long
  straight stretches — is rewritten. The curve no longer deserves it; **the shoreline
  still does**, and the paragraph now says so.
- The **Last Glacial Maximum pause** asserted "sea level ~120 m below today", which was
  the typed curve's −125 rounded. It now states the record's own minimum, **116 m**, at
  23,100 ya, and cites it.

**One open tension, not resolved and not hidden:** the `mwp1a` pause says Meltwater Pulse
1A raised sea level "roughly 16–20 metres in under 500 years". Across 14,700–14,300 ya
this record rises **1.3 m**. The pause's figure comes from the MWP-1A literature, not
from this curve; the Red Sea record does not resolve the pulse at that width. The pause
text is left alone and the disagreement is recorded here.

**The error column is deliberately not carried.** The file's variable line calls it "Sea
level 2S error (m)"; the file's own description calls those columns "fully-propagated
chronological uncertainties"; and the values rise monotonically with age from 0.07 to
3.67, which is what a chronological uncertainty in kyr does. One label is wrong and this
pass cannot say which, so the number is not put on the page under a guess.

### 7b. Arabia's green was missing the lakes that date it

**Measured before anything was changed:**

| | weight | nearest painted ground |
|---|---|---|
| `h01` Khall Amayshan 4 (27.90 N, 40.90 E) | **0.000** | 44 km |
| `h02` Al Wusta (25.90 N, 41.00 E) | **0.000** | 257 km |

**The cause was not the biome fade.** Beyer 2020 calls both sites class 21, *Desert*,
with a full 3×3 neighbourhood of Desert around each. It was the **extent**: Natural
Earth's `An Nafud Desert` polygon stops at 27.64 N, nine tenths of a degree short of
Khall Amayshan 4, and there is **no Natural Earth polygon at all** for the corridor Al
Wusta sits in, 2.87° further south. The wet-phase green was missing the two lake sites
that date the wet windows, because the polygon list was never drawn for that purpose.

**Arabia's extent now comes from Beyer 2020, grown from the named polygons.** The
polygons seed it; the extent grows into any neighbouring cell the present-day
reconstruction calls **Desert or Barren**, over land, out to a cap. Still no polygon is
edited and nothing is digitised by hand: one approved source answering a question the
other was never asked. **Arabia only** — the other eight desert fields are byte-identical.

**The cap is 3.0° and it was measured, not chosen:**

| cap | cells | Khall Amayshan | Al Wusta | leaks |
|---|---|---|---|---|
| 1.0° | 13,202 | yes | no | — |
| 2.0° | 17,324 | yes | no | — |
| **3.0°** | **20,592** | **yes** | **yes** | none |
| 4.0° | 23,233 | yes | yes | none |
| 6.0° | 26,163 | yes | yes | **Sinai** |
| uncapped | 37,545 | yes | yes | **Sinai, the Nile, the Eastern Desert** |

3.0 is the smallest cap that reaches both dated lakes. The build **refuses to finish** if
the growth touches Sinai, the Nile at Taramsa, Egypt's Eastern Desert, the Dasht-e Kavir
or any Sahara polygon — six gate points, asserted every build. Iran is never reached at
any cap, because the Persian Gulf is water and the fill will not cross it.

**After: Khall Amayshan 4 reads 1.000 and Al Wusta 0.690.** Painted cells 11,842 → 24,243.

### 7c. `r00` crossed a door this map had already shut

`c_exit_north`, "Northern exit — the Nile corridor", ends at **65,000 ya**, because it is
gated entirely by the Green Sahara and the last documented humid pulses are ~78,000 and
~67,000 ya. `r00` runs **55,000–45,000 ya** — ten thousand years later — and carried **no
note at all**, so clicking it only dimmed the map to its lineage and explained nothing.

**The proposal, and what was built: give it the note, do not move the line.** The
evidence is this map's own:

> **What the door gates is the Saharan interior, not the river.** The Nile flows whether
> or not the desert is green — which is the whole reason the Nile corridor is interesting
> — and **Taramsa Hill (`eg13`), a *sapiens* burial on the Nile in Upper Egypt, is
> OSL-dated to 80,400–49,800 ya with a best estimate of 55,000**, at the same latitude
> this line passes through, in the year it starts. `g07` Bir Tarfawi and `g08` Sodmein
> say the same thing on either side of the valley.

So the line stays and the door stays shut. What changes is that neither is now silent
about the other. **`c_exit_north` itself is not altered**: narrowing its label to name the
Saharan gate specifically would be a change to an approved set and is left for a ruling.

### 7d. The admixture, as a date only

**Sümer *et al.* 2025**, *Nature* 638:711–717, doi:10.1038/s41586-024-08420-x: the
Neanderthal admixture every non-African carries comes from **one event, ~49,000–45,000
ya**, shared by all non-Africans sequenced so far, read off ~45,000-year-old genomes from
Ilsenhöhle in Ranis and from Zlatý kůň.

It is in the **ERA strip at 49,000 ya and is not an anchor**, because an anchor would
need a coordinate and the genetics does not supply one. The note says so in those words.
Check `n8` asserts there is exactly one such entry, that it says it has no coordinate,
and that **no anchor anywhere** carries it.

The authors' own harder implication is in the note too: modern human remains outside
Africa older than 50,000 years belong to other non-African populations — ones that left
no descendants. Misliya, Skhul, Qafzeh and Al Wusta are all on the far side of that line.

---

## 8. THE CHECKS

**203 in all, every one green.** 98 desktop, 22 phone, 40 story, 21 moment, and the two
new M1 suites:

`geowork/m1/check_dated.py` — 9 checks, read off the built file:

| | |
|---|---|
| d1 | every anchor named in `dated.json` carries a block (19) |
| d2 | seven fields each, none empty |
| d3 | every source names a DOI, **or is marked UNSOURCED in the data and in the age the page shows** |
| d4 | `from` is the older bound and `best` is inside the range |
| d5 | the anchor's own `appear` is inside the published range — the check that would have caught Khall Amayshan's 100 |
| d6 | **every named dispute carries both dates**, each with its own DOI and its own reason, and an `alt` that merely repeats the primary range fails |
| d7 | every tier is one the map uses |
| d8 | **the ruled values are the values on the page** — 11 assertions across 7 anchors, so a later edit cannot quietly put Misliya back to solid or Skhul back to 90,000 |
| d9 | the four new anchors are complete, and `il13` is on `il10` |

`geowork/m1/check_m1.py` — 13 checks, read off the running browser:

| | |
|---|---|
| n1–n3 | the curve **is** Grant's, `seaLevel()` reads it (the discriminating test is the 127,948 ya highstand the typed curve missed by eight thousand years), and the page's own report on its curve is true |
| n4 | **"the first exit" is gone** from the anchors, the routes, the era strip, the connectors and the rendered text |
| n5 | Misliya is contested with both readings and all three citations |
| n6 | the four new anchors are in, each with a region, and `REGION_MISSING` is 0 of 576 |
| n7 | `r00` names the door, its 65,000, and `eg13` |
| n8 | the admixture is a date only, with no coordinate anywhere |
| n9 | **the weight the layer holds at the two lake sites, read from the browser**, is not 0 — the ruling in its own words — and is still 0 on the Nile and in Sinai |
| n9b | and the paint lands there, in green, read off the canvas |
| n10 | the region counts in the lane note are read from the data file, not typed |
| n11 | the LGM pause states the record's own minimum |
| n12 | console clean |

### A typed count that had drifted, found on the way

The lane note said **"114 of the 565 sit inside two or three regions' boxes at once."**
The data file already said **117 of 572**. A count typed into prose drifts away from the
data it describes — the same fault the header counts were fixed for in `0d46ca1`. The
page reads both numbers from `anchor_regions.json` now (117 of 576 after this ruling),
and check `n10` fails if a typed one comes back.

---

## 8b. THE SECOND RULING OF 2026-11-30 — THE DOOR, AND THE PULSE

### The door names what it shuts

`c_exit_north` was **"Northern exit — the Nile corridor"**. It is not the river. Every
window it has is a Green Sahara window — viable ~246,000–96,000 ya with final pulses at
~78,000 and ~67,000 ya — and its own note already said *gated entirely by the Green
Sahara*. The Nile never shuts; the desert on either side of it does.

The old name is what made the map contradict itself in a way it took a sourcing pass to
see: `r00` runs up that valley at 55,000–45,000 ya, ten thousand years after "the Nile
corridor" had supposedly closed, and `eg13` Taramsa says people were there.

**Renamed to "Northern exit — the Saharan gate", everywhere it is read:** the connector's
label and note, the ERA entry that opens it at 246,000 ya, and `r00`'s note, which quotes
the label. The connector's note keeps one sentence recording what it used to be called,
because this map keeps its corrections on the page.

**Check `n13`** fails if the phrase comes back for this door. It does **not** ban the
words: `r89` is the Bronze Age Egypt–Nubia route and is correctly called the Nile
corridor, and `eg14` sits on it. The check names the places the phrase is allowed —
including the one retirement clause in the door's own note, matched exactly — and fails
on any other.

### Meltwater Pulse 1A — the figure kept, and sourced

The pause said "roughly 16–20 metres in under 500 years" **with no citation at all**, and
the new curve reads 1.3 m across that window. Founder-ruled: keep the figure, cite it,
and say in one line why the curve does not show it.

The honest version needed one thing more, and it is on the page: **the magnitude is
itself contested.**

| source | magnitude |
|---|---|
| Hanebuth *et al.* 2000, Sunda Shelf, doi:10.1126/science.288.5468.1033 | **~16 m** |
| Bard *et al.* 1990, Barbados, doi:10.1038/346456a0 | **19 m** |
| Deschamps *et al.* 2012, Tahitian corals, doi:10.1038/nature10902 | **14–18 m**, between 14,650 and 14,310 ya |
| Liu *et al.* 2016, GIA-corrected reanalysis, *Nat. Geosci.* 9:130–134, doi:10.1038/ngeo2616 | **global mean 8.6–14.6 m** (95%) |

The map keeps 16–20 m — the range the older site records support — names all four, and
says plainly that the size is contested while the event is not.

**And the curve's limit is stated rather than hidden:** Grant *et al.* 2012's record is
smoothed with a 1 kyr Gaussian filter and its points here are centuries apart, so a rise
of this size inside three or four hundred years is averaged away. Across 14,700–14,300 ya
the curve rises about 1.3 m. A record built to resolve 150,000 years cannot resolve a
pulse this short. **Check `n14`** holds the four DOIs, the kept figure, and that line.

---

## 8c. THE THIRD RULING OF 2026-11-30 — THE CARRIED RELIC, AND THE WATER

### Qafzeh is an anchor now: `il16`

32.6885 N, 35.3180 E, drawn at **92,000 ya**, tier **solid**. Coordinate from **Wikidata
Q2121357** (CC0), the source this map already used for the Taş Tepeler anchors —
OpenStreetMap has no Qafzeh Cave feature at all, and neither dating paper publishes a
coordinate.

**The date, by two methods the authors themselves reconcile.** TL on burnt flint from the
burial layers: a mean of **92 ± 5 ka**, individual determinations from 82.4 ± 7.7 to
109 ± 9.9 ka, no systematic change with depth (Valladas *et al.* 1988, *Nature*
331:614–616, doi:10.1038/331614a0). ESR on tooth enamel — **from large mammals, not from
the hominins** — in the same layers: **96 ± 13 ka** on early uranium uptake, **115 ± 15
ka** on linear uptake (Schwarcz *et al.* 1988, *J. Hum. Evol.* 17:733–737,
doi:10.1016/0047-2484(88)90063-2).

**It is NOT marked contested, and that is a reading of the papers, not a preference.**
The ruling said to mark it contested if the papers disagree. They do not: Schwarcz *et
al.* write that "the EU estimate overlaps that obtained by TL analysis … while the LU
estimate is only marginally larger at the 1σ level". That is not the Sodmein case, where
two teams got incompatible answers, nor Ksar Akil, where they reached opposite
conclusions. The full spread, **130,000–83,000**, is in the `dated` block, and the ESR
linear figure is carried as an `alt` so nothing is hidden.

**What the layers held:** seven adults and several juveniles in graves, almost all in
layer XVII, one child (H.11) in layer XXII; **ten *Glycymeris insubrica* valves** from
layers XXIV–XXI below them; and red ochre in quantity, most of it in layers XIX and XXI.

### A new field: `finds` — the things in the dated layer that are not the date

Founder-ruled for the Skhul beads, and used for Qafzeh's shells and ochre too. Each
record carries `what`, `from`/`to`, `method`, **`caveat`** and `source` with a DOI.

**The caveat field is not decoration.** At Skhul and at Qafzeh both, the perforations in
the shells are **natural, not drilled**. The case for ornament rests on selection, wear
and context — at Qafzeh, naturally holed valves are a minority of the beach population,
four of the seven umbo-bearing valves have stringing notches, and three carry ochre. A
game that scored these as manufactured beads would be scoring something nobody published,
so the caveat is required by the patch and by check `d11`.

| anchor | find | dated | how |
|---|---|---|---|
| `h04` Skhul | **two *Nassarius gibbosulus***, with *Acanthocardia*, *Laevicardium* and *Pecten* | 135,000–100,000 | **not directly dated**: elemental analysis of the sediment adhering to one shell places it in the layer that holds ten human fossils. Vanhaeren *et al.* 2006, *Science* 312:1785–1788, doi:10.1126/science.1128139 |
| `il16` Qafzeh | **ten *Glycymeris insubrica* valves**, carried 35–40 km from the sea | 130,000–83,000 | not directly dated; layers XXIV–XXI. doi:10.1016/j.jhevol.2008.10.005 |
| `il16` Qafzeh | **red ochre**, with grating traces, from outcrops 8–60 km away | 130,000–83,000 | not directly dated; the ~92 ka often quoted for "the Qafzeh ochre" is the TL mean for the layers, not a date on the pigment. Hovers *et al.* 2003, *Current Anthropology* 44:491–522, doi:10.1086/375869 |

### Springs and permanent water — three found, cited, none added

New anchors are an approved-set change, so these are **researched and held for a ruling**.

| | dated | verdict |
|---|---|---|
| **The Jubbah palaeolake**, Nefud (Petraglia *et al.* 2012, *PLoS ONE* 7:e49840, doi:10.1371/journal.pone.0049840) | three excavated localities with **published coordinates of their own**: JQ-1 at 211 ± 16 / 95 ± 7 / 75 ± 5 ka; JKF-1's artefact-bearing Unit H at 87 ± 6 and 86 ± 11 ka; JSM-1 constrained "between ~140 ka and ~40 ka" | **recommended.** Inside the window and the extent, and the paper says in its own words that the occupations sat "along the Jubbah palaeolake-shores" |
| **Kharga Oasis fossil-spring tufas**, Egypt (Smith *et al.* 2007, *J. Hum. Evol.* 52:690–701, doi:10.1016/j.jhevol.2007.01.004) | MSA at Mata'na Site G bracketed between tufa at **127.9 ± 1.3 ka** below and **103 ± 14 ka** above; Bulaq Wadi 3 capped at **114.4 ± 4.2 ka**; KH/MD-10 on tufa deposited after ~124 ka; Wadi Midauwara tufa ~133 ka with no artefacts | **candidate.** The abstract was read through an institutional page whose rendering of the Mata'na overlying figure was garbled — confirm 103 ± 14 against the paper first |
| **Shishan Marsh 1**, Azraq, Jordan (Pokines *et al.* 2019, *Quat. Res.* 91:768–791, doi:10.1017/qua.2018.113) | **no number in the abstract** — "late middle Pleistocene", and the title says Late Lower Palaeolithic | **not for M1**: older than the window and no figure that could be shown. Kept because it is the clearest published spring-and-people case: the fauna "were drawn to the relatively lush oasis environment" and "were a dietary resource of the hominin groups exploiting the wetlands resources" |

**Sinai: still nothing.** Three targeted searches across two passes, and no dated spring or
permanent-water site inside 120,000–40,000 ya. Not an exhaustive review, and said as such.

**Not read, and the obvious next one:** Dakhleh Oasis's spring-deposited sediments
(Adelsberger & Smith 2010, *CATENA* 83:7–22, doi:10.1016/j.catena.2010.06.009).

### And a possible coordinate error on an approved anchor, flagged and not acted on

**`h01` Khall Amayshan 4 sits at 27.90 N, 40.90 E — 9 km from the published coordinate of
Jebel Katefeh 1 at the *Jubbah* palaeolake** (27°55′18.64″ N, 40°48′18.14″ E), which is a
different basin. Gazetteers put the dune Khall ʿAmayshān about **155 km west**, near
27.908 N, 39.327 E. Groucutt *et al.* 2021 studied both basins, so the anchor may be drawn
at Jubbah under Khall Amayshan's name.

A gazetteer is not an excavation coordinate and `h01` is approved, so **nothing was
changed.** It needs a coordinate from the paper and a ruling. Note that this does not
disturb the Arabia-mask work: that measured the point the map actually draws.

---

## 8d. 2026-12-01 — THE COORDINATE THAT WAS 152 KM WRONG, AND JUBBAH

### `h01` Khall Amayshan 4 moved, from the paper

Flagged on 2026-11-30 as *possibly* wrong and deliberately not touched. It was wrong.
**Groucutt *et al.* 2021's own Supplementary Information, section 1, states:**

> "The site of Khall Amayshan (KAM) 4 was discovered in 2013 as part of the Palaeodeserts
> Project. **It is located at 28.028 N, 39.352 E** in the western Nefud Desert, northern
> Saudi Arabia."

The map had it at **27.90 N, 40.90 E — 152 km east, on the Jubbah basin.** The anchor is
now at the published coordinate, and the quotation is in its `dated.source` and its
`coordSource`.

**Where the coordinate was found, because it took four tries.** The main text, the
Methods, the Extended Data captions and the Author Correction publish no coordinate for
any site. PMC's own link to the Supplementary PDF serves a JavaScript interstitial; Europe
PMC's supplementary-files endpoint returned 503. The file came from Springer's
static-content host — 20.5 MB — and was text-extracted locally.

**The error was found by sourcing something else.** Jubbah's published coordinates landed
9 km from `h01`, which is what made the anchor's position a question at all.

### The re-measure, done before anything was changed

The founder ruling was explicit: re-measure what read `h01`'s point, and **say so before
changing the mask again** if the redrawn mask no longer covers the true site.

| | weight |
|---|---|
| **KAM 4, at its published 28.028 N, 39.352 E** | **1.000** |
| 27.90, 40.90 — where the map used to draw it | 1.000 |
| `h06` Jebel Qattar 1 | 1.000 |
| `h07` Jebel Katefeh 1 | 1.000 |
| Jebel Umm Sanman 1 | 1.000 |
| `h02` Al Wusta | 0.690 |

**The mask redrawn for the wrong point covers the right one too. No mask change was
needed**, and none was made. The build gate now tests the true coordinate *and* the three
Jubbah points *and* the old point — widened, not loosened — and check `d12` asserts the
coordinate, that its source quotes it, and that `h01` is not sitting on top of `h06` or
`h07`, which is the shape of the error that hid this.

### Two new anchors on the Jubbah palaeolake

| id | site | drawn at | dated | coordinate from |
|---|---|---|---|---|
| `h06` | **Jebel Qattar 1** | 211,000 | OSL **211 ± 16 ka** (28 artefacts, the oldest reliably dated occurrence in Arabia), **95 ± 7 ka**, **75 ± 5 ka** (114 Levallois artefacts) | the paper: "Jebel Qattar 1 (JQ-1) (28°00′53.20 N, 41°03′35.94 E)", confirmed by Groucutt's SI at 28.014552 N, 41.06033 E |
| `h07` | **Jebel Katefeh 1** | 87,000 | OSL **87 ± 6** and **86 ± 11 ka** on Unit H, 1,222 artefacts; younger grains at 53 ± 6 ka | the paper: "Jebel Katefeh 1 (JKF-1) (27°55′18.64 N, 40°48′18.14 E)" |

Petraglia *et al.* 2012, *PLoS ONE* 7:e49840, doi:10.1371/journal.pone.0049840. Both notes
quote the lake–occupation link in the paper's own words. Neither site has hominin fossils,
and the paper refuses to guess the species.

**`JSM-1` Jebel Umm Sanman 1 is NOT anchored.** Its own burial ages span 140 ± 14 to
42 ± 9 ka and the paper constrains it only to "between ~140 ka and ~40 ka" — a
hundred-thousand-year window is not a date this map can draw at. Groucutt *et al.* 2021
narrow it to a late MIS 5 occupation at about 75 ka, which would make it anchorable on a
later ruling.

### Kharga: pending, by ruling

Not added. The figures come from an abstract read through an institutional page whose
rendering of the Mata'na overlying tufa was garbled ("b C y tufa", "a, ge of 103 ± 14 ka").
The publisher page is paywalled and PubMed refuses automated fetches. **It goes on when
the full paper confirms the figure.** Shishan Marsh and Sinai stay out.

---

## 9. STILL OPEN

- **`g07` Bir Tarfawi's 175,000 end** — settling it means the Bluszcz 1993 chapter, which
  is not online. Named, not guessed.
- **Dederiyeh**, not researched.
- **Sinai**, nothing dated found in two searches.
- **Kebara's coordinate**, 3.3 km between `il10` and OpenStreetMap's cave entrance.
- **Kharga Oasis**, pending the full paper.
- **Jebel Umm Sanman 1**, anchorable once Groucutt's ~75 ka reading is ruled on.
- **Beyer 2020's own land mask** as a moving coastline for 120–40 ka — already an approved
  source on this map, evaluated and not built.
- **Grant *et al.* 2014** (doi:10.1038/ncomms6076), the same series over five glacial
  cycles, if this map ever reaches past 150,000 ya.

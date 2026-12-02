# THE PACIFIC EDGE — A DESIGN FOR RULING

2026-11-30. **No code written.** Every number below was measured in the running browser
today, on the side-by-side layout, before any of it was designed.

---

## 1. WHAT IS ACTUALLY WRONG, AND WHAT IS NOT

### Not wrong: the antimeridian itself

I expected to find routes drawn the long way round the planet, and **they are not.** Six
routes have a leg that crosses 180° — `r05`, `r08`, `r10`, `r42`, `r126`, `r127`. Measured
in the browser with the Lapita leap complete at 2,701 ya, `r127` comes back as **one
polyline whose last longitude is 184.9** — that is −175.09 unwrapped past the meridian.
The renderer carries it correctly, exactly as the anchor notes claim it does.

So the thing the page says about itself is true, and the design does not need to fix it.
**It is worth saying plainly because an earlier version of this map's own distance
function did get it wrong**, and two anchor notes still carry the correction: Bluefish
Caves was reported 1.23° from `r42` when the real figure was 8.82°, and `r08` was reported
4.91° from a Sumatran site when it is 23.34°.

### Wrong: ten of the twelve Pacific anchors cannot be put in the middle of the screen

`maxBounds` is `[[-84,-179],[84,179]]` with `maxBoundsViscosity: 1.0`. The map will not
let the *viewport* leave that box, so the *centre* can never get closer to the edge than
half a screen. Measured at zoom 4 on the 655 px map:

| anchor | | true lon | the map can only reach | **short by** |
|---|---|---|---|---|
| `oc19` | Nukuleka | −175.09 | −150.22 | **24.9°** |
| `a62` | Kupe, Aotearoa | 174.80 | 150.22 | **24.6°** |
| `oc20` | Wairau Bar | 174.06 | 150.22 | **23.8°** |
| `a22` | Tonga / Samoa | −172.10 | −150.22 | **21.9°** |
| `a13` | Beringia / North Pacific | −172.00 | −150.22 | **21.8°** |
| `oc18` | Teouma | 168.35 | 150.22 | **18.1°** |
| `oc17` | Mwanihuki | 161.50 | 150.22 | 11.3° |
| `s03` | Duvanny Yar | 159.00 | 150.22 | 8.8° |
| `a40` | Nan Madol | 158.33 | 150.22 | 8.1° |
| `o12` | Kilu Cave, Buka | 154.67 | 150.22 | 4.5° |
| `a21` | Bismarck Archipelago | 152.20 | 150.22 | 2.0° |
| `o01` | Raʻiatea | −151.45 | −150.22 | 1.2° |

The clamp is viewport-width dependent — on the wider pre-side-by-side map it measured
45.8° for Tonga and 38.9° for Teouma. **`reachable()` already clamps before flying, so
nothing lies about where it landed; it simply cannot land there.**

### Wrong, and the deeper version of the same thing: the Pacific is cut in half

`noWrap: true`, `worldCopyJump: false`, one world only, and the seam runs down the middle
of the ocean this map spends six routes crossing. The eastern end of the Lapita leap is
drawn at 184.9° — **five degrees outside the world the reader is allowed to pan to.** The
last voyages, the Polynesian triangle, the Bering crossing and the Lapita leap all happen
across a join.

---

## 2. FOUR OPTIONS, WITH WHAT EACH COSTS

### Option A — Frame it, don't centre it *(cheapest; ~1 day)*

Stop trying to centre Pacific targets. Give Oceania a prepared `fitBounds` view, and make
any clamped flight **say so on screen** instead of landing 25° off in silence.

- **Gains:** every Pacific anchor becomes visible and framed. The reader is told when the
  map could not do what was asked.
- **Loses:** the seam stays. Tonga and Aotearoa still sit at the right-hand edge, and the
  Lapita leap still runs off the side.
- **Risk:** low. No tiles, no layers, no data.

### Option B — Let the centre reach the bound *(cheap; ~1 day)*

Keep one world, but let the viewport show empty space past ±180 so the *centre* can get
to the edge. In practice: widen `maxBounds` to about `[[-84,-200],[84,200]]` while
leaving the tiles where they are.

- **Gains:** every anchor can be centred. Small change.
- **Loses:** **grey gutters.** Pan east of 180 and the world simply stops. This map's
  whole manner is that nothing is drawn where nothing is known — but a blank ocean
  because of a coordinate convention is not an evidence boundary, and would read as one.
- **Risk:** low technically, wrong in spirit. Not recommended alone.

### Option C — An eastern lobe: extend the world to **240°E** *(the real fix)* **← RULED, AND BUILT**

> **The number in this document was 200 and it was wrong. Founder-ruled 240 on 2026-12-01,
> from the measurement below.** At zoom 4 on the 655 px side-by-side map half a viewport is
> **28.78°**, so an east bound of 200 lets the *centre* reach only 171.22 — and the lobe
> copies sit further east than that. Six of twelve anchors were still short at 200.
>
> | anchor | the flight aims at | needs the bound at |
> |---|---|---|
> | Wairau Bar | 174.06 | 202.8 |
> | Kupe | 174.80 | 203.6 |
> | Nukuleka | 184.91 | 213.7 |
> | Tonga / Samoa | 187.90 | 216.7 |
> | Beringia | 188.00 | 216.8 |
> | **Raʻiatea** | **208.55** | **237.3** |
>
> **240 centres all twelve. 217 would centre eleven and leave Raʻiatea out.**

Extend `maxBounds` east to 240° (= 120°W) and make every layer paint that lobe.

**The relief costs nothing to produce.** The tiles for 180–200°E are the *same images* as
−180 to −160°W. At zoom 5 the pyramid is 32 columns; the lobe is columns 32–35, which a
three-line `getTileUrl` wrapping `x` modulo `2^z` serves from the files already on disk.
**1,366 tiles, 15 MB, and not one new byte.**

**What does cost work:** every canvas layer has to draw a second pass offset by 360° —
the shelf, the flood-age tiles, the borders, the deserts, the Sahara, the ice, the tundra,
the genetics and the nations panes. Each already has one `draw()`, so each gains an offset
argument and a second call. Markers and routes need the same (Leaflet already accepts
longitudes past 180 — the Lapita leap proves it).

- **Gains:** the Pacific becomes one ocean. Every anchor centres. Every crossing is drawn
  whole, on ground the reader can pan to. Nothing is grey that should not be.
- **Loses:** nine layers to touch, and nine chances to leave one of them half-painted.
- **Risk:** medium, and **the risk is exactly what checks are for.** See §3.

### Option D — A second, Pacific-centred tile pyramid *(expensive; ~1–2 weeks)*

Re-render the relief about a 180° origin and offer a "Pacific view".

- **Gains:** a genuinely Pacific-centred map, which is how the people this map is about
  would have drawn it.
- **Loses:** two worlds to keep in step, every layer rendered twice for real, and every
  coordinate in the page needing to know which world it is in.
- **Risk:** high. Not for this piece of work. Worth remembering if the map ever tells an
  Oceania-first story.

---

## 3. THE RECOMMENDATION, AND HOW IT WOULD BE HELD

**Option C, with Option A's honesty built into it.** The lobe makes the Pacific whole;
the "this view is clamped" message stays, because a 200° bound still has an edge and
something will eventually sit beyond it.

Done in this order, each step shippable on its own:

1. **A (one day).** Prepared Oceania view, and the clamp states itself. The Pacific is
   usable immediately, whatever happens to the rest.
2. **The relief lobe.** `getTileUrl` wraps `x`; `maxBounds` east to 200. Measure: does
   anything else move?
3. **The canvas layers, one at a time, each with its own check**, in the order they
   matter for the Pacific: shelf (Sahul and Beringia are the point), flood-age, ice,
   deserts and the Sahara, tundra, borders, nations, genetics.
4. **Markers, routes and the moment flights.**

### The checks that would hold it

Written now, before the code, in the manner the M1 pass used:

- **x1** — every one of the twelve Pacific anchors can be centred: `reachable()` returns
  the anchor's own longitude, not a clamped one. The table in §1 is the before. **Built;
  seen to fail on all twelve, now passing on all twelve at 240.**
- **x6, x7, x8** — written after the build, when the lobe broke the moment flights, and
  seen to fail before the fix: a Pacific flight arrives inside two seconds with frames to
  spare (the bar is the pre-lobe 17/27/12/18 at 336–524 ms); it does not pull back a zoom
  it no longer needs; and a second click 0.7 s later still wins. **They live in their own
  suite, `pacific/check_flights.py`, in a browser of their own**, because this project's
  recorded compositor defect kills frame production partway through a long run and x3
  reads eight canvases before them.
- **x2** — the six antimeridian routes are drawn as one line each, and the line's own
  length is the short way: measured in degrees, `r127`'s last leg is about 8°, not 352°.
> **VERIFIED 2026-12-02, and one of them was not drawn in the lobe at all.** The label
> that stood here for an afternoon said the borders were *drawn in the lobe but not yet
> checked*. **They were not drawn in it.** `x3` measured 138 painted pixels over
> California at −123° and **0** at its lobe twin at 237° — a half-painted layer, found by
> the check written for exactly that, which caught it in the record as well as in the
> page. The borders paint their lobe pass now.
>
> **The lobe reaches −120°, not −160°.** At 240°E the duplicated ground runs from the
> antimeridian to the American west coast, which is what made the borders and the deserts
> testable at all.
>
> **Where it stands, by measurement at identical framing** (61°N 150°W against its twin at
> 210°, which both can be centred, where 237° cannot):
>
> | pane | world | lobe | |
> |---|---|---|---|
> | borders (127 ya) | 109,738 | 109,738 | **verified** |
> | tundra (127 ya) | 160,934 | 160,934 | **verified** |
> | deserts (127 / 20,000 ya) | 149 / 556 | 149 / 556 | **verified** |
> | shelf and flood fill (20,000 ya) | 102,485 | 102,485 | **verified** |
> | ice (20,000 ya) | 179,077 | 179,077 | **verified** |
> | **nations** | 0 | 0 | **untestable** |
> | **genetics** | 0 | 0 | **untestable** |
> | **the Sahara** | 0 | 0 | **untestable** |
>
> The last three paint **nothing anywhere in the lobe window at any date probed** — four
> dates and ten places, including Hawaii, Anchorage, Fairbanks, Juneau and the California
> coast. The nations layer's content is thin lines and scattered polygons that a pixel
> probe does not land on; the genetics layer draws nothing there; and **the Sahara is in
> Africa, 150 degrees from the lobe, and can never have anything in it.** `x3b` names
> those nine pane-dates in its own output rather than passing as though it had tested
> them.

- **x3** — **no layer is half-painted in the lobe.** For each canvas layer, read the
  pixel at a test coordinate on both sides of 180 at a date when that layer is active,
  and fail if one is painted and the other is not. This is the check that catches the
  one layer somebody forgot, and it is the reason Option C is safe to attempt.
- **x4** — the relief lobe serves real tiles, not 404s: fetch the four corner tiles of
  the lobe at zoom 5 and assert 200 and a non-blank image.
- **x5** — nothing west of the Pacific moved: the existing 98-check desktop suite passes
  unchanged, and a screenshot of the Mediterranean at a fixed view is identical.
- **x6** — a clamped flight says it is clamped, and an unclamped one says nothing.

### What I would want ruled before starting

1. ~~**200°E, or further?**~~ **RULED: 240°E**, from the measurement above. My recommended
   200 was short by 37 degrees for Raʻiatea, because I sized it against a half-viewport I
   had not measured on this layout.
2. **Does the lobe show in the lanes and the moment panel too**, or only on the map?
3. **Frames first, as always.** Done: eight before/after frames at 240 in
   `Before-Us/_incoming/tlw_frames/`, with the 200 set archived beside them in
   `at_200_superseded/`.

---

## 4. ONE THING THAT IS NOT THE PACIFIC EDGE, BUT IS NEXT TO IT

`a13` "Beringia / North Pacific coast" is clamped by 21.8°, and `s03` Duvanny Yar by 8.8°.
The Bering crossing is as cut by this seam as the Lapita leap is. **Any ruling on the
Pacific edge is also a ruling on how this map draws the peopling of the Americas**, and
the two should be designed together rather than one after the other.

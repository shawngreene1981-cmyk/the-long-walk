# DESIGN — SIDE BY SIDE, AND THE FLIGHT FIXED PROPERLY

**Status: DESIGN ONLY. Nothing is built.** Branch `side-by-side`, cut from `main` at
`fc616ca`. The live site is untouched.

Two things, together, because they are the same change: **a side-by-side map is a
different-sized map, and the size of the map is what decides whether a flight can land.**

---

## 1. SIDE BY SIDE

The Meanwhile panel moves beside the map on desktop, so **the map never leaves the
screen while the rows are read**. The map column is sticky; the panel scrolls against
it. The phone is unchanged — stacked, as published.

Frames: `sbs_30ce_desktop.png`, `sbs_yd_desktop.png`, `sbs_lapita_desktop.png`, at
1500 px. **The panel in them is the real panel**: its markup is lifted from the live
page at each moment and its styles are lifted from `index.html`, so every row, date,
tier and source is exactly what ships. Only the layout is proposed. The map is a
photograph of the live map at that date, **taken at 890 px — the width it would have
beside a panel** — because a narrower map shows less and, as §2 shows, clamps a flight
differently.

**What the frames show.** Seven of the nine rows are visible without scrolling at
1500 × 1000; South Asia and East Asia need a short scroll, and the map stays put while
you do it — which is the whole point. At the Younger Dryas the four *no source checked*
rows sit together and read as a statement rather than as a hole.

### The proportions, and what they cost

| | |
|---|---|
| map column | **62%** — 890 px at 1500 |
| panel column | 38% — 540 px |
| panel height | capped at 76vh, scrolling inside |
| map | `position: sticky`, so it holds while the panel moves |

**The map loses 246 px of width** against today's full-bleed 1136 px. That is the real
cost and it is not nothing: at zoom 3 the visible span narrows from about 160° to about
125°, so a reader sees less of the world at once. **The trade is deliberate** — today
you cannot see the map and the row you are reading at the same time, which is what the
founder asked for.

## 2. THE FLIGHT — AND I HAD THE CAUSE WRONG

**What I wrote in `0bee2d6` was a guess, and the measurements do not support it.** I
said the scrubber's own map work was dropping the flight. Here is what instrumenting
the live map actually shows.

### Three live flights, timed

```
flight 1  Southeast Asia, 30 CE    click 1016   flyTo 1017   moveend 2143     ARRIVES 1.1 s
flight 3  East Asia, the Pyramid   click  917   flyTo  917   moveend 2038     ARRIVES 1.1 s

flight 2  Oceania, Lapita          click  920   flyTo  920
                                   zoomend 2027 → panTo 2027 → setView 2027   KNOCKED OFF
                                   retry 2556, 2958, 3364, 3767
                                   moveend 5140                               ARRIVES 5.1 s
```

**The interior flights were never the problem.** They land in 1.1 seconds and always
did. The slow ones are all in the Pacific, and this is why:

```
target                     map centres at        off by     still visible?
Co Loa      21.12, 105.88  21.12, 105.88          0.0°      yes
Chengziya   36.74, 117.39  36.74, 117.39          0.0°      yes
Cahuachi   -14.82, -75.12 -14.82, -75.12          0.0°      yes
Tonga      -21.11,-175.09 -21.11, -129.30        45.8°      yes
Teouma     -17.75, 168.32 -17.75,  129.38        38.9°      yes
```

**The map has `maxBounds` of −179…179, and at zoom 4 a 1136 px map is about 100° wide.**
Centring on Tonga would put the viewport edge past the bound, so **Leaflet pans the map
back inside** — the `panTo`/`setView` at 2027 ms in flight 2 is Leaflet's own bounds
enforcement, not the page's. My retry then flew at it again, four times, and the two
fought until one stuck.

**So the real faults are two, and neither is the one I named:**

1. **The target is unreachable and the code does not know it.** For a Pacific row the
   requested centre is 40° outside what `maxBounds` permits. The flight can never
   satisfy it.
2. **The check asked the wrong question.** It asserted *the centre equals the row*. What
   a reader needs is *the place is on screen* — and in every case above, **it already
   was**. The check failed on flights that had, in the way that matters, succeeded.

### The fix

- **Clamp the target before flying.** Ask Leaflet what centre it will actually accept
  for this point at this zoom, and fly to that. Leaflet then has nothing to correct and
  does not bounce the view.
- **Assert visibility, not centre equality.** `map.getBounds().contains(point)` is the
  requirement; the centre is an implementation detail. Where a point cannot be centred,
  the row should still land it on screen, and the check should say so.
- **Keep one re-assert, drop the loop.** With nothing fighting the flight, a single
  retry after 1.5 s covers a genuinely dropped call; four retries exist only to out-wait
  a fight that will not happen any more.
- **L27's target becomes two seconds**, as ruled, and it keeps flying **ten** rows
  across three moments. **On today's live page that check fails at 5.9 s** — which is
  the point of writing the number into the check.

### Why this belongs with the layout change

A 890 px map at zoom 4 is about **78° wide instead of 100°**, so the clamp bites
*sooner*: more targets become un-centrable, not fewer. **Fixing the flight after the
layout change would mean discovering a worse version of the same bug**; fixing it with
the change means one measurement, one design, one set of frames.

## 3. WHAT IS NOT CHANGING

The phone, which stays stacked. The panel's content, rows, tiers and sources. The
window per moment. Story mode and Explore. The anchor set, which stays at 572.

## 4. WHAT I AM NOT DOING YET

No code on the page. `geowork/sbs/` builds the mockups and nothing in it is in the build
chain. Nothing in `index.html` or `data/` is touched on this branch.

**When the frames are approved**, the build order is: the clamp and the visibility
check first — it is independent of the layout and it can be proven on today's page —
then the two-column layout behind a width query, then the frames again, built beside
these mockups.

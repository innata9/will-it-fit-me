# Will It Fit Me — the working app (Claude artifact)

`will-it-fit-me.html` is the source of the live app published in Claude.
Republish it from this file after every change.

## Rule: choosing a shop photo is the only step

The user picks a product photo and it goes straight onto the avatar. There is **no**
"mark the garment" / crop / draw-a-box step. `gfExtract` removes the studio background,
the model's skin (face, neck, arms, legs) and leftovers (hair, shoes) automatically,
keeps skin-coloured prints and nude/peach garments, and `measureCanvas` trims to the garment.

## Rule: reading a product link also brings the product photo

When Claude reads a product link for the app, it also saves the main product photo (front
view, ideally a flat-lay / plain-background shot) to the app's own file store and puts its
`/_blob/<id>` url in the inbox item as `photoUrl`. The check keeps it (`input.photoUrl`) and
`autoGarment()` puts it on the avatar automatically — same cut-out and fitting as a photo the
user picks. "Use the drawing instead" sets `input.photoOff` so it is not re-applied.

The cut-out must keep pale fabric on white backdrops: the backdrop tolerance adapts to how
much the backdrop varies, the fill runs on an eroded mask so it cannot leak through near-white
highlights, and skin needs a clear red cast (cream / butter yellow is not skin).
When the chart has no length, a typical length for the named style (mini/knee/midi/maxi) is
used and the app says it is an estimate.

## Rule: shop photos are fitted to the user's body

A shop photo of a garment must **never** be pasted on the avatar as a plain rectangle.
All photo try-on goes through `fitPhoto()` → `gfPlan()` / `gfSVG()` (the code in `garment-fit.js`, embedded verbatim in the HTML):

1. The cut-out is trimmed to the garment and its outline is measured row by row (`gfMeasure`).
2. Each row is redrawn at the width it would have on *this* body at that height
   (shoulders, bust, waist, hips, thighs, calves from the profile): the photographed shape at true scale, widened where the body is wider, never narrower than the body where it must cover it (bust down; everywhere for bottoms). Necklines, halters and straps keep their own shape.
3. Length comes from the size chart's total length for the recommended size, converted by the user's height; without a chart, from the photo re-scaled from the model's height.

## Rule: length is where the hem lands above the floor

Never estimate length as "the model's hem moved by some % of the height difference".
A garment's total length starts at a point on the body (`GF_START`: shoulder, bodice top for
strappy / halter / strapless dresses, or the waistband for bottoms) whose height is a fixed share
of the wearer's height. The hem sits at `start height − length` above the floor, for the user and
the model alike. The verdict gets these numbers per size (`computedLength`), the avatar draws the
hem there, and the size she actually bought (fit feedback) is used when known.
Real case behind this rule: Le Privé "Roseline" XS, 125 cm, on a 158 cm customer — the old rule
said ~5 cm longer than on the model; in reality it lay ~11 cm on the floor.

Before publishing, run:

```
node --test web/test/
```

The tests fail if a manual selection step comes back, if the cut-out stops removing background/skin, if the HTML stops using the fitter, drifts from `garment-fit.js`, or if the garment stops following the body.

## Rule: a colour outside the colour type makes the check Risky

When a colour type is saved and an item's main colour falls outside it
(`paletteFit` returns `avoid` or `unknown`, or the AI rates the colour axis
`bad`), the check shows **Risky** even if size and cut are fine. This is applied
at render time by `effVerdict(c)`, so old checks follow the rule too. It never
softens a "Won't fit". The item page explains that the risk comes from colour.

## Rule: Recent checks can be filtered by verdict

Chips above Recent checks (All · Buy it · Conditional · Risky · Won't fit, each
with a count) filter the list by the verdict the user sees, using
`effVerdict(c)` so the colour rule is included. Picking a chip returns to page 1;
pagination (20 per page) works on the filtered list.

## Rule: one-size stretchy knits don't need a size chart

Beanies, knit hats, scarves and snoods sold in one size are not marked
"Conditional" just because the shop gives no measurements. `oneSizeKnitRule`
runs after the AI verdict: with a head of 54–59 cm (or for any scarf), the size
and fabric axes become "good", and a "conditional" with no "bad" axis becomes
"buy". Structured hats (pillbox, beret, cap) are not covered: they still need a
head size. The AI prompt states the same rule.

## Rule: a failed check can always be retried

If the AI's verdict comes back incomplete, `runCheck` asks again automatically
(up to 3 tries). If it still fails, the error page shows **Try again** for every
check that has saved input, including items read from a link (not only checks
made from uploaded screenshots).

## Rule: every item check shows a size guide

Modelled on a shop size guide (COS). `sizeGuide(c)` renders five steps:
1. **Fit type** (fitted, regular, loose, oversized, bottoms, shoes, one size),
   detected by `fitKind` from the shop's fit words, and which measurements decide.
2. **Your measurements vs the size table**: every size, every measure, coloured
   fits / too small / roomy, with the deciding columns underlined. New checks
   store `sizeMatch.rows`; older checks show the shop's table text.
3. **Length** (not for shoes, bags, accessories): where the hem lands on you.
4. **Model reference**: model height and size versus your height.
5. **Your size** plus a between-sizes rule for that fit (`betweenSizes`). If the
   table alone points to a different size than the verdict, it says so.
A "How to measure" panel repeats the measuring instructions for the deciding
measurements and links to the profile.

## Rule: palette swatches can be strings or objects

A saved colour type may store its `best`, `neutrals` and `avoid` lists as
`{name, hex}` objects or as bare `"#hex"` strings. `paletteFit` reads both
(`swHex`) and `load()` normalises them (`normPalette`). Before this fix, string
lists made every colour "unknown", so black and navy were wrongly marked Risky.
Also: black is always a neutral for Winter types, and pale swatches (whites,
icy tones) must match closely, so a warm cream no longer counts as "white".

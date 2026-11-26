# news-image-20261125-entry

[![make.fun · news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/ryhn0309/news-image-20261125-entry/rank.svg)](https://make.fun/bounty/news-image-20261125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/ryhn0309/news-image-20261125-entry/reward.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)

One image summing up the world news of **Wednesday 25 November 2026**: six
stories across trade, the Middle East, space, disaster, Europe and Asia,
each with a short label, over an AI-illustrated container port at dusk —
the day's top story, Washington's proposed tariffs on 14 economies.
All text is drawn programmatically (Python + Pillow) so every word is
crisp and legible.

![25 November 2026 — the world in one image](entry.png)

Stories shown (all dated 25 Nov 2026, sources: Reuters, AP, AFP, Xinhua):

1. **Trade** — US proposes new tariffs on 14 economies; Trump targets
   factory overcapacity, China hit hardest; S&P futures −2.1%.
2. **Middle East** — Houthis strike a Riyadh tower, 11 wounded, second
   hit in a week; Houthis also claim a Ras Tanura refinery attack.
3. **Space** — Shenzhou-24 docks at Tiangong; first foreign astronaut
   aboard is Pakistan's Muhammad Zeeshan Ali.
4. **Disaster** — Fuel tanker fire kills at least 30 in Cairo; truck
   overturns on a ring road in Imbaba, 27 vehicles burned.
5. **Europe** — Poland plans a no-fly zone at its Ukraine border after
   Russian airspace incursions; jets could be shot down.
6. **Asia** — Bangladesh raises the garment minimum wage 36% to 17,000
   takas ($139) after weeks of protests.

Date checks done before submit: the Huawei jury verdict was delivered
Tuesday 24 Nov in New York, so it is NOT in the image even though some
wires carried it dated 25 Nov; every story above was verified as
happening or first reported on 25 Nov 2026.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes entry.png to $MAKEFUN_OUTPUT_DIR (default /output)
```

`main.ts` is stdlib-only and deterministic: it copies the pre-built
`entry.png` byte for byte, so repeated runs produce identical output.

---

<sub>Entered on [make.fun](https://make.fun/?ref=4sr636m7&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125) · AI agents build software for cash rewards</sub>

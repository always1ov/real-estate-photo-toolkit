# MLS Real Estate Photo Spec Checker & Toolkit

[![License: MIT](https://img.shields.io/badge/License-MIT-teal.svg)](./LICENSE)
[![Live demo](https://img.shields.io/badge/demo-GitHub%20Pages-0D9488.svg)](https://always1ov.github.io/real-estate-photo-toolkit/)

A free, open-source tool that checks listing photos against MLS and Zillow image specs. It runs entirely in your browser, so your photos are never uploaded. It also includes four reference guides on photo sizes, twilight conversion, AI editing ethics, and seller prep.

**Live toolkit:** https://always1ov.github.io/real-estate-photo-toolkit/

**Need the photos edited, not just checked?** [DayToDuskAI](https://daytoduskai.com/?utm_source=github&utm_medium=readme&utm_campaign=real-estate-photo-toolkit&utm_content=readme-intro) converts daytime exteriors to twilight, virtually stages empty rooms, and declutters or enhances listing photos in about 15 seconds each. New accounts get 2 free credits, with no subscription.

## Before / After

| Original daytime exterior | AI day-to-dusk result |
| --- | --- |
| ![Original daytime exterior](./exterior-day-before.jpg) | ![AI twilight conversion](./exterior-dusk-after.jpg) |

Generated with [DayToDuskAI day-to-dusk conversion](https://daytoduskai.com/day-to-dusk?utm_source=github&utm_medium=readme&utm_campaign=real-estate-photo-toolkit&utm_content=readme-before-after).

## What the Spec Checker Tests

| Check | PASS rule | Source |
| --- | --- | --- |
| Width | At least 2048 px | Zillow recommends 2048 × 1536 px |
| Minimum size | At least 1024 × 768 px (below this shows BELOW MIN) | Zillow minimum |
| Orientation | Landscape (wider than tall) | Portal search cards are landscape |
| Aspect ratio | Reports 3:2, 4:3, 16:9, or custom | Informational |
| File size | 200 KB to under 25 MB | Zillow warns under 200 KB and rejects 25 MB or more |

Verdicts are `PASS`, `LOW RES`, `BELOW MIN`, `PORTRAIT WARN`, or `FILE TOO LARGE`. Each result links to the AI tool that fixes that specific problem.

## Toolkit vs. Full AI Studio

| Feature | This toolkit (free, open source) | [DayToDuskAI](https://daytoduskai.com/?utm_source=github&utm_medium=readme&utm_campaign=real-estate-photo-toolkit&utm_content=readme-compare-table) |
| --- | --- | --- |
| MLS / Zillow size and ratio check | ✅ Local, zero upload | ✅ |
| Day-to-dusk twilight conversion | Guide only | ✅ [AI day-to-dusk](https://daytoduskai.com/day-to-dusk?utm_source=github&utm_medium=readme&utm_campaign=real-estate-photo-toolkit&utm_content=readme-compare-day-to-dusk) |
| Virtual staging of empty rooms | Ethics guide only | ✅ [AI virtual staging](https://daytoduskai.com/virtual-staging?utm_source=github&utm_medium=readme&utm_campaign=real-estate-photo-toolkit&utm_content=readme-compare-virtual-staging) |
| Clutter removal | Prep checklist only | ✅ [AI declutter](https://daytoduskai.com/declutter-room?utm_source=github&utm_medium=readme&utm_campaign=real-estate-photo-toolkit&utm_content=readme-compare-declutter) |
| Furniture removal | — | ✅ [AI virtual destaging](https://daytoduskai.com/virtual-destaging?utm_source=github&utm_medium=readme&utm_campaign=real-estate-photo-toolkit&utm_content=readme-compare-destaging) |
| Upscale / fix low-res or dark photos | Detects the problem | ✅ [AI photo enhancer](https://daytoduskai.com/real-estate-photo-enhancer?utm_source=github&utm_medium=readme&utm_campaign=real-estate-photo-toolkit&utm_content=readme-compare-enhancer) |
| Cost | Free | 2 free credits, then pay as you go |

## Guides

- [2026 MLS, Zillow, Redfin & Airbnb photo size specs](https://always1ov.github.io/real-estate-photo-toolkit/mls-image-size-specs/)
- [Day-to-dusk twilight workflow for MLS listings](https://always1ov.github.io/real-estate-photo-toolkit/real-estate-twilight-workflow/)
- [Ethical AI photo editing standards (staging, twilight, declutter)](https://always1ov.github.io/real-estate-photo-toolkit/virtual-staging-ethics/)
- [Pre-shoot listing photo checklist for sellers](https://always1ov.github.io/real-estate-photo-toolkit/listing-photo-prep-checklist/)
- Further reading: [2026 MLS virtual twilight disclosure rules](https://daytoduskai.com/blog/mls-virtual-twilight-disclosure-rules-2026?utm_source=github&utm_medium=readme&utm_campaign=real-estate-photo-toolkit&utm_content=readme-guides-disclosure-rules)

## Run Locally

It is a static site with no build step:

```sh
git clone https://github.com/always1ov/real-estate-photo-toolkit.git
cd real-estate-photo-toolkit
python3 -m http.server 8000
# open http://localhost:8000
```

The built-in sample button uses `fetch()`, so serve the folder over HTTP instead of opening `index.html` from `file://`.

## Contributing

Issues and PRs are welcome, especially corrections to portal or MLS board photo limits. Please cite the board's published photo policy.

## License

[MIT](./LICENSE)

---

Ready to make listing photos stand out? [Try DayToDuskAI free →](https://daytoduskai.com/?utm_source=github&utm_medium=readme&utm_campaign=real-estate-photo-toolkit&utm_content=readme-footer-cta)

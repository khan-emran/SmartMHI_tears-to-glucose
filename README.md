# From Tears to Glucose

A smart contact lens for needle-free diabetes monitoring. This is the website for our final project in Smart Medicine and Health Informatics (November 2026).

**Live site:** https://smart-mhi-tears-to-glucose.vercel.app
**App prototype (LensTrack):** https://yc030772.github.io/LensTrack/

## What the project is about

Tear glucose runs about ten times lower than blood glucose, so a lens sensor has to be very sensitive. Earlier attempts stalled in 2018 because tear and blood readings did not agree consistently. A 2024 human study (Park et al., Nature Communications) showed that the two track each other once each person's lag is corrected.

We propose **GlucoSight**, a concept lens built around that finding:

- a glucose electrode, as in the 2024 human study
- a tear-state electrode that detects reflex tears and pauses readings
- a battery-free design: NFC power plus a colour patch that a phone camera can read
- a one-week personal calibration in the app

GlucoSight is a concept design for education. It is not a medical device and gives no medical advice.

## What is on the site

- The problem: diabetes burden and the gap between finger-prick meters and CGM
- Research timeline from 2014 to 2026 and four sensing approaches
- Park et al. 2024 case study, with an interactive lag demo (synthetic data)
- The GlucoSight design: requirements, lens anatomy, system flow, calibration model, comparison table
- LensTrack, our app UI design, embedded as a live simulator
- A 14-day pilot study plan, forecast and risks
- Conclusion, discussion questions and 19 references
- The team: course instructor and presenters

## Project structure

```
.
├── index.html   # the whole site: HTML, CSS, JS and team photos in one file
└── README.md
```

There is no build step and no dependencies. The only external request is Google Fonts (Schibsted Grotesk and DM Mono), plus the LensTrack iframe.

## Run locally

Open `index.html` in a browser. To serve it instead:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

**Vercel**

1. Import this repository at vercel.com/new.
2. Framework Preset: **Other**. Leave the build command empty and set the output directory to `.`.
3. Deploy.

**GitHub Pages**

1. In the repository, go to Settings, then Pages.
2. Set the source to the `main` branch, root folder.

## Course instructor

Mei-Ju May Chen 陳玫如, Assistant Professor, National Taiwan University

## Presenters

| Name |
| --- |
| Emran Khan 甘宜仁 |
| Thanh Van Vo 武雲青 |
| Yichen Chen 陳弈辰 |
| Hoang Nam Phan 潘黃南 |
| Khaing Nyein Nyein Phyu 楊佳希 |

## Sources

The site draws on 19 sources, listed in full in the References section of the page. Main ones: the IDF Diabetes Atlas (11th ed.), Garg et al. 2022 on Dexcom G7, Teo et al. 2021 on diabetic retinopathy, and Park et al. 2024 on tear and blood glucose correlation.

## Disclaimer

This is a student project. Nothing here is medical advice, and the lens described is a proposal that has not been built or tested.

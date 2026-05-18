# CBSE Class 10 Grade Calculator

A fast, mobile-first web tool for CBSE Class 10 students to convert CGPA to percentage instantly. Built as a single static HTML file — no build tools, no dependencies, no server required.

**Live:** [cbse-calculator.vercel.app](https://cbse-grade-calculator.vercel.app/)

---

## What It Does

- Accepts grades (A1–E) for 5 CBSE subjects via dropdowns
- Calculates CGPA using the official CBSE formula
- Converts CGPA to approximate percentage (`CGPA × 9.5`)
- Classifies result into First Division with Distinction / First Division / Second Division / Pass
- One-click copy of results to clipboard
- Displays Google AdSense ads (top + bottom slots)

---

## Project Structure

```
cbse-grade-calculator/
└── index.html       ← entire app (HTML + CSS + JS, single file)
```

That's it. One file. Zero dependencies.


## CBSE Grade Reference

| Grade | Grade Points | Marks Range |
|---|---|---|
| A1 | 10 | 91–100 |
| A2 | 9 | 81–90 |
| B1 | 8 | 71–80 |
| B2 | 7 | 61–70 |
| C1 | 6 | 51–60 |
| C2 | 5 | 41–50 |
| D | 4 | 33–40 |
| E | 0 | 0–32 (Fail) |

**Formulas used:**

```
CGPA  = (Sum of grade points of 5 main subjects) / 5
%     = CGPA × 9.5
```

---

## Division Classification

| Percentage | Result |
|---|---|
| 75% and above | First Division with Distinction |
| 60% – 74% | First Division |
| 45% – 59% | Second Division |
| Below 45% | Pass |

---

## Performance Targets

| Metric | Target |
|---|---|
| Lighthouse Performance | 95+ |
| Lighthouse Mobile | 90+ |
| Load Time (3G) | < 1.5 seconds |
| Bundle Size | < 60 KB |
| Core Web Vitals | All green |

---

## SEO Configuration

All SEO metadata is pre-configured inside `index.html`:



<code-artifact index="0"></code-artifact>

**Target keywords:**
- `CBSE grade calculator`
- `CBSE percentage calculator`
- `CGPA to percentage CBSE`
- `Class 10 grade calculator`
- `CBSE CGPA converter`

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5 + CSS3 + Vanilla JS |
| Fonts | Google Fonts (Poppins) |
| Hosting | Vercel (free tier) |
| Ads | Google AdSense |
| Version Control | GitHub |

---

## Privacy

This tool collects **zero user data**. No cookies. No backend. No database.  
Calculation happens entirely in the browser.

---

## License

MIT License — free to use, modify, and distribute.

---

**Owner:** Krishna Thondepu
**Version:** 1.0
**Last Updated:** May 18, 2026
**Status:** Production Ready
```

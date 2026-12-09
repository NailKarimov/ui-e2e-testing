## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.25 s | 🟢 0.71 s | 🟢 34 ms | 🟢 0.073 |
| search | 97 | 🟢 1.19 s | 🟢 0.70 s | 🟢 38 ms | 🟢 0.039 |
| login | 97 | 🟢 1.19 s | 🟢 0.71 s | 🟢 41 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 63 | 🟡 6.65 s | 🟡 3.46 s | 🟡 266 ms | 🟢 0.065 |
| search | 60 | 🟡 5.73 s | 🟡 3.47 s | 🟡 438 ms | 🟢 0.065 |
| login | 62 | 🟡 5.52 s | 🟡 3.48 s | 🟡 402 ms | 🟢 0.034 |

### Interaction to Next Paint (user flow)

🟢 **INP 124 ms** (median of 3: 132, 124, 122 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 96 ms, Presentation delay 28 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

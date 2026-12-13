## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 95 | 🟢 1.25 s | 🟢 0.70 s | 🟢 27 ms | 🟢 0.073 |
| search | 97 | 🟢 1.20 s | 🟢 0.71 s | 🟢 32 ms | 🟢 0.039 |
| login | 97 | 🟢 1.19 s | 🟢 0.71 s | 🟢 40 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 64 | 🟡 6.68 s | 🟡 3.46 s | 🟡 229 ms | 🟢 0.065 |
| search | 62 | 🟡 5.69 s | 🟡 3.47 s | 🟡 368 ms | 🟢 0.065 |
| login | 62 | 🟡 5.56 s | 🟡 3.49 s | 🟡 395 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 120 ms** (median of 3: 119, 120, 121 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 91 ms, Presentation delay 29 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

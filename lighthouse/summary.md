## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 95 | 🟢 1.26 s | 🟢 0.69 s | 🟢 46 ms | 🟢 0.075 |
| search | 97 | 🟢 1.19 s | 🟢 0.71 s | 🟢 38 ms | 🟢 0.039 |
| login | 96 | 🟢 1.19 s | 🟢 0.74 s | 🟢 57 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 64 | 🟡 6.68 s | 🟡 3.46 s | 🟡 245 ms | 🟢 0.065 |
| search | 60 | 🟡 5.85 s | 🟡 3.47 s | 🟡 426 ms | 🟢 0.065 |
| login | 61 | 🟡 5.55 s | 🟡 3.49 s | 🟡 438 ms | 🟢 0.034 |

### Interaction to Next Paint (user flow)

🟢 **INP 132 ms** (median of 3: 140, 131, 132 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 103 ms, Presentation delay 29 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

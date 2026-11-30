## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 95 | 🟢 1.26 s | 🟢 0.69 s | 🟢 44 ms | 🟢 0.075 |
| search | 97 | 🟢 1.17 s | 🟢 0.70 s | 🟢 23 ms | 🟢 0.041 |
| login | 97 | 🟢 1.16 s | 🟢 0.71 s | 🟢 30 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 66 | 🟡 6.74 s | 🟡 3.46 s | 🟡 214 ms | 🟢 0.002 |
| search | 62 | 🟡 5.85 s | 🟡 3.47 s | 🟡 371 ms | 🟢 0.065 |
| login | 63 | 🟡 5.56 s | 🟡 3.48 s | 🟡 375 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 121 ms** (median of 3: 125, 118, 121 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 1 ms, Processing duration 93 ms, Presentation delay 28 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

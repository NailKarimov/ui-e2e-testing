## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 95 | 🟢 1.30 s | 🟢 0.70 s | 🟢 44 ms | 🟢 0.073 |
| search | 97 | 🟢 1.17 s | 🟢 0.71 s | 🟢 31 ms | 🟢 0.039 |
| login | 97 | 🟢 1.17 s | 🟢 0.71 s | 🟢 44 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 64 | 🟡 6.67 s | 🟡 3.46 s | 🟡 224 ms | 🟢 0.065 |
| search | 60 | 🟡 5.71 s | 🟡 3.47 s | 🟡 418 ms | 🟢 0.065 |
| login | 62 | 🟡 5.54 s | 🟡 3.48 s | 🟡 404 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 124 ms** (median of 3: 126, 120, 124 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 93 ms, Presentation delay 30 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

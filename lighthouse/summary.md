## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.25 s | 🟢 0.69 s | 🟢 35 ms | 🟢 0.073 |
| search | 97 | 🟢 1.19 s | 🟢 0.71 s | 🟢 37 ms | 🟢 0.039 |
| login | 97 | 🟢 1.19 s | 🟢 0.71 s | 🟢 49 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 64 | 🟡 6.64 s | 🟡 3.46 s | 🟡 235 ms | 🟢 0.065 |
| search | 60 | 🟡 5.74 s | 🟡 3.47 s | 🟡 413 ms | 🟢 0.065 |
| login | 62 | 🟡 5.47 s | 🟡 3.48 s | 🟡 422 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 115 ms** (median of 3: 121, 114, 115 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 86 ms, Presentation delay 29 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

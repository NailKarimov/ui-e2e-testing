## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.23 s | 🟢 0.69 s | 🟢 6 ms | 🟢 0.073 |
| search | 97 | 🟢 1.14 s | 🟢 0.69 s | 🟢 7 ms | 🟢 0.041 |
| login | 97 | 🟢 1.10 s | 🟢 0.85 s | 🟢 13 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 68 | 🟡 6.54 s | 🟡 3.46 s | 🟢 120 ms | 🟢 0.065 |
| search | 68 | 🟡 5.61 s | 🟡 3.46 s | 🟢 195 ms | 🟢 0.065 |
| login | 68 | 🟡 5.41 s | 🟡 3.47 s | 🟡 246 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 99 ms** (median of 3: 103, 99, 82 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 75 ms, Presentation delay 23 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

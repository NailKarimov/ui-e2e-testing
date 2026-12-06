## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.24 s | 🟢 0.69 s | 🟢 13 ms | 🟢 0.073 |
| search | 97 | 🟢 1.15 s | 🟢 0.70 s | 🟢 11 ms | 🟢 0.039 |
| login | 97 | 🟢 1.11 s | 🟢 0.73 s | 🟢 26 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 67 | 🟡 6.59 s | 🟡 3.46 s | 🟢 161 ms | 🟢 0.065 |
| search | 64 | 🟡 5.66 s | 🟡 3.46 s | 🟡 316 ms | 🟢 0.065 |
| login | 66 | 🟡 5.45 s | 🟡 3.48 s | 🟡 292 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 105 ms** (median of 3: 119, 105, 95 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 1 ms, Processing duration 82 ms, Presentation delay 22 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

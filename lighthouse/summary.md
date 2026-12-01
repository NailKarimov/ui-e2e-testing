## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 95 | 🟢 1.22 s | 🟢 0.85 s | 🟢 0 ms | 🟢 0.075 |
| search | 98 | 🟢 1.13 s | 🟢 0.69 s | 🟢 5 ms | 🟢 0.039 |
| login | 97 | 🟢 1.13 s | 🟢 0.70 s | 🟢 14 ms | 🟢 0.016 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 68 | 🟡 6.59 s | 🟡 3.46 s | 🟢 112 ms | 🟢 0.065 |
| search | 68 | 🟡 5.56 s | 🟡 3.46 s | 🟢 194 ms | 🟢 0.065 |
| login | 70 | 🟡 5.24 s | 🟡 3.47 s | 🟢 193 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 82 ms** (median of 3: 86, 82, 80 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 1 ms, Processing duration 61 ms, Presentation delay 20 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

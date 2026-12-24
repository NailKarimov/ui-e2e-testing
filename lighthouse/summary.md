## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.23 s | 🟢 0.69 s | 🟢 17 ms | 🟢 0.075 |
| search | 98 | 🟢 1.12 s | 🟢 0.70 s | 🟢 4 ms | 🟢 0.039 |
| login | 98 | 🟢 1.11 s | 🟢 0.70 s | 🟢 14 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 68 | 🟡 6.70 s | 🟡 3.46 s | 🟢 133 ms | 🟢 0.065 |
| search | 67 | 🟡 5.60 s | 🟡 3.46 s | 🟡 237 ms | 🟢 0.065 |
| login | 68 | 🟡 5.42 s | 🟡 3.47 s | 🟡 243 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 96 ms** (median of 3: 97, 96, 90 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 75 ms, Presentation delay 21 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

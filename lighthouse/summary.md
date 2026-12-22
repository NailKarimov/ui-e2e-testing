## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.22 s | 🟢 0.70 s | 🟢 8 ms | 🟢 0.075 |
| search | 97 | 🟢 1.14 s | 🟢 0.70 s | 🟢 5 ms | 🟢 0.039 |
| login | 98 | 🟢 1.12 s | 🟢 0.70 s | 🟢 10 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 68 | 🟡 6.61 s | 🟡 3.46 s | 🟢 125 ms | 🟢 0.065 |
| search | 68 | 🟡 5.59 s | 🟡 3.47 s | 🟡 214 ms | 🟢 0.065 |
| login | 69 | 🟡 5.39 s | 🟡 3.47 s | 🟡 217 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 86 ms** (median of 3: 86, 85, 87 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 66 ms, Presentation delay 20 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

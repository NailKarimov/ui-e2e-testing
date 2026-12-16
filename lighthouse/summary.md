## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 95 | 🟢 1.26 s | 🟢 0.69 s | 🟢 37 ms | 🟢 0.075 |
| search | 97 | 🟢 1.18 s | 🟢 0.70 s | 🟢 36 ms | 🟢 0.039 |
| login | 97 | 🟢 1.22 s | 🟢 0.72 s | 🟢 49 ms | 🟢 0.016 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 62 | 🟡 6.67 s | 🟡 3.46 s | 🟡 290 ms | 🟢 0.065 |
| search | 60 | 🟡 5.72 s | 🟡 3.47 s | 🟡 422 ms | 🟢 0.065 |
| login | 62 | 🟡 5.58 s | 🟡 3.49 s | 🟡 398 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 116 ms** (median of 3: 116, 122, 116 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 1 ms, Processing duration 90 ms, Presentation delay 26 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

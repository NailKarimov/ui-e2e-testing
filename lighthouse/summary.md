## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.23 s | 🟢 0.69 s | 🟢 4 ms | 🟢 0.073 |
| search | 98 | 🟢 1.12 s | 🟢 0.69 s | 🟢 2 ms | 🟢 0.041 |
| login | 97 | 🟢 1.13 s | 🟢 0.85 s | 🟢 12 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 68 | 🟡 6.67 s | 🟡 3.46 s | 🟢 109 ms | 🟢 0.065 |
| search | 68 | 🟡 5.72 s | 🟡 3.46 s | 🟢 190 ms | 🟢 0.065 |
| login | 68 | 🟡 5.40 s | 🟡 3.47 s | 🟡 222 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 84 ms** (median of 3: 85, 84, 82 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 1 ms, Processing duration 62 ms, Presentation delay 21 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

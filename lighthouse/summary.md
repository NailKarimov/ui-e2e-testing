## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.23 s | 🟢 0.69 s | 🟢 5 ms | 🟢 0.073 |
| search | 97 | 🟢 1.13 s | 🟢 0.69 s | 🟢 4 ms | 🟢 0.041 |
| login | 98 | 🟢 1.06 s | 🟢 0.70 s | 🟢 8 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 68 | 🟡 6.69 s | 🟡 3.46 s | 🟢 128 ms | 🟢 0.065 |
| search | 68 | 🟡 5.74 s | 🟡 3.46 s | 🟡 208 ms | 🟢 0.065 |
| login | 68 | 🟡 5.28 s | 🟡 3.47 s | 🟡 249 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 92 ms** (median of 3: 83, 92, 103 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 65 ms, Presentation delay 26 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.24 s | 🟢 0.69 s | 🟢 12 ms | 🟢 0.073 |
| search | 97 | 🟢 1.15 s | 🟢 0.70 s | 🟢 10 ms | 🟢 0.039 |
| login | 97 | 🟢 1.14 s | 🟢 0.70 s | 🟢 29 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 67 | 🟡 6.58 s | 🟡 3.46 s | 🟢 178 ms | 🟢 0.065 |
| search | 66 | 🟡 5.62 s | 🟡 3.46 s | 🟡 268 ms | 🟢 0.065 |
| login | 67 | 🟡 5.42 s | 🟡 3.47 s | 🟡 279 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 101 ms** (median of 3: 111, 99, 101 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 1 ms, Processing duration 73 ms, Presentation delay 27 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

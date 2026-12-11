## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 95 | 🟢 1.24 s | 🟢 0.70 s | 🟢 22 ms | 🟢 0.075 |
| search | 97 | 🟢 1.16 s | 🟢 0.70 s | 🟢 26 ms | 🟢 0.039 |
| login | 97 | 🟢 1.19 s | 🟢 0.72 s | 🟢 32 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 65 | 🟡 6.77 s | 🟡 3.46 s | 🟡 202 ms | 🟢 0.065 |
| search | 63 | 🟡 5.68 s | 🟡 3.47 s | 🟡 341 ms | 🟢 0.065 |
| login | 64 | 🟡 5.47 s | 🟡 3.48 s | 🟡 345 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 111 ms** (median of 3: 113, 111, 104 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 84 ms, Presentation delay 27 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.23 s | 🟢 0.69 s | 🟢 11 ms | 🟢 0.073 |
| search | 97 | 🟢 1.14 s | 🟢 0.70 s | 🟢 12 ms | 🟢 0.041 |
| login | 97 | 🟢 1.08 s | 🟢 0.86 s | 🟢 20 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 68 | 🟡 6.72 s | 🟡 3.46 s | 🟢 122 ms | 🟢 0.065 |
| search | 69 | 🟡 5.55 s | 🟡 3.46 s | 🟢 182 ms | 🟢 0.065 |
| login | 68 | 🟡 5.24 s | 🟡 3.47 s | 🟡 238 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 93 ms** (median of 3: 85, 94, 93 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 71 ms, Presentation delay 22 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

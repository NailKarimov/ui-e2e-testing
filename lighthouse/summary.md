## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.22 s | 🟢 0.69 s | 🟢 12 ms | 🟢 0.073 |
| search | 98 | 🟢 1.13 s | 🟢 0.69 s | 🟢 7 ms | 🟢 0.039 |
| login | 97 | 🟢 1.11 s | 🟢 0.71 s | 🟢 14 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 68 | 🟡 6.61 s | 🟡 3.46 s | 🟢 121 ms | 🟢 0.065 |
| search | 68 | 🟡 5.73 s | 🟡 3.46 s | 🟢 191 ms | 🟢 0.065 |
| login | 70 | 🟡 5.24 s | 🟡 3.47 s | 🟢 194 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 80 ms** (median of 3: 81, 78, 80 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 61 ms, Presentation delay 19 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.24 s | 🟢 0.69 s | 🟢 31 ms | 🟢 0.073 |
| search | 97 | 🟢 1.18 s | 🟢 0.70 s | 🟢 31 ms | 🟢 0.039 |
| login | 97 | 🟢 1.13 s | 🟢 0.71 s | 🟢 34 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 66 | 🟡 6.65 s | 🟡 3.46 s | 🟢 198 ms | 🟢 0.065 |
| search | 62 | 🟡 5.84 s | 🟡 3.49 s | 🟡 354 ms | 🟢 0.065 |
| login | 63 | 🟡 5.40 s | 🟡 3.48 s | 🟡 400 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 119 ms** (median of 3: 126, 119, 117 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 91 ms, Presentation delay 28 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

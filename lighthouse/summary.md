## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 95 | 🟢 1.24 s | 🟢 0.69 s | 🟢 26 ms | 🟢 0.073 |
| search | 97 | 🟢 1.17 s | 🟢 0.70 s | 🟢 25 ms | 🟢 0.039 |
| login | 97 | 🟢 1.17 s | 🟢 0.71 s | 🟢 33 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 66 | 🟡 6.66 s | 🟡 3.46 s | 🟢 199 ms | 🟢 0.002 |
| search | 63 | 🟡 5.69 s | 🟡 3.47 s | 🟡 359 ms | 🟢 0.002 |
| login | 64 | 🟡 5.37 s | 🟡 3.48 s | 🟡 340 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 114 ms** (median of 3: 114, 112, 114 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 85 ms, Presentation delay 28 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

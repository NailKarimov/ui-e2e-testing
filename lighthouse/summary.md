## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.25 s | 🟢 0.69 s | 🟢 29 ms | 🟢 0.073 |
| search | 97 | 🟢 1.16 s | 🟢 0.70 s | 🟢 27 ms | 🟢 0.039 |
| login | 97 | 🟢 1.18 s | 🟢 0.72 s | 🟢 39 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 64 | 🟡 6.66 s | 🟡 3.46 s | 🟡 242 ms | 🟢 0.065 |
| search | 60 | 🟡 5.70 s | 🟡 3.47 s | 🟡 435 ms | 🟢 0.065 |
| login | 62 | 🟡 5.48 s | 🟡 3.48 s | 🟡 417 ms | 🟢 0.034 |

### Interaction to Next Paint (user flow)

🟢 **INP 120 ms** (median of 3: 126, 120, 120 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 91 ms, Presentation delay 29 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

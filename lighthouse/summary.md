## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 95 | 🟢 1.26 s | 🟢 0.69 s | 🟢 51 ms | 🟢 0.073 |
| search | 97 | 🟢 1.21 s | 🟢 0.71 s | 🟢 38 ms | 🟢 0.039 |
| login | 97 | 🟢 1.19 s | 🟢 0.72 s | 🟢 49 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 62 | 🟡 6.86 s | 🟡 3.47 s | 🟡 299 ms | 🟢 0.065 |
| search | 58 | 🟡 5.75 s | 🟡 3.47 s | 🟡 500 ms | 🟢 0.065 |
| login | 61 | 🟡 5.53 s | 🟡 3.50 s | 🟡 456 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 148 ms** (median of 3: 150, 146, 148 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 116 ms, Presentation delay 32 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

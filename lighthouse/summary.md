## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 96 | 🟢 1.25 s | 🟢 0.69 s | 🟢 45 ms | 🟢 0.073 |
| search | 97 | 🟢 1.16 s | 🟢 0.70 s | 🟢 37 ms | 🟢 0.039 |
| login | 97 | 🟢 1.21 s | 🟢 0.72 s | 🟢 59 ms | 🟢 0.018 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 64 | 🟡 6.66 s | 🟡 3.46 s | 🟡 246 ms | 🟢 0.065 |
| search | 59 | 🟡 5.71 s | 🟡 3.47 s | 🟡 456 ms | 🟢 0.065 |
| login | 61 | 🟡 5.55 s | 🟡 3.48 s | 🟡 425 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 118 ms** (median of 3: 118, 117, 123 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 89 ms, Presentation delay 29 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

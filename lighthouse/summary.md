## Performance: Lighthouse CI (median of 3 runs)

### desktop

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 95 | 🟢 1.27 s | 🟢 0.69 s | 🟢 48 ms | 🟢 0.073 |
| search | 97 | 🟢 1.19 s | 🟢 0.71 s | 🟢 33 ms | 🟢 0.039 |
| login | 97 | 🟢 1.13 s | 🟢 0.71 s | 🟢 45 ms | 🟢 0.016 |

### mobile

| Page | Score | LCP | FCP | TBT | CLS |
|---|---:|---:|---:|---:|---:|
| home | 63 | 🟡 6.68 s | 🟡 3.46 s | 🟡 260 ms | 🟢 0.065 |
| search | 60 | 🟡 5.69 s | 🟡 3.47 s | 🟡 419 ms | 🟢 0.065 |
| login | 63 | 🟡 5.54 s | 🟡 3.48 s | 🟡 383 ms | 🟢 0.035 |

### Interaction to Next Paint (user flow)

🟢 **INP 127 ms** (median of 3: 127, 137, 127 ms; target 200, ceiling 300)

Slowest interaction: `div.search-area > app-mat-search-bar#searchQuery > div.search-container > input.ng-untouched` — Input delay 0 ms, Processing duration 97 ms, Presentation delay 30 ms

🟢 meets the Core Web Vitals target · 🟡 misses the target, within the ceiling · 🔴 over the ceiling (the build fails)

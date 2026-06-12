# margin-demo

An interactive, single-page explainer that teaches **profit maximization through
marginal analysis**. Drag four sliders for demand and cost, and watch the
revenue/cost/profit curves — and the marginal curves — update live, so you can
see *why* profit is maximized where marginal revenue equals marginal cost.

Built for smart colleagues who aren't economists. Plain language, one idea at a
time. The whole thing is one self-contained `index.html` — no build step, no
framework, no backend.

To help it teach:

- **Example presets** (Coffee cart, Software seat, Concert tickets, Handmade
  goods) load real-world scenarios into the sliders with a one-line story, so
  the abstract parameters become something recognizable.
- Both charts share a single dashed **"best quantity" marker line** that tracks
  the optimum as you drag — so you can see the profit gap is widest and the
  MR/MC lines cross at the *same* quantity.
- A live plain-English **readout** under the result cards narrates what the
  current numbers mean.

## Screenshot

<!-- Replace with a real screenshot once deployed -->
![margin-demo screenshot](screenshot.png)

## The model

Linear demand, linear cost, with four parameters:

| Symbol | Name | Default |
|--------|------|---------|
| `a` | choke price (price where demand → 0) | 100 |
| `b` | demand slope | 2 |
| `F` | fixed cost | 200 |
| `c` | unit (variable) cost | 20 |

```
p(q)  = a − b·q          demand (price)
R(q)  = a·q − b·q²        revenue
C(q)  = F + c·q           cost
P(q)  = R(q) − C(q)       profit
MR(q) = a − 2b·q          marginal revenue
MC(q) = c                 marginal cost
MP(q) = a − 2b·q − c      marginal profit

q* = (a − c) / (2b)       profit-maximizing quantity (clamped ≥ 0)
```

With the defaults: **q\* = 20, p\* = $60, max profit = $600, MR = MC at $20.**

Note that fixed cost `F` shifts profit but never changes `q*` — poking the
sliders to see what moves (and what doesn't) is exactly what *sensitivity
analysis* means.

## Run locally

Just open the file:

```
open index.html      # macOS
```

Or double-click `index.html` in your file browser. The only external dependency
is Chart.js, loaded from a CDN, so you need an internet connection the first
time.

## Deploy to GitHub Pages

1. Create a public repo named `margin-demo` and push `index.html` + `README.md`
   to the `main` branch.
2. Repo **Settings → Pages → Build and deployment → Source: Deploy from a
   branch → `main` / `root` → Save**.
3. The site goes live at `https://<username>.github.io/margin-demo/` within a
   minute or two.

## Built with

- [Chart.js v4](https://www.chartjs.org/) for the line charts.
- Vanilla HTML/CSS/JS — no framework.
- Light and dark mode via CSS custom properties.

## License

[MIT](LICENSE)

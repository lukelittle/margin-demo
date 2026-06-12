# margin-demo

An interactive, single-page explainer that teaches **how a business picks the
quantity that maximizes profit** — and *why* that quantity is the one where the
next unit you make earns exactly what it costs.

Built for smart colleagues who aren't economists. Plain language, one idea at a
time. The whole thing is one self-contained `index.html` — no build step, no
framework, no backend. **[Open the live demo →](https://lukelittle.github.io/margin-demo/)**

This README teaches the concept on its own. The app lets you *feel* it by
dragging sliders.

---

## The idea in one sentence

> Keep making units while the next one earns more than it costs. Stop the moment
> they're equal.

That's it. Everything below is just making that sentence precise and showing why
it gives the right answer.

## Why "the next unit" is the trick

The hard-sounding question is *"how many units should I make?"* — a single big
decision with thousands of options. Marginal analysis replaces it with a stack
of tiny, obvious decisions:

- *Should I make the 1st unit?* It earns a lot, costs a little → **yes.**
- *The 10th?* Still earns more than it costs → **yes.**
- *The 21st?* Now it costs more than it earns → **no, stop.**

"Marginal" is just economist-speak for **"from the next one."** Marginal revenue
(MR) is what the next unit adds to your income; marginal cost (MC) is what it
adds to your spending. Make the unit whenever **MR > MC**.

## Walk through it with real numbers

Take the app's default scenario: you can charge **$100** when you sell almost
nothing, the price drops **$2** for every extra unit the market has to absorb,
and each unit costs **$20** to make.

Because the price falls as you sell more, each additional unit brings in a little
less than the last. Marginal cost stays flat at $20. So the table looks like
this:

| Units made | MR — the next unit earns | MC — the next unit costs | Make it? |
|-----------:|-------------------------:|-------------------------:|:---------|
| 1st        | $96                      | $20                      | ✅ easily |
| 10th       | $60                      | $20                      | ✅ still worth it |
| 19th       | $24                      | $20                      | ✅ just barely |
| **20th**   | **$20**                  | **$20**                  | **break-even — the stopping point** |
| 21st       | $16                      | $20                      | ❌ loses $4 |
| 25th       | $0                       | $20                      | ❌ loses $20 |

So you make **20 units**. Sell them at **$60** each (that's the price the demand
curve gives you at 20 units), and you clear **$600** in profit. Push to 21 units
and you've made a unit that lost money — total profit *falls*. That's why 20 is
the peak, not a number you reached by trying all of them.

## Why "marginal revenue = marginal cost" is the rule

Look at the 20th unit above: MR and MC are both $20. That's not a coincidence,
it's the definition of the stopping point.

- While **MR > MC**, the next unit adds to profit — so you haven't gone far enough.
- Once **MR < MC**, the next unit subtracts from profit — so you've gone too far.
- The boundary between "not far enough" and "too far" is exactly **MR = MC**.

On the app's second chart you can watch the MR line slope down and cross the flat
MC line at precisely the best quantity. On the first chart, that same quantity is
where the gap between the revenue hump and the cost line is widest — the two
pictures are telling the same story.

## The surprise: fixed costs don't change the answer

There are two kinds of cost:

- **Variable cost** (`c`): what each *additional* unit costs. This is part of
  every "make the next one?" decision, so it absolutely moves the answer — raise
  it and the best quantity drops.
- **Fixed cost** (`F`): rent, equipment, the things you pay whether you make 1
  unit or 1,000. It never appears in a "make the next one?" decision, because the
  next unit doesn't change it.

So raising the fixed cost lowers your *total* profit but leaves the best quantity
and price **exactly where they were**. Try it in the app: drag the *Fixed cost*
slider and watch the q\* and price cards sit perfectly still while max profit
falls. (This is also why economists say a sunk cost shouldn't change your
decision — it's the same idea.)

## The one formula worth remembering

All of the above collapses to a single line. The profit-maximizing quantity is:

```
q* = (a − c) / (2b)
```

where `a` is the most anyone will pay, `c` is the cost per unit, and `b` is how
fast the price falls as you sell more. Plug in the defaults: `(100 − 20) / (2·2)
= 20`. Notice what's *missing* from that formula: `F`, the fixed cost. It isn't
there because, as we just saw, it can't change the answer.

## Try it yourself

Open the app and start with a **preset** — each is a different real-world shape:

- **Coffee cart** — cheap to make, low overhead, thin margins → you win on volume.
- **Software seat** — nearly free to serve one more user but huge fixed costs →
  the clearest demonstration that big fixed costs dent profit without moving q\*.
- **Concert tickets** — people will pay a lot, but demand drops off fast → you
  stop well short of filling the hall.
- **Handmade goods** — expensive per unit → a small batch at a high price.

Then drag the sliders one at a time and notice what moves and what doesn't.
Changing one input to see how the answer responds *is* what people mean by
**sensitivity analysis**.

---

## Reference: the model

Linear demand, linear cost, four parameters:

| Symbol | Name | Default | Range |
|--------|------|---------|-------|
| `a` | choke price (price where demand → 0) | 100 | 40–160 |
| `b` | demand slope (how fast price falls) | 2 | 1–5 |
| `F` | fixed cost | 200 | 0–600 |
| `c` | unit (variable) cost | 20 | 0–80 |

```
p(q)  = a − b·q          demand (the price you can charge at quantity q)
R(q)  = a·q − b·q²        revenue   = p · q
C(q)  = F + c·q           cost      = fixed + per-unit
P(q)  = R(q) − C(q)       profit    = revenue − cost
MR(q) = a − 2b·q          marginal revenue (the slope of R)
MC(q) = c                 marginal cost (constant here)
MP(q) = a − 2b·q − c      marginal profit = MR − MC

q* = (a − c) / (2b)       profit-maximizing quantity (clamped ≥ 0)
```

With the defaults: **q\* = 20, p\* = $60, max profit = $600, MR = MC at $20.**

## Run locally

Just open the file — double-click `index.html`, or:

```
open index.html      # macOS
```

The only external dependency is Chart.js, loaded from a CDN, so you need an
internet connection the first time.

## Deploy to GitHub Pages

1. Push `index.html` + `README.md` to the `main` branch of a public repo.
2. Repo **Settings → Pages → Build and deployment → Source: Deploy from a
   branch → `main` / `root` → Save**.
3. The site goes live at `https://<username>.github.io/margin-demo/` within a
   minute or two.

## Built with

- [Chart.js v4](https://www.chartjs.org/) for the line charts.
- Vanilla HTML/CSS/JS — no framework, no build step.
- Light and dark mode via CSS custom properties.

## License

[MIT](LICENSE)

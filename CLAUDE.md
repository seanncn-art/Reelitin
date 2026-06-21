# Big Island Poke Co. — Operations & P&L App

A mobile-friendly web app to run a Hawaiian poke food-truck / pop-up business.
The crew logs each event from their phones during service; the owner tracks
profit, sees which venues perform, and decides how much fish to buy.

**Operating name:** Kawena & Makoa · **Brand:** Big Island Poke Co.

---

## Tech choices (and why — written for a non-developer)

- **One self-contained `index.html` file, plain HTML/CSS/JavaScript.** No build
  step, no Node, no `npm install`. You can open it on any phone instantly and it
  just works. Easiest possible thing to run and maintain.
- **Data is stored on the device** (the browser's `localStorage`) for Phase 1.
  No account or internet needed to use it. There's an Export/Restore backup
  button in Settings so nothing is ever truly stuck on one phone.
- **Installable to the home screen (PWA).** `manifest.webmanifest` + `sw.js`
  let you "Add to Home Screen" so it opens like a real app, even offline.
- **All data access goes through one `Store` object** in `index.html`. That's
  deliberate: in Phase 3 we swap that one object for Supabase (cloud + login)
  and the rest of the app is untouched. No rewrite.

> Phase 1 is intentionally local-only. **Shared cloud data + logins come in
> Phase 3** (the brief scopes it that way), at which point we add Supabase and
> deploy to Vercel/Netlify.

---

## Files

| File | What it is |
|------|------------|
| `index.html` | The entire app (UI + logic + the `Store` data layer). |
| `manifest.webmanifest` | Lets phones install it to the home screen. |
| `sw.js` | Service worker — makes it open offline. |
| `icon.svg` | App icon. |
| `reel-it-in.html` + `*.mp3` | An unrelated old game that was already in this repo. Kept, not deleted. |

---

## Business constants (pre-loaded; editable in the Settings screen)

| Constant | Default |
|----------|---------|
| Kit cost (Norpac all-in poke kit) | **$18.95 / lb** |
| Fish per bowl | **6 oz** |
| Bowl sell price | **$24.95** |
| Rice / veg / toppings | **$1.75 / bowl** |
| Packaging | **$0.50 / bowl** |
| Card processing fee | **2.9% of sale** |
| Kit shelf life | **5 days** |
| Truck cold-hold capacity | **300 lb / load** |
| Wasabi Tobikko price premium | editable (default $2.00) |
| Events per month (for fixed-cost allocation) | editable (default 12) |

**Menu SKUs:** Shoyu, Spicy Ahi, Wasabi Tobikko · **Sides:** Limu Poke, Pickled Ogo

**Monthly fixed costs (editable lines):** Truck loan **$1,259**, Labor, Insurance,
Fuel, Propane/Generator, Commissary, Maintenance reserve, Permits.

**Look & feel:** deep ocean blue + teal, warm **coral = profit** accent. Clean,
operator-focused — a financial tool, not a cutesy tropical theme.

---

## How the per-event P&L is calculated

```
revenue            = entered gross sales, or (bowls × bowl price) if left blank
fish COGS          = lbs sold × kit cost ($/lb)
toppings           = bowls × toppings/bowl
packaging          = bowls × packaging/bowl
card fee           = revenue × card fee %
contribution margin= revenue − fish COGS − toppings − packaging − card fee
fixed cost share   = (total monthly fixed costs) ÷ (events per month)
NET PROFIT         = contribution margin − fixed cost share
food cost %        = (fish COGS + toppings) ÷ revenue
spoilage $         = lbs spoiled/comped × kit cost
```

"Events per month" is how a monthly fixed cost gets fairly charged to a single
event. Change it in Settings to match how busy a typical month is.

---

## Phases

- **Phase 1 (DONE — test this):** Add Event, automatic per-event P&L, season
  dashboard. Plus Venues + Settings screens (needed to hold the data).
- **Phase 2:** Demand-by-venue + recommended load, forward Projections
  calculator, Buy/Loading planner with the 300 lb limit and 5-day FIFO countdown.
  *(Owner has a working projections calculator to drop in as a reference.)*
- **Phase 3:** Logins + multiple users with shared cloud data (Supabase), and
  web deploy (Vercel/Netlify) so it's usable from any phone via a link.

---

## How to run it (Phase 1)

It's a static site — no install. Pick one:

1. **Quickest local test:** open `index.html` in a phone or desktop browser.
2. **Local server (recommended, makes "install to home screen" work):**
   ```
   cd path/to/this/folder
   python3 -m http.server 8000
   ```
   Then open `http://<your-computer-ip>:8000` on your phone (same Wi-Fi).
3. **Put it online (free):** drag this folder onto https://app.netlify.com/drop,
   or connect the repo to Vercel. You get a phone-friendly link in seconds.

To ship an update later: edit `index.html`, bump the `CACHE` name in `sw.js`
(e.g. `bipc-v1` → `bipc-v2`) so phones fetch the new version, commit, and
redeploy.

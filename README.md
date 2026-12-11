# Commute Carbon Calculator · Smaller Footprint Co (Good Steps)

A small, fast web calculator that estimates the yearly CO₂ from how a person travels: their daily commute (including mixed trips such as auto + metro) and the last-mile delivery trips from their online orders (food, 10-minute grocery, parcels and returns). It suggests easy swaps with estimated savings.

- **No frameworks, no tracking, no build step.** Plain HTML, CSS and JavaScript (about 30 KB in total), so it loads quickly and uses very little energy.
- **Private by design.** Nothing typed leaves the browser. Inputs are remembered only in the visitor's own browser.
- **Indian emission factors first.** Mostly TERI (Delhi data) and India's CEA grid factor; UK government factors only where no Indian figure is published.

> **Disclaimer:** Results are estimates based on average emission factors for each mode. Real emissions vary with the vehicle, its age and fuel, traffic, occupancy and route. The calculator is for awareness and comparison only. It is not a certified carbon assessment and should not be used for official reporting or offsetting.

## Files

| Path | What it does |
| --- | --- |
| `index.html` | The page |
| `css/styles.css` | Look and feel (Smaller Footprint colours) |
| `js/factors.js` | **All emission factors and their sources.** Edit this file to update numbers |
| `js/calc.js` | The maths (no page code, so it can be tested) |
| `js/app.js` | Connects the form to the maths and draws the results |
| `tests/calc.test.js` | Automatic checks of the maths |
| `.github/workflows/test.yml` | Runs the checks on GitHub every time you save a change |

## Emission factors

| Mode | g CO₂ per km | Basis | Source |
| --- | --- | --- | --- |
| Walk or cycle | 0 | per person | — |
| Metro / suburban train | 25 | per passenger-km | TERI (midpoint of 20.7–29.3) |
| City bus | 29.5 | per passenger-km | TERI |
| E-rickshaw / electric auto | 31.7 | per passenger-km | 61 Wh/km (LBNL) × 0.727 kg/kWh (CEA) ÷ 1.4 passengers |
| Auto-rickshaw (CNG) | 64.1 | per passenger-km | TERI |
| Electric scooter | 24 | per vehicle-km | 33 Wh/km (LBNL) × 0.727 kg/kWh (CEA) |
| Two-wheeler (petrol) | 41.3 | per vehicle-km | TERI |
| Electric car | 95.2 | per vehicle-km | 131 Wh/km (ICCT 2025 average) × 0.727 kg/kWh (CEA) |
| App cab / taxi | 114.4 | per vehicle-km | TERI 98.58 × 1.16 occupancy |
| Car (petrol / diesel / CNG) | 140.4 | per vehicle-km | TERI 87.73 × 1.6 occupancy |

**Online orders (g CO₂ per order, last-mile delivery only)**

| Order type | g per order | Source / assumption |
|---|---|---|
| Food delivery | 330 | Assumed 4 km each way on a petrol two-wheeler × 41.3 g/km (TERI). Zomato starts distance fees at 4 km; no official average is published |
| 10-minute grocery | 165 | About 2 km each way (Blinkit: average trip under 2 km) × 41.3 g/km |
| E-commerce parcel | 285 | Stand.earth (2022), India average per delivery |
| Return pickup | 285 | Assumed one extra pickup trip |

"Per vehicle-km" factors are divided by the number of people sharing the vehicle. Electric-vehicle factors exclude charging losses and battery manufacturing.

Sources:
- TERI: https://teriin.org/sites/default/transport/Per_passenger_emission_in_Delhi_Different_Modes.pdf
- CEA CO₂ Baseline Database v20.0: https://cea.nic.in/cdm-co2-baseline-database/?lang=en
- Saxena, Gopal & Phadke (LBNL), Applied Energy 115 (2014): https://ideas.repec.org/a/eee/appene/v115y2014icp582-590.html
- ICCT 2025 automaker rating (via Rest of World): https://restofworld.org/2026/indian-evs-beat-tesla-byd-icct-efficiency-ranking/
- UK DESNZ conversion factors: https://www.gov.uk/government/collections/government-conversion-factors-for-company-reporting
- UK ORR Rail environment: https://dataportal.orr.gov.uk/statistics/infrastructure-and-emissions/rail-emissions

## Put it online with GitHub Pages (free, about 15 minutes)

You need a free GitHub account. No coding tools are needed: everything can be done in the browser.

1. **Create the repository.** Sign in at github.com. Click **+** (top right) → **New repository**. Name it `commute-carbon-calculator`. Choose **Public** (GitHub Pages is free for public repositories). Tick **Add a README file**. Click **Create repository**.
   - Using the company account? Create it under the Smaller Footprint organisation instead of a personal account (**+** → **New organization** if you don't have one yet).
2. **Upload the files.** In the new repository click **Add file** → **Upload files**. Unzip the folder you received and drag **everything inside it** (including the `css`, `js`, `tests` and `.github` folders) into the upload box. Type a short message such as "First version" and click **Commit changes**.
   - If the hidden `.github` folder doesn't upload by dragging, skip it: the site still works. It only runs the automatic checks.
3. **Switch on GitHub Pages.** Go to **Settings** → **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, **Branch** to `main` and folder to `/ (root)`. Click **Save**.
4. **Open your site.** After a minute or two, refresh the Pages settings. You'll see a link like `https://<your-account>.github.io/commute-carbon-calculator/`. Open it and test it on a phone too.
5. **Check the automatic tests.** Open the **Actions** tab. A green tick next to "Test calculator" means the maths checks passed.

### Use your own web address (optional)

1. In your domain provider's settings, add a `CNAME` record, for example `calculator.smallerfootprint.co` pointing to `<your-account>.github.io`.
2. In GitHub **Settings** → **Pages** → **Custom domain**, type that address and click **Save**. Tick **Enforce HTTPS** once it becomes available.

### Put it inside another website or LMS

Paste this where you want the calculator to appear:

```html
<iframe src="https://<your-account>.github.io/commute-carbon-calculator/" title="Commute carbon calculator" width="100%" height="1400" style="border:0"></iframe>
```

## Branding

- **Colours** are at the top of `css/styles.css` (`--dark`, `--green`, `--amber` and so on). Change them there to match brand guidelines.
- **Logo:** `assets/logo.png` (header) and `assets/favicon.png` (browser tab). Replace these files to update the logo. The single-file version has them built in.
- **Links:** smallerfootprint.co and Good Steps courses appear in the header, the Good Steps panel near the bottom, and the footer, all in `index.html`.
- **Wording:** all page text is in `index.html`.

## Updating an emission factor

1. Open `js/factors.js` on GitHub and click the pencil icon to edit.
2. Change the `g` value and update the `note` and source for that mode. Update `VERSION` (for example `2027-06`).
3. Update the matching expected values in `tests/calc.test.js` if you changed the car, auto or metro factor, or a delivery factor.
4. Click **Commit changes**. The site updates within a minute or two, and the Actions tab shows whether the checks still pass.

## Run the checks on your own computer (optional)

With Node.js 18 or newer installed:

```bash
node --test tests/calc.test.js
```

## Licence

© 2026 Smaller Footprint Co. All rights reserved. See `LICENSE`.


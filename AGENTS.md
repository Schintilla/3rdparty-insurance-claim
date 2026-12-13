# 3rdPartyClaim — Project Instructions

## Purpose

Single-file, offline calculator for South African third-party motor claims. `index.html` contains all markup, CSS, and JavaScript. There is no build, install, server, or network dependency. It is an illustrative planning tool, not legal, financial, or insurance advice.

## Layout

- `index.html` — entire app: inputs, calculation model, results, print styles, and localStorage defaults.
- `README.md` — user-facing explanation of inputs, route model, write-off codes, limitations, and hosting.
- Published from `main` via Netlify per `README.md`; pushing to `main` redeploys the site.

## Run and verify

- Open `index.html` in any modern browser.
- Test representative values across Auto, Force write-off, and Force repair.
- Check the repair-to-value trigger just below, at, and above the write-off threshold; a tie repairs.
- Check that a write-off switches the claim builder to the payout plus selected tow/storage and hire, and hides repair and loss-in-value.
- Check both Code 2 and Code 3, including that Code 3 disables the keep-wreck route and makes re-certification and resale-loss inputs inactive.
- Check that the replacement cost can be below the payout and the difference shows as negative.
- Check that only repair-estimate lines turn red above the threshold, not total outlay or the write-off payout.
- Check that age updates from the year model and does not affect any result.
- Verify Save as defaults, Load defaults, Clear, and Print / Save as PDF.
- There is no automated test suite.

## Model invariants

- The insurer writes off when the cheaper accepted repair estimate is above the write-off threshold percentage of its market value; otherwise it repairs.
- Repair cost = accepted repair amount + accepted towing/storage + insurer share of hire to repair.
- Write-off cost = market value less selected salvage + accepted towing/storage + insurer share of hire to settlement. This is shown for comparison; it does not choose the route.
- A tie goes to repair.
- Cash settlement uses the lower of the two accepted quotes, and only if the insurer agrees to cash in lieu of repair.
- The write-off threshold chooses the route and marks only the repair-estimate lines red; total outlay and the write-off payout are not threshold triggers.
- The insurer’s market value and the retail replacement cost are separate inputs; the replacement difference is replacement cost less market value and may be negative.
- On a write-off, the claim builder uses the payout plus selected tow/storage and hire; repair and post-repair loss do not apply.
- Hire on a write-off is paid to settlement, or to replacement if that happens earlier; later hire is the claimant’s cost.
- Code 3 is permanently unfit and cannot be re-registered, so keeping the wreck and repairing privately is not offered.
- Code 2 can be kept and repaired privately; re-certification and write-off resale loss apply only then.
- Age is calculated from the year model for information only and does not affect the model.
- Save as defaults uses localStorage, per browser and origin.

## Guardrails

- Keep it single-file and offline; do not add a backend, framework, build step, or network dependency without a clear reason.
- Preserve print behaviour, including `.no-print`, `.print-only`, and the printed timestamp.
- Update `README.md` when inputs, model behaviour, outputs, or hosting change.

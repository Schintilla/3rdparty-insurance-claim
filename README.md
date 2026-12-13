# Third-party insurance claim calculator

A single-file, offline calculator for South African **third-party motor claims** — where you are not at fault, you have no own cover (or 3rd-party-only, or comprehensive cover you do not want to use), and you are claiming off the other driver's insurer. No personal injuries.

The tool answers two questions:

1. Which route is the insurer likely to take — repair or write-off?
2. Which outcome leaves you best off, and what will you have to absorb yourself?

It is meant for planning ahead (what information you will need), for managing your finances, and for disputing or negotiating the insurer's decision.

## Using it

There is nothing to build or install. Open `index.html` in any modern browser — either directly from disk or from the hosted copy. Everything runs locally in the page; nothing is sent anywhere.

## Inputs

| Group | What you enter |
| --- | --- |
| Vehicle | Currency symbol, make/model, year, registration |
| Scenario | Book value (Mead & McGrouther / TransUnion), car age, write-off threshold %, auto/forced decision |
| Repair quotes | Lowest OEM quote and lowest non-OEM quote, plus the % the insurer accepts of each (it will exclude betterment and unrelated damage) |
| Towage and storage | Total amounts, plus the % the insurer accepts |
| Hire car | Cost per day, % accepted, and the days needed for each route (insurer repair, private repair, write-off settlement) |
| Your claim | Choose OEM or non-OEM repair, and tick towing/storage, hire car and normal post-repair loss in value (no write-off); enter the estimated loss in value |
| If written off | Write-off code, salvage value per code, extra needed to buy a replacement |
| Keeping the car | Private repair cost, re-certification, extra resale loss caused by write-off status (% of book; normally not claimable) |

## How the model decides

The insurer is assumed to take its cheapest total route:

- **Repair (OEM or non-OEM):** accepted repair amount + accepted towing/storage + its share of hire.
- **Write-off:** book value less salvage + accepted towing/storage + its share of hire.

A tie goes to repair. "Auto" lets the tool pick the cheaper route; "Force write-off" and "Force repair" override it so you can test scenarios. Each route's cost is also shown as a percentage of book value, and turns red when it is above your write-off threshold — insurers often compare the repair estimate on its own against the car's value.

## Write-off codes

- **Code 2** — used / uneconomical to repair, but repairable and re-registerable. Typically worth more as a wreck.
- **Code 3** — permanently unfit for use (usually after a serious crash, fire or flood) and has to be dismantled, so the salvage is worth less.

Pick the code you expect the insurer to use; both salvage values can be entered, and only the selected one feeds the insurer's write-off cost. Because a Code 3 car cannot be re-registered, the owner-kept "keep the wreck, repair privately" route is not offered under Code 3, and the re-certification and resale-loss inputs do not apply.

The **settlement extra for a replacement** applies only when you accept the write-off. The insurer pays out, the car is salvaged or scrapped, and you buy a replacement for more than the payout — the extra is what that costs you on top. When the insurer repairs the car instead, there is no payout or replacement, so the extra is not used and the field is greyed out.

## Two resale-loss figures

The tool distinguishes two different drops in resale value:

- **Normal post-repair loss in value** — the drop after a repair where the car is **not** written off. This is normally claimable and is included in the claim builder.
- **Extra resale loss from write-off status** — the additional drop caused by the car carrying a write-off record if you keep and repair the wreck. It is usually higher, is a consequence of choosing to keep the car, and is **normally not** claimed from the insurer. It is deducted in the keep-the-wreck route.

## Your result

- The route the insurer will take, and how much it saves against the next-cheapest route.
- The best net position for you across the available routes, plus the towing/storage/hire you will not recover.
- A per-route breakdown, including the break-even private repair cost when keeping the wreck is on the table.
- A build-your-own claim total from the selected heads of claim: repair (OEM or non-OEM), towing/storage, hire car and normal post-repair loss in value. This uses the full quotes and costs, before the insurer’s acceptance percentages.

Cash settlement is modelled as the **lower** of the two accepted quotes, since an insurer choosing its cheapest route would settle at that figure.

## Buttons

- **Save as defaults** — stores every field in the browser's `localStorage`.
- **Load defaults** — restores what you saved.
- **Clear** — blanks all inputs and resets the dropdowns and checkboxes to their defaults.
- **Print / Save as PDF** — prints the current scenario with a timestamp.

Saved defaults are per browser and per origin, so they do not follow the page to another machine or browser.

## Limitations

Illustrative tool only. It is not legal, financial or insurance advice, and it is only as good as the figures you put in. Insurers are not transparent about their processes, so any subjectivity in fault will be exploited. Always check the insurer's terms, owner-retention rules and re-certification requirements.

## Hosting

`index.html` is published from `main` via Netlify. Pushing to `main` redeploys the site.

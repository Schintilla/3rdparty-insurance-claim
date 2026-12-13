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
| Scenario | Insurer’s market value (Mead & McGrouther / TransUnion), year model (age is calculated for information), write-off threshold %, auto/forced decision |
| Repair quotes | Lowest OEM quote and lowest non-OEM quote, plus the % the insurer accepts of each (it will exclude betterment and unrelated damage) |
| Towage and storage | Total amounts, plus the % the insurer accepts |
| Hire car | Cost per day, % accepted, and days to insurer repair, private repair, write-off settlement and replacement |
| Your claim | If repaired: choose OEM or non-OEM repair, and tick towing/storage, hire car and normal post-repair loss in value (arguable; often disputed). On a write-off the claim is the payout plus selected tow/storage and hire. |
| If written off | Write-off code, salvage value per code, retail replacement cost; the extra over the payout is calculated |
| Keeping the car | Private repair cost, re-certification, extra resale loss caused by write-off status (% of market value; normally not claimable) |

## How the model decides

The insurer writes off when the cheaper accepted repair estimate is above the write-off threshold percentage of its market value. Otherwise it repairs. A tie goes to repair.

- **Repair (OEM or non-OEM):** accepted repair amount + accepted towing/storage + the insurer’s share of hire to repair.
- **Write-off:** market value less salvage + accepted towing/storage + the insurer’s share of hire to settlement (or to replacement, if that happens earlier).

The cards still show what each route costs the insurer and mark the lowest cost, but the cheapest total no longer chooses the route. **Auto** applies the repair-to-value threshold; **Force write-off** and **Force repair** override it. Red marks a repair-estimate line above the threshold; total outlay is not the trigger.

## Write-off codes

- **Code 2** — used / uneconomical to repair, but repairable and re-registerable. Typically worth more as a wreck.
- **Code 3** — permanently unfit for use (usually after a serious crash, fire or flood) and has to be dismantled, so the salvage is worth less.

Pick the code you expect the insurer to use; both salvage values can be entered, and only the selected one feeds the insurer's write-off cost. Salvage values are assumed to be net of auction and disposal costs. Because a Code 3 car cannot be re-registered, the owner-kept "keep the wreck, repair privately" route is not offered under Code 3, and the re-certification and resale-loss inputs do not apply.

The **replacement cost** applies only when you accept the write-off. Enter the retail cost of a replacement; the tool calculates the extra over the payout, which can be negative if you can replace the car for less. When the insurer repairs the car instead, there is no payout or replacement, so the field is not used and is greyed out.

## Two resale-loss figures

The tool distinguishes two different drops in resale value:

- **Normal post-repair loss in value** — the drop after a repair where the car is **not** written off. This is arguable and often disputed by insurers; it is included in the claim builder as a claim head, not a guaranteed recovery.
- **Extra resale loss from write-off status** — the additional drop caused by the car carrying a write-off record if you keep and repair the wreck. It is usually higher, is a consequence of choosing to keep the car, and is **normally not** claimed from the insurer. It is deducted in the keep-the-wreck route.

## Your result

- The route the insurer will take, and whether that saves it money against the next-cheapest route or costs it more than the cheapest route.
- The best net position for you across the available routes, plus the towing/storage/hire you will not recover.
- A per-route breakdown, including the break-even private repair cost when keeping the wreck is on the table.
- A build-your-own claim total from the selected heads of claim: repair (OEM or non-OEM), towing/storage, hire car and normal post-repair loss in value. On a write-off it is the payout plus selected tow/storage and hire; repair and loss-in-value do not apply. The total uses the gross figures, before the insurer applies its acceptance percentages.

Cash settlement is modelled as the **lower** of the two accepted quotes, but only **if the insurer agrees to cash in lieu of repair**. An insurer choosing its cheapest repair route would settle at that figure; using the higher figure would overstate your position.

## Buttons

- **Save as defaults** — stores every field in the browser's `localStorage`.
- **Load defaults** — restores what you saved.
- **Clear** — blanks all inputs and resets the dropdowns and checkboxes to their defaults.
- **Print / Save as PDF** — prints the current scenario with a timestamp.

Saved defaults are per browser and per origin, so they do not follow the page to another machine or browser.

## Assumptions and exclusions

- **VAT** is assumed to be included in every amount.
- The **repair quote** is treated as the final repair cost and is assumed to allow for extras.
- **Salvage values** are assumed to be net of auction and disposal costs.
- The insurer’s **acceptance percentages** are assumed to include any deduction for shared blame.
- **Outstanding finance** is excluded; the payout may be paid to the bank first.
- The other driver’s **policy limits and excess** are excluded; as a third party you have no visibility of them.
- **Age** is calculated from the year model for information only and does not affect the model.
- **Loss in value after repair** is arguable and often disputed by insurers.
- On a write-off, **hire** is usually paid only to settlement, or to replacement if that happens earlier; hire after that is your own cost.

## Limitations

Illustrative tool only. It is not legal, financial or insurance advice, and it is only as good as the figures you put in. Insurers are not transparent about their processes, so any subjectivity in fault will be exploited. Always check the insurer's terms, owner-retention rules and re-certification requirements.

## Hosting

`index.html` is published from `main` via Netlify. Pushing to `main` redeploys the site.

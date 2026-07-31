# US State Income Tax - 2026 (all 51 jurisdictions)

State individual income tax rules for tax year 2026, for all 50 states plus the District of Columbia, as clean JSON and CSV. For each jurisdiction: whether it taxes income at all, whether the tax is flat or graduated, the bracket thresholds and rates, standard deductions for single and married-filing-jointly, and detailed notes on retirement-income treatment, local taxes, and recent changes.

Most state tax data online is buried in per-state HTML tables or PDFs. This puts all 51 in one machine-readable place, brackets included.

## What's inside

| File | Contents |
|---|---|
| `data/state-income-tax-2026.json` | Full structured record per state (brackets, deductions, flags, notes) |
| `csv/state-tax-summary.csv` | One row per state: `state, abbr, has_income_tax, kind, flat_rate, std_deduction_single, std_deduction_mfj, notes` |
| `csv/state-tax-brackets.csv` | One row per bracket: `state, abbr, filing_status, income_up_to, rate` (315 rows) |

`kind` is one of `none` (no income tax), `flat`, or `graduated`. In the brackets file, `income_up_to` is the top of that bracket, or `and above` for the final open-ended bracket.

Examples:

```
Texas,      TX, has_income_tax=false, kind=none          # no state income tax
Colorado,   CO, has_income_tax=true,  kind=flat,  4.4%    # single flat rate
California, CA, has_income_tax=true,  kind=graduated      # multi-bracket
```

## Coverage notes

- The nine no-income-tax states (AK, FL, NV, SD, TN, TX, WA, WY, and NH on wages) are marked `has_income_tax=false`.
- Flat-rate states carry their single rate in `flat_rate`; graduated states carry their full bracket schedule.
- The `notes` field captures the details that matter for a real calculation: standard-deduction phaseouts, personal exemptions, Social Security and pension treatment, local wage taxes, and 2025-2026 rate changes.

## Source and use

Figures are compiled from state departments of revenue for tax year 2026, cross-checked against public references (Tax Foundation, AARP state tax guides). Tax rates and brackets are matters of public fact.

This is informational data, **not tax advice**. Rules change and have exceptions; confirm against your state's official tax authority before filing or building anything that people rely on.

## Interactive version

[govcalcs.com](https://govcalcs.com) uses this data in its free [paycheck calculator](https://govcalcs.com/paycheck-calculator) - take-home pay after federal tax, state tax, Social Security, and Medicare, by state. Use the site if you want the calculation done for you; this repo is the underlying state-tax data.

## License

- **Data:** tax rules are public fact; use freely.
- **Tooling:** MIT, see `LICENSE`.

Contributions welcome - open an issue if a rate or bracket does not match your state's official 2026 schedule.

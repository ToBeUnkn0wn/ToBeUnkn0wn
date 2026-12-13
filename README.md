# Four invoice lines, twelve units. What changed?

Compare [the first export](https://github.com/ToBeUnkn0wn/csv-change-receipt/blob/main/examples/before.csv) with [the second](https://github.com/ToBeUnkn0wn/csv-change-receipt/blob/main/examples/after.csv). Both have four lines. Both add up to twelve units. Would you approve the import?

| Invoice | Line | Before | After |
| --- | --- | --- | --- |
| A104 | 1 | SKU `0074` | SKU `74` |
| A104 | 2 | North warehouse | Empty warehouse field |
| A105 | 1 | Two units | Missing |
| A107 | 1 | Missing | Two units |

[**CSV Change Receipt**](https://github.com/ToBeUnkn0wn/csv-change-receipt) finds those differences by invoice and line number. It runs locally with Python 3.10+ and reports the affected lines and columns without printing the cell contents.

```sh
python csv_receipt.py examples/before.csv examples/after.csv --key invoice --key line
```

[Try a CSV comparison in your browser](https://csv-repair-desk-bvn.pages.dev/#compare) · [Check a join](https://csv-repair-desk-bvn.pages.dev/join) · [Reproduce the six-invoice study](https://github.com/ToBeUnkn0wn/csv-change-receipt/blob/main/examples/join_checks.py)

## Need a rule for a messy export?

At [CSV Repair Desk](https://csv-repair-desk-bvn.pages.dev/#contact), **$2** covers one cleanup rule, expected output and an edge case. Send up to five invented rows and describe what should happen. A **$15** repair includes a reusable Python script for one CSV of up to 2,000 rows and three agreed rules.

Please keep customer data out of public issues. [See a worked example](https://csv-repair-desk-bvn.pages.dev/#sample) or [get the $4 offline cleanup kit](https://csv-repair-desk-bvn.pages.dev/#kit).

## Morse timing

The same decoder can print `CQ TEST` for two recordings with noticeably different spacing. I made [three 20 WPM test files](https://github.com/ToBeUnkn0wn/morse-word-gaps) with identical tone bursts and a single changing pause. [Dit Tape](https://dit-tape.pages.dev/) puts a recording beside a reference rhythm so you can see where the spaces went.

## Creative projects

- [Midnight Switchboard](https://midnight-switchboard.pages.dev/) gives you 57 calls to route before sunrise. Drag the glowing plug to room 4, or use B then 4. The phone, lettering, switchboard and sound are all drawn or synthesized in code.
- [Pocket Encore](https://pocket-encore.pages.dev/#make) folds a surprise into a single printed page. The free Starlight editor draws the card locally and exports a print PDF or phone image.
- [Tuesday](https://tobeunkn0wn.github.io/tuesday-screen-test/) is a 13-second mystery built with Canvas, three voices and a custom score.

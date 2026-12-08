# WhoHolds data: which Indian mutual funds hold each listed stock

Open monthly data from [WhoHolds](https://whoholds.com), a free lookup of the Indian mutual fund schemes and ETFs
that hold each listed company. Every figure is built from the schemes' own monthly portfolio disclosures, which
each fund house (AMC) publishes under SEBI's rules.

Every month WhoHolds reads those disclosures and works out, for each stock, which schemes hold it, how much, and
what changed since the month before. This repository publishes those figures as CSV files: free to use, with a
credit and a link (see [License](#license)).

## Files

### `data/2026-10/`: what mutual funds bought and sold in October 2026

The figures behind the report
[What Indian mutual funds bought and sold in October 2026](https://whoholds.com/research/mutual-fund-buying-selling-october-2026)
and the page [/smart-money/2026-10](https://whoholds.com/smart-money/2026-10).

- **`stock-flows.csv`**: the 297 stocks whose number of holding schemes changed between September and October 2026.
  148 gained schemes, 135 lost some, 10 were held for the first time (Jio Platforms by 30 schemes) and 4 were no
  longer held by any compared scheme. Columns:

  | Column | Meaning |
  |---|---|
  | `schemes_sep_2026`, `schemes_oct_2026`, `change_in_schemes` | compared schemes holding the stock in each month, and the change |
  | `value_sep_2026_cr`, `value_oct_2026_cr`, `value_change_cr` | their holdings' market value, ₹ crore |
  | `opened_active`, `opened_passive` | schemes that started a position (active, or index funds, ETFs and factor funds) |
  | `closed_active`, `closed_passive` | schemes that sold out |
  | `move` | `more schemes`, `fewer schemes`, `new holding` or `no longer held` |
  | `whoholds_url` | the stock's page, with every holder and its weight |

- **`coverage.csv`**: the schemes compared, by fund house. A scheme counts only if it published a September and an
  October 2026 book, so one month's trades are never mixed with several. For October that is 306 schemes (145
  active) from 9 fund houses: SBI, HDFC, DSP, Groww, Mirae Asset, Canara Robeco, PPFAS, NJ and JM Financial. Houses
  whose newest disclosed book was older (LIC, Motilal Oswal, Sundaram and Tata: August; Axis, Edelweiss, Franklin
  Templeton, ICICI Prudential, ITI, Kotak, Quant and UTI: September) are left out of the month's comparison, and so
  are Nippon India's and Aditya Birla Sun Life's October books (no September book to compare with).

**Read the value change with care.** It is the change in the market value of the holdings, so it includes the
stock's own price move. It is not money spent or received.

### `data/latest/`: who holds what, now

As on whoholds.com on 7 December 2026. Each scheme's newest disclosed book: October 2026 for most, August or
September 2026 for the houses listed above.

- **`stocks-held-by-mutual-funds.csv`**: 1,356 stocks, sorted by how many schemes hold them, with the total value
  held (₹ crore), the largest weight any one scheme gives the stock (%), the NSE symbol where there is one, and the
  stock's WhoHolds page. ICICI Bank and HDFC Bank lead, each held by about 500 schemes.
- **`funds.csv`**: 985 schemes and ETFs: fund house, SEBI category, the number of stocks held, assets under
  management (₹ crore, from AMFI) and the equity value of the disclosed book, with each scheme's WhoHolds page.

## How it is made

A pipeline downloads each fund house's monthly portfolio files (Excel, in no common format) and reads the equity
section of every scheme, leaving out bonds, treasury bills, cash, derivatives and totals. It scales every scheme's
weights to percentages, dates each book from its own as-of date, and keys every stock by its ISIN, carried across ISIN
changes. Scheme names and categories come from AMFI's scheme master, and assets under management from AMFI's average
AUM disclosure. The full method, with its limits, is at [whoholds.com/methodology](https://whoholds.com/methodology).

New months are added after the fund houses publish, usually around the 20th of the following month. New reports
also appear in the site's [RSS feed](https://whoholds.com/feed.xml).

## License

The data in this repository is licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Use it
in articles, research, apps and teaching. Credit **WhoHolds (whoholds.com)** with a link to the page you used.
A suggested citation:

> WhoHolds (whoholds.com), "What Indian mutual funds bought and sold in October 2026",
> https://whoholds.com/research/mutual-fund-buying-selling-october-2026, accessed <date>.

The underlying disclosures are published by the fund houses. This is information, not investment advice.

## More

- Look up any stock or fund: [whoholds.com](https://whoholds.com)
- Monthly reports: [whoholds.com/research](https://whoholds.com/research)
- For listed companies' investor-relations teams: the active schemes that hold your peers but not you,
  [checked free](https://whoholds.com/investor-relations)
- For AI assistants and crawlers: [whoholds.com/llms.txt](https://whoholds.com/llms.txt)

Questions or corrections: open an issue, or write to contact@whoholds.com.

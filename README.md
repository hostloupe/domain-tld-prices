# Domain (TLD) price history

Dated registration, renewal and transfer prices for domain extensions (.com, .net, .io and more) at major registrars, checked by hand on each registrar's official price list.

Maintained by [Hostloupe](https://hostloupe.com/), a hosting & domain price tracker. Every row is one dated check, so you can see how prices move over time, not just today's price.

- **Files:** [`data/tld-prices.csv`](data/tld-prices.csv) and [`data/tld-prices.json`](data/tld-prices.json) (same rows), plus [`data/summary.json`](data/summary.json).
- **Updated:** monthly. The date of the last export is in [`data/LAST_UPDATED`](data/LAST_UPDATED).
- **Licence:** [CC BY 4.0](LICENSE). Free to use, including commercially, as long as you credit Hostloupe (see below).

## Columns

| Column | Meaning |
|---|---|
| `date` | Day the price was checked (YYYY-MM-DD) |
| `registrar` | Registrar id (slug) |
| `registrar_name` | Registrar name |
| `tld` | Domain extension, e.g. `.com` |
| `register_usd_year` | First-year registration price, US$ |
| `renew_usd_year` | Renewal price per year, US$ |
| `transfer_usd` | Transfer-in price, US$ (empty if not listed) |
| `whois_privacy` | WHOIS privacy terms, e.g. "Free" |
| `note` | Short public note, e.g. "first year only" |
| `history_url` | Page on hostloupe.com with the full history |

## How the prices are collected

- Prices are read from the provider's **official pricing page** and entered by hand, then dated. Nothing is scraped from third-party sites.
- All prices are in **US dollars**, before tax, for the default term the provider shows. Domain prices are per year.
- A row is added each time a price is checked, even when it has not changed, so a gap in dates means the price was not checked in that period.
- Prices can differ by country, currency, coupon or checkout options. Always confirm on the provider's site before buying.
- This dataset contains **prices only**. It makes no claims about speed, uptime or quality.

## Questions you can answer with it

- **Where is .com cheapest to renew?** Filter `tld = .com`, take each registrar's latest `date`, sort by `renew_usd_year`.
- **Is a first-year deal worth it?** Compare `register_usd_year` with `renew_usd_year` over the years you plan to keep the domain.
- **Did a registrar raise .com prices?** Compare `renew_usd_year` across dates for one registrar.

## Use it

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/hostloupe/domain-tld-prices/main/data/tld-prices.csv")
```

```js
const rows = (await (await fetch("https://cdn.jsdelivr.net/gh/hostloupe/domain-tld-prices@main/data/tld-prices.json")).json()).rows;
```

## Credit

Please credit like this, with a link:

> Source: [Hostloupe domain (tld) price history](https://hostloupe.com/) (CC BY 4.0)

See [`CITATION.cff`](CITATION.cff) for academic citation.

## Found a wrong price?

[Open an issue](../../issues/new?template=wrong-price.md) with the provider, the plan, the price you see and a link to the official page. We re-check and correct it in the next export.

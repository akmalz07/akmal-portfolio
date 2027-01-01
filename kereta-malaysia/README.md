# KeretaMalaysia: car registrations 2026

A data analyst project on Malaysian car registrations, January to November 2026: top models and makers, electric cars, busiest months and popular colours.

Live: https://akmalz07.github.io/akmal-portfolio/kereta-malaysia/

## Files

- `index.html`: the website, with no build step or libraries
- `data/`: the summary figures behind each chart
- `Malaysia_Car_Registrations.ipynb`: downloads the raw JPJ files and counts them in pandas

## Run it

The page loads CSV files, so serve it instead of opening the file directly:

    python3 -m http.server

## Data

Source: Road Transport Department (JPJ) through [data.gov.my](https://data.gov.my/data-catalogue/registration_transactions_car), CC BY 4.0.

| File | Where the figures come from |
|---|---|
| `models.csv`, `makers.csv` | [Car Popularity page](https://data.gov.my/dashboard/car-popularity), data.gov.my |
| `monthly.csv` | Counts of JPJ data published by [PRO-NET dashboard](https://pronetjpj.netlify.app/), [evcharge.my](https://evcharge.my/2026/10/20/malaysia-ev-registrations-jan-sep-2026/) and [SoyaCincau](https://soyacincau.com/2026/12/10/malaysia-jpj-ev-registration-november-2026/) |
| `colours.csv` | Count of JPJ data by [ProductNation](https://productnation.co/my/31868/malaysia-new-car-colour-grey-uJYA/), January to July each year |

The monthly and colour figures have not been recounted from the raw files yet. Run the notebook to do that. Registrations are not the same as sales.

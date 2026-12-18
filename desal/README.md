# Desalination plant map

A map of desalination plants around the world, built from open data and modeled on [desalmap.com](https://www.desalmap.com/).

## Data updates
The data refreshes itself every day. A GitHub Actions workflow (`.github/workflows/desal-daily.yml`) runs `pull-desal.mjs`. That script reads EMODnet, Wikipedia, OpenStreetMap and Geoscience Australia and saves the results to `data/desal-plants.csv`. When the data has changed, the workflow commits the new file.

To run it by hand instead (needs Node 18 or newer, no packages):
```bash
cd desal
node pull-desal.mjs
```

## Data credits
[EMODnet Human Activities](https://emodnet.ec.europa.eu/en/human-activities), [Wikipedia](https://en.wikipedia.org/wiki/Desalination_by_country) (CC BY-SA), [OpenStreetMap](https://www.openstreetmap.org/) contributors (ODbL), [Geoscience Australia](https://www.ga.gov.au/). Some locations are approximate: EMODnet places plants on their town's centre point.

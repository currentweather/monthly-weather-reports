# Monthly weather reports for big cities

Each month in 473 big cities compared with the 1991–2020 average for that month: average high, low and temperature, the difference from normal, the month's highest and lowest temperature next to the 1991–2020 records, and the share of comfortable daylight hours. One CSV file per month, calculated from ERA5 data.

Each month is also published as a report with a map and tables at [currentweather.org/insights](https://currentweather.org/insights).

## Files

`2026-11.csv` (November 2026), UTF-8, one row per city. A file is added for each new month.

| Column | Meaning |
| --- | --- |
| `city`, `country` | City name (GeoNames) and country |
| `url` | The city's page on currentweather.org |
| `latitude`, `longitude` | City coordinates (GeoNames) |
| `avg_high_c`, `avg_low_c` | Mean of the daily highest and lowest temperature at 2 m in the month, °C |
| `avg_temp_c` | Mean of the daily high and low, °C |
| `normal_high_c`, `normal_low_c`, `normal_avg_c` | The same three values for this month, averaged over 1991–2020, °C |
| `anomaly_c` | `avg_temp_c` minus `normal_avg_c`, °C |
| `highest_c`, `highest_date` | Highest daily high of the month and its date |
| `lowest_c`, `lowest_date` | Lowest daily low of the month and its date |
| `great_daylight_hours_pct` | Share of daylight hours rated Great (85 or more of 100) on the [CurrentWeather comfort score](https://currentweather.org/comfort), % |
| `usual_great_pct_2015_2024` | The same share for this month, averaged over 2015–2024, % |
| `record_high_1991_2020_c`, `record_high_year` | Highest daily high of this month in 1991–2020 and its year |
| `record_low_1991_2020_c`, `record_low_year` | Lowest daily low of this month in 1991–2020 and its year |

## Method

- Hourly ERA5 data on single levels for one ERA5 point per city, the same 473 cities and points as the [climate comfort ranking](https://currentweather.org/comfort-ranking). Days are counted in UTC, as in the normals.
- The normals and the 1991–2020 records are from the ERA5 monthly indices of the Copernicus Climate Atlas, for the same point.
- Comfort uses hourly temperature, humidity, wind and rain. An hour counts as rainy from 0.5 mm. Clouds, fog, thunder, UV and air quality are not counted.

## Limits

- Data for recent months is the preliminary ERA5T release. When the final ERA5 replaces it, the month is checked again and any change is listed under Changes.
- ERA5 describes a grid cell about 28 km from north to south, not a weather station, so a city's own station can differ by a degree or two, most on coasts and in hills.
- Cities are places with 1 million people or more in GeoNames; for some the count covers the wider municipality or metro area. Cities in russia are not covered.

## Sources and licence

- ERA5 hourly data on single levels, [time series](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels-timeseries), and ERA5 monthly indices of the [Copernicus Climate Atlas](https://cds.climate.copernicus.eu/datasets/multi-origin-c3s-atlas), Copernicus Climate Change Service (C3S). Hersbach, H. et al. (2020), The ERA5 global reanalysis, Quarterly Journal of the Royal Meteorological Society 146, 1999–2049, doi:10.1002/qj.3803.
- City names, coordinates and population: [GeoNames](https://www.geonames.org/), CC BY 4.0.

## Changes

- 2026-12-31: `great_daylight_hours_pct` and `usual_great_pct_2015_2024` for November 2026 were calculated again with a rain limit of 0.5 mm an hour instead of 0.1 mm. Temperatures did not change.
- 2026-12-19: first version, November 2026.

Contains modified Copernicus Climate Change Service information 2026. Neither the European Commission nor ECMWF is responsible for any use that may be made of the Copernicus information or data it contains.

This dataset is published under [CC BY 4.0](LICENSE). Please credit it as:

> CurrentWeather, Monthly weather reports for big cities, https://currentweather.org/insights

Also published with a DOI on Zenodo, [10.5281/zenodo.25420702](https://doi.org/10.5281/zenodo.25420702), and mirrored on [GitHub](https://github.com/currentweather/monthly-weather-reports), [Kaggle](https://www.kaggle.com/datasets/currentweatherorg/monthly-weather-reports-for-big-cities) and [Hugging Face](https://huggingface.co/datasets/currentweather/monthly-weather-reports).

Questions: support@currentweather.org

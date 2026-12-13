# Used Car Data Wrangling & Analysis (DST387)

A data science assignment on **cleaning and wrangling a messy real-world dataset** of 10,100 used car listings, using Python and pandas. The work starts from raw data with missing values, duplicates and inconsistent types, and ends with a clean, analysis-ready dataset and a few insights.

The full notebook with code and outputs is in [`docs/Used_Car_Data_Wrangling_Report.pdf`](docs/Used_Car_Data_Wrangling_Report.pdf).

## Dataset

`used_car_data.csv`: **10,100 rows × 9 columns**

| Column | Description |
| --- | --- |
| `id` | Listing ID |
| `brand` | Car brand (Audi, BMW, Ford, Honda, Toyota, …) |
| `vehicle_type` | SUV, sedan, hatchback, wagon, convertible |
| `price` | Listing price |
| `mileage` | Distance driven |
| `year_of_registration` | Year first registered |
| `listing_date` | Date the listing was posted |
| `condition` | new, used, certified |
| `description` | Free-text description |

## What Was Done

**1. Big data context**
- Explained what big data is and why data wrangling matters before any analysis
- Looked at example big data sources: Twitter, Fitbit and wearables, and Amazon

**2. Loading and inspection**
- Used `head`, `tail`, `shape`, `info` and `describe` to understand the structure and distributions

**3. Cleaning and wrangling**
- Found **1,499 missing values**: brand 205, price 504, mileage 303, description 487
- Filled the gaps with defaults: `0` for numeric columns, and `"Unknown"` or `"No description provided"` for text
- Removed **49 duplicate rows**, leaving 10,100 → 10,051 rows
- Converted columns to proper types: `category` for brand and vehicle type, `datetime` for listing date, `string` for description
- Cleaned text by trimming whitespace and collapsing extra spaces

**4. Transformation and feature engineering**
- Extracted `listing_year` from `listing_date`
- Created a `price_segment` column: Low (< 5k), Medium (< 15k), High (< 30k) and Luxury
- Standardized vehicle type labels using a mapping dictionary

**5. Filtering and Python fundamentals**
- Filtered with conditions, for example 4,707 cars priced above 25,000, and BMW or Audi listings only
- Practised loops, lists, tuples and dictionaries on real data, such as a low-mileage subset and price summary statistics

## Key Findings

| Insight | Result |
| --- | --- |
| Highest listed price | 49,984 |
| Most frequent brand | Toyota |
| Most common price segment | Luxury |
| Rows removed (duplicates) | 49 |
| Missing values handled | 1,499 |

## Tech Stack

Python · pandas · NumPy · Google Colab

## Limitations and Next Steps

- Filling missing prices and mileage with `0` distorts statistics. Median imputation per brand or vehicle type would be more accurate.
- The `listing_date` column stored only time values, so it couldn't be parsed. It was filled with a placeholder date of 2020-01-01, which means `listing_year` carries no real information.
- Next steps: add visualizations (price distribution, price vs. mileage, brand breakdown) and a price prediction model.

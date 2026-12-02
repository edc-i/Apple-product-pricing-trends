# Apple-product-pricing-trends
Exploratory analysis of Apple product pricing from 2020–2026, focused on price changes over time and differences across available product attributes.

# Apple Product Pricing Trends (2020–2026)

## Project Overview

This project explores Apple product pricing records dated from 2020 through 2026. The analysis looks at how listed prices and recorded discounts vary over time, by product category, marketplace, condition, and sale-event label.

This is an exploratory analysis of pricing data. It does not analyze sales performance, demand, or revenue.

## Research Questions

- How did category-level median listed prices change over the available period?
- How do listed prices and recorded discounts vary across product categories?
- How do new and renewed or refurbished listings compare?
- How do Amazon and Flipkart listings compare in this dataset?
- Which recorded sale-event labels have the highest median discounts?

## Dataset

- **Notebook input file:** `apple_products_pricing_cleaned.csv`
- **Date range in the data:** September 19, 2020 to July 31, 2026
- **Records:** 80,000
- **Product categories:** Mac, iPhone, iPad, and Watch
- **Platforms:** Amazon and Flipkart

The analysis notebook does not identify the dataset’s original source or license. Add those details from the original dataset source before publicly redistributing the CSV. Do not describe the results as verified market prices unless the data provenance supports that claim.

## Tools

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Methodology

The notebook:

1. Converts date, text, and numeric fields into usable data types.
2. Removes a sequential index column if one is present.
3. Checks required fields and keeps records with positive prices.
4. Keeps blank sale-event values as “Event not recorded.”
5. Checks for exact duplicate rows and repeated same-day product keys.
6. Uses median values to consolidate repeated observations and summarize prices by day, month, product category, platform, and condition.
7. Compares listed prices and recorded discounts using summary tables and visualizations.

## Findings

### Overall data checks

- The dataset contained **80,000 rows before cleaning**. No exact duplicate rows were found, and all 80,000 rows were retained after the required-field and positive-price checks.
- **73,351 rows (91.69%)** had no recorded `Sale_Event`. These values were retained and labeled “Event not recorded.”
- Some date, platform, product, and condition keys appeared more than once. The notebook identified **15,885 repeated keys**, involving **37,274 rows**. These were not exact duplicate rows; the analysis consolidated repeated observations using median values.

### Category-level price trends

The category-level median USD listed price changed between each category’s first and last available month:

| Category | First and last available month | Change in median listed price |
|---|---|---:|
| Mac | November 2020 to July 2026 | Increased 62.0% |
| Watch | September 2020 to July 2026 | Decreased 40.1% |
| iPad | October 2020 to July 2026 | Decreased 39.2% |
| iPhone | October 2020 to July 2026 | Decreased 33.8% |

The start month differs by category. These are changes in category-level medians, not like-for-like changes for the same product model over one common period.

### Category summary

| Category | Median listed price (USD) | Median recorded discount |
|---|---:|---:|
| Mac | $1,236.04 | 23.4% |
| iPhone | $677.53 | 26.7% |
| iPad | $414.84 | 34.4% |
| Watch | $325.39 | 37.6% |

These are descriptive medians from the notebook’s grouped data, not recommended prices or current market quotes.

### New vs. renewed or refurbished listings

Renewed or refurbished listings had lower median USD listed prices and higher median recorded discounts than new listings in all four categories.

| Category | New median price | Renewed/refurbished median price | New median discount | Renewed/refurbished median discount |
|---|---:|---:|---:|---:|
| Mac | $1,667.84 | $1,266.46 | 8.80% | 29.20% |
| Watch | $334.57 | $278.01 | 23.80% | 40.80% |
| iPad | $500.61 | $402.21 | 24.30% | 39.75% |
| iPhone | $793.94 | $609.40 | 12.80% | 32.80% |

### Amazon vs. Flipkart

The aggregate median USD listed prices were relatively close across the two platforms within each category. Median recorded discounts varied by category.

| Category | Amazon median price | Flipkart median price | Amazon median discount | Flipkart median discount |
|---|---:|---:|---:|---:|
| Mac | $1,394.20 | $1,384.13 | 15.5% | 15.4% |
| Watch | $331.03 | $330.52 | 26.2% | 27.1% |
| iPad | $490.76 | $492.73 | 30.8% | 30.7% |
| iPhone | $707.29 | $708.12 | 23.0% | 21.5% |

This is an aggregate comparison. It does not control for differences in product models, conditions, or dates across the platforms.

### Recorded sale-event labels

| Recorded event label | Median recorded discount | Median listed price (USD) | Daily product keys |
|---|---:|---:|---:|
| Big Billion Days | 39.40% | $495.01 | 1,162 |
| Prime Day | 36.48% | $554.07 | 788 |
| Great Indian Festival | 35.30% | $539.90 | 1,087 |
| Black Friday | 32.95% | $586.08 | 1,834 |

Among the recorded event labels, Big Billion Days had the highest median recorded discount. Since 91.69% of rows have no recorded event, this is an exploratory comparison and does not show that an event caused a discount.

## Data Quality and Limitations

- The recorded discount percentage matched the calculation from USD launch and current listed prices within 0.2 percentage points for **100% of rows**.
- The same calculation using INR prices matched within 0.2 percentage points for only **9.43% of rows**. INR-based discount findings should not be relied on until those fields are validated.
- Category-level trends may reflect changes in the mix of models, platforms, or product conditions, as well as price changes.
- The notebook does not establish whether the records are verified retail observations or synthetic data. Findings should be described as patterns in this dataset until its source and provenance are confirmed.
- Listed prices do not necessarily represent final transaction prices.
- This analysis does not make claims about sales, demand, or revenue.

## Running the Notebook

1. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter

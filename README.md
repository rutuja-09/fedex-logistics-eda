# FedEx Logistics Analysis

An exploration of shipment data with Python: how goods are sent, what freight costs, and how often deliveries arrive late. It is a capstone project built around a FedEx logistics scenario.

**Built with:** Python, Pandas, Matplotlib and Seaborn

## Data

`SCMS_Delivery_History_Dataset.csv` has 10,324 records and 33 columns. They cover health supplies, mostly HIV medicines and tests, sent to 43 countries. It is not FedEx's own data.

## What the notebook does

1. Checks the data for missing values, duplicates and text in number columns
2. Fills missing values, converts dates and numbers, and calculates the delivery delay
3. Explores the data with 20 charts, each with an explanation
4. Ends with recommendations and a conclusion

## Findings

- **Transport:** Air is the most used mode (62.7%), followed by truck (27.4%). This counts 360 records with no mode as air.
- **Destinations:** South Africa, Nigeria and Côte d'Ivoire receive the most shipments.
- **Products:** HIV medicines (ARV) make up 83% of the records.
- **Delivery:** 88.5% of shipments arrived on or before the planned date.
- **Late deliveries:** 1,186 shipments were late, by 21 days on average.

Average freight cost per shipment:

| Mode | Average cost |
|---|---|
| Truck | $10,176 |
| Air | $10,272 |
| Ocean | $12,733 |
| Air charter | $21,052 |

Ocean shipments are also much heavier than air shipments on average, so this table does not show that ocean costs more. For shipments of similar weight, ocean usually costs less than air.

## Limits

- 4,126 records have no freight amount and 3,952 have no weight. They are left out of the cost and weight charts.
- Heavier shipments usually cost more, but not always. The simple correlation is only 0.23 because a few extremely heavy records distort it. Comparing ranks gives 0.74.
- The charts show patterns, not causes. The data does not say why a shipment was late.

## Run it

```bash
pip install pandas matplotlib seaborn plotly notebook
jupyter notebook
```

Open `FedEx_Logistics_Performance_Analysis.ipynb` and run the cells in order. Keep the CSV file in the same folder.

## Related project

The same data is shown in an interactive [Power BI dashboard](https://github.com/rutuja-09/fedex-logistics-powerbi-dashboard).

## Author

**Rutuja Waghmare**

# Olist E-Commerce Operations & Delivery Analytics

A Power BI dashboard on revenue, delivery performance and customer satisfaction for Olist, a Brazilian e-commerce marketplace (2016–2018).

![Dashboard](dashboard.png)

## Business questions
- How did GMV change month by month?
- Do late deliveries hurt review scores?
- Which product categories and states bring the most GMV?
- Where is delivery slowest?

## Headline KPIs
| Total GMV | Total Orders | Avg Order Value | On-Time Delivery | Avg Review Score |
|---|---|---|---|---|
| R$ 15.84M | 99,441 | R$ 159.33 | 91.89% | 4.09 / 5 |

## Key insights
- **Late delivery goes with much lower ratings:** 2.57 for late orders vs 4.29 for on-time orders.
- **GMV is concentrated:** SP, RJ and MG bring about 62% of GMV. SP alone brings about 37%.
- **Delivery differs by state:** SP averages 8.76 days (94.11% on time), while BA averages 19.31 days (86.05% on time).
- **Top categories:** health_beauty (R$ 1.44M), watches_gifts (R$ 1.31M) and bed_bath_table (R$ 1.24M).

## Recommendations
- Review carrier performance and delivery estimates for RJ and BA first.
- Alert customers early when an order is likely to be late.

## Data model
![Data model](data_model.png)

- Built from the Olist CSV files: orders, order items, payments, reviews, customers, sellers, products, category translation and geolocation.
- `Dim_Geolocation` holds one row per zip code prefix, and `Dim_Date` supports time analysis.
- A `Delivery SLA` column classifies each order as On Time, Late or Not Delivered.
- DAX measures are kept in a separate `_Measures` table.

## Tools
Power BI Desktop, Power Query, DAX

## Data source
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). The raw CSVs are not included in this repository.

## Note
The first and last months of the data are incomplete, so the sharp drop in September 2018 is not a real fall in sales.

📧 [devenderpr73@gmail.com](mailto:devenderpr73@gmail.com) · 🔗 [LinkedIn](https://www.linkedin.com/in/devenderkumar7)

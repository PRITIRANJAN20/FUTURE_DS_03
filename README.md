# E-Commerce Funnel and Conversion Analysis (October 2019)

Future Interns, Data Science and Analytics, Task 3

![Dashboard](dashboard.png)

## Objective
Find where shoppers drop off between viewing a product and buying it, and which categories, brands, price bands and times convert best.

## Data and tools
- Dataset: [eCommerce behavior data from multi category store](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store) (Kaggle), October 2019
- Python (pandas) in Google Colab for preparation, Power BI for the dashboard

## Key findings
| Area | Finding |
|---|---|
| Overall funnel | About 6.8% of sessions with a product view ended in a purchase |
| Biggest drop-off | View to cart: most viewing sessions never add to cart |
| Cart abandonment | 49.07% of sessions with a cart event did not purchase |
| Category | Among the top 10 by views, electronics converts best and apparel lowest |
| Brand | Apple and Samsung lead the top 10 brands by views |
| Price | Bands of 100 and above generally convert better than cheaper ones |
| Hour (UTC) | Conversion is highest from about 05:00 to 11:00 |
| Day | Fairly steady, with a small peak in mid-October |

## Recommendations
1. **Improve product pages** (images, reviews, delivery details), since the largest loss is before the cart.
2. **Recover abandoned carts** with reminder messages, and test clear shipping costs and a shorter checkout.
3. **Test ad timing** around the higher-converting morning hours (UTC).
4. **Review low-converting categories** such as apparel, furniture and accessories for pricing and product information.
5. **Keep top products visible** in electronics and from leading brands.

## Notes and limitations
- The overall funnel is session-based. The category, brand, price and time charts compare purchases with views, so their rates are on a different scale from the 6.8%.
- Some purchases have no recorded cart event, so the funnel is not strictly step by step.
- The dataset has no marketing channel field, so categories and brands are compared instead.
- "unknown" means the category or brand was not recorded.
- One month of data: patterns may differ in other seasons.

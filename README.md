# Which customers should a marketing campaign contact?

A pilot phone campaign contacted 2,240 customers. Each contact cost 3 and each sale earned 11, but only 15% bought, so contacting everybody lost money.
This project describes the customers, groups them, and predicts who will buy, to find how many are worth contacting.

## Results

**Contact about 18% of customers, those most likely to buy.** The loss becomes a profit:

| Who is contacted | ROC AUC | Share contacted | Profit per 1,000 customers |
|---|---|---|---|
| Everybody | | 100% | -1,321 |
| **Logistic regression** | 0.88 | 18% (15 to 20%) | **556** (494 to 696) |
| Random forest | 0.88 | 22% (14 to 26%) | 515 (287 to 611) |

Averages of ten random test sets; lowest and highest values in brackets. Profit in monetary units.

- **The two models are about equally good.** Logistic regression earned more in 6 of 10 test sets.
- Customers who accepted earlier campaigns buy much more often: 9% with none accepted, 31% with one, 82% with three or more.

![Profit by share of customers contacted](images/profit_curve.png)

![Purchase rate by type of customer](images/purchase_rate.png)

## Customer segments

A Self-Organizing Map (SOM) places similar customers close together; its cells are then grouped into three segments.

| Segment | Customers | Average income | Average spending | Children | Bought |
|---|---|---|---|---|---|
| 1. Low spending | 969 | 35,365 | 106 | 1.2 | 9% |
| 2. Medium spending, most discounts | 547 | 57,754 | 745 | 1.2 | 15% |
| 3. High spending, few children | 536 | 76,144 | 1,367 | 0.2 | 27% |

![Segments on the map](images/som_segments.png)

## Limitations

- One pilot campaign: the best share may change with another product, cost or price.
- The segments are not sharply separated (silhouette 0.28 with three groups, 0.37 with two).
- The date a customer joined is not used in the models.

## Files

- `marketing_campaign_targeting.ipynb`: full analysis
- `presentation.pdf`: project slides, updated with the corrected results; some of their charts are not in the notebook but use the same data and models
- `requirements.txt`: Python packages

**Data:** [Marketing Campaign](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign) on Kaggle (O. Parr-Rud, SAS Institute, 2014). Not included, because the page states no licence: download it and save it as `data/marketing_campaign.csv`.

## Authors

Isabella Cappiello, Diego Fracassi. Data Visualization course (Prof. Marco Guerzoni), Université de Strasbourg, 2024–2025.

*This is a corrected version. Added later: removal of 182 repeated customers, segments built from the SOM, and the share to contact chosen on training data only.*

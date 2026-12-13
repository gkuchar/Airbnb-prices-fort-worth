# What Drives Airbnb Prices in Fort Worth?

**Griffin Kuchar, Walker King & Mason Schroeder**
ECON 40313 035: Econometrics, Prof. Rishav Bista. December 12, 2026

A multiple regression (OLS) analysis of nightly Airbnb listing prices in Fort Worth, Texas, built on a hedonic pricing framework. The full paper is in [docs/Kuchar_King_Schroeder_Final_Report.pdf](docs/Kuchar_King_Schroeder_Final_Report.pdf), and the original proposal is in [docs/Kuchar_King_Schroeder_Proposal.pdf](docs/Kuchar_King_Schroeder_Proposal.pdf).

---

## Abstract

This project asks what determines nightly Airbnb prices in Fort Worth, Texas. Using 1,782 Inside Airbnb listings observed on September 17, 2026, we regress log nightly price on property type, bedrooms, bathrooms, distance from Sundance Square, log number of reviews and average guest rating. We also interact the hotel indicator with distance to test whether hotel prices fall faster away from downtown. The model explains about 59% of the variation in log price. Capacity, type of stay and proximity to downtown drive Fort Worth's Airbnb prices, and hotels depend on a central location far more than other listings do.

## Key findings

| Finding | Estimate |
|---|---|
| Variance in log price explained (R²) | ≈ 59% |
| Each additional bedroom | ≈ +19% price |
| Each additional bathroom | ≈ +21% price |
| Private room vs. entire home | ≈ −70% price |
| Each mile from downtown, non-hotel listings | ≈ −1.1% price |
| Each mile from downtown, hotel listings | ≈ −11% price |
| More reviews (log) | small positive effect (elasticity ≈ 0.034) |
| Average rating | no significant effect |

All effects hold the other variables constant.

## Research question and motivation

*What makes one Fort Worth Airbnb more expensive per night than another?*

Listings in the sample range from about $23 to more than $1,900 a night. The answer helps:

- **Hosts** price a listing and decide whether an upgrade, such as an extra bathroom, is worth the cost.
- **Guests** judge whether a listing is fairly priced.
- **City officials** understand a growing part of the local housing and tourism market.

Fort Worth is an interesting case because demand comes both from tourists visiting the Stockyards and downtown, and from families visiting Texas Christian University (TCU), who often need room for several people.

## Theoretical model and literature

Following Rosen (1974), a listing is a bundle of characteristics whose price reflects the implicit price of each. Airbnb studies group these characteristics into **property features**, **location** and **reputation** (Gibbs et al., 2018; Wang & Nicolau, 2017). The model includes at least one variable from each group. Housing work (Anglin & Gencay, 1996) supports bedrooms, bathrooms and location, and Teubner et al. (2017) support reputation.

The population model is:

$$
\begin{aligned}
\ln(\text{Price}_i) = {} & \beta_0 + \beta_1 \text{RentalUnit}_i + \beta_2 \text{PrivateRoom}_i + \beta_3 \text{Hotel}_i + \beta_4 \text{Guesthouse}_i \\
& + \beta_5 \text{Townhouse}_i + \beta_6 \text{Condo}_i + \beta_7 \text{Other}_i + \beta_8 \text{Bedrooms}_i + \beta_9 \text{Bathrooms}_i \\
& + \beta_{10} \text{Distance}_i + \beta_{11} \ln(\text{Reviews}_i) + \beta_{12} \text{Rating}_i + \beta_{13} (\text{Hotel}_i \times \text{Distance}_i) + u_i
\end{aligned}
$$

- **Base category:** Entire home.
- **Why logs:** price and review counts are always positive and heavily right-skewed. Logging makes both close to symmetric, and it gives percentage interpretations: an extra bedroom should raise price by a similar *percentage* for cheap and expensive listings.
- **Interaction:** distance has two slopes. It is β₁₀ for non-hotel listings and β₁₀ + β₁₃ for hotels.

### Hypotheses (H₀: βⱼ = 0 for all)

| Variable | H₁ | Intuition |
|---|---|---|
| Private room (β₂) | < 0 | Shared space, less privacy |
| Hotel (β₃) | > 0 | Professional service, built where demand is highest |
| Rental unit, guesthouse, townhouse, condo, other (β₁, β₄–β₇) | ≠ 0 | Exclusive use like a home, so there is no clear expected direction |
| Bedrooms (β₈) | > 0 | Capacity |
| Bathrooms (β₉) | > 0 | Comfort, holding capacity fixed |
| Distance (β₁₀) | < 0 | Downtown access is valuable |
| ln(Reviews) (β₁₁) | ≠ 0 | Reputation (+), but cheaper listings book more (−) |
| Rating (β₁₂) | > 0 | Quality signal |
| Hotel × Distance (β₁₃) | < 0 | Hotel guests pay for convenience, so location matters more for hotels |

## Data

**Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), Fort Worth, Texas listings file (`listings.csv.gz`), snapshot of **September 17, 2026**. It is an independent, public project that compiles listing information from Airbnb's public website.

- **Type:** cross-sectional. One observation is one Airbnb listing.
- **Sample:** the raw file has 2,431 listings. After dropping listings with a missing value in any model variable, **1,782 listings** remain.
- **Constructed variables:** `distance` is the haversine distance in miles from each listing's latitude/longitude to the center of Sundance Square. `int_hotel_distance` = hotel dummy × distance. Every other variable comes directly from the file.

### Variables

| Variable (Stata name) | Definition | Unit | Data type |
|---|---|---|---|
| ln(Price) (`lg_price`) | Natural log of the listed nightly price | Log dollars | Continuous (dependent) |
| Property type (`ptype_*`) | Seven 0/1 dummies: entire rental unit, private room in home, hotel, entire guesthouse, entire townhouse, entire condo, other. Base: entire home | 0/1 | Nominal |
| Bedrooms (`bedrooms`) | Number of bedrooms | Count | Discrete |
| Bathrooms (`bathrooms`) | Number of bathrooms (a half-bath is 0.5) | Count | Discrete |
| Distance (`distance`) | Haversine distance to Sundance Square | Miles | Continuous |
| ln(Reviews) (`lg_num_reviews`) | Natural log of all-time review count | Log reviews | Discrete |
| Average rating (`avg_rating`) | Mean guest rating | Score 1–5 | Interval, continuous |
| Hotel × Distance (`int_hotel_distance`) | Hotel dummy × distance | Miles | Continuous |

### Property type distribution

| Entire home | Entire rental unit | Private room in home | Other | Entire guesthouse | Hotel | Entire townhouse | Entire condo |
|---|---|---|---|---|---|---|---|
| 888 (49.8%) | 294 (16.5%) | 249 (14.0%) | 102 (5.7%) | 96 (5.4%) | 62 (3.5%) | 56 (3.1%) | 35 (2.0%) |

### Summary statistics (N = 1,782)

| Variable | Mean | Std. dev. | Min | Max |
|---|---:|---:|---:|---:|
| price ($) | 212.88 | 163.76 | 23.26 | 1,919.20 |
| lg_price | 5.135 | 0.677 | 3.147 | 7.560 |
| bedrooms | 2.091 | 1.224 | 0 | 8 |
| bathrooms | 1.591 | 0.746 | 0 | 5.5 |
| distance (mi) | 5.307 | 3.975 | 0.087 | 19.692 |
| num_reviews | 53.04 | 79.24 | 1 | 739 |
| lg_num_reviews | 2.908 | 1.627 | 0 | 6.605 |
| avg_rating | 4.790 | 0.449 | 1 | 5 |

Notable features: 10 listings charge over $1,000 a night and 82 charge under $50. 36 listings have 0 bedrooms (studios). 536 listings have a perfect 5.0 rating (skewness −5.6). 54 listings are more than 15 miles from downtown.

## Data analysis and diagnostics

- **Correlations with ln(price):** bedrooms 0.62, bathrooms 0.57, private room −0.60, distance −0.18, ln(reviews) 0.14, rating 0.06.
- **Multicollinearity:** the largest pairwise correlations are hotel × interaction term (0.86) and bedrooms × bathrooms (0.78). Neither is high enough for serious concern.
- **Homoskedasticity:** the residuals-vs-fitted plot shows no fanning in or out.
- **Normality:** the Jarque-Bera test gives 40.06, χ²(2), p ≈ 2.0e-9, so exact normality is rejected (mild right skew, heavy tails). The residual histogram is bell-shaped and centered on zero, and with N = 1,782 the CLT makes t-tests and CIs approximately valid.
- **Zero conditional mean:** this cannot be tested from residuals. Omitted amenities, host characteristics and photo quality are the main threats.

## Regression results

Estimated in Stata:

```stata
regress lg_price ptype_entire_rental_unit ptype_private_room_in_home ptype_hotel ///
    ptype_entire_guesthouse ptype_entire_townhouse ptype_entire_condo ptype_other ///
    bedrooms bathrooms distance lg_num_reviews avg_rating int_hotel_distance, level(99)
```

| Variable | Coefficient | Std. err. | t | P>\|t\| | 99% CI |
|---|---:|---:|---:|---:|---|
| Entire rental unit | 0.1174 | 0.0350 | 3.36 | 0.001 | [0.0272, 0.2076] |
| Private room in home | −0.7017 | 0.0403 | −17.43 | 0.000 | [−0.8055, −0.5979] |
| Hotel | 0.6107 | 0.1137 | 5.37 | 0.000 | [0.3175, 0.9040] |
| Entire guesthouse | −0.0024 | 0.0513 | −0.05 | 0.963 | [−0.1347, 0.1300] |
| Entire townhouse | 0.0771 | 0.0619 | 1.24 | 0.213 | [−0.0826, 0.2368] |
| Entire condo | −0.0068 | 0.0766 | −0.09 | 0.930 | [−0.2042, 0.1907] |
| Other | −0.0314 | 0.0484 | −0.65 | 0.516 | [−0.1562, 0.0933] |
| Bedrooms | 0.1935 | 0.0157 | 12.31 | 0.000 | [0.1529, 0.2340] |
| Bathrooms | 0.2072 | 0.0227 | 9.13 | 0.000 | [0.1487, 0.2656] |
| Distance from downtown | −0.0113 | 0.0029 | −3.84 | 0.000 | [−0.0188, −0.0037] |
| ln(Reviews) | 0.0337 | 0.0067 | 5.02 | 0.000 | [0.0164, 0.0509] |
| Average rating | 0.0249 | 0.0242 | 1.03 | 0.302 | [−0.0374, 0.0872] |
| Hotel × Distance | −0.0972 | 0.0212 | −4.59 | 0.000 | [−0.1519, −0.0426] |
| Intercept | 4.3156 | 0.1237 | 34.90 | 0.000 | [3.9967, 4.6344] |

| Fit statistic | Value |
|---|---|
| Observations | 1,782 |
| R² | 0.5926 |
| Adjusted R² | 0.5896 |
| F(13, 1768) | 197.82 (p < 0.001) |
| Root MSE | 0.43384 |

**Interpretation.** At the 1% level (critical t = ±2.5786), every coefficient is significant **except** entire guesthouse, entire townhouse, entire condo, other and average rating. The F-test rejects the joint null that all slopes are zero. Root MSE 0.434 means a typical prediction ranges from about 35% below to 54% above the actual price (e^±0.434). So the model explains log price fairly well but is weaker as a point predictor.

## Conclusions, omitted variable bias and limitations

**Omitted variable bias.**
- *Pool:* a pool likely raises price and is positively correlated with bathrooms, so the bathroom coefficient is likely **biased upward**.
- *Distance to TCU:* closeness to TCU likely raises price, and distance to TCU correlates 0.86 with distance to downtown. The downtown distance effect is therefore likely **overstated in magnitude**.

**Limitations.**
- Listed (asking) prices, not paid prices, from a single date, so seasonality (TCU move-in, football weekends) is not captured.
- The 62 hotel listings come from only ~15 distinct hotels, so the standard error on Hotel × Distance is likely understated.
- Listings with zero reviews were dropped because their average rating is missing.
- Amenities are omitted, and location is captured only by distance to one point.

**Extensions.**
- A recurring data pipeline to pull new Inside Airbnb snapshots and re-estimate over time.
- Drop average rating and use ln(reviews + 1) to keep zero-review listings.
- Add macro-location (distance to TCU, the Stockyards) and micro-location (nearest grocery store or gym) variables.

## Repository structure

```
.
├── README.md
├── data/
│   ├── inside_airbnb_ftworth_raw.dta   # raw Inside Airbnb Fort Worth listings (2,431 obs)
│   └── ftworth_airbnb_clean.dta        # cleaned analysis dataset (1,782 obs)
└── docs/
    ├── Kuchar_King_Schroeder_Proposal.pdf
    └── Kuchar_King_Schroeder_Final_Report.pdf
```

## Reproducing the results

1. Open `data/ftworth_airbnb_clean.dta` in Stata.
2. Run `summarize` and `correlate` for Tables 1–2, then run the `regress … , level(99)` command above for Table 3.
3. Diagnostics: `predict yhat`, `predict resid, residuals`, `scatter resid yhat`, `hist resid, normal`, `jb resid` (the `jb` command is in the user-written `jb` package: `ssc install jb`).

## References

Anglin, P. M., & Gencay, R. (1996). Semiparametric estimation of a hedonic price function. *Journal of Applied Econometrics, 11*(6), 633–648.

Gibbs, C., Guttentag, D., Gretzel, U., Morton, J., & Goodwill, A. (2018). Pricing in the sharing economy: A hedonic pricing model applied to Airbnb listings. *Journal of Travel & Tourism Marketing, 35*(1), 46–56.

Inside Airbnb. (2026). *Fort Worth, Texas listings data* [listings.csv.gz]. Retrieved November 4, 2026, from https://insideairbnb.com/get-the-data/

Rosen, S. (1974). Hedonic prices and implicit markets: Product differentiation in pure competition. *Journal of Political Economy, 82*(1), 34–55.

Teubner, T., Hawlitschek, F., & Dann, D. (2017). Price determinants on Airbnb: How reputation pays off in the sharing economy. *Journal of Self-Governance and Management Economics, 5*(4), 53–80.

Wang, D., & Nicolau, J. L. (2017). Price determinants of sharing economy based accommodation rental: A study of listings from 33 cities on Airbnb.com. *International Journal of Hospitality Management, 62*, 120–131.

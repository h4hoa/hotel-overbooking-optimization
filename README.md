# How Many Rooms Should a Hotel Overbook?

**Overbooking policies and cancellation prediction for a city hotel and a resort in Portugal**

Team project · MMGMT 722 Data Analytics using Python · McMaster University · Fall 2026
Ethan Ram · Suchana Das · Hanna Nguyen · Amarachi Chukwu · Shrey Kumar

---

## Key results

| Question | Method | Result (busy nights, Jan–Aug 2017, walk cost m = 2) |
|---|---|---|
| Should the hotels overbook? | Average-rate baseline vs. no overbooking | Cost cut by **74.5%** (City) and **61.7%** (Resort), about **€1.32M** and **€0.67M** |
| Does a cautious rule do better? | Newsvendor rule (critical ratio 1 ÷ (1 + m)) | Walked far fewer guests (111 vs 393 at City) but cost **10–22% more** in 2017, because cancellations rose after the period its rates came from |
| Can we predict which bookings cancel? | Logistic regression, random forest (time-based split) | Random forest: **AUC 0.753**, Brier 0.184, **16% better** than one per-hotel rate (Brier skill 0.1625) |
| Is one common rate good enough? | Prediction-based nightly limit | Using each night's predicted rate cut cost a further **25%** (City) and **8%** (Resort) |

**Takeaway for revenue managers:** the choice of formula matters less than keeping the cancellation rate current and reflecting each night's mix of bookings.

## The problem

At these two hotels, 37% of bookings were cancelled or no-shows (2015–2017). An empty room cannot be resold once the night has passed, but accepting too many bookings forces the hotel to "walk" guests to another hotel, which costs more than an empty room. We asked:

1. How many bookings should each hotel accept per night to minimise the cost of empty rooms and walked guests?
2. Can we predict which bookings will cancel, and is one common cancellation rate good enough?

## Approach

- **Data:** Hotel Booking Demand (Antonio, de Almeida & Nunes, 2019): 119,390 bookings, July 2015 – August 2017. Cleaned to 118,565 bookings; 14,587 non-refundable bookings (99.4% cancelled, released group blocks) are excluded from the main analysis and kept as a robustness check.
- **Time-based split:** 2015–2016 for estimation, January–August 2017 for testing. Hotel capacity is estimated from training nights only.
- **Policies compared:** no overbooking, an average-rate baseline, the newsvendor rule, the best number in hindsight (yardstick only), and a prediction-based nightly limit. All scored with the same cost function at walk costs m = 1.5, 2 and 4.
- **Prediction:** 16 features known before arrival (leakage columns excluded), logistic regression and a random forest tuned with time-ordered cross-validation for AUC and Brier score.

## My contributions

This was a five-person team project; each member owned one part of the analysis, and the whole team wrote the introduction, conclusions and presentations.

**I built the newsvendor overbooking rule and its robustness checks** (notebook sections 6 and 7c–7f; report sections 3.3–3.5):

- Implemented the newsvendor rule at three walk costs (m = 1.5, 2 and 4). It sets a "careful" cancellation rate at the critical-ratio percentile of past busy-night rates, so it overbooks less than the baseline when walking a guest is expensive.
- Ran the cost-sensitivity analysis and two robustness checks: rates estimated from all nights instead of busy nights, and keeping non-refundable group bookings.
- Explained why the rule cost 10–22% more than the baseline in 2017: busy-night cancellation rates rose from 31.3% to 36.0% (City) and 26.0% to 34.4% (Resort), so any rate fixed on 2015–2016 accepted too few bookings. An in-sample check (5–36% cheaper on the nights its rates came from) and a month-by-month comparison confirmed the rule works when cancellation patterns are stable.
- This finding became the team's recommendation to recalculate the cancellation rate each season.

## Repository contents

```
hotel_booking_analysis.ipynb   full analysis, raw file → results (about 15–30 min to run)
reports/
  Hotel_Overbooking_Final_Report.pdf
  Hotel_Overbooking_Slides.pdf
```

## How to run

1. Download the raw Hotel Booking Demand file from Kaggle ([link to the exact dataset you used]) and save it as `hotel_booking.csv` next to the notebook.
2. Install `pandas`, `numpy`, `scikit-learn`, `matplotlib` and `plotly`.
3. Run all cells from the top. The notebook cleans the raw file, runs every analysis in report order and checks key figures against expected values.

The raw data is not included in this repository. The notebook drops the dataset's generated personal-detail columns (names, emails, phone numbers, card numbers) as its first cleaning step.

## Limitations

Capacity and the cost of walking a guest are estimated, so results are shown for three walk costs. Walked guests are not visible in the data, so the evaluation assumes enough demand on busy nights. The prediction-based savings are an upper bound, because a hotel only knows each night's full set of bookings close to the date.

## AI use

Claude (Anthropic) was used to review and combine code, check figures, and draft and shorten report text. The team made every analytical decision and verified every number against the notebook. Details, including the errors we caught, are in Appendix B of the report.

## Data source

Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief, 22*, 41–49. https://doi.org/10.1016/j.dib.2018.11.126

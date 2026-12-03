# Quba Mosque Visitors: 1448H Forecast

Forecasting monthly visitors to Quba Mosque (Madinah) for every month of Hijri year **1448**, using three years of official data (1445 to 1447H), and answering three planning questions:

1. Which months will be **least crowded**?
2. Which months will be **most crowded**?
3. What is the expected **growth rate** of 1448H?

It also classifies each month as **Low / Medium / High** crowd level, so visitors and operators can plan around it.

**Live interface:** `https://<your-username>.github.io/quba-mosque-forecast/` (see "Interactive interface" below)

---

## Data

- **Source:** [Saudi Open Data Portal: Numbers of visitors to Quba Mosque](https://open.data.gov.sa/ar/datasets/view/6b4a85e7-c8d1-478d-bb07-0a3a6e7eaf0d/resources)
- **Content:** monthly visitor counts, Hijri years 1445, 1446 and 1447 (36 months)

| Hijri year | Total visitors |
|---|---|
| 1445 | 22,876,030 |
| 1446 | 25,264,463 |
| 1447 | 29,665,661 |

---

## Method

With only 36 data points, a complex model would overfit. I used two simple, explainable methods and averaged them.

1. **Cleaning:** the file stores the year only on the first row of each year and has yearly total rows, so I forward-filled the year, removed total rows, converted Arabic month names to month numbers, and **validated** that every year has exactly 12 months and no unknown names.
2. **Growth method:** each month of 1447 multiplied by the 1447 / 1446 total growth ratio.
3. **Regression:** linear regression on `log(visitors)` with a yearly trend plus one effect per month (month dummies). The log makes growth behave as a percentage.
4. **Blend:** the average of both methods is the final forecast. Blending reduces the risk of relying on one method's weakness.
5. **Crowd level:** each month's forecast divided by the 1448 average month. **Low** below 0.9, **Medium** 0.9 to 1.2, **High** above 1.2.

---

## Results

- **1448H forecast total: 33,986,117 visitors**, a growth of **+14.6%** over 1447H.
- Most crowded months: **<fill from notebook section 5.2>**
- Least crowded months: **<fill from notebook section 5.1>**
- Full month-by-month forecast and crowd levels: see the notebook and `quba_results_1448.xlsx`.

---

## Interactive interface

`Quba_Mosque_Visitors.html` is a self-contained, Arabic (RTL) web interface that presents the history, the forecast and the answers. It needs no server: download it and open it in a browser, or view it live through GitHub Pages.

---

## Tools

`Python` · `pandas` · `NumPy` · `scikit-learn` · `Plotly` · `openpyxl` · `HTML/CSS/JavaScript` · `Google Colab`

---

## How to run

**Google Colab:** open the notebook, choose *Runtime → Run all*, and upload the CSV from `data/` when asked. An Excel file with the results downloads at the end.

**Local Jupyter**
```bash
git clone https://github.com/<your-username>/quba-mosque-forecast.git
cd quba-mosque-forecast
pip install -r requirements.txt
jupyter notebook Quba_Forecast_1448H.ipynb
```
Local use: the notebook imports `google.colab` for the upload dialog. Replace the upload cell with `data = pd.read_csv("data/<csv file name>")` and delete the `google.colab` import.

---

## Repository structure

```
quba-mosque-forecast/
├── Quba_Forecast_1448H.ipynb
├── index.html                  # interactive interface (also served by GitHub Pages)
├── data/
│   └── Numbers of visitors to Quba Mosque CSV.csv
├── requirements.txt
└── README.md
```

---

## Limitations

- **Only 3 years (36 points):** seasonality is estimated from three observations per month, so the forecast is an estimate, not a guarantee.
- **Hijri calendar shifts:** Ramadan and Hajj move across Gregorian seasons, but the Hijri-month view used here keeps them aligned.
- **No prediction intervals** and no external factors (events, capacity, policy changes).
- **No backtest yet:** accuracy was not measured on held-out data.

## Future work

- Backtest by forecasting 1447 from 1445 to 1446 and report the error (MAPE).
- Add prediction intervals.
- Try seasonal models (SARIMA, Prophet) once more years are available.

---

## Author

**[Your Name]** · [LinkedIn](https://linkedin.com/in/your-profile) · [Email](mailto:you@example.com)

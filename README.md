# Forecasting Next-Day Bike Rental Demand in Washington, D.C. Using Machine Learning

M516 Business Project in Big Data & AI · Parthiv Trivedi

The notebook compares two calendar rules with Ridge and histogram gradient boosting for a one-day-ahead forecast of network-wide rentals.

## Project links

- Repository — [Bike-Rental-Demand-Forecasting](https://github.com/Parth1v/Bike-Rental-Demand-Forecasting)
- Screen demonstration — [Watch on YouTube (3 min 58 sec)](https://youtu.be/dmmkyd472nc)

## Run in Jupyter

1. Keep the included `day.csv` beside `M516_Bike_Demand_Harvard.ipynb`. To get a fresh copy, download [Bike Sharing in Washington D.C.](https://www.kaggle.com/datasets/marklvl/bike-sharing-dataset) and extract day.csv. Place it beside M516_Bike_Demand_Harvard.ipynb.
2. Use a Python 3.11–3.13 environment with Jupyter. Install the tested data packages in that environment with the command below.
3. Open the notebook, choose the matching Python kernel and select **Run → Run All Cells**. Tables and charts appear inline.

```bash
python -m pip install numpy==2.3.5 pandas==2.2.3 scikit-learn==1.8.0 matplotlib==3.10.8
```

The notebook expects one row per day for 2011–2012 with dteday and cnt. If the import stops, check the filename, folder, and that you selected the daily file. The first seven dates provide history. The remaining 724 rows split into 540 training, 92 validation and 92 test observations. Each forecast uses the actual counts known through the preceding day.

## Expected results

Ridge has a validation MAE of 667.09 and a test MAE of 918.07 rentals per day. Yesterday’s count gives a test MAE of 951.74. Section 11 illustrates the next forecast with 2,702 rentals for 1 January 2013.

## Data attribution

Fanaee-T, H. 2013. *Bike Sharing*. UCI Machine Learning Repository. [Online]. Available at https://doi.org/10.24432/C5W894 [Accessed 12 December 2026]. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The original day.csv is used unchanged.

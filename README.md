# Do Low-Variance Principal Components Predict Rain?

Testing Jolliffe's (1982) warning on 142,000 days of Australian weather data.

When PCA is used before a regression, the usual habit is to keep the components that explain 80 to 95% of the variance and throw away the rest. Jolliffe (1982) argued that this is a mistake: PCA ranks components by how much the **inputs** vary, never by how strongly they relate to the **target**, so a tiny component can still be an important predictor. His examples did not include rainfall, so this project tests his warning on next-day rain prediction.

This is my part (Paper 3) of a three-person team research project for CS481. My teammates covered the other two papers.

## Key findings

- **The biggest component is not the most useful.** PC1 (mostly temperature) holds 32.4% of the sensor variance but only 5.4% of the rain information. PC2 (pressure and cloud) carries 68.1%.
- **The 90% rule throws away rain information.** It drops PC10 to PC16, which hold 7.6% of the variance but 13.2% of the rain information in the training years, and 17.1% in the unseen test years.
- **Three dropped components are among the most useful for rain.** PC12 (gustiness), PC13 (gap between night and day temperature) and PC15 (pressure falling during the day) rank 3rd, 4th and 8th for rain. PC15 holds only 0.19% of the variance.
- **Choosing components by their link to rain beats choosing by size.** With 6 components, the rain-ranked model has a test RMSE of 0.745 against 0.761 for the variance-ranked one, and it also beats the 95% rule with 11 components (0.755).
- **The usual rules keep too few components here.** The 80/90/95% rules keep 6, 9 and 11 components; cross-validation picks 15.

![Sensor variance vs rain signal for each component](figures/figures/fig4_variance_vs_rain_train_test.png)

*Light bars: share of sensor variance. Dark bars: share of rain information in the training and test years. The shaded area is what the 90% rule throws away.*

![Test error at equal size for both ways of ranking components](figures/figures/fig5_equal_size_ranking.png)
*Test error (lower is better) for models using the same number of components, ranked by variance (usual) or by link to rain (Jolliffe).*

## Data

[Rain in Australia (weatherAUS)](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package) on Kaggle, based on daily observations from the Australian Bureau of Meteorology. The dataset is not included in this repository; the notebook downloads it from Kaggle.

- 49 stations, November 2007 to June 2017
- **Inputs:** 16 daily sensor readings (temperature, humidity, pressure, wind, cloud, sunshine, evaporation, rainfall)
- **Target:** the next day's rainfall at the same station, modelled as log(1 + mm)
- **Split by time:** train on 2007 to 2014 (98,853 days), test on January 2015 to June 2017 (43,164 days)

## Method

1. Fill missing sensor values with the training median and standardise each sensor (fitted on training days only).
2. Run PCA and note how many components the 80%, 90% and 95% variance rules keep.
3. For each component, compare its share of variance with its share of the rain information (its squared correlation with the target).
4. Repeat Jolliffe's cloud-base example with pairs of related sensors (for example MinTemp and MaxTemp).
5. Add the dropped components back one at a time to see which ones lower the test error.
6. Choose the number of components with time-series cross-validation, and compare ranking components by variance with ranking them by their link to rain (inside each fold).
7. Compare all rules on the test years using RMSE, R² and AUC (rain vs no rain).

## How to run

Open `P3_Prince_Jolliffe_weatherAUS.ipynb` in [Google Colab](https://colab.research.google.com/) (File → Open notebook → GitHub) and run all cells. The first cell downloads the dataset from Kaggle with `kagglehub`. To run it locally instead, install the libraries in `requirements.txt` and run it in Jupyter.

## Limitations

- Principal component regression is a linear model; it explains about 35% of the variation in next-day rain (R² 0.35). The goal is to compare rules for choosing components, not to build the best possible forecast.
- All 49 stations are modelled together; stations in different climates may behave differently.
- Sunshine, evaporation and cloud are missing at many stations and were filled with the training median.

## References

- I. T. Jolliffe, "A Note on the Use of Principal Components in Regression," *Journal of the Royal Statistical Society, Series C (Applied Statistics)*, 31(3):300–303, 1982. [doi:10.2307/2348005](https://doi.org/10.2307/2348005)
- S. Manandhar, S. Dev, Y. H. Lee, S. Winkler, Y. S. Meng, "Systematic Study of Weather Variables for Rainfall Detection," 2018. [arXiv:1805.01957](https://arxiv.org/abs/1805.01957)
- S. Sahriman, A. Djuraidah, A. H. Wigena, "Application of Principal Component Regression with Dummy Variable in Statistical Downscaling to Forecast Rainfall," *Open Journal of Statistics*, 4(9):678–686, 2014. [doi:10.4236/ojs.2014.49063](https://doi.org/10.4236/ojs.2014.49063)
- F. Pedregosa et al., "Scikit-learn: Machine Learning in Python," *JMLR* 12, 2011.

## Author

Prince Yadav. Team members on the wider project: Christin Philip and Jagadeesh Mithery.

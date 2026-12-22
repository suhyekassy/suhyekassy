[← Portfolio](https://github.com/suhyekassy) &nbsp; / &nbsp; NO. 02 &nbsp; / &nbsp; TEAM

# Busan Metro

<img alt="A metro train passes the Busan skyline and Gwangan Bridge at sunset." src="./metro.jpg" width="520">

## Forecasting hourly boardings on Busan Metro

Our team tested whether XGBoost could beat a simple forecast for each station and hour. For a Friday at 8 a.m., the baseline averages the previous four Fridays at 8 a.m.

Across 981,120 station hours, the model cut mean absolute error by 33.4%. Past ridership made the biggest difference. We used observed weather for the forecast day, so real forecasts may be less accurate.

On days with a home game scheduled, Sajik Station averaged 1,612 boardings from 9 to 10 p.m. The model predicted 1,188. It caught the evening surge but missed 424 riders on average.

**Highest project score in the Machine Learning course**

[Code and experiments on GitHub](https://github.com/suhyekassy/busan-metro-forecasting)

---

[Back to profile](https://github.com/suhyekassy) &nbsp; / &nbsp; [Next project → EviCARE](./care.md)

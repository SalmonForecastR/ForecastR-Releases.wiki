## Step 1: Choose Basic Settings For Model Ranking

*Note: These settings are selected on the left-hand panel in the "Compare" Tab.*

### Choose An Evaluation Type



### Choose Performance Measures

* Rank models based on 1 of the performance measures, or some aggregate index of multiple, user-selected performance measures. (See list of performance measures [here](https://github.com/SalmonForecastR/ForecastR-Releases/wiki/8-Performance-Evaluation#performance-measures))
* Default setting is to include all 6 alternative performance measures (with equal weighting)


### 



## Step 2: Review Alternative Ranking Approaches

*Note: 

* 3 basic options:
   * Choose best performing model by age, then add the forecasts (Total_SumBestByAge)
       * This option take the residuals for each age class, calculates the performance measures for each age class, 
         and calculates the rank for each age class
       * Then it selects the best model for each age class based on the average rank for that age class across the 
         alternative performance measures
       * Lastly, the best forecast for each age class are added up
   * Choose the single model with the best performing total forecast (Total_FC)
       * For each forecast, this option adds up the annual observed by age and the annual forecast by age to get annual 
         total residuals
       * Then it calculate the performance measures and model ranks using these total residuals and selects the model with 
         the best average rank across performance measures
       * Lastly, it take the forecast from the model with the best rank based on total residuals
   * Choose the single model with the best performance across age classes (Sum_CumulRank)
       * This option takes the residuals for each age class, calculates the performance measures for each age class, 
         and calculates the rank for each age class
       * Then it selects the best overall model based on the sum of ranks across age classes, where the rank for each age 
         is the average across the alternative performance measures
       * Lastly, it takes the forecast for the best overall model

## Step 3: Choose How Ranks Are Calculated

In addition, forecastR can produce model ranking using two different approaches: ordinal and scaled. Ranks of model relative performance are commonly calculated on an ordinal scale (first, second, third,... place). In forecastR a model's rank, by each performance measure (PM), is calculated and the PM ranks by model are then summed (or averaged) to produce an overall rank estimate. Ordinal ranking removes fine scale information on the relative performance of models, potentially resulting in model rank ties. Scaled ranking is an alternative method to ordinal ranking that preserves the relative performance of models as represented in each PM. Additionally, as each PM outcome is presented on a common scale (i.e. rank), results across PM types can be compared and summarized. The scaled method simply applies a linear scaling of the distance between PM values while fixing the best PM value equal to 0 and the worst PM value equal to the number of models assessed. Thus, like ordinal scaling the top model will have a rank of 1 and the worst model rank will equal the number of models assessed, but intermediate models will have fractional values indicating relative distance from the best model. ForecastR can present results using either ordinal or scaled ranking.

In cases when the ordinal ranking (which is the default approach) produces the same best average rank for more than one model, scaled ranking can be useful to identify a winner model.

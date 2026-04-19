## Correlation Analysis ###
SKU sales show a stronger relationship with housing completions (COMPUTSA) than with housing starts (HOUST). The most useful signals are generally smoothed trends (roll3) and year-over-year changes (pct_12m), rather than raw monthly levels or one-month changes. The most common winning timing pattern is a 3- to 6-month lag, especially 6 months, which suggests sales tend to respond to housing activity with a delay.

At the SKU level, many of the best-fit correlations are moderately strong, but they should be treated as exploratory rather than final, because each SKU was optimized across many feature combinations. The clearest portfolio-level takeaway is that COMPUTSA, especially in smoothed or YoY form, is the better macro driver to use as a benchmark signal. If you want one standardized macro relationship to carry forward, COMPUTSA_roll3_lag6 is the strongest candidate from this analysis.

Use best_beta as the SKU-level scaling coefficient and best_corr as the confidence check.
For each SKU, best_beta tells you the estimated change in sales_units associated with a 1-unit increase in the selected housing driver (COMPUTSA or HOUST). For example, if a SKU has best_beta = 0.18, then a 1-unit increase in the chosen housing series is associated with an estimated increase of 0.18 sales units for that SKU. best_corr should not be used as the scaling factor; instead, it tells you how strong and reliable that relationship appears to be. Higher absolute values mean a stronger relationship.

In practice, use best_beta for planning or sensitivity calculations, and use best_corr plus observation count as a filter before trusting the result. A simple rule is to rely more on coefficients where abs(best_corr) is at least moderate and the SKU has enough history. So the workflow is: identify the SKU, check its best_driver, use best_beta as the coefficient, and confirm that best_corr is strong enough to make the relationship worth using.




## Correlation Analysis
Make sure to create the config.json file and include your FRED API key. Use the format below
{ 
  "FRED_API_KEY": "(Enter your key here)" 
}

## Correlation Analysis Data Dictionary
    sku_nbr: Unique product number
    sku_name: Unique Product name
    correlation: Percent strength of relationship
    abs_correlation: absolute value percent strength of relationship
    sales_feature: The sales metric that was tested against each FRED feature.

    Possible values:

    sales_level = raw sales_units
    sales_pct_1m = month-over-month percent change in sales_units
    sales_pct_12m = year-over-year percent change in sales_units
    sales_roll3 = 3-month rolling average of sales_units

    ## Loop tests each sales_feature against each fred_feature and stores which pairing had the strongest correlation for that SKU.
    fred_feature: The database and window used
    n_obs: Number of observations to use in the rolling average calculation
    best_beta: the regression slope for the best driver - ####This is the coefficent####
    best_driver: Which Fred Database performed best 
    best_corr: The correlation best between the best driver and the target variable

Running the full correlation_analysis notebook will give you the graph outputs for each sku

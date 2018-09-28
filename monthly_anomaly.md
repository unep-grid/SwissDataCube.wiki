This script allows user to compute anomaly on a selected month and year using the full Sentinel 2 imagery for the selected month.

1. Extract a mini dataset for selected area and month
1. Apply a mask
1. Apply mathematical expression to all dates & calculate mean (to be used as baseline)
1. Extract selected year & calculate mean
1. Calculate anomaly the inverse way of CEOS example ((selected - baseline) / baseline)
1. Compute quality and add it to dataset_out

### Main input parameters:

- **anom_year** & **anom_month**: year and month to compute anomaly (mean compared with mean of all available scenes for the selected month)
- **bands**: bands needed by the mathematical expression
- **math_expr**: mathematical expression to apply on **bands**
- **cat_band**: band containing the classification (either *slc* or *cf_mask* for respectively Sentinel 2 or Landsat products
- **keep_cats**: categories of cat_band considered as data (see table below)
- **chunk_size** = chunk area (benchmark showed 0.15 is the best value (in used hardware) in the case of a 2 bands expression)
- **dis_range**: values range to display (to be zero centered it has to be symetrical) on figures

![](https://github.com/GRIDgva/SwissDataCube/blob/master/notebooks/diagrams/documentation/mask_bands_table.png)

For example using **cat_band = 'slc'** with **keep_cats = [4]** will compute the anomaly on pixel classified as vegetated only (see below figure with French Geoportail Ortophoto as a background).

![](https://github.com/GRIDgva/SwissDataCube/blob/master/notebooks/diagrams/documentation/s2_monthly_anomaly_veg_only.png)

For more details see *Configuration* section and *expr_anom* function below


### Output:
- Percentage of change (anomaly)
- Output quality (percentage of pixel with data (through time) baseline * selected)

![](https://github.com/GRIDgva/SwissDataCube/blob/master/notebooks/diagrams/documentation/ndvi_anomaly_products.png)

Outputs are available as

- geotiff (full dataset, integer format using "deflate" compression (*compress="deflate" added to utils/dc_utilities.py write_geotiff_from_xr*))
- figures (in script): maps & histograms (restricted to **dis_range** values)

![](https://github.com/GRIDgva/SwissDataCube/blob/master/notebooks/diagrams/documentation/monthy_anomaly_output.png)

If you have credentials for the Swiss Data Cube, you can play with a demo script at [http://calc.unepgrid.ch:8080/notebooks/monthly_anomaly.ipynb](http://calc.unepgrid.ch:8080/notebooks/monthly_anomaly.ipynb)

The code and the demo jupyter notebook script can be found [here](https://github.com/GRIDgva/SwissDataCube/tree/master/notebooks)
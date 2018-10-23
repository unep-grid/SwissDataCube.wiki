The following function (**__draw_map__**) allows a user to create an empty map to be used to draw a polygon or rectangle. Then the user can use the output of the function (dc) to get the AOI extent and visualize it using (**__display_map__**) function.

You may have to install **__ipyleaflet__** extension and enable it:
```bash
source /home/sdcuser/Datacube/datacube_env/bin/activate
pip install ipyleaflet
jupyter nbextension enable --py --sys-prefix ipyleaflet
```
If you have credentials for the Swiss Data Cube, you can play with a demo script at

[http://sdc.unepgrid.ch:8080/notebooks/demo_FUN_draw_map.ipynb](http://sdc.unepgrid.ch:8080/notebooks/demo_FUN_draw_map.ipynb)

or

[http://calc.unepgrid.ch:8080/notebooks/demo_FUN_draw_map.ipynb](http://calc.unepgrid.ch:8080/notebooks/demo_FUN_draw_map.ipynb)

The code and the demo jupyter notebook script can be found [here](https://github.com/GRIDgva/SwissDataCube/tree/master/notebooks)
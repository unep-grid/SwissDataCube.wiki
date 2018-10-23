The following function (**__draw_map__**) allows a user to create an empty map to be used to draw a polygon or rectangle. Then the user can use the output of the function (dc) to get the AOI extent and visualize it using (**__display_map__**) function.

You may have to install **__ipyleaflet__** extension and enable it:
```bash
source /home/sdcuser/Datacube/datacube_env/bin/activate
pip install ipyleaflet
jupyter nbextension enable --py --sys-prefix ipyleaflet
```
This repo contains a set of scripts that can produce a series of image pairs and scatter plots as well as CSV files containing cloud distance and height information.

This can be called a shell script `Findclouds.sh`:

which call the following python functions in order:

1. `optical depth plotter.py` Takes in camera (int) and date (str: 'YYYY-MM-DD') arguments
   * takes a set data path structure for GEOS data and photos.
   * camera details currently set in script
   * known points set in script e.g. observatory
   * outputs pngs to images/FOV_on_optical_depth/<date>/camera/<camera>/<date>.png and csv of distances to cloud for each photo time  results/<date>/Cloud_distnaces_camera_<camera>.csv

2. `cloudtop_pixel_heights.py` Takes in camera (int) and date (str: 'YYYY-MM-DD') arguments
   * takes a set data path structure for photos.
   * outputs csv of pixels of boxes round clouds for each photo to  results/<date>/cloud_pixels_camera.csv, outputs boxed cloud image to images/cloud_top_heights/<date>/<camera>

3. `calculate_heights.py` Takes in camera (int) and date (str: 'YYYY-MM-DD') arguments

4. `image_pairs.py` Takes in camera (int) and date (str: 'YYYY-MM-DD') arguments




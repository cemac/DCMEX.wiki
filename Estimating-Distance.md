Distance to from camera to cloud estimate.

## Data 

* GPS of camera taken from metadata.

* Yaw data recorded daily on camera set up (dubious quality data)

* GEOS optical depth data (regridded and parallax effect taken into account

# Preprocessing 

## GEOS data:

The optical depth data was adjusted and regridded following the method of [Bielinski et al 2020](https://www.mdpi.com/2072-4292/12/3/365), this is outline in script [distance estimator parallax](https://github.com/cemac/DCMEX/blob/main/manual/distance_estimator_parallax.py. Code provided my Declan Finney. For this workflow we extract area and times of interest from channel ABI-L2-CODC in the preprocessed data.

We extract the frames the cover the timeframe we have photos for and then filter out cirrus cloud by setting an optical depth-threshold of 3.6 as we are looking for cumulus cloud rather than cirrus cloud. This was taken from X (*i don't have a good reference for this*

## Camera Field of View and location of objects 

I order to work out what is in the picture we estimated the cameras field of view. Using thin lens equations [1,2]

$$\text{AFOV} = 2 \times \tan ^{-1} \left(\frac{ \text{sensor width} }{2  \times \text{focal length}}  \right) $$


![https://github.com/cemac/DCMEX/blob/main/figures/FOV_example.png?raw=true](https://github.com/cemac/DCMEX/blob/main/figures/FOV_example.png?raw=true)





References:
* [1]*"Fundamentals of Photonics, Bahaa E. A. Saleh and Malvin Carl Teich, 2007, FOV diagram"*
* [2]*"Introduction to Modern Optics, Author: Grant R. Fowles, Dover Publications, 1989 - thin lens equations"*


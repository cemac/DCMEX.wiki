Each script outputs figures and CSV files.

# Final outputs

## Images:

* image pairs library `/gws/nopw/j04/dcmex/users/hburns/images/image_pairs/<YYYY-MM-DD>/<camera number>/`
* scatter plots `/gws/nopw/j04/dcmex/users/hburns/results/<date>/`
   * cloud top and bases heights estimated from box 1 and box 2 separately vs time
   * max cloud top estimated from either box vs time
   * horizontal movement of box 1 and box 2 (center x point in picture) vs time
   * distance vs time
* single images: `/gws/nopw/j04/dcmex/users/hburns/images/cloud_top_heights/<YYYY-MM-DD>/<camera number>/` and `/gws/nopw/j04/dcmex/users/hburns/images/FOV_on_optical_depth/<YYYY-MM-DD>/<camera number>/` also exist but its probably best to look at just the image pairs 


## CSV files ##

### cloud_top_heights.csv

|   | Time                | distance_to_cloud (km) | CT1  | CT2  | CB1  | CB2  | CTP1 | CTP2 | CBP1 | CTBP2 | W1  | W2  | X1  | X2  | MAXCTH | CBP2 |
|---|---------------------|-------------------|------|------|------|------|------|------|------|-------|-----|-----|-----|-----|--------|------|
| 0 | 2022-07-25 15:43:36 | 29.756961342305225| 2.64 | 3.77 | 2.45 | 3.42 | 3700 | 3261 | 3774 |       | 559 | 360 | 5393 | 4274 | 3.77   | 3394.0|


* **Time:** Time YYYY-MM-DD HH:MM:SS 
* **distance to cloud:** (km)
* **CT1:** Cloud top height (top of box 1 ) (km asl)
* **CT2:** Cloud top height (top of box 2 )(km asl)
* **CB1:** Cloud base height (bottom of box 1 )(km asl)
* **CB2:** Cloud base height (bottom of box 2 )(km asl)
* **MAXCTH:** max cloud top height from box one or 2 (km asl)
* **CTP1:** top of box 1 pixel height (pixel) (required for image pairs) 
* **CTP2:** top of box 2 pixel height (pixel) (required for image pairs) 
* **CBP1:**  bottom of box 1 pixel height (pixel) (required for image pairs) 
* **CTBP2:** bottom of box 2 pixel height  (pixel) (required for image pairs) 
* **W1:** width of box1 (pixels) (required for image pairs) 
* **W2:** width of box2 (pixels) (required for image pairs)
* **X1:** left side starting point box1 (pixels) (required for image pairs)
* **X2:** left side starting point box2 (pixels) (required for image pairs)

### cloud_pixels_camera_<x>.csv

Temporary data store

* **Times:** HHMMSS
* **CT1:** top of box 1 pixel height (pixel) (required for image pairs) 
* **CT2:** top of box 2 pixel height (pixel) (required for image pairs) 
* **CB1:**  bottom of box 1 pixel height (pixel) (required for image pairs) 
* **CB2:** bottom of box 2 pixel height  (pixel) (required for image pairs) 
* **W1:** width of box1 (pixels) (required for image pairs) 
* **W2:** width of box2 (pixels) (required for image pairs)
* **X1:** left side starting point box1 (pixels) (required for image pairs)
* **X2:** left side starting point box2 (pixels) (required for image pairs)

## Cloud_distnaces_camera_<x>.csv

Temporary data store

|   | Datetimes                 | Distance          | CT_lat | CT_lon |
|---|---------------------------|-------------------|--------|--------|
| 0 | 2022-07-25T16:02:35.760992000 | 29.756961342305225 | 27     | 27     |

* **Datetimes:**
* **Distance:** distance to cloud in km
* **CT_lat:** index of max depth latitude
* **CT_lon:** index of max depth longitude

# Example scatter plots and image pairs

![](https://github.com/cemac/DCMEX/blob/main/figures/catter_2_1.png?raw=true)

![](https://github.com/cemac/DCMEX/blob/main/figures/Scatter_2_2.png?raw=true)

![](https://github.com/cemac/DCMEX/blob/main/figures/Scatter_2max.png?raw=true)

![](https://github.com/cemac/DCMEX/blob/main/figures/scatter1.png?raw=true)

![](https://github.com/cemac/DCMEX/blob/main/figures/impair1.png)

![](https://github.com/cemac/DCMEX/blob/main/figures/impair2.png)


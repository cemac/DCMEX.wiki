Manually we can just measure the pixel height of using a program like Gimp or Inkscape, this isn't feasible to do for all 15000 images though! [cloudtop_pixel_heights.py](https://github.com/cemac/DCMEX/blob/main/automated/Scripts/cloudtop_pixel_heights.py) uses OpenCV to automatically find the cloud top edge.

# Process

## Read in image

![](https://github.com/cemac/DCMEX/blob/main/figures/cloud_example.png?raw=true)

## Grey scale it

![](https://github.com/cemac/DCMEX/blob/main/figures/cloud_example_grey.png?raw=true)

## Apply Mask using whiteness threshold, and apply guassian blur

![](https://github.com/cemac/DCMEX/blob/main/figures/cloud_example_grey_masked_blurred.png?raw=true)

## Use open CV edge dection

![](https://github.com/cemac/DCMEX/blob/main/figures/cloud_edge.png?raw=true)

## Box cloud  

![](https://github.com/cemac/DCMEX/blob/main/figures/cloud_box_example1.png?raw=true)

<hr>

# Examples

![](https://github.com/cemac/DCMEX/blob/main/figures/cloud_contour3.png?raw=true)
![](https://github.com/cemac/DCMEX/blob/main/figures/cloud_box_example3.png?raw=true)
![](https://github.com/cemac/DCMEX/blob/main/figures/cloud_contour4.png?raw=true)
![](https://github.com/cemac/DCMEX/blob/main/figures/cloud_box_example4.png?raw=true)


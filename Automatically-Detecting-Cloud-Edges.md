Manually we can just measure the pixel height of using a program like Gimp or Inkscape, this isn't feasible to do for all 15000 images though! [cloudtop_pixel_heights.py](https://github.com/cemac/DCMEX/blob/main/automated/Scripts/cloudtop_pixel_heights.py) uses OpenCV to automatically find the cloud top edge.

# Process

1. Read in image
2. Grey scale it
3. Apply Gaussian Blur
4. Use open CV edge dection
5. Box cloud  

27, 1,1538

# Camera info
# https://www.digicamdb.com/specs/canon_eos-6d-mark-ii/
#
# 26,200,000 photosites (pixels) on this area. distance between pixels: 5.73 µm
# 861.6 mm2
#
# Sensor height = 35.9 x 24 mm so 24mm high
# Image width x height: 6240 x 4160
# Camera parameters
D = 1000        # Distance from camera to object in meters
focal_length_mm = 50         # Focal Length in mm
sensor_height_mm = 24        # Sensor height in mm
sensor_width_mm = 35.9       # Sensor width in mm
focal_length_mm = 50.0       # Focal length in mm

Height (mm) / height (pix) = (Distance to Object (mm) x Object height on sensor (px)) / Focal Length (mm)


# Object height on sensor =  (Sensor height (mm) × Object height (pixels))
#                                      / Sensor height (pixels)
# Sensor height (px) = Sensor height (mm) / distance between pixels
# sensor_height_pixels = 24*10**-3 / 5.73*10**-6
# sensor_height_pixels = 4188



![](https://github.com/cemac/DCMEX/blob/main/manual/figures/FOV.png?raw=true)

Adjust for pitch!

![](https://github.com/cemac/DCMEX/blob/main/manual/figures/pitch_correct.png?raw=true)


# References
* Fundamentals of Photonics, Bahaa E. A. Saleh and Malvin Carl Teich, 2007, 
FOV diagram
Introduction to Modern Optics, Author: Grant R. Fowles,
Dover Publications, 1989 - thin lens equations
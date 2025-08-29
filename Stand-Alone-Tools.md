# height_calculator.py

This tool uses the equations outlined in [the calculating heights from pixel height wiki](https://github.com/cemac/DCMEX/wiki/Calculating-height-from-pixel-height)

Tool usage:

If you have already set up an environment like in [https://cemac.github.io/DCMEX2/](https://cemac.github.io/DCMEX2/) you can use that environment; otherwise, to set up an environment:
 
`conda env create -f /gws/nopw/j04/dcmex/users/hburns/DCMEX/DCMEX.yml` 
`conda activate DCMEX`

running the tool with no arguments e.g.

`/gws/nopw/j04/dcmex/users/hburns/DCMEX/StandAloneTools/height_calculator.py`

will return

`Usage: python calculate_heights.py <pixels> <distance in km> <pitch in degrees>"`

To obtain the pixel go to `/gws/nopw/j04/dcmex/users/hburns/images2/image_pairs/<date>`

The images will have the pitch and distance in the image titles and the pixel number can be read off the y-axis as is.

Example use:

`/gws/nopw/j04/dcmex/users/hburns/DCMEX/StandAloneTools/height_calculator.py 2500 28 14.05`

**NB this calculator uses an assumed height of camera of 1450m asl for the asl value ** 

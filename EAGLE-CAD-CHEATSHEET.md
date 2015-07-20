Useful EAGLECAD things

# Making Bill of Materials
Example excel spreadsheet is in \doc\PCB, free components from PCB train also there.
Use `run bom` and choose Parts and CSV options. Then import the resultant .csv into excel by choosing "From Text" under "get external data" on the data tab. Use semicolon delimiter (even though it supposed to _comma_ separated). Then delete the parts you are not going to use/hand solder, and add the Farnell codes along with indications if it PCB TRAIN FREE STOCK.  Complete the "number of unique components" formula by ctr-shift+enter when editing formula.

# Making Pick and Place Data
..



# Making Gerber files
I used the sfe-gerb274.cam file from [sparkfun](https://github.com/sparkfun/SparkFun_Eagle_Settings). but I added the layers tName and bName to the silkscreens. [here](http://www.gerber-viewer.com/)

# Misc commmands
* `run length` in board mode check length of all nets, and most importantly _show unrouted amount_
* `run renumber-sheet` in schematic - renumber all parts from x/y coords
* `run name` allows changing name of things even to names that exist. has to be used to rename polygons and vias
* `rats ! GND` will _hide_ the airwires for GND
* `rats GND` will show them again

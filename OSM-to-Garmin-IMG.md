# Create OSM File
* Download JSOM : https://josm.openstreetmap.de/
* Install & Open JSOM
* Menu > Imagery > OpenStreetMap Carto
* Draw your nodes and add your tags
* Menu > Save > OSM File
# OSM to IMG
* Download command line mkgmap: https://www.mkgmap.org.uk/download/mkgmap.html
* Unzip package
* Edit TYP default to change layout
```
vim ./examples/typ-files/mapnik.txt
```
* For example change for red texture polygons
```
[_polygon]
type=0x02
[...]
"1 c #FF0000"
[end]
```
* Build new TYP file
```
java -jar mkgmap.jar ./examples/typ-files/mapnik.txt
```
* Edit default style to indicate which texture we want to apply on OSM tag
```
vim ./examples/styles/default/polygons
```
* For example change red texture on each polygon with ref tag
```
ref=* [0x02 resolution 20]
```
* Convert OSM file to IMG within TYP definition
```
java -jar mkgmap.jar --gmapsupp --description="domain" --transparent --style-file=./examples/styles/default ../domain.osm mapnik.typ
```
* Copy new gmapsupp.img into Garmin device
# Useful links
* https://wiki.openstreetmap.org/wiki/Mkgmap/help/options
* https://wiki.openstreetmap.org/wiki/Mkgmap/help/TYP_files
* https://www.cferrero.net/maps/guide_to_TYPs.html
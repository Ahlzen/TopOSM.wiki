This is a list of ideas for future improvements of TopOSM. Feel free to [contact me](Contact) and/or edit this page if you have additional ideas, comments on existing topics, or want to implement one.

For bugs or minor things, you can also [add an issue](https://github.com/Ahlzen/TopOSM/issues) on GitHub.

## Large projects

* Use **Carto**, **Cascadenik**, **MapCSS** or a similar language for styling. A more compact and expressive language would make styling tweaks much more manageable. 
* Support **on-demand rendering**. The (experimental) [tilestache](https://github.com/Ahlzen/TopOSM/tree/tilestache) branch already supports this, but significant performance improvements and cleanup would be required for this to be practical.
* **Worldwide rendering**. This would require additional data sources for elevation (SRTM, ASTER, ...?), and hydrography (fall back on OSM?) outside of the US.
* **Localized highway shields**, probably on a state level. See existing work on this topic, including Richard Weait's writeup (down?), [Phil Gold](http://lists.openstreetmap.org/pipermail/talk-us/2012-April/007735.html) (prototype [here](http://elrond.aperiodic.net/shields/)), and the OSM Wiki on [US Road Signs](http://wiki.openstreetmap.org/wiki/Road_signs_in_the_United_States).
* **Remove dependency on mapnik patches.** This might be achieved by using the compositing features in future mapnik versions (see e.g. Artem Pavlenko's [smart halos](http://mapnik.org/news/2012/04/20/smart-halos/) experiments) or through a third party compositor like tilestache. Note that the [tilestache](https://github.com/Ahlzen/TopOSM/tree/tilestache) branch already works correctly with a stock mapnik. Each adds some complexity and performance penalty, however.
* Try Mike Migurski's **[DEM-tools](https://github.com/migurski/DEM-Tools)** for hillshading? Other layers?
* Add an accurate **map legend**. Preferably, it would adjust per zoom level so that only currently relevant features are included. [TopOSM-Massachusetts](http://tile1.toposm.com/ma/) has an example of this (click _show legend_ at bottom right.)

## Smaller Ideas

* TODO: Fix nodata transparency for .vrt layers
* TODO: Re-enable SVG shields

## Styling and Cartography

* Switch to using the [NPS map symbols](http://www.nps.gov/hfc/carto/map-symbols.htm). (kkenny)
* Render additional point features to the map? (kkenny)
* Better trail visibility.
* Improved typography.
* Try point-in-polygon solution for labels as suggested by kkenny (while waiting for native mapnik support...)
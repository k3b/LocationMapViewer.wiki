# Data Formats

LocationMapViewer is based on the geoparsing of [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper).

For supported dataformats see [k3b-geoHelper lib dataformat support](https://github.com/k3b/k3b-geoHelper/wiki/data).

<a name='toc'>Data Formats Table of content</a>

* Introduction
	* [region of the world](https://github.com/k3b/k3b-geoHelper/wiki/data#region)
	* [point-of-interest](https://github.com/k3b/k3b-geoHelper/wiki/data#marker)
* [dataformats](https://github.com/k3b/k3b-geoHelper/wiki/data#dataformats)
	* [Geo uri](https://github.com/k3b/k3b-geoHelper/wiki/data#geo)
	* [gpx-1.0 and gpx-1.1](https://github.com/k3b/k3b-geoHelper/wiki/data#gpx)
	* [kml-2.2](https://github.com/k3b/k3b-geoHelper/wiki/data#kml)
	* [wikimedia](https://github.com/k3b/k3b-geoHelper/wiki/data#wikimedia) that is used by web-apis of wikipedia and wikivoyage
	* [poi](https://github.com/k3b/k3b-geoHelper/wiki/data#poi)
* [Data Fields](https://github.com/k3b/k3b-geoHelper/wiki/data#data)
	* [ll=lat,lon](https://github.com/k3b/k3b-geoHelper/wiki/data#ll) : Latitude(north), Longitude(east)
	* [n=name](https://github.com/k3b/k3b-geoHelper/wiki/data#n) : name, title or caption of the point
	* [d=description](https://github.com/k3b/k3b-geoHelper/wiki/data#d) : Information about the point.
	* [z=zoomLevel](https://github.com/k3b/k3b-geoHelper/wiki/data#z) : how much detail should be shown
	* [z2=ZoomMax](https://github.com/k3b/k3b-geoHelper/wiki/data#z2) : (not used yet. reserved for zoom intervalls)
	* [link](https://github.com/k3b/k3b-geoHelper/wiki/data#link) : url pointing to additional informations
	* [s=symbol](https://github.com/k3b/k3b-geoHelper/wiki/data#s) : symbol-id or url pointing to a symbol, preview-image, icon
	* [id=id](https://github.com/k3b/k3b-geoHelper/wiki/data#id) : unique number or value identifying the point.
	* [t=time](https://github.com/k3b/k3b-geoHelper/wiki/data#t) : that relates to the point
	* [geoUri](https://github.com/k3b/k3b-geoHelper/wiki/data#geoUri) : (xml only) contains info in geo-uri format
	* [infer=1](https://github.com/k3b/k3b-geoHelper/wiki/data#infer) : (xml with geoUri only) try to infer lat,lon and name from description

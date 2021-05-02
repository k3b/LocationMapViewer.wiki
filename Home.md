## LocationMapViewer ![](https://github.com/k3b/LocationMapViewer/blob/master/LocationMapViewer/src/main/res/drawable/ic_launcher.png)

An android app to display geografic information from url or local gpx/kml file in a [map](map).

![](https://github.com/k3b/LocationMapViewer/blob/master/fastlane/metadata/android/en-US/images/phoneScreenshots/1-LocationMapViewer.png)

## <a name='features'>Features:</a>

* Every geo info is displayed as a bubble. If you click on a bubble you get a popup window that displays title, description and a link.
* Support for displaying [gpx](https://github.com/k3b/k3b-geoHelper/wiki/data#gpx), [kml](https://github.com/k3b/k3b-geoHelper/wiki/data#kml) or [poi](https://github.com/k3b/k3b-geoHelper/wiki/data#poi) files
    * Example: open a gpx or kml file in an android filemanager
    * Example: open a link to a gpx or kml file in an android webbrowser
* Support for [geo-uri-s](https://github.com/k3b/k3b-geoHelper/wiki/data#geo)
    * Example: open a link to a geo uri in an android webbrowser.
        * &lt;a href='geo:0,0?q=53.0,8.0(Hello)'><a href='geo:0,0?q=53.0,8.0(Hello)'>geo:0,0?q=53.0,8.0(Hello)</a> &lt;/a>
* Support for pupular online map services
    * https://maps.google.com
    * https://www.openstreetmap.org https://openstreetmap.org
    * https://maps.yandex.ru and https://maps.yandex.com
    * https://here.com , https://www.here.com, https://goto.here.com ....
* Support for [geo-bookmarks](bookmarks)
    * to remember and quickly navigate to named latitude/longitude/zoomlevel
* Can work offline (without internet/wifi) once geodata is downloaded and cached.
* Other android apps can use LocationMapViewer through an [intent api](api#intent) ...
    * ... to show a map at certain [latitude longitude zoomlevel](https://github.com/k3b/k3b-geoHelper/wiki/data#region) with [points of interest](https://github.com/k3b/k3b-geoHelper/wiki/data#marker)
    * ... to pick a location from a map (i.e. "Where was this photo taken?")

### <a name='toc'>Table of content</a>

* The [map's user ingerface](map)
* [geo-bookmarks](bookmarks) to remember and quickly navigate to named latitude/longitude/zoomlevel
* Customizing LocationMapViewer: [settings](settings)
* Supported [dataformats](https://github.com/k3b/k3b-geoHelper/wiki/data)
* How other apps can use LocationMapViewer through the [intent api](api#intent)

### <a name='requirements'>Minimal requirements:</a>

* Version 0.3.5.170911 and below: Android 2.3.7 (API 10),
* Version 0.3.7.210429 and later: Android 4.1 (API 16),
* internet/wifi-connection to download geodata and a SD-Card to cache geodata<br/>
* Licence: [GPLv3](http://www.gnu.org/licenses/gpl-3.0)<br/>

### <a name='permissions'>Requred permissions:</a>

* INTERNET: to download map data from Open Streetmap Server
* ACCESS_NETWORK_STATE and ACCESS_WIFI_STATE: to find out if wifi/internet is online to start downloading mapdata
* WRITE_EXTERNAL_STORAGE
    * to cache downloaded map data in local file system
    * to load gpx/kml-Files to be displayed in the map
* ACCESS_FINE_LOCATION and ACCESS_COARSE_LOCATION: to display my own location in the map

The code uses [osmdroid library](https://github.com/osmdroid/osmdroid)
with [osmbonuspack library](http://code.google.com/p/osmbonuspack/)
to display maps from [Open Street Map](http://www.openstreetmap.org).

LocationMapViewer is designed to be used by other apps. This means in Terms of [GPLv3](http://www.gnu.org/licenses/gpl-3.0) that your app
that uses the Intent-Iterface [is not considered a Derived Work.](https://en.wikipedia.org/wiki/GPL_v3#Point_of_view:_linking_is_irrelevant)

In other words: you can used LocationMapViewer as a [driver for your non gpl/non opensource app.](http://www.rosenlaw.com/lj19.htm).

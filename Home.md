# Motivation
This is a first experience in Python, trying to implement something [that overcomes the flaw on Qgis, of not having legends for pie charts](http://gis.stackexchange.com/questions/15157/pie-charts-in-qgis-legends?rq=1).

# Installation and Usage=
This plugin was submitted to the official QGIS repositories, so you can grab it from there (read [[Pie_Chart_Legend#More|here]] for more information).
<!--
In order to use this plugin, just [[Pie_Chart_Legend#Download|download]] it, and unpack it in your personal plugin directory (generally $HOME/.qgis/python/plugins).
-->

After installing it, enable "DiagLeg" in the Plugin->Manage Plugins menu, and you should see a new plugin entry called "GISforEAF". Following this menu, you will enter the sub-menu that leads to "DiagLeg".
After enabling, you can also load it directly using the F7 shortcut key!

In version 1.2, "DiagLeg" produces a legend for a layer with "Overlay" type diagrams; since this functionality was not ported to QGIS 2.0, the new plugin version (2.0) was refactored to use the "Diagram" type diagrams, instead.

To use the plugin, first you must create a map with this diagrams. Before calling the plugin, make sure the layer you want to work with is the active layer.

After calling "DiagLeg", you only need to press the "Generate" button, and it will display a table with the colors on the first column and the classes on the second column. The software allows exporting this output to <del>an openOffice Formula document ("out.odf"),</del> a webpage or an image. <del>currently they both reside on the temp directory of the OS. To "refresh" the legend, just press the "Ok" button again</del>. The default export directory is set to the TMP of your OS, but you can change it to anything you like!

[[File:Pie legend.png|500px|thumb|center|Sample legend exported by the plugin;]]

Please refer to [[QGIS_How-to#WMS_Mapping|this tutorial]] for an example of the usage of this plugin.

# Implementation
The QGis styles are read directly from the style file (.xml). Initially they were read from a physical file and in the last implementation, the plugin flushes a temporary file, reads from it, and deletes it on each request.

Although the lifetime of this file on disk is really short, it would be desirable to have an implementation were the styles were read directly from memory; however, this was not possible, since there are no python bindings returning the style as a string, and the option of saving the style in qgis.db does not seem to work either!

The attributes are not indexed in the style file, and therefore they are retrieved by a query to the attribute table.

There are two elements in the dialogue: one QTextDocumentWriter and QGraphicsScene, although only the second one is visible.

The legend is written as an HTML based table, in both items; in the QTextDocumentWriter as text and in the QGraphicsScene as a QGraphicsTextItem(); Once we select the export format, we can choose to export the QTextDocumentWriter (for plain HTML) or the QGraphicsScene (for an image).

# RoadMap
*As commented in [[Pie_Chart_Legend#Implementation|Implementation]], it would be nice to read the style directly from the memory or from a database, but nevertheless there are no significant performance issues with the current implementation.
*<del>Next step would be the output format of the legend. It would be more useful to have it as an image to stick into the map composer, but the current implementation using the QDocumentWriter class does not allow such behaviour.</del>. ''This is currently implemented using the QGraphicsScene class.''
*<del>Move the legend into a tab on the main window, similarly to the [http://plugins.qgis.org/plugins/CSIWMSLegend/ CSI WMS Legend] plugin.
*There is also some room for improvement in the UI. The output of the table could be customised (for instance "headers") and the form itself should allow details on different tasks ("generate the table", "export table").</del>
*<del>Needless to say the output directories should be configurable (set by the user) and it would also be nice to give the option of reading the style directly from a named file.</del>
*<del>The current paths may need to be "reviewed" to multi-plattform settings (right now the plugin was only tested in Linux!)</del>
*Allow the users to customize a few settings on the look-and-feel of the legend (e.g.: headers, variable names, size of the squares, borders)
*Create a circle on top of the legend, whose radius corresponds to the maximum value of the radius-defining variable.
*Finally, it would be nice to extend the plugin functionality to the "Overlay" tab, that also allows to generate diagrams.
*<del>Package everything to ship in the QGIS public repository (e.g. about, description, etc)</del>
*Add documentation (HTML-based help)
*(edit to add more suggestions here! <-----------)

# Screenshots

[[File:Plugin screenshot.png|500px|thumb|center|Screenshot of the main form of the "Pie chart legend" plugin (vs 1.0);]]

[[File:Diagleg latest.png|500px|thumb|center|Screenshot of the main form of the "Pie chart legend" plugin (vs 2.0);]]

# More
This project is separated in two repositories on github, since version 1.2 (compatible with QGIS 1.8) and version 2.0 (compatible with QGIS 2.0) are very different:

Old version (deprecated):

http://plugins.qgis.org/plugins/DiagLeg/

New version (active):

http://plugins.qgis.org/plugins/DiagLeg2/

You can grabb any of them using git clone.

The two versions are also available through the QGIS public repository. Therefore, you can install it using the QGIS Python Plugin fetcher ("Plugins->Fetch Python Plugins"); as the plugin is marked as "experimental", do not forget to set in the "Allowed plugins" options to allow for experimental plugins.

There is also a [http://hub.qgis.org/projects/diagleg trac page] here, in case you want to sign any issues.

If you like it, please vote for it! :-) Thanks!!
<!--
You can clone this project with:

 git clone ladybug.no-ip.org:/git/DiagLeg.git
-->



.. _ngw_webmaps_client:

Web Map viewer
=================

A special web application for viewing Web Maps is included in NextGIS Web (see :numref:`webmap_client`).

To view the Web Map press |button_open_web_map| next to its name in the resource list or open the resource page and select **Display** in the Actions panel on the right. The following page will open:

.. figure:: _static/webmap_client_eng_4.png
   :name: webmap_client
   :align: center
   :width: 19cm
   
   The interface of viewer client application

Numbers indicate: 

* 1 – map;
* 2 – map `panels <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-panels>`_;
* 3 - open `Web Map settings <https://docs.nextgis.com/docs_ngweb/source/webmaps_admin.html#web-map-layers>`_;
* 4 - `layer tree <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-layers>`_ with layer menu buttons;
* 5 – `dropdown list of basemaps <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-basemap>`_; 
* 6 and 7 - `map tools <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-tools>`_;
* 8 - `status bar <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-scale>`_ and copyright.


.. _ngw_webmaps_client_scale:

Zoom and rotation
--------------------

The status bar (see :numref:`webmap_client`) displays the current scale of the map. If you use the identify tool to click on the map, a pop-up window will show the coordinates of the point you clicked on and list map features if present in this point of the map.

You can change the scale of the map using zoom tools (see item 5 in :numref:`webmap_client`). To reset the map to its initial extent, press the house icon.
 
There are some options to work with map: 

* if you click on ``alt + shift`` simultaneously and execute round cursor movements around a monitor, a map will turn for a certain degrees to the right or to the left,
* if you simultaneously click on ``shift`` and select of the necessary part of a map on a monitor by a cursor, you will highlight this part and zoom in it on the map.

To view your current location on the map, press |button_my_location|. See how it works in our video:

.. raw:: html

   <iframe width="560" height="315" src="https://www.youtube.com/embed/HVvuDMX1pEo?si=u4ALUrxkaUHGzqcB" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Watch on `youtube <https://youtu.be/HVvuDMX1pEo?si=YzQcqFMw-ge50qPA>`_.

.. _ngw_webmaps_client_panels:

Panels
--------

On the left side of the workspace are the functional panels:

* |panel_layers| `Layers <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-layers>`_
* |panel_ident| `Feature identification <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-ident>`_
* |panel_search| `Search <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-search>`_
* |panel_annot| `Annotations <https://docs.nextgis.com/docs_ngweb/source/annotation.html>`_
* |panel_info| `Description <https://docs.nextgis.com/docs_ngcom/source/webmap_create.html#add-a-description-and-map-legend>`_
* |panel_bookmarks| `Bookmarks <https://docs.nextgis.com/docs_ngweb/source/webmaps_admin.html#bookmarks>`_
* |panel_share| `Share <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-share>`_ here you can generate a link to the Web Map or an `embed code <https://docs.nextgis.com/docs_ngweb/source/embed_webmap.html>`_
* |panel_print| `Print <https://docs.nextgis.com/docs_ngweb/source/print.html>`_ 
* |panel_trackers| `Trackers <https://docs.nextgis.com/docs_ngcom/source/tracking.html>`_
* |panel_toolbox| `NextGIS Toolbox <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-toolbox>`_ - online geoprocessing tools.


.. _ngw_webmaps_client_tools:

Map tools
----------

Tools to work with the Web Map (see :numref:`webmap_client` item 6) named from left to the right:

Top left:

* |button_zoom| zoom;
* |button_home| back to initial extent;
* |button_my_location| show my location.

Bottom left:

* |panel_ident_small| `Identify <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-ident>`_
* |button_zoom_in| `Zoom in <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#zoom-and-rotation>`_
* |button_zoom_out| `Zoom out <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#zoom-and-rotation>`_
* |button_measure_distance| `Measure distance <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#measuring-tools>`_
* |button_measure_area_map| `Measure area <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#measuring-tools>`_
* |button_swipe_off| `Swipe <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-tools-swipe>`_
* |button_maptool_panorama| `Panoramas <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#view-panoramas>`_
* |button_extent_coord| `Show cursor coordinates/extent <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#show-extent-or-cursor-coordinates>`_

See detailed descriptions below.

.. _ngw_webmaps_client_tools_measure:

Measuring tools
~~~~~~~~~~~~~~~~~

Map tools allow to measure distance (straight or segmented line) and area. Activate the tool and draw a line by clicking on the map. Double-click to finish line creation. You can draw multiple measuring lines on a map and compare results. To delete one of the measurement lines, press X on the measurement results lable. To clear selection, press the tool button again.

.. figure:: _static/ngw_map_measure_line_en.png
   :name: ngw_map_measure_line_pic
   :align: center
   :width: 20cm

   Measuring distance on the Web Map

To measure area draw a custom polygon on the map.  Double-click to finish the polygon.

.. figure:: _static/ngw_map_measure_area_en.png
   :name: ngw_map_measure_area_pic
   :align: center
   :width: 20cm

   Measuring areas on the Web Map

Measurement units are selected in the `Control panel <https://docs.nextgis.com/docs_ngweb/source/webmap_set.html#ngw-contr-panel-webmap-measure>`_


.. _ngw_webmaps_client_tools_swipe:

Swipe
~~~~~~~

Swipe  makes the selected layer transparent to one side of the line.

To select a layer click on it in the layer tree (it will be highlighted in blue), then press the swipe button |button_swipe_off| (see :numref:`ngweb_webmap_choose_layer`).
   
.. figure:: _static/choose_layer_swipe_en_2.png
   :name: ngweb_webmap_choose_layer
   :width: 20cm
   :align: center
   
   Horizontal swipe. Selected layer is marked in blue

Use the square in the center to move the swipe and the circle on the line to rotate it 90 degrees.

Swipe makes it possible to “peek” under the selected layer and compare it with the substrate or another layer on the map. The tool will be useful if we want to compare changes in the terrain by satellite images for different dates (for example, to identify forest felling or floods).

.. figure:: _static/swiped_satellite_en.png
   :name: ngweb_webmap_swyped
   :width: 20cm
   :align: center
   
   Satellite image after applying the vertical swipe

.. _ngw_webmaps_client_tools_coord_extent:
 
Show extent or cursor coordinates
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A field can be added to the Web Map interface to show the coordinates of the current cursor position or the extent of the visible map area. To activate it, press the |button_extent_coord| button in the map tools panel.



The icon on the right indicates what is displayed. Click on it to switch between modes. 

.. figure:: _static/web_client_coordinates.png
   :name: web_client_coordinates_pic
   :width: 20cm
   :align: center

   Cursor coordinates mode

.. figure:: _static/web_client_extent.png
   :name: web_client_extent_pic
   :width: 20cm
   :align: center

   Extent mode

.. _ngw_webmaps_client_share:

Share
-------

In the |panel_share_intext| "Share" panel you can:

* copy a link to the Web Map (the link includes zoom level and layer visibility);
* add the visible fragment of the Web Map to `favorites <https://docs.nextgis.com/docs_ngweb/source/favorites.html#ngw-favorites-wm-fragment>`_;
* configure and copy the code for embedding the Web Map to a Web site.

.. figure:: _static/web_client_share_en.png
   :name: web_client_share_pic
   :width: 20cm
   :align: center

   "Share" panel


.. _ngw_webmaps_client_feature_link:

Link to a Web Map feature
--------------------------

The easiest way is to zoom in on the area and copy the link via the **Share** panel (:numref:`webmap_client`)

Using specially generated GET queries you can share a link to a particular feature of a layer. The link will open with the geographical context that you can select in the Web Map settings.

All you need to do is create links in the information systems. By clicking on them users will be directed to the map with the selected feature and context.

Such links can be automatically generated by your system integrated with NextGIS Web.

Example:

https://demo.nextgis.com/resource/6118/display?panel=layers&hl_lid=6108&hl_attr=OSM_ID&hl_val=230629285&zoom=17


You can make such a link **manually**. Here's what you need:

* Link to the Web Map: https://demo.nextgis.com/resource/6118/display?panel=layers

For the feature:

* hl_lid - layer ID (open the layer resource page and see the number in the URL, for example https://demo.nextgis.com/resource/6114, here ``hl_lid=6114``

* hl_attr – the name of the ID attribute field, for example ``OSM_ID``;

* hl_val – the value of the ID field.

You can also add:

* zoom - value in numbers with 1 being the minimum.

Here's the resulting link:

https://demo.nextgis.com/resource/6118/display?panel=layers&hl_lid=6114&hl_attr=OSM_ID&hl_val=1058246738&zoom=17

.. figure:: _static/webmap_feature_lik_ID_en_2.png
   :name: webmap_feature_lik_ID_pic
   :width: 20cm
   :align: center

   Web Map opened via the link. The link contains the ID of the layer and the ID field name and value for the selected feature


.. _ngw_webmaps_client_layers:

Legend in the layers tree
--------------------------

The **Layer tree** panel |panel_layers_small| contains a list of all layer styles added to the Web Map.

The panel allows to:

* Disable/Enable layer visibility by ticking the checkbox on the left. You can also hide parts of a layer by selecting items in the Web Map lengend. It's helpful for big projects where one layer may contain a variety of features grouped by value of an attribute.

* Change the order of the layers by dragging them within the layer tree. Refresh the page to restore the original order.

Click on the three dots next to the panel title to open the menu. In this menu you can:

* |button_extent_all| Zoom to all layers;
* |button_visibility_off| Hide all layers;
* |button_restore| Reset layers to the initial visibility setting without reloading the page,
* |button_plus_layer| Add layers;
* |button_plus_layer| Add group - creates a new group in the layer tree. To add layer to the group, drag and drop it.

.. figure:: _static/webmap_layers_panel_menu_en_3.png
   :name: webmap_layers_panel_menu_pic
   :align: center
   :width: 20cm

   Layer panel menu

If you want the current state of the map legend to be the default for this Web Map, click |button_save_blue| in the bottom left corner.

More on how to `configure the legend <https://docs.nextgis.com/docs_ngweb/source/webmaps_admin.html#ngw-legend>`_.

Functionality of the layer panel is presented in our video:

.. raw:: html

   <iframe width="560" height="315" src="https://www.youtube.com/embed/4Pd5AKtoR2g?si=-PsdgClPwYiUyNvh" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Watch on `youtube <https://youtu.be/4Pd5AKtoR2g?si=0lMooDE3ZzpO0xxz>`__.

.. _ngw_webmaps_client_layer_menu:

Layer menu
------------

Click on the three dots to the right of the layer name to open its menu. The following options are available:

.. figure:: _static/ngweb_webmap_layer_menu_en_5.png
   :name: ngweb_webmap_layer_menu_pic
   :align: center
   :width: 19cm
   
   Layer menu on the Web Map

* |button_extent_all| **Zoom to layer** - sets the map extent so that all features of the select area are in it.
* |button_filter| **Filter** - display only the features fitting `set conditions <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#filter>`_.
* |button_table| **Feature table** - opens the layer's `feature table <https://docs.nextgis.com/docs_ngweb/source/feature_table.html#ngw-feature-table-webmap>`_ on the map. 
* |button_edit_black| **Edit on map** - activates the ability to to modify the features of the selected layer. To complete the process, open the dropdown menu again and select **Stop editing** (`read more here <https://docs.nextgis.com/docs_ngweb/source/feature_edit.html#edit-mode>`_) or click |button_maptool_save| on the map.
* |button_download| **Export** - save layer to a file, `learn more on export settings <https://docs.nextgis.com/docs_ngweb/source/admin_interface.html#ngw-vector-export>`_ (`How to hide this option from the menu <https://docs.nextgis.com/docs_ngweb/source/look.html#ngw-res-export>`_)
* |button_tune| **Properties** - how the layer behaves on this particular Web Map (`more about layes on a Web Map <https://docs.nextgis.com/docs_ngweb/source/webmaps_admin.html#admin-webmap-create-layers>`_).
* |button_article| **Description** - view the description of the selected layer, if it has one.
* |button_close| **Remove layer** from the legend (to reset it, click |button_restore| Reset layers in the panel menu).
* |button_palette| **Edit style**, opens in a pop-up window, `more on style settings <https://docs.nextgis.com/docs_ngweb/source/mapstyles.html>`_.
* |button_gear| **Edit layer**, opens the layer resource settings in a pop-up window, more on `vector layer settings <https://docs.nextgis.com/docs_ngweb/source/layers_settings.html>`_.
* **Identifiable** flag - when it is on, a click on the map opens the `Identify panel <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngw-webmaps-client-ident>`_ with the information about the layer feature. Untick it to have the layer ignored by the identification.
* |button_opacity| To change the transparency of the layer use the slider.

See how it works in our video:

.. raw:: html

   <iframe width="560" height="315" src="https://www.youtube.com/embed/M4cThWxdaZg?si=VtCw4Coh2Lg1E5BV" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Watch on `youtube <https://youtu.be/M4cThWxdaZg?si=8sohojUzoB8oovvY>`__.


   
.. _ngw_webmaps_client_filter:

Filter
------

For any vector layer you can add a filter. Select **Filter** in the layer menu. In the pop-up window add one or several conditions. If you add multiple conditions, you can select if all of them must be satisfied at once or any one of them is sufficient. You can also generate a filter with AI. `More on how filters work <https://docs.nextgis.com/docs_ngweb/source/feature_table.html#table-search-filter>`_.

.. figure:: _static/web_map_filter_add_en.png
   :name: web_map_filter_add_pic
   :width: 14cm
   :align: center

   Filter condition

Click **Apply**. Only the features that answer the conditions are still displayed on the Web Map and in the Feature table.

.. figure:: _static/web_map_filter_result_en.png
   :name: web_map_filter_result_pic
   :width: 20cm
   :align: center

   Filtered features: lakes larger than 400 square kilometers

You can also filter the features within a `selected area <https://docs.nextgis.com/docs_ngweb/source/feature_table.html#ngw-feature-table-filter-area>`_.

.. _ngw_webmaps_client_ident:

Feature identification
-----------------------



To get information about features on the Web Map activate the |panel_ident_small| identify panel. Click anywhere on the map to get info on vector features and raster pixels.

.. figure:: _static/ngw_panel_id_en.png
   :name: ngw_panel_id_pic
   :align: center
   :width: 20cm

   Identify panel with feature information

If a raster layer has raster attribute table, classes from it are displayed alongside the numerical value of the pixel.

.. note:: To use this feature, create raster layer via `Web interface <https://docs.nextgis.com/docs_ngweb/source/layers.html#ngw-create-raster-layer>`_. Combine the .TIF and the corresponding .XML file into a ZIP-arhive. Then select this archive while creating a raster layer.

.. figure:: _static/landcover_rat_ident_en.png
   :name: landcover_rat_ident_pic
   :align: center
   :width: 20cm

   Displaying a class from RAT



If there are multiple features (for example a point and a line going through it), the identify panel will show the feature of the topmost layer. To view information on the other features click on the downward arrow to the right of the feature name and select the feature from the dropdown list.

.. figure:: _static/ngw_panel_id_select_feature_en_2.png
   :name: ngw_panel_id_select_feature_pic
   :align: center
   :width: 20cm

   Selecting feature in the identification panel

To clear selection, click on |button_maptool_clear| in the bottom left corner. When no feature is selected, this button looks like this: |panel_ident_small|.



To configure how far from the clicks the features can be to be identified and what parameters are displayed in the panel go to the `Control panel <https://docs.nextgis.com/docs_ngweb/source/webmap_set.html#ngw-contr-panel-webmap-ident>`_.

You can turn off identification for a particular layer in the layer menu. Also, you can disable identification for individual layers and modify their order in the `Web Map settings <https://docs.nextgis.com/docs_ngweb/source/webmaps_admin.html#ngw-map-layers>`_.

To modify attribute values of the feature, click on the pencil icon in the top right corner of the panel (`more details <https://docs.nextgis.com/docs_ngweb/source/feature_edit.html#ngweb-editing-when-viewing-map>`_).

.. figure:: _static/ngw_panel_id_edit_en.png
   :name: ngw_panel_id_edit_pic
   :align: center
   :width: 20cm

   Opening attribute editing window from the panel




.. _ngw_webmaps_client_search:

Search
------

**Search** is performed using three sources:

1. Coordinates.
2. Attributes of layers added to a map.
3. Address database (OpenStreetMap or Yandex.Maps, depending on `address search settings <https://docs.nextgis.com/docs_ngweb/source/webmap_set.html#address-search>`_). 

Results are shown as user inputs text and are sorted in this order: points on the map matching the coordinates, then feature numbers for attribute search and finally full addresses.

In the list of results you'll see the fid of the feature or the `label attribute <https://docs.nextgis.com/docs_ngweb/source/layers_settings.html#ngweb-admin-layers-attr>`_ if it is set. Hover over the result to view the attribute containing the search words.



.. figure:: _static/webmap_search_results_en_2.png
   :name: webmap_search_results_pic
   :align: center
   :width: 20cm

   Search results for "logan": found in the "Name" label attribute as well as in "Address: Street name" attribute

Click on a search result to view the feature. The entire list of search results remains available, you can switch between them.

To view the attributes of the feature click on the blue cursor icon next to the search result. 

.. figure:: _static/webmap_search_results_logan_en.png
   :name: webmap_search_results_fish_pic
   :align: center
   :width: 20cm

   Feature viewed on the map, the highlighted button opens attributes

.. figure:: _static/webmap_search_results_logan_attr_en.png
   :name: webmap_search_results_fish_attr_pic
   :align: center
   :width: 20cm

   Attributes of the selected feature

Click on |button_tune| on the search panel to open search settings.

.. figure:: _static/webmap_search_settings_en.png
   :name: webmap_search_settings_pic
   :align: center
   :width: 20cm

   Search settings

You can configure the following parameters:

* Which layers to search: all, visible or particular layer;
* Disable search by coordinates and/or address database;
* Map behaviour when selecting a search result: zoom to the feature or just pan.

.. _ngw_webmaps_search_coord:

Search by coordinates
~~~~~~~~~~~~~~~~~~~~~

To find a point using the coordinates, enter the latitude and longitude in degrees, minutes and second, degrees and decimal minutes or decimal degrees (make sure to use straight single and double quotes), for example: 
   
.. code-block:: bash

    79 W 43 N
    W 79 N 43
    -79 43 (the results will contain two points: 79 W, 43 N and 43 E, 79 S)
    79- 43
    -79 W 43 N
    79°4'14.08" W 43°4'59.37" N
    -79°4'14.08"  43°4'59.37"
    -79 4.25 W  43 4.95 N
    -79 4.25  43 4.95
    79.068493 43.079920
    79.068 W 43.08 N

See how it works in our video:

.. raw:: html

   <iframe width="560" height="315" src="https://www.youtube.com/embed/tjPHvUWtpKs?si=Nbod2AQEUzjQZU01" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Watch on `youtube <https://youtu.be/tjPHvUWtpKs?si=Od-yUzIhM0yr4JwM>`__.

When the feature table is opened on the Web Map, you can filter features by area (`read more <https://docs.nextgis.com/docs_ngweb/source/admin_interface.html#ngw-feature-table-filter-area>`_).



.. _ngw_webmaps_client_basemap:

Basemap
----------

To change a basemap use the dropdown list (see :numref:`webmap_client`). By default you can select:

* OpenStreetMap
* None - disable the basemap so that a white background is shown instead.

You can add other basemaps, see the instructions in `Adding resources <https://docs.nextgis.com/docs_ngweb/source/webmaps_admin.html#creating-basemap>`_.

Usually a basemap is shared by thrid-party services in the Internet. Users can not influence their content. 

If the Internet access is expected to be poor or if the Web GIS is deployed in local network without access to the Internet, you can add base data as Web GIS layers (for example, a `Tileset <https://docs.nextgis.com/docs_ngweb/source/layers.html#ngw-tile-set>`_) or deploy `NextGIS GeoServices <https://docs.nextgis.com/docs_geoserv_prem/source/intro.html>`_ to host your own basemaps.





.. _getintouch:

Contact Web GIS owner
--------------------------

User viewing a publicly available Web Map can send a message to the Web Map administrator. 

.. figure:: _static/webmap_getintouch_en.png
   :name: webmap_getintouch_pic
   :width: 20cm
   :align: center

   Get in touch with Web GIS owner

Clicking this icon redirects to the account page (you have to log in with your `NextGIS ID <https://docs.nextgis.com/docs_ngcom/source/create.html>`_). Fill the message form:

.. figure:: _static/webmap_owner_contact_en.png
   :name: webmap_owner_contact_pic
   :width: 20cm
   :align: center

   Message form

The Web GIS administrator will receive your message and email address so that they can reply by email.


.. _view_panoramas:

View integrated panoramas
-------------------------

If Google streetview `is added to your Web GIS <https://docs.nextgis.com/docs_ngweb/source/webmap_set.html#panoramas-global>`_, you can view the panoramas on any Web Map.

Activate panoramas by clicking |button_maptool_panorama|. Click on the point on the map for which you want to see the streetview. A panel opens displaying the panoramic view of the place.

.. figure:: _static/webmap_panor_global_view_en.png
   :name: webmap_panor_global_view_pic
   :width: 20cm
   :align: center

   Google panoramas on a Web Map. 1 - button that activates panoramas, 2 - selected point and its view angle, 3 - new viewpoint selection.


.. _ngw_toolbox:

NextGIS Toolbox online geoprocessing tools
-----------------------------------------------

|panel_toolbox| Toolbox panel contains a catalog of online geoprocessing tools that allow you to combine layers and Web Maps, perform calculations, export reports on resource versioning, download data from open sources and so on. The complete tool catalog is also available at https://toolbox.nextgis.com.

On the panel you'll find:

* Search bar;
* Tag dropdown menu – each tool is marked with one or more tags. You can choose a tag from this menu or pick one from any of the tools.

.. figure:: _static/webmap_toolbox_panel_en.png
   :name: webmap_toolbox_panel_pic
   :width: 20cm
   :align: center

   Toolbox panel on the Web Map, the "Web GIS" tag is selected – tools that work directly with your Web GIS resources

By default, the most popular and recently added tools appear first in the list. 

.. tip:: If you couldn't find the tool you need in the catalog, `let us know <https://docs.google.com/forms/d/e/1FAIpQLSeWGI-pcabwGjk5iNpn4UmfwYi6qGk0rsrSeO44QZOhnbNmYQ/viewform>`_

Clicking on the tool name opens a new page. Log in using your NextGIS ID, fill in the fields, and click the **Run** button. Each tool comes with a detailed manual and a demo example. 

.. figure:: _static/ngw_toolbox_page_en.png
   :name: ngw_toolbox_page_pic
   :width: 20cm
   :align: center

   Online tool Combine two web maps into a new one






.. |button_open_web_map| image:: _static/button_open_web_map.png
   :width: 8mm
   :alt: magnifying glass on map

.. |button_my_location| image:: _static/button_my_location.png
   :width: 6mm

.. |button_zoom| image:: _static/button_zoom.png
   :width: 5mm

.. |button_home| image:: _static/button_home.png
   :width: 6mm

.. |button_zoom_in| image:: _static/button_zoom_in.png
   :width: 6mm
   :alt: magnifying glass +

.. |button_zoom_out| image:: _static/button_zoom_out.png
   :width: 6mm
   :alt: magnifying glass -

.. |button_measure_distance| image:: _static/button_measure_distance.png
   :width: 6mm
   :alt: ruler

.. |button_measure_area_map| image:: _static/button_measure_area_map.png
   :width: 6mm
   :alt: drafting triangle

.. |button_swipe_off| image:: _static/button_swipe_off.png
   :width: 6mm
   :alt: rectangle with vertical line

.. |button_extent_coord| image:: _static/button_extent_coord.png
   :width: 6mm

.. |button_maptool_clear| image:: _static/button_maptool_clear.png
   :width: 6mm
   :alt: X

.. |panel_layers| image:: _static/panel_layers.png
.. |panel_ident| image:: _static/panel_ident.png
.. |panel_search| image:: _static/panel_search.png
.. |panel_annot| image:: _static/panel_annot.png
.. |panel_info| image:: _static/panel_info.png
.. |panel_bookmarks| image:: _static/panel_bookmarks.png
.. |panel_share| image:: _static/panel_share.png
.. |panel_print| image:: _static/panel_print.png
.. |panel_trackers| image:: _static/panel_trackers.png
.. |panel_toolbox| image:: _static/panel_toolbox.png

.. |panel_share_intext| image:: _static/panel_share.png
   :width: 6mm

.. |panel_layers_small| image:: _static/panel_layers.png
   :width: 5mm

.. |panel_ident_small| image:: _static/panel_ident.png
   :width: 5mm

.. |button_restore| image:: _static/button_restore.png
   :width: 6mm
   :alt: arrow counterclockwise

.. |button_visibility_off| image:: _static/button_visibility_off.png
   :width: 6mm
   :alt: crossed out eye

.. |button_open_feature_table| image:: _static/button_open_feature_table.png
   :width: 6mm
   :alt: table

.. |button_edit| image:: _static/button_edit.png
   :width: 6mm
   :alt: pencil

.. |button_filter| image:: _static/button_filter.png
   :width: 6mm
   :alt: funnel

.. |button_opacity| image:: _static/button_opacity.png
   :width: 6mm
   :alt: drop

.. |button_gear| image:: _static/button_gear.png
   :width: 6mm
   :alt: gear

.. |button_palette| image:: _static/button_palette.png
   :width: 6mm
   :alt: palette

.. |button_close| image:: _static/button_close.png
   :width: 6mm
   :alt: Х

.. |button_article| image:: _static/button_article.png
   :width: 6mm
   :alt: lined rectangle

.. |button_edit_black| image:: _static/button_edit_black.png
   :width: 6mm
   :alt: pencil

.. |button_table| image:: _static/button_table.png
   :width: 6mm
   :alt: table

.. |button_tune| image:: _static/button_tune.png
   :width: 6mm
   :alt: three lines with handles

.. |button_save_blue| image:: _static/button_save_blue.png
   :width: 6mm
   :alt: floppy disk on blue

.. |button_maptool_save| image:: _static/button_maptool_save.png
   :width: 6mm
   :alt: floppy disk on white

.. |button_plus_layer| image:: _static/button_plus_layer.png
   :width: 6mm
   :alt: table

.. |button_extent_all| image:: _static/button_extent_all.png
   :width: 6mm
   :alt: table

.. |button_download| image:: _static/button_download.png
   :width: 6mm
   :alt: down arrow to tray

.. |button_maptool_panorama| image:: _static/button_maptool_panorama.png
   :width: 6mm
   :alt: circle crossed by a band
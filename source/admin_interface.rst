

.. _ngw_admin_interface:

Main interface
==================

Available controls are different `for guests <https://docs.nextgis.com/docs_ngweb/source/admin_interface.html#guest>`_ and users who are `logged in <https://docs.nextgis.com/docs_ngweb/source/admin_interface.html#authorization>`_.


Authorization
--------------

Open the Web GIS and press "Sign in" in the top right corner.

.. figure:: _static/ngweb_before_signin_en.png
   :name: ngweb_before_signin_pic
   :align: center
   :width: 20cm
   
   Signing in from Web GIS main page

In the opened dialog press the blue button that reads **Sign in with NextGIS ID**.

.. figure:: _static/ngweb_signin_nextgisid_en.png
   :name: ngweb_signin_nextgisid_pic
   :align: center
   :width: 20cm
   
   Selecting sign-in via NextGIS

You will be redirected to my.nextgis.com authorization page. Enter your username or email you used for registration, then on the next page enter your password. 

.. figure:: _static/ngid_signup_signin_en.png
   :name: ngweb_nextgisid_pic
   :align: center
   :width: 16cm
   
   Signing in with NextGIS

After the authorization is completed successfully you will be redirected back to the Web GIS.


.. _ngw_home_page:

Home page
--------------------------------

After login the user is taken to the home page shown on :numref:`admin_index_pic`

.. figure:: _static/ngweb_main_page_administrative_interface_en.png
   :name: admin_index_pic
   :align: center
   :width: 25cm

   Home page

   The numbers indicate: 1 - Main menu; 2 - User settings (Exit and Change language); 3 - Resource search bar in Web GIS 4 – Main resource group description; 5 - Child resources; 6 - User permissions for main resource group; 7 - Types of items that could be added to the main resource group; 8 - Actions that could be performed with main resource group

Home page includes main menu pane, (see item 1 in :numref:`admin_index_pic`) which has the following links (see :numref:`ngweb_main_page_main_menu_pic`):

* Resources
* Control Panel
* Help
* Account

.. figure:: _static/ngweb_main_page_main_menu_eng_2.png
   :name: ngweb_main_page_main_menu_pic
   :align: center
   :width: 20cm

   Main menu in NextGIS Web
 
Description pane (see item 4 in :numref:`admin_index_pic`) displays type of resource and owner as well as description (if available).

Child resources pane (see item 5 in :numref:`admin_index_pic`) contains a list of all resources placed in a main group.
The table contains name and type of the resource and action buttons (edit, delete, for some types of resources - preview, open the attribute table).

"Create resoruce" button opens a pop-up window where you can choose the type of resource you want to create.

In current version it is possible to add the following types of data to the Main resource group:

* Basemap
* Collector project
* Lookup table
* OGC API - Features service
* PostGIS connection
* PostGIS layer
* Raster layer
* Resource group
* TMS connection
* TMS layer
* Trackers group
* Vector layer
* Web Map
* WFS service
* WMS connection
* WMS layer
* WMS service

Depending on your NGW version you may also add:

* SVG marker library
* 3D model
* 3D scene
* 3D tileset

Actions pane (see item 7 in :numref:`admin_index_pic`) contains tools for adding data and executing operations with the current resource. For the Main resource group the only available operation is Update (i.e. edit).

On the main page there is also a block of extra links:

* `Demo projects <https://docs.nextgis.com/docs_ngcom/source/demoprojects.html>`_;
* User permissions - show access rights for the logged in user. `Learn more about user permissions <https://docs.nextgis.com/docs_ngcom/source/permissions.html>`_;
* JSON view.

.. _ngw_change_lang:

Language change
---------------

Any authorized user can switch the interface language.
To do this, in the upper right corner on the user icon, go to the "Settings" section.

.. figure:: _static/admin_settings_lang_en.png
   :name: admin_settings_lang_pic
   :align: center
   :width: 10cm

   Go to Settings bar

The following languages are available for selection (:numref:`admin_settings_lang_pic`)

* Default browser
* Russian
* English
* Bulgarian
* Chinese
* Czech
* French
* German
* Italian
* Polish
* Spanish
* Portuguese

.. figure:: _static/admin_select_lang_en_2.png
   :name: admin_select_lang_pic
   :align: center
   :width: 16cm

   Selecting language



.. _ngw_search_bar:

Resource search
---------------

For easy search for resources and navigation, there is a search bar in the top bar (:numref:`admin_search_bar_pic`).
The search is carried out in the entire existing database, regardless of which directory the user is currently in.

.. figure:: _static/admin_search_bar_en.png
   :name: admin_search_bar_pic
   :align: center
   :width: 12cm

   Finding Resources in Web GIS

See how the search works in our video:

.. raw:: html

   <iframe width="560" height="315" src="https://www.youtube.com/embed/q6h-zL4yg0c?si=1_xkTl5GRvpu1DJv" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Watch on `youtube <https://youtu.be/q6h-zL4yg0c?si=FKHlTbneOmen5O5k>`_.

Advanced search with more parameters is activated by the  |button_tune| icon next to the search bar.

.. hint:: Click on |button_tune| with the scroll wheel to open the advanced search page in a new tab.

In advanced search mode you can search resources by:

* Resource type - select one or multiple;
* Owner - select one or multiple;
* Root resource;
* Name.

Pick the parameters and click **Search**.

.. figure:: _static/advanced_search_en.png
   :name: advanced_search_pic
   :align: center
   :width: 20cm

   Advanced search: vector and raster layers created by either Administrator or Jacques Paganel inside the Example resource group that have "line" in the name, 16 resources found

Search results show the full path to the resource.

You can also search by `metadata <https://docs.nextgis.com/docs_ngweb/source/edit_resource.html#ngw-metadata-tab>`_ and technical key of the resource. To activate these search parameters, click |button_tune| next to the **Search** button.

To search by metadata, click |button_tune| and enter a key-value pair. You can add multiple metadata pairs.

.. |button_plus_layer| image:: _static/button_plus_layer.png
   :width: 6mm

.. figure:: _static/search_metadata_en.png
   :name: search_metadata_pic
   :align: center
   :width: 20cm

   Searching by metadata

See how the advanced search works in our video:

.. raw:: html

   <iframe width="560" height="315" src="https://www.youtube.com/embed/RGFhdQHjXjE?si=Ll2hIQ2xLrft-z7r" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Watch on `youtube <https://youtu.be/RGFhdQHjXjE?si=1quN_6Q2VOet8XK7>`_.

.. _ngw_control_panel:

Control panel
---------------

NextGIS Web Control panel is available through the main menu. Press the |button_main_menu| button in the top right corner (see item 1 in :numref:`admin_index_pic`) and select "Control panel".

Control panel has several sections, see :numref:`admin_control_panel`.

.. figure:: _static/ngw_control_panel_en.png
   :name: admin_control_panel
   :align: center
   :width: 16cm

   Control panel

Control panel allows to execute the following actions:

* `Manage NextGIS Web groups and users <https://docs.nextgis.com/docs_ngweb/source/users.html>`_
* `Display information about the system and storage <https://docs.nextgis.com/docs_ngweb/source/infowebgis.html>`_
* Access cadaster services
* `Manage list of Collectors <https://docs.nextgis.com/docs_ngweb/source/collector.html>`_
* `Set the name of your Web GIS <https://docs.nextgis.com/docs_ngweb/source/look.html#web-gis-name>`_
* `Configure CORS <https://docs.nextgis.com/docs_ngweb/source/cors.html>`_
* `Manage custom fonts <https://docs.nextgis.com/docs_ngweb/source/look.html#font-management>`_
* `Set CSS styles <https://docs.nextgis.com/docs_ngweb/source/look.html#customize-the-design-with-css>`_
* `Specify NGW start page (home path) <https://docs.nextgis.com/docs_ngweb/source/look.html#how-to-change-the-homepage-address>`_
* `Set custom Logo (in the upper left corner) <https://docs.nextgis.com/docs_ngweb/source/look.html#upload-a-logo>`_
* `Set up Analytics <https://docs.nextgis.com/docs_ngweb/source/analytics.html>`_
* `Specify which users see the data export button <https://docs.nextgis.com/docs_ngweb/source/webmap_set.html#resource-export>`_
* `Customize display of Tracks <https://docs.nextgis.com/docs_ngweb/source/trackers.html>`_
* Set up `Feature versioning by default <https://docs.nextgis.com/docs_ngweb/source/version.html#vers-ngw-default>`_
* `Customize Web Maps <https://docs.nextgis.com/docs_ngweb/source/webmap_set.html>`_
* `Add spacial reference systems <https://docs.nextgis.com/docs_ngweb/source/ngw_srs.html>`_
* `Customize UI elements with White Label module <https://docs.nextgis.com/docs_ngweb/source/label.html>`_

For more information about creation of user groups and users and granting 
permissions see `this section <https://docs.nextgis.com/docs_ngweb/source/users.html`_.


.. _ngw_view_resource:

Resource view
------------------

After login to administrative interface the user is taken to home page.

.. figure:: _static/resource_group_en_2.png
   :name: resource_group
   :align: center
   :width: 20cm

   Resource groups

The resource list allows users to perform some actions by clicking icons next to the resource name: 

* |button_edit| open the resource edit page;
* |button_delete| delete resource;
* |button_key| view user permissions for the resource;
* |button_json| open JSON view of the resource.

Other actions can be available depending on the resource type, including:

* |button_preview| preview;
* |button_open_web_map| open (for Web Maps);
* |button_open_gallery| view resource gallery;
* |button_open_feature_table| open feature table (for vector layers);
* |button_attachments| manage attachments (for vector layers);
* |button_download| save features of the vector layer as a file, etc.

Press three dots in the right corner of the table title to open the resource list menu.

.. figure:: _static/options_resource_list_en.png
   :name: options_resource_list_pic
   :align: center
   :width: 20cm

   Resource list menu

This menu allows to:

* Select multiple resource to be `moved <https://docs.nextgis.com/docs_ngweb/source/edit_resource.html#using-multiple-selection>`_ or `deleted <https://docs.nextgis.com/docs_ngweb/source/edit_resource.html#deleting-several-resources-at-once>`_;
* View additional columns in the resource list table: resource ID, creation date and resource volume.

Additional columns allow to sort the resource list by date or size:

.. figure:: _static/sorted_by_size_en.png
   :name: sorted_by_size_pic
   :align: center
   :width: 22cm

   Resource list sorted by volume

To open the resource page click on the corresponding row of the table. The resource page contains properties, attributes, a link for external access and a list of child resources if there are any (see  :numref:`resource_details_pic`).

.. figure:: _static/resource_details_en_2.png
   :name: resource_details_pic
   :align: center
   :width: 20cm
 
   Vector layer parameters

Here you can also enter the resource `edit mode <https://docs.nextgis.com/docs_ngweb/source/edit_resource.html>`_.

.. _ngw_feature_table:

Feature table
-----------------

Some resources contain a set of features that can be viewed as a table.
Press the "Table" icon opposite the resource name or, if you are on the layer's resource page, select "Table" in the features pane.

.. figure:: _static/feature_table_choice_from_group_en.png
   :name: feature_table_choice_from_group_pic
   :align: center
   :width: 20cm

   Opening feature table from the resource list

.. figure:: _static/feature_table_choice_eng_2.png
   :name: admin_table_objects_upload
   :align: center
   :width: 20cm

   Opening feature table from the resource page

.. figure:: _static/map_and_tree_layers_eng_3.png
   :name: admin_map_and_tree_layers_upload
   :align: center
   :width: 20cm

   Opening feature table from the map


Authorized users can `edit features <https://docs.nextgis.com/docs_ngweb/source/feature_table.html>`_ from the feature table.


.. _ngw_vector_export:

Data export
-----------------
  
The Export button |button_download| is available:

* in the layer menu from the resource list;
* on the layer resource page;
* in the layer `feature table <https://docs.nextgis.com/docs_ngweb/source/feature_table.html>`_;
* in the `layer menu on a Web Map <https://docs.nextgis.com/docs_ngweb/source/webmaps_client.html#ngweb-webmap-layer-menu-pic>`_.

.. figure:: _static/ngw_data_export_from_list_en_2.png
   :name: ngw_data_export_from_list_pic
   :align: center
   :width: 20cm
   
   Selecting "Export" action

.. figure:: _static/ngw_data_export_from_page_en.png
   :name: ngweb_data_export
   :align: center
   :width: 20cm
   
   Selecting "Export" action on the layer page

On the next page you can configure the export file.
Click **Save** to save the file to your device.


.. figure:: _static/ngw_data_export_set_en_2.png
   :name: ngw_data_export_set_en
   :align: center
   :width: 20cm

   Data export settings

By default data is exported to a GeoPackage file using UTF-8 encoding with all fields included. `Learn more <https://docs.nextgis.com/docs_ngweb/source/admin_interface.html#export-settings>`_ about export settings.

.. note:: 
	This way exports only geometry and attributes. 
  
You can also export:
  
* `feature descriptions <https://docs.nextgis.com/docs_ngweb/source/feature_edit.html#ngw-manage-descriptions>`_;
* `attached photos and other files <https://docs.nextgis.com/docs_ngweb/source/feature_edit.html#ngw-attachments-imp-exp>`_.
  
Features' descriptions, metadata and images can't be exported in the described way but can be requested using :ref:`NextGIS API <ngcom_ngapi>`.

You can also export data from vector layers using `NextGIS connect plugin for desktop app QGIS <https://docs.nextgis.com/docs_ngconnect/source/export.html>`_.


.. _ngw_vector_export_settings:

Export settings
~~~~~~~~~~~~~~~~~~~

The parameters of the export are:

* **Data format** - GeoPackage as the default, select one of supported formats from the dropdown menu:

  * :term:`GeoPackage`
  * :term:`CSV` and CSV for Microsoft Excel
  * :term:`ESRI Shapefile`
  * :term:`AutoCAD DXF`
  * :term:`Mapinfo TAB`
  * :term:`MapInfo MIF/MID`
  * :term:`GeoJSON`
  * :term:`KML`
  * :term:`KMZ`
  * :term:`GPX`

* **Spacial reference system** - in addition to standard coordinate systems Longitude-Latitude (EPSG: 4326) and Mercator (EPSG: 3857) you can select custom coordinate systems created earlier (how to add custom SRS see `this page <https://docs.nextgis.com/docs_ngweb/source/ngw_srs.html>`_). Note that KML, KMZ and GPX formats can only be exported in EPSG: 4326;
* **Encoding** - UTF-8, Windows-1251, or Windows-1252;
* **FID field** is used for setting a field name to be added to a exported data where the object identifiers will be placed (the default is “ngw_id”).;
* You can choose to **Use field display names instead of keynames** Keynames are technical and use only plain Latin symbols.  Display names can be in any language, usually they are seen as column headers or field labels in a form (for more details see `this section <https://docs.nextgis.com/docs_ngweb/source/layers_settings.html#ngw-attributes-edit>`_).;
* **Fields** - By default, all are selected. To remove a field, click on the cross by its name or untick it in the drop-down menu. To add a field again, tick it in the drop-down menu;

.. figure:: _static/export_fields_en_3.png
   :name: export_fields_pic
   :align: center
   :width: 20cm    

   Selcting fields

.. raw:: html

   <iframe width="560" height="315" src="https://www.youtube.com/embed/Hukt3lD-JyQ?si=aZH_hwK3z655jwvq" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Watch on `youtube <https://youtu.be/Hukt3lD-JyQ?si=c8Cbut245FWU7LMQ>`__.

* Limit by extent - If you need to export only the features within a particular area. The extent is set in degrees;
* Filter text - only export features containing a certain key word. Search is performed in all fields that don't have `text search <https://docs.nextgis.com/docs_ngweb/source/edit_resource.html#edit-vector-layer-attributes-table>`_ disabled, just like in the feature table;
* Filter - here you can set up more complicated conditions (`more on filters <https://docs.nextgis.com/docs_ngweb/source/feature_table.html#search-and-filter>`_); 
* If you need to have the file archived, select *ZIP archive*. Output in ESRI Shapefile or MapInfo TAB results in a Zip archive with necessary files. For single-file formats (like GeoJSON or CSV) creation of Zip archive is optional.

All export options are available through HTTP API.
For example, this query will get you data in CSV format, EPSG:4326, UTF-8 encoding, zipped::

  https://demo.nextgis.com/api/resource/4077/export?format=csv&srs=4326&zipped=true&fid=ngw_id&encoding=UTF-8 



.. _guest:

Interface for guests
--------------------

User who is not logged in can view resources and resource groups allowed by `permissions set for Guests <https://docs.nextgis.com/docs_ngcom/source/permissions.html>`_.

On the right there is **Sign in** button. Click on it to `log into the system <https://docs.nextgis.com/docs_ngweb/source/admin_interface.html#authorization>`_.

To open the main menu, click |button_main_menu| in the top right corner. Tree options are available for guests:

* Resource - redirects to the main resource group;
* Help - link to the `web site page <https://nextgis.com/help/>`_ containing information about technical support, documentation etc.;
* Contact Web GIS administrator - redirects to the account page (you have to log in with your `NextGIS ID <https://docs.nextgis.com/docs_ngcom/source/create.html>`_ or create an account). Here you can fill the message form:

.. figure:: _static/webmap_owner_contact_en.png
   :name: webmap_owner_contact_pic
   :width: 20cm
   :align: center

   Message form

The Web GIS administrator will receive your message and email address so that they can reply by email.



.. |button_main_menu| image:: _static/button_main_menu.png
   :width: 8mm
   :alt: three lines

.. |button_delete| image:: _static/button_delete.png
   :width: 6mm
   :alt: trash can

.. |button_edit| image:: _static/button_edit.png
   :width: 6mm
   :alt: pencil

.. |button_json| image:: _static/button_json.png
   :width: 6mm
   :alt: curly brackets

.. |button_key| image:: _static/button_key.png
   :width: 6mm
   :alt: key

.. |button_attachments| image:: _static/button_attachments.png
   :width: 6mm
   :alt: paper clip

.. |button_download| image:: _static/button_download.png
   :width: 6mm
   :alt: down arrow

.. |button_open_gallery| image:: _static/button_open_gallery.png
   :width: 6mm
   :alt: tree frames

.. |button_open_web_map| image:: _static/button_open_web_map.png
   :width: 6mm
   :alt: magnifying glass on map

.. |button_open_feature_table| image:: _static/button_open_feature_table.png
   :width: 6mm
   :alt: table

.. |button_preview| image:: _static/button_preview.png
   :width: 6mm
   :alt: eye

.. |button_tune| image:: _static/button_tune.png
   :width: 6mm
.. _ngw_admin_interface:

Основные элементы интерфейса
================================

Доступные элементы интерфейса отличаются в зависимости от того, авторизован ли пользователь.

Подробнее про `интерфейс, доступный для гостей <https://docs.nextgis.ru/docs_ngweb/source/admin_interface.html#guest>`_.

.. _ngw_admin_login:

Авторизация
-----------

Для того, чтобы авторизоваться, откройте Веб ГИС и нажмите **Войти** в правом верхнем углу.

.. figure:: _static/ngweb_before_signin_ru.png
   :name: ngw_before_signin_pic
   :align: center
   :width: 20cm
   
   Вход с главной страницы Веб ГИС

В открывшемся диалоговом окне нажмите синюю кнопку **Войти через NextGIS ID**.

.. figure:: _static/ngweb_signin_nextgisid_ru.png
   :name: ngw_signin_nextgisid_pic
   :align: center
   :width: 20cm
   
   Выбор входа по NextGIS ID

Вы будете перенаправлены на страницу авторизации my.nextgis.com. Введите имя пользователя или емейл, использованный при регистрации аккаунта, и в следующем окне пароль. 

.. figure:: _static/ngid_signup_signin_ru.png
   :name: ngw_nextgisid_pic
   :align: center
   :width: 16cm
   
   Страница входа NextGIS ID

После успешной авторизации вы будете возвращены на страницу Веб ГИС.

.. _ngw_home_page:

Главная страница
--------------------------------

После авторизации пользователь попадает на главную 
страницу, представленную на рисунке :numref:`ngweb_main_page_administrative_interface_pic`

.. figure:: _static/ngweb_main_page_administrative_interface_ru.png
   :name: ngweb_main_page_administrative_interface_pic
   :align: center
   :width: 25cm

   Главная страница

   Цифрами обозначены: 1 - Основное меню; 2 - Пользовательские настройки (Выход, Избранное и Смена языка); 3 – Строка поиска ресурсов в Веб ГИС; 4 - Описание основной группы ресурсов; 5 - Дочерние ресурсы; 6 - Кнопка добавления ресурсов; 7 - Операции, которые можно проводить с основной группой; 8 - кнопка техподдержки.

В блоке основного меню (см. :numref:`ngweb_main_page_administrative_interface_pic`, п.1) размещены следующие пункты:

* Ресурсы
* Панель управления
* Справка
* План и функции

   
В блоке "Описание" (см. :numref:`ngweb_main_page_administrative_interface_pic`, п.4) размещается такая информация, как тип ресурса, его владелец и другие данные в зависимости от типа пресурса.

Блок "Дочерние ресурсы" (см. :numref:`ngweb_main_page_administrative_interface_pic`, п.5) 
включает в себя перечень всех ресурсов, которые размещены в основной группе. В виде таблицы
доступны название и тип ресурса. Одновременно с этим есть кнопки различных действий над ресурсами (редактирование, удаления, предпросмотр, открытие таблицы атрибутов).

Кнопка создания ресурса (см. :numref:`ngweb_main_page_administrative_interface_pic`, п.6) вызывает всплывающее окно, в котором можно выбрать тип ресурса для создания.

В текущей версии в главную группу ресурсов возможно добавить следующие виды данных (см. :numref:`ngweb_main_page_administrative_interface_pic`, п.7):

* Группа ресурсов
* Веб-карта
* Векторный слой
* Растровый слой
* Группа трекеров
* Набор тайлов
* Подложка веб-карты
* Проект Collector

* Сервис OGC API - Features

* Слой PostGIS
* Соединение PostGIS

* Соединение TMS
* Слой TMS

* Сервис WFS
* Соединение WMS
* Cлой WMS
* Сервис WMS

В зависимости от вашей версии NGW также могут быть подключены:

* Библиотека маркеров SVG
* 3D модель
* 3D сцена
* 3D тайлсет

Блок операций (см. :numref:`ngweb_main_page_administrative_interface_pic`, п.7) позволяет изменять/удалять эту группу (основную группу удалить нельзя - она является корневой).

Возможные операции над ресурсами:

* Изменить
* Удалить

Также на главной странице расположены дополнительные ссылки:

* `Демо-проекты <https://docs.nextgis.ru/docs_ngcom/source/demoprojects.html>`_;
* Права пользователя - позволяет посмотреть, какие права имеет пользователь в данной ВебГИС. `Подробнее о правах доступа <https://docs.nextgis.ru/docs_ngcom/source/permissions.html>`_;
* Представление JSON.

.. _ngw_change_lang:

Переключение языка
------------------

Любой авторизованный пользователь может переключить язык интерфейса.
Для этого в правом верхнем углу экрана по иконке пользователя нужно перейти в раздел "Настройки" (:numref:`admin_select_lang_pic`)

.. figure:: _static/admin_settings_lang_rus.png
   :name: admin_settings_lang_pic
   :align: center
   :width: 10cm

   Переход в настройки

Для выбора доступны следующие языки (:numref:`admin_settings_lang_pic`):

* По умолчанию в браузере
* Русский
* Английский 
* Болгарский
* Итальянский
* Испанский
* Китайский
* Немецкий
* Польский
* Португальский
* Французский
* Чешский


.. figure:: _static/admin_select_lang_rus_2.png
   :name: admin_select_lang_pic
   :align: center
   :width: 16cm

   Изменение языка интерфейса


.. _ngw_search_bar:

Поиск ресурсов
---------------

Для удобного поиска ресурсов и навигации в NextGIS Web существует строка поиска в верхней панели интерфейса (:numref:`admin_search_bar_pic`)
Поиск осуществляется по всей меющейся базе данных, независимо от того, в какой директории пользователь в данный момент находится.

.. figure:: _static/admin_search_bar_rus.png
   :name: admin_search_bar_pic
   :align: center
   :width: 10cm

   Поиск ресурсов в веб ГИС

Помимо названия ресурса, можно искать также по другим параметрам, для этого нажмите иконку |button_tune|.

.. hint:: Нажмите |button_tune| средней кнопкой мыши (колёсиком), чтобы открыть расширенный поиск в новой вкладке.



На странице расширенного поиска можно искать ресурсы по следующим параметрам:

* Тип ресурса - можно выбрать несколько;
* Владелец - можно выбрать несколько;
* Корневой ресурс;
* Наименование.

Выбрав необходимые параметры, нажмите **Поиск**.

.. figure:: _static/advanced_search_ru.png
   :name: advanced_search_pic
   :align: center
   :width: 20cm

   Расширенный поиск: найдены все векторные и растровые слои, принадлежащие выбранным пользователям, внутри папки "Примеры", содержащие в названии "line"

В результатах поиска показывается полный путь до найденных ресурсов.

Также доступен поиск по `метаданным <https://docs.nextgis.ru/docs_ngweb/source/edit_resource.html#ngw-metadata-tab>`_ и техническому ключу ресурса. Чтобы активировать эти параметры, нажмите |button_tune| рядом с кнопкой **Поиск**.

Для поиска по метаданным нажмите |button_plus_layer| и задайте пару ключ-значение. Можно добавить несколько строк метаданных.

.. |button_plus_layer| image:: _static/button_plus_layer.png
   :width: 6mm

.. figure:: _static/search_metadata_ru.png
   :name: search_metadata_pic
   :align: center
   :width: 20cm

   Поиск ресурсов по метаданным

.. _ngw_control_panel:

Панель управления
--------------------------------

В панель управления NextGIS Web можно попасть через основное меню, которое вызывается кнопкой |button_main_menu| в правом верхнем углу (см. :numref:`ngweb_main_page_administrative_interface_pic`, п.1). Панель управления представлена на :numref:`ngweb_control_panel`.

.. figure:: _static/ngweb_control_panel_ru.png
   :name: ngweb_control_panel
   :align: center
   :width: 16cm

   Панель управления

Панель управления позволяет выполнять следующие действия:

* `Управлять группами и пользователями NextGIS Web <https://docs.nextgis.ru/docs_ngweb/source/users.html>`_
* `Показать информацию о системе <https://docs.nextgis.ru/docs_ngweb/source/infowebgis.html>`_
* `Настроить кадастровые сервисы <https://docs.nextgis.ru/docs_ngweb/source/cadaster.html>`_
* `Добавить учетные записи пользователей <https://docs.nextgis.ru/docs_ngweb/source/collector.html>`_ для проектов Collector
* `Задать название веб ГИС <https://docs.nextgis.ru/docs_ngweb/source/look.html#ngw-name>`_
* `Настроить CORS <https://docs.nextgis.ru/docs_ngweb/source/cors.html>`_
* `Задать стилии CSS <https://docs.nextgis.ru/docs_ngweb/source/look.html#css>`_
* `Настроить пользовательские шрифты <https://docs.nextgis.ru/docs_ngweb/source/look.html#ngw-fonts>`_
* `Указать стартовую страницу NGW <https://docs.nextgis.ru/docs_ngweb/source/look.html#ngw-homepage>`_
* `Задать Логотип (в верхнем левом углу) <https://docs.nextgis.ru/docs_ngweb/source/look.html#ngw-css-logo>`_
* `Подключить метрики и аналитику <https://docs.nextgis.ru/docs_ngweb/source/analytics.html>`_
* Настроить категорию пользователей, которые имеют `права экспортировать данные <https://docs.nextgis.ru/docs_ngweb/source/look.html#ngw-res-export>`_
* `Настроить Трекинг <https://docs.nextgis.ru/docs_ngweb/source/trackers.html>`_
* Включить `версионирование по умолчанию <https://docs.nextgis.ru/docs_ngweb/source/version.html#vers-ngw-default>`_
* `Настроить веб-карту <https://docs.nextgis.ru/docs_ngweb/source/webmap_set.html>`_
* `Управлять системами координат <https://docs.nextgis.ru/docs_ngweb/source/ngw_srs.html#ngw-srs>`_
* Персонализировать элементы интерфейса при помощи `модуля White Label <https://docs.nextgis.ru/docs_ngweb/source/label.html>`_ 

Ряд настроек доступен только для пользователей плана `Premium <http://nextgis.ru/nextgis-com/plans>`_ .



.. _ngw_view_resource:

Просмотр ресурсов
------------------

После авторизации пользователь попадает на главную страницу.

.. figure:: _static/resource_group_ru_3.png
   :name: ngweb_resource_group
   :align: center
   :width: 20cm

   Главная страница

Из списка ресурсов можно совершать ряд операций, нажимая на иконки в строке:

* |button_edit| перейти в редактирование ресурса;
* |button_delete| удалить ресурс;
* |button_key| посмотреть права пользователя для ресурса;
* |button_json| открыть представление JSON для ресурса.

В зависимости от типа ресурса могут быть доступны другие действия, в том числе:

* |button_preview| предпросмотр;
* |button_open_web_map| открыть (для веб-карты);
* |button_open_gallery| перейти к галерее;
* |button_open_feature_table| открыть таблицу атрибутов (для векторных слоёв);
* |button_attachments| управление вложениями (для векторных слоёв);
* |button_download| сохранить объекты векторного слоя в файл.

Три точки в заголовке таблицы вызывают меню списка ресурсов.

.. figure:: _static/options_resource_list_ru.png
   :name: options_resource_list_pic
   :align: center
   :width: 20cm

   Меню списка ресурсов

В этом меню можно:

* Выбрать несколько ресурсов для массового `перемещения <https://docs.nextgis.ru/docs_ngweb/source/edit_resource.html#ngw-parent-change-multi>`_ или `удаления <https://docs.nextgis.ru/docs_ngweb/source/edit_resource.html#ngw-delete-resource-multi>`_;
* Включить дополнительные колонки в таблице: размер ресурсов, дата создания и ID ресура.

Включение дополнительных колонок позволяет отсортировать ресурсы по размеру и дате создания соответственно.

.. figure:: _static/sorted_by_size_ru.png
   :name: sorted_by_size_pic
   :align: center
   :width: 22cm

   Список ресурсов отсортирован по размеру

Нажмите на строку с ресурсом, чтобы перейти на его страницу и увидеть информацию о ресурсе и список его дочерних ресурсов.

Отсюда также можно перейти в режим `редактирования ресурса <https://docs.nextgis.ru/docs_ngweb/source/edit_resource.html>`_.

.. figure:: _static/options_vector_layer_ru.png
   :name: ngweb_options_resource_group
   :align: center
   :width: 20cm
 
   Параметры векторного слоя

.. _ngw_feature_table:

Таблица объектов
-----------------

Ряд слоев (векторые, PostGIS) состоят из набора объектов. Для удобной работы с этими данными существуют Таблицы объектов.
Чтобы открыть таблицу слоя, нужно либо нажать на иконку таблицы в списке дочерних ресурсов (см. :numref:`feature_table_choice_from_group_pic`) либо пройти внутрь ресурса этого слоя и в блоке операций выбрать "Таблица объектов" (см. :numref:`ngweb_Object_table`).

.. figure:: _static/feature_table_choice_from_group_ru.png
   :name: feature_table_choice_from_group_pic
   :align: center
   :width: 20cm

   Выбор таблицы объектов в списке ресурсов

.. figure:: _static/feature_table_choice_rus_2.png
   :name: ngweb_Object_table
   :align: center
   :width: 20cm

   Выбор таблицы объектов на странице слоя


.. figure:: _static/map_and_tree_layers_rus_3.png
   :name: ngweb_admin_map_and_tree_layers_upload
   :align: center
   :width: 20cm

   Открытие таблицы объектов на веб-карте

Авторизованные пользователи могут `редактировать объекты через таблицу <https://docs.nextgis.ru/docs_ngweb/source/feature_table.html>`_.


.. _ngw_vector_export:

Экспорт векторных данных
-------------------------

Кнопку экспорта данных |button_download| вы найдёте:

* в меню слоя в списке ресурсов;
* на странице ресурса слоя в правом меню;
* в `таблице объектов <https://docs.nextgis.ru/docs_ngweb/source/feature_table.html>`_ ;
* в `меню слоя на веб-карте <https://docs.nextgis.ru/docs_ngweb/source/webmaps_client.html#ngweb-webmap-layer-menu-pic>`_.

.. figure:: _static/ngw_data_export_from_list_ru_2.png
   :name: ngw_data_export_from_list_pic
   :align: center
   :width: 18cm

   Экспорт из списка ресурсов

.. figure:: _static/ngw_data_export_from_page_ru_2.png
   :name: ngw_data_export_from_page_pic
   :align: center
   :width: 18cm

   Экспорт со страницы слоя

Откроется страница настройки экспорта.

Нажмите **Экспорт**, чтобы скачать файл себе на устройство.

.. figure:: _static/ngw_data_export_set_ru_2.png
   :name: ngw_data_export_set_en
   :align: center
   :width: 16cm

   Страница экспорта данных

По умолчанию экспорт будет произведён в формат GeoPackage в кодировке UTF-8 с включением всех полей. `Подробнее о настройках экспорта <https://docs.nextgis.ru/docs_ngweb/source/admin_interface.html#ngw-vector-export-settings>`_ ниже.

.. note:: Таким способом экспортируются геометрии и атрибуты объектов. Отдельно можно также:
  
  * `Выгрузить вложения <https://docs.nextgis.ru/docs_ngweb/source/feature_edit.html#ngw-attachments-imp-exp>`_
  * `Выгрузить описания <https://docs.nextgis.ru/docs_ngweb/source/feature_edit.html#ngw-manage-descriptions>`_

  Описания, метаданные и вложения объектов также могут быть :ref:`переданы по NextGIS API <ngcom_ngapi>`.

.. raw:: html

   <iframe width="560" height="315" src="https://rutube.ru/play/embed/90d560f23df007b4d4b376eb0100d260/" frameBorder="0" allow="clipboard-write; autoplay" webkitAllowFullScreen mozallowfullscreen allowFullScreen></iframe>

Посмотреть видео на `YouTube <https://youtu.be/cGKK5crJCKo>`_, `RuTube <https://rutube.ru/video/90d560f23df007b4d4b376eb0100d260/>`_.

Также можно выполнить экспорт объектов слоя (всех или некоторых) `с помощью настольного приложения NextGIS QGIS <https://docs.nextgis.ru/docs_ngconnect/source/export.html>`_.

.. _ngw_vector_export_settings:

Параметры экспорта
~~~~~~~~~~~~~~~~~~~

При экспорте векторного слоя можно настроить следующие параметры:

* **Формат** - по умолчанию GeoPackage, в выпадающем меню можно выбрать другой поддерживаемый формат:

  * :term:`GeoPackage`
  * :term:`GeoJSON`
  * :term:`CSV`
  * CSV для Microsoft Excel
  * :term:`ESRI Shapefile`
  * :term:`AutoCAD DXF`
  * :term:`Mapinfo TAB`
  * :term:`MapInfo MIF/MID`
  * :term:`KML`
  * :term:`KMZ`
  * :term:`GPX`

* **Система координат** - помимо стандартных вариантов Широта-Долгота (EPSG: 4326) и Меркатор (EPSG: 3857) есть возможность выбрать другие системы координат, добавленные ранее (о том, как добавить настраиваемые системы координат см. в `этом разделе <https://docs.nextgis.ru/docs_ngweb/source/ngw_srs.html>`_). Экспорт в форматы KML, KMZ и GPX производится только в EPSG: 4326;
* **Кодировки** можно выбрать для выходного файла одну из кодировок: UTF-8, Windows-1251, Windows-1252;
* Настройка **Поле FID** предназначена для задания имени атрибутивного поля, которое будет создано в экспортируемом слое и в которое будут помещены идентификаторы объектов в системе (по умолчанию «ngw_id»).
* Далее можно включить опцию **Использовать наименования полей вместо ключей**. Ключ - техническое обозначение поля, в котором используется только латиница без дополнительных символов. Наименование может быть на любом языке, обычно оно отображается как подпись колонки или поля в форме (см. `подробнее <https://docs.nextgis.ru/docs_ngweb/source/layers_settings.html#ngw-attributes-edit>`_).
* **Поля** таблицы данных, которые будут включены в файл при экспорте. По умолчанию все поля добавлены. Для того, чтобы удалить лишние, можно нажать на крестик рядом с соответствующим ключом или снять галочку в выпадающем меню. Чтобы снова добавить поле, отметьте его в выпадающем меню.

.. figure:: _static/export_fields_ru_3.png
   :name: export_fields_pic
   :align: center
   :width: 16cm    

   Выбор полей

.. raw:: html

   <iframe width="560" height="315" src="https://rutube.ru/play/embed/3c2ff0e798f391f91cc8e4c1dc01a701/" frameBorder="0" allow="clipboard-write; autoplay" webkitAllowFullScreen mozallowfullscreen allowFullScreen></iframe>

Посмотреть видео на `YouTube <https://youtu.be/7dvCIbl_psc>`__, `RuTube <https://rutube.ru/video/3c2ff0e798f391f91cc8e4c1dc01a701/>`__.

* Опция **Ограничить охватом** позволяет экспортировать не все объекты слоя, а только те, которые находятся в нужной области. Охват задается в градусах.
* **Текстовый фильтр** выбирает для экспорта только те объекты, которые содержат заднное ключевое слово. Поиск производится по всем полям, для которых не отключен `полнотекстовый поиск <https://docs.nextgis.ru/docs_ngweb/source/layers_settings.html#ngw-attributes-edit>`_, так же как в таблице атрибутов.
* **Фильтр** позволяет задать более сложные условия для отбора объектов, `подробнее <https://docs.nextgis.ru/docs_ngweb/source/feature_table.html#table-search-filter>`_;
* При экспорте в такие форматы, как ESRI Shapefile или MapInfo TAB, в результате создаётся **ZIP-архив** с нужными файлами. Для однофайловых форматов (например, GeoJSON) создание архива является опциональным. 

Для разработчиков все параметры экспорта доступны через HTTP :term:`API`.
Например, такой запрос выдаст данные слоя в формате CSV, системе координат EPSG:4326, кодировке UTF-8::

  https://demo.nextgis.ru/api/resource/4077/export?format=CSV&srs=4326&zipped=true&fid=ngw_id&encoding=UTF-8




.. _guest:

Интерфейс, доступный для гостей
--------------------------------

Неавторизованный пользователь видит те ресурсы и группы ресурсов, для которых установлены соответствующие `права доступа <https://docs.nextgis.ru/docs_ngcom/source/permissions.html>`_.

Справа находится кнопка **Войти**, нажав на которую, можно `авторизоваться <https://docs.nextgis.ru/docs_ngweb/source/admin_interface.html#ngw-admin-login>`_.

В главном меню, которое открывается кнопкой |button_main_menu| в правом верхнем углу, доступны три пункта:

* Ресурсы - переход к основной группе ресурсов;
* Справка - ссылка на `страницу веб-сайта <https://nextgis.ru/help/>`_ с информацией о техподдержке, документации и т.п.;
* Связаться с администратором Веб ГИС - перенаправляет в личный кабинет (нужно будет авторизоваться по `своему NextGIS ID <https://docs.nextgis.ru/docs_ngcom/source/create.html>`_ или зарегистрироваться). После этого откроется форма создания сообщения:

.. figure:: _static/webmap_owner_contact_ru.png
   :name: webmap_owner_contact_pic
   :width: 20cm
   :align: center

   Форма отправки сообщения

Владелец Веб ГИС получит сообщение с указанием адреса электронной почты, на который сможет вам ответить.

.. |button_tune| image:: _static/button_tune.png
   :width: 6mm

.. |button_main_menu| image:: _static/button_main_menu.png
   :width: 8mm
   :alt: три горизонтальные синие полоски

.. |button_delete| image:: _static/button_delete.png
   :width: 6mm
   :alt: мусорная корзина

.. |button_edit| image:: _static/button_edit.png
   :width: 6mm
   :alt: карандаш

.. |button_json| image:: _static/button_json.png
   :width: 6mm
   :alt: фигурные скобки

.. |button_key| image:: _static/button_key.png
   :width: 6mm
   :alt: ключ

.. |button_attachments| image:: _static/button_attachments.png
   :width: 6mm
   :alt: скрепка

.. |button_download| image:: _static/button_download.png
   :width: 6mm
   :alt: стрелка вниз

.. |button_open_web_map| image:: _static/button_open_web_map.png
   :width: 6mm
   :alt: карта с лупой

.. |button_open_gallery| image:: _static/button_open_gallery.png
   :width: 6mm
   :alt: три рамки

.. |button_open_feature_table| image:: _static/button_open_feature_table.png
   :width: 6mm
   :alt: табличка

.. |button_preview| image:: _static/button_preview.png
   :width: 6mm
   :alt: глаз в рамке
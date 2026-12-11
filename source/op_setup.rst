Configure
=========

.. important:: All steps in this section must be performed by the ``root`` user. If you use ``sudo`` to avoid mixing up the commands, we recommend first running ``sudo -i`` to get a fully functional root user session.

Changing endpoints
------------------

Changing endpoints may be required if the the name of the DNS server where the system is deployed changes, or if you change the settings of the reverse proxy. To modify the endpoints edit the file ``docker-compose.yaml``, you can find it in ``/srv/ngwdocker`` in the ``x-shared`` section. Then restart the stack.

.. code:: bash

   $ cd /srv/ngwdocker
   $ nano docker-compose.yaml
   $ docker compose up -d

Storage usage accounting
------------------------

Unlike the cloud version of NextGIS Web, storage usage accounting is disabled by default in the on-premise version. To enable it, set the following environment variable in the ``services.app.environment`` section of the ``docker-compose.yaml`` file:

.. code:: yaml

   NEXTGISWEB__CORE__STORAGE__ENABLED: "true"

After modifying ``docker-compose.yaml``, restart the stack to apply the new settings, then estimate the storage usage:

.. code:: bash

   $ cd /srv/ngwdocker
   $ docker compose up -d
   $ docker compose run --rm app nextgisweb storage estimate

Storage usage information will then be available in the NextGIS Web interface.

Note that the reported value is an estimate of the data volume, not the actual disk space used. Actual disk usage is typically somewhat higher due to overhead.

Enabling raster mosaics
-----------------------

The raster mosaic component lets you work with a set of rasters as a single resource and create a single coverage from them. Since the component is experimental, it is disabled by default: its functionality may change in future versions, and the component itself may be removed. To enable it, set the following environment variable in the ``services.app.environment`` section of ``docker-compose.yaml``:

.. code:: yaml

   NEXTGISWEB__ENVIRONMENT__COMPONENT__RASTER_MOSAIC: "true"

Then stop the stack, apply the migrations, and start the stack again:

.. code:: bash

   $ cd /srv/ngwdocker
   $ docker compose down
   $ docker compose run --rm app nextgisweb migration upgrade --no-dry-run
   $ docker compose up -d

Configuring the LLM provider
----------------------------

AI tools in NextGIS Web, such as generating filters for the feature table in natural language, work on the BYOK (Bring Your Own Key) principle. This means that to use these features, you need to provide your own access key to the OpenAI-compatible API of the LLM provider.

You can specify the connection parameters and the model used in ``docker-compose.yaml`` in the ``services.app.environment`` section using the following environment variables:

.. code:: yaml

   NEXTGISWEB__LLM_CORE__BASE_URL: "https://api.openai.com/v1"
   NEXTGISWEB__LLM_CORE__API_KEY: "<API key>"
   NEXTGISWEB__LLM_CORE__MODEL: "gpt-4o-mini"

After making changes, you need to restart the stack with the command ``docker compose up -d`` to apply the new settings. After that, AI tools will be available in the NextGIS Web interface.

.. _ldaps:

Using LDAP over TLS
-------------------

At the moment, NextGIS ID deployed on your own server does not support LDAP over TLS, meaning that connection to the LDAP server is only possible via plain LDAP without encryption. If you need to use LDAP over TLS, you can add an auxiliary service within the stack that will accept connections from NextGIS ID and forward them to the LDAP server over a secure channel.

For example, this can be done using Ghostunnel. To do this, you need to add the ``ldap`` service in ``docker-compose.yaml`` as shown below:

.. code:: yaml

   x-shared: &shared # ...
   
   services:
     # Existing services: app, postgres, archivist
   
     ngid:
       # ...
   
     # BEGIN OF ADDED FRAGMENT
   
     ldap:
       image: ghostunnel/ghostunnel:v1.12.0
       command:
         - client
         - --listen=0.0.0.0:389
         - --target=ldap.example.com:636
         - --unsafe-listen
         - --disable-authentication
       restart: unless-stopped
       networks:
         default: { aliases: [ldap.internal] }
   
     # END OF ADDED FRAGMENT

Replace ``ldap.example.com:636`` with the address and port of your LDAP server.

If you need to use TLS certificates from a corporate CA, add the ``--cacert=/etc/ssl/certs/ca-certificates.crt`` item to ``services.ldap.command`` and mount the file as described in :ref:`the instructions for connecting certificates from a corporate certificate authority <op_ca>`.

To apply the changes, run ``docker compose up -d``. After that, you can use ``ldap://ldap.internal:389`` in the NextGIS ID settings to connect to the LDAP server.

.. _move_server:

Migrating to another server
---------------------------

Steps:

1. On the **source server**, create an offline backup following the :ref:`Create backup <backup_offline_create>` instructions.

2. On the **new server**, install NextGIS Web following the :doc:`op_install` instructions.

    .. important::

        The version installed on the new server must match the version on the
        source server. Restoring a backup across different versions is not
        supported.

3. Copy the backup file to the new server, for example::

.. code:: bash

   $ scp /var/lib/docker/volumes/ngwdocker_backup/_data/archivist-20260117-002345.tar.zst \
        root@new-server:/var/lib/docker/volumes/ngwdocker_backup/_data/

4. Restore the data from the backup following the :ref:`Restore from backup <backup_offline_restore>` instructions.

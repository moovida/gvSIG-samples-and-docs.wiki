Debugging your plugin
===========================



Debugging in gvSIG throught Eclipse (linux)
---------------------------------------------

It is possible to attach the debugger of eclipse to gvSIG to debug the developed plugin, which was installed in the gvSIG installation.

To do so the following steps are necessary:

* you need to have in the path of your home a file named **.gvsig-devel.properties** 
  that contains a line defining the installation of gvSIG to use::

      gvsig.product.folder.path=/home/user/mypathto/gvsig-desktop-2.2.0-2313-final-lin-x86_64/

* with the above setting, whenever **mvn install** is run to build the project, the generated 
  plugin is also installed in the gvSIG installation. Once this happens, if you run gvSIG
  you will be able to see and test the plugin.

* to be able to connect the debugger to check on the plugin, you will need to run gvSIG with 
  a few additional options::

      gvsig --debug --pause

  This will make sure that gvSIG will pause before starting, waiting for the debugger to attach 
  to the process. The console in which you launched it will also tell you the port at which the 
  debugger should connect. Something like::

      Listening for transport dt_socket at address: 8765

  From within Eclipse, from the **Run** menu, go into **Debug Configurations** and create a new **Remote Java Application**. The project to reference is the **org.gvsig.landregistryviewer.app.mainplugin**, the connection type **Standard**, the host is the **localhost** and the port is the one give us by running gvSIG in debug mode (in this case **8765**). The panel will look like:

.. figure:: images/attach_debugger.png
   :align: center

   **The Debug Configurations panel.**
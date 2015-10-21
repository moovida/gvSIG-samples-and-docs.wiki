.. contents::

The project
================
The example project is a plugin that will basically open a map view and 
automatically load a shapefile of city blocks. It will also load in memory a 
shapefile of cadaster parcels.

It will then expose a tool to query the city blocks and list the cadaster
parcels that intersect with the selected block.

Project structure
=====================

The project is a plugin named ``org.gvsig.landregistryviewer``. GvSIG plugins are separated into different pieces following the logic:

* a **main subproject** containing the **extensions**
* the project is then divided into **logic part and GUI part**
* both logic and GUI parts are again subdivided into **API and implementation**

The API and implementation seems to be separated because each gvSIG plugin should also be available to any other plugin in form of a library, which should expose its API.

This makes our project up of 5 subprojects::

    org.gvsig.landregistryviewer.lib.api
    org.gvsig.landregistryviewer.lib.impl
    org.gvsig.landregistryviewer.swing.api
    org.gvsig.landregistryviewer.swing.impl
    org.gvsig.landregistryviewer.app.mainplugin

To best understand the code we walk through it:

1. starting from the library API, 
2. then its implementation, 
3. then the GUI API and 
4. implementation. 
5. At the end we will look into the main app plugin that handles the connection to gvSIG.


Library Part, the API: org.gvsig.landregistryviewer.lib.api
-------------------------------------------------------------------

This subproject contains the API of the logic, so basically interfaces.

LandregistryviewerLibrary
+++++++++++++++++++++++++++++++++
It extends AbstractLibrary and is de facto the Library object. It takes care of initialization and registration of the library with the system.

In its **doRegistration** method it registers itself as API and also defines its dependencies (the data access and geometry library):

.. code-block:: java

   public void doRegistration() {
      this.registerAsAPI(LandRegistryViewerLibrary.class);
      this.require(DALLibrary.class);
      this.require(GeometryLibrary.class);
   }

While here nothing needs to be done at initialization time (i.e. method **initialitze**), the **doPostInitialize**, which is executed when all libraries have been initialized already is used to check if at least one implementation of the API has been registered (as we will see later, the ``org.gvsig.landregistryviewer.lib.impl`` supplies an implementation). 

Doing so is as simple as getting the manager from the locator and make sure that it is not null:

.. code-block:: java

   protected void doPostInitialize() throws LibraryException {
      // Validate there is any implementation registered.
      LandRegistryViewerManager manager = LandRegistryViewerLocator.getManager();
      if (manager == null) {
          throw new ReferenceNotRegisteredException(
              LandRegistryViewerLocator.MANAGER_NAME, LandRegistryViewerLocator.getInstance());
      }
   }

LandregistryviewerLocator
+++++++++++++++++++++++++++

The locator of the library is responsible for providing the manager instance. It extends **BaseLocator** and is a singleton. It provides basic static methods to register/gather implementations of the API.

LandregistryviewerManager
+++++++++++++++++++++++++++++
The manager of the library is the interface that defines what can be done in the library.

In the case of the example it defines methods get the features of the city blocks and parcels, 
as well as getting the feature of the block in a given point.

.. code-block:: java

    public void initialize( FeatureStore parcels, FeatureStore blocks );
    public void initialize( File parcelsFile, File blocksFile );
    public FeatureStore getParcels();
    public FeatureStore getBlocks();
    public LandRegistryViewerBlock getBlock( Geometry queryPoint ) throws LandRegistryViewerException;



LandregistryviewerBlock
+++++++++++++++++++++++++

An interface representing a city block entity. It provides methods to get the geometry of the block or the list of parcels that intersect it.

.. code-block:: java

    public LandRegistryViewerManager getManager();
    public Geometry getShape();
    public List<LandRegistryViewerParcel> getParcels() throws LandRegistryViewerException;

LandRegistryViewerParcel
+++++++++++++++++++++++++++++

An interface representing a cadastral parcel. It has methods to access its properties.

.. code-block:: java

    public LandRegistryViewerManager getManager();
    public String getCode();
    public int getCreationDate();
    public Geometry getShape();
    public int getMunicipalityCode();

Library Part, the implementation: org.gvsig.landregistryviewer.lib.impl
----------------------------------------------------------------------------

The implementation part does *nothing more* than implementing the API with some real stuff.

It is good habit to prepend the names of the classes of the API with **Default**.

DefaultLandRegistryViewerLibrary
+++++++++++++++++++++++++++++++++++++++++

This is the implementation of the library object ``LandRegistryViewerLibrary``. This is done by extending **AbstractLibrary**. Similar as in the API part, it registres itself as implementation of its API counterpart and declares dependencies.

It is important to note that if I had other dependencies than the once needed to define the API classes and interface, I would need to add them here.

.. code-block:: java

    public void doRegistration() {
        this.registerAsImplementationOf(LandRegistryViewerLibrary.class);
        this.require(DALLibrary.class);
        this.require(GeometryLibrary.class);
    }

In this class we register to implementation of the manager (implementing its API interface **LandRegistryViewerManager**) that will be used for the plugin:

.. code-block:: java

    protected void doInitialize() throws LibraryException {
        LandRegistryViewerLocator.registerManager(DefaultLandRegistryViewerManager.class);
    }

DefaultLandRegistryViewerManager
++++++++++++++++++++++++++++++++++++++

The implementation of the manager supplies the necessary code to complete the actions requested from its interface.

The manager can be initialized supplying shapefile paths or directly the already opened featurestores.

In the first case, the shapefiles are openend through the following code (in **openShape**), which relies on the data access library to connect to the shapefile datastore:

.. code-block:: java

            DataManager manager = DALLocator.getDataManager();
            DataStoreParameters parameters = manager.createStoreParameters("Shape");
            parameters.setDynValue("shpfile", shape);
            parameters.setDynValue("crs", "EPSG:23030");
            return (FeatureStore) manager.openStore("Shape", parameters);

Apart of the simple getters for parcels and block, the logic to extract a block by intersection with a point needs to be implemented. This is done in:

.. code-block:: java

            String attrGeomName = blocks.getDefaultFeatureType().getDefaultGeometryAttributeName();
            FeatureQuery query = blocks.createFeatureQuery();
            query.setFilter(new IntersectsEvaluator(attrGeomName, point));
            set = blocks.getFeatureSet(query);
            if (set.isEmpty()) {
                return null;
            }
            it = set.fastIterator();
            Feature f = (Feature) it.next();
            LandRegistryViewerBlock block = new DefaultLandRegistryViewerBlock(this, f.getGeometry(attrGeomName));
            return block;


DefaultLandRegistryViewerBlock
++++++++++++++++++++++++++++++++++

For the implementation of the city block the only code that needs attention is the one that supplies all the parcels that intersect with the geometry of the current block.

.. code-block:: java

            List<LandRegistryViewerParcel> intersectingParcelsList = new ArrayList<LandRegistryViewerParcel>();
            FeatureStore parcelsStore = this.manager.getParcels();
            String attrGeomName = parcelsStore.getDefaultFeatureType().getDefaultGeometryAttributeName();
            FeatureQuery query = parcelsStore.createFeatureQuery();
            query.setFilter(new IntersectsEvaluator(attrGeomName, this.shape));
            set = this.manager.getParcels().getFeatureSet(query);
            if (set.isEmpty()) {
                return null;
            }
            it = set.fastIterator();
            while( it.hasNext() ) {
                Feature f = (Feature) it.next();
                LandRegistryViewerParcel parcel = new DefaultLandRegistryViewerParcel(this.manager,
                        f.getString(PARCEL_CODE), f.getGeometry(attrGeomName), f.getInt(PARCEL_CREATIONDATE),
                        f.getInt(PARCEL_MUNICODE));
                intersectingParcelsList.add(parcel);
            }
            return intersectingParcelsList;

Also here the code explains clearly how the parcel features intersecting the city block geometry shape are extracted.

DefaultLandRegistryViewerParcel
+++++++++++++++++++++++++++++++++++++

The implementation of the parcel is simple as its interface. I just exposes getters for its properties.


GUI Part, the API: org.gvsig.landregistryviewer.swing.api
--------------------------------------------------------------

For the Graphical User Interface part, things work quite like in the library part.

LandRegistryViewerSwingLibrary
++++++++++++++++++++++++++++++++++

The GUI library object first registers itself as API and then declares in its dependencies
the library object defined in the library part before.

.. code-block:: java

        this.registerAsAPI(LandRegistryViewerSwingLibrary.class);
        this.require(LandRegistryViewerLibrary.class);  

Then in the *doPostInitialize* method a check is done if a GUI manager has been registered to supply an implementation of the API.

.. code-block:: java

        // Validate there is any implementation registered.
        LandRegistryViewerSwingManager manager = LandRegistryViewerSwingLocator.getSwingManager();
        if (manager == null) {
            throw new ReferenceNotRegisteredException(LandRegistryViewerSwingLocator.SWING_MANAGER_NAME,
                    LandRegistryViewerSwingLocator.getInstance());
        }


LandRegistryViewerSwingLocator
++++++++++++++++++++++++++++++++++

This locator works exactly as the one described before. A singleton used to register and get a manager, in this case a **swing manager**.


LandRegistryViewerSwingManager
++++++++++++++++++++++++++++++++++

This interface mostly defines the need for a method that creates a panel to visualize a **LandRegistryViewerBlock** in.

.. code-block:: java 

    public LandRegistryViewerBlockJPanel createLandRegistryViewerBlockJPanel( LandRegistryViewerBlock block )  

LandRegistryViewerBlockJPanel
++++++++++++++++++++++++++++++++

The interface that represents the panel. It extends **org.gvsig.tools.swing.api.Component** and defines methods to get and set a **LandRegistryViewerBlock** to change selection on user input. 

GUI Part, the implementation: org.gvsig.landregistryviewer.swing.impl
----------------------------------------------------------------------

DefaultLandRegistryViewerSwingLibrary
+++++++++++++++++++++++++++++++++++++++++

This just registers itself as an implementation of the **LandRegistryViewerSwingLibrary**.

On initialization it registers the **DefaultLandRegistryViewerSwingManager** with the GUI locator. Remember how this is then checked in the API in the **LandRegistryViewerSwingLibrary**?

.. code-block:: java

   LandRegistryViewerSwingLocator.registerSwingManager(DefaultLandRegistryViewerSwingManager.class);


DefaultLandRegistryViewerSwingManager
++++++++++++++++++++++++++++++++++++++++++

Not much left to say about it. It needs to implement the **createLandRegistryViewerBlockJPanel**, which is done in one line, since it needs only to create a panel for a given block:

.. code-block:: java

   LandRegistryViewerBlockJPanel panel = new DefaultLandRegistryViewerBlockJPanel(this, block);


DefaultLandRegistryViewerBlockJPanel
+++++++++++++++++++++++++++++++++++++++

Here the GUI is created. The city block is passed as a parameter, from it the parcels are taken and placed with their properties in a table. This is then what the user sees if he clicks on the city block. A panel pops up and the table of parcels intersecting are shown.


The main application plugin: org.gvsig.landregistryviewer.app.mainplugin
---------------------------------------------------------------------------

The main application is the link to the andami framework, which is the engine that handles the loading of the application and the handling of all GUI windows and views.

The main class that activates the tool is the **LandRegistryViewerExtension**.
 
LandRegistryViewerExtension
++++++++++++++++++++++++++++++++

This is the main extension. It extends andami's **Extension**, therefore ensuring the availability of the necessary methods to initialize and execute the extension.

Also in this case the **initialize** and **postInitialize** paradigma are valid. Therefor in the post part, the extensions' datastores and GUI components are created.

.. code-block:: java

            manager = LandRegistryViewerLocator.getManager();
            // Open the stores and initialize the logic manager whit this stores.
            manager.initialize(getResource("data/parcels.shp"), getResource("data/blocks.shp"));

            viewWindow = this.createViewWindow();

First the datastores are initialized on the parcels and blocks datasets to have them available to the tool. 

Then the view window is created and automatically opened and maximized. The comments explain the workflow for doing so:

.. code-block:: java

        // 1. Create a new view and set the name.
        ViewManager viewManager = (ViewManager) projectManager.getDocumentManager(ViewManager.TYPENAME);
        ViewDocument view = (ViewDocument) viewManager.createDocument();
        view.setName(i18nManager.getTranslation(MY_VIEW_NAME));

        // Setting view's projection to shapefile's known CRS
        view.getMapContext().setProjection(CRSFactory.getCRS("EPSG:23030"));

        // 2. Create a new layer with the blocks
        FLyrVect layer = (FLyrVect) application.getMapContextManager().createLayer(i18nManager.getTranslation("_Blocks"),
                this.manager.getBlocks());

        // Add a new property to the layer to identify it.
        layer.setProperty("ViewerLayer", Boolean.TRUE);

        // 3. Add this layer to the mapcontext of the new view.
        view.getMapContext().getLayers().addLayer(layer);

        // 4. Add the view to the current project.
        projectManager.getCurrentProject().add(view);

        // 5. Force to show the view's window.
        IView viewWindow = (IView) viewManager.getMainWindow(view);
        application.getUIManager().addWindow(viewWindow, GridBagConstraints.CENTER);
        try {
            // 6. and maximise the window
            application.getUIManager().setMaximum((IWindow) viewWindow, true);
        } catch (PropertyVetoException e) {
            logger.info("Can't maximize view.", e);
        }

At the end of this we want our tool to listen to point selections done by the user. This is done by adding the right listener to the map control

.. code-block:: java

        // 7. Register the tool in the mapcontrol of the view to listen to point selections.
        PropertiesOfBlockListener listener = new PropertiesOfBlockListener();
        viewWindow.getMapControl().addBehavior(TOOL_NAME, new PointBehavior(listener));

 
Which brings us to the listener class.

ParcelsOfBlockListener
++++++++++++++++++++++++++

The **PointBehavior** class calls its point listener's (extending **AbstractPointListener**) ``point( PointEvent event )`` method once the mouse is released. 

In that method we just get the managers for logic and gui:

.. code-block:: java

        LandRegistryViewerManager logicManager = LandRegistryViewerLocator.getManager();
        LandRegistryViewerSwingManager guiManager = LandRegistryViewerSwingLocator.getSwingManager();

and with those we first get the selected city block:

.. code-block:: java

    LandRegistryViewerBlock block = logicManager.getBlock(event.getMapPoint());

And then pass that to a window for visualization of its data. If it is the first user click, then the window needs to be created by the GUI manager:

.. code-block:: java

                this.blockPanel = guiManager.createLandRegistryViewerBlockJPanel(block);
                // this.blockPanel.setCloseButtonVisible(false);
                JComponent panel = blockPanel.asJComponent();
                ToolsSwingLocator.getWindowManager().showWindow(panel, i18nManager.getTranslation("_Block_registry_information"),WindowManager.MODE.TOOL);

If the panel already exists, then the city block is just passed to it to fill its table.


The link to gvSIG
=======================

In this section we will see how a plugin is recognized by gvSIG and how its extensions are loaded.

config.xml
----------------

The configuration file contains a whole pile of information necessary to gvSIG to properly identify and load the plugin.

Let's see the ones in the example application:

* ``<depends plugin-name="org.gvsig.app.mainplugin" />``: defines the dependency to the main gvSIG plugin
* ``<resourceBundle name="text" />``: defines where the string resources are places. This means that inside the plugin there will be default **resources-plugin/i18n/text.properties** file containing the string values (and if translated some text_en.properties or similar).
* ``<libraries library-dir="lib" />``: defines a folder in which additional libraries can be placed to be added to the classpath. In the case of the example plugin that is not necessary.  

The **extensions** part defines the extensions that need to be loaded.

We want to load the **LandRegistryViewerExtension** and add the proper entries in the toolbar and menu. To do so an action is first defined in the extension:

.. code-block:: xml

		<extension
			class-name="org.gvsig.landregistryviewer.app.mainplugin.LandRegistryViewerExtension"
			description="" active="true" priority="1">

			<action name="view-show-land-registry-information" 
				label="_Show_land_registry_information"
				tooltip="_Show_land_registry_information" 
				action-command="view-show-land-registry-information"
				icon="view-show-land-registry-information" 
				position="001009000000"
				accelerator="" />

                 ...
		</extension>

Obviously a **class-name** needs to be provided to define the class that implements the extension.

The priority of the extension defines the priority in loading the plugin. This is usually not necessary and can be omitted. It has a value between 1 and 99999.

The action has several attributes:

* name: the name of the button. This can be useful to get the button (by name) if we need to change its icon for example
* label: an optional text that the button can show
* tooltip: the tooltip to show on mouse hover
* action-command: this is the internal name of the action command that needs to be executed. In our example it has been defined in the **LandRegistryViewerExtension** as private variable: ``ACTION_SETINFOTOOL = "view-show-land-regisytry-information";``
* icon: the icon to be used for the action. Why is this also defined in the **LandRegistryViewerExtension** as ``IconThemeHelper.registerIcon("action", "view-show-land-regisytry-information", this);``
* position: the position of the button on the toolbar. Buttons with lower value are placed more left than ones with higher value. Buttons without this attribute will be placed more  right than ones with a defined position
* accelerator: ??


To insert the action in the main **View** menu:

.. code-block:: xml

	<menu text="View/_Show_land_registry_information" name="view-show-land-registry-information" />


To insert the action in the toolbar:

.. code-block:: xml

        <tool-bar name="LandRegistryViewer" position="1">
	         <action-tool name="view-show-land-registry-information" />
	</tool-bar>

Also here it is possible to define a position of the button on the toolbar. The same as before applies. 

If different extensions define different positions for the same toolbar, then the one with the highest priority is chosen.

Custom themes
-----------------

Any plugin can force its own theme to be applied to the gvSIG application it is loaded in, based on the priority given to its theme.

In our example we supply a custom:

* splashscreen
* application backgroun
* window icon for the application

To do so, one needs to have inside the **resources-plugin** folder of the plugin a theme folder containing the theme files. In our example the theme can be found inside: ``org.gvsig.landregistryviewer.app.mainplugin/src/main/resources-plugin/theme``.

The main file is the **andami-theme.xml** file, which contains:

.. code-block:: xml

	<AndamiProperties>
	    <ApplicationImages>
		<SplashImages>
		    <Splash
			path="test_splash.png"
			timer="10000"
			x="225" y="50"
			fontsize="16" color="80,170,240"
			version="${version}.${buildNumber}"/>
		</SplashImages>	
		<BackgroundImage path="black-background.png"/>
		<BackgroundColor color="0,0,0"/>
		<WallpaperType value="CENTERED"/>
		<Icon path="black-icon16x16.png"/>
	    </ApplicationImages>
	    <ApplicationName value="Custom gvSIG ${version}.${buildNumber}"/>
	    <priority value="100"/>
	</AndamiProperties>

If not specified differently, the referenced files are interpreted as relative paths to the andami xml file.

In the above xml it is simple to see how we customized the images of splash, background and icon, as well as the name of the main gvSIG application window.
All the images used have been placed in the same folder as the **andami-theme.xml** file.

Looking at the log of the application it is possible to see how the custom theme is applied over the default one::

  INFO [main] (Launcher.java:496) - Initialize andami theme
  INFO [main] (Launcher.java:1019) - search andami-theme in plugins folder '/home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/gvSIG/extensiones'.
  INFO [main] (Launcher.java:1037) - search andami-theme in user's home /home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/home/gvSIG/theme/andami-theme.xml
  INFO [main] (Launcher.java:1048) - search andami-theme in installation folder /home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/theme/andami-theme.xml
  INFO [main] (Launcher.java:1062) - Found andami-themes in:
  INFO [main] (Launcher.java:1064) -  - 100, /home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/gvSIG/extensiones/org.gvsig.landregistryviewer.app.mainplugin/theme/andami-theme.xml
  INFO [main] (Launcher.java:1064) -  - 10, /home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/gvSIG/extensiones/org.gvsig.app.mainplugin/theme/andami-theme.xml
  INFO [main] (Launcher.java:1064) -  - 5, /home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/theme/andami-theme.xml
  INFO [main] (Launcher.java:1068) - Using theme '/home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/gvSIG/extensiones/org.gvsig.landregistryviewer.app.mainplugin/theme/andami-theme.xml'.

As you can see, 3 themes were found, but since our custom had a given priority of 100 over the other two of 5 and 10, our theme was picked.


Debugging your plugin
===========================

Debugging the plugin's functionalities
--------------------------------------------

TODO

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

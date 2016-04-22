## config.xml

The configuration file contains a whole pile of information necessary to gvSIG to properly identify and load the plugin.

Let's see the ones in the example application:

* ``<depends plugin-name="org.gvsig.app.mainplugin" />``: defines the dependency to the main gvSIG plugin
* ``<resourceBundle name="text" />``: defines where the string resources are places. This means that inside the plugin there will be default **resources-plugin/i18n/text.properties** file containing the string values (and if translated some text_en.properties or similar).
* ``<libraries library-dir="lib" />``: defines a folder in which additional libraries can be placed to be added to the classpath. In the case of the example plugin that is not necessary.  

The **extensions** part defines the extensions that need to be loaded.

We want to load the **LandRegistryViewerExtension** and add the proper entries in the toolbar and menu. To do so an action is first defined in the extension:

```xml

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
```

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

```xml
	<menu text="View/_Show_land_registry_information" name="view-show-land-registry-information" />
```

To insert the action in the toolbar:

```xml
        <tool-bar name="LandRegistryViewer" position="1">
	         <action-tool name="view-show-land-registry-information" />
	</tool-bar>
```
Also here it is possible to define a position of the button on the toolbar. The same as before applies. 

If different extensions define different positions for the same toolbar, then the one with the highest priority is chosen.

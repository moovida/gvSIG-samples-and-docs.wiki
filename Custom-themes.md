Any plugin can force its own theme to be applied to the gvSIG application it is loaded in, based on the priority given to its theme.

In our example we supply a custom:

* splashscreen
* application backgroun
* window icon for the application

To do so, one needs to have inside the **resources-plugin** folder of the plugin a theme folder containing the theme files. In our example the theme can be found inside: ``org.gvsig.landregistryviewer.app.mainplugin/src/main/resources-plugin/theme``.

The main file is the **andami-theme.xml** file, which contains:

```xml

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
```
If not specified differently, the referenced files are interpreted as relative paths to the andami xml file.

In the above xml it is simple to see how we customized the images of splash, background and icon, as well as the name of the main gvSIG application window.
All the images used have been placed in the same folder as the **andami-theme.xml** file.

Looking at the log of the application it is possible to see how the custom theme is applied over the default one:
```
  INFO [main] (Launcher.java:496) - Initialize andami theme
  INFO [main] (Launcher.java:1019) - search andami-theme in plugins folder '/home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/gvSIG/extensiones'.
  INFO [main] (Launcher.java:1037) - search andami-theme in user's home /home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/home/gvSIG/theme/andami-theme.xml
  INFO [main] (Launcher.java:1048) - search andami-theme in installation folder /home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/theme/andami-theme.xml
  INFO [main] (Launcher.java:1062) - Found andami-themes in:
  INFO [main] (Launcher.java:1064) -  - 100, /home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/gvSIG/extensiones/org.gvsig.landregistryviewer.app.mainplugin/theme/andami-theme.xml
  INFO [main] (Launcher.java:1064) -  - 10, /home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/gvSIG/extensiones/org.gvsig.app.mainplugin/theme/andami-theme.xml
  INFO [main] (Launcher.java:1064) -  - 5, /home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/theme/andami-theme.xml
  INFO [main] (Launcher.java:1068) - Using theme '/home/hydrologis/SOFTWARE/GVSIG/gvsig-desktop-2.2.0-2313-final-lin-x86_64/gvSIG/extensiones/org.gvsig.landregistryviewer.app.mainplugin/theme/andami-theme.xml'.
```

As you can see, 3 themes were found, but since our custom had a given priority of 100 over the other two of 5 and 10, our theme was picked.
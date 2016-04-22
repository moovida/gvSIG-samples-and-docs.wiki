There are 3 types of maven projects in gvSIG:

* the pom type
* the jar type
* the (gvSIG) plugin type

When **maven install** is executed the pom and jar type projects are placed in the local maven repository.

The gvSIG plugins, besides being placed in the local maven repo, are placed in the gvSIG installation, if:

* you have in the path of your home a file named **.gvsig-devel.properties** 
  that contains a line defining the installation of gvSIG to use:

  ```
      gvsig.product.folder.path=/home/user/mypathto/gvsig-desktop-2.2.0-2313-final-lin-x86_64/
  ```

* with the above setting, whenever **mvn install** is run to build the project, the generated 
  plugin is also installed in the gvSIG installation. Once this happens, if you run gvSIG
  you will be able to see and test the plugin.

The trick is how it is decided if the jar project is of type plugin. It is simple but not very intuitive. If a project contains the file **buildNumber.properties** together with the **pom.xml**, it is defined as gvSIG plugin. 

For example in the project **org.gvsig.desktop**
```
  org.gvsig.desktop/org.gvsig.desktop.plugin/org.gvsig.app/org.gvsig.app.mainplugin
```
the buildNumber file exists.

In fact we see that in each folder we have a buildNumber file, since all the subfolders are gvSIG plugins:
```
  org.gvsig.desktop/org.gvsig.desktop.plugin/*/*.app.mainplugin
```

The buildNumber file contains something like:
```
buildNumber=1
```
and when **maven release-deploy** is executed, maven will increment the value of buildNumber.

If what you are trying to do is to override the configuration that you have in the **.gvsig-devel.properties**, I am not sure if that can be done. even if at the begin code has been added to be able to do so, it has never been used.

The code in the pom to look for the alternative file to the one in the home is:

```xml
            <plugin>
                <!-- load ".gvsig-devel.properties" -->
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>properties-maven-plugin</artifactId>
                <configuration>
                    <files>
                        <!-- Define gvsig.product.folder.path in this property -->
                        <file>${user.home}/.gvsig-devel.properties</file>
                        <file>${env.HOME}/.gvsig-devel.properties</file>
                        <file>${project.basedir}/gvsig-devel.properties</file>
                        <file>buildNumber.properties</file>
                    </files>
                    <quiet>true</quiet>
```

It is not so clear where the **${project.basedir}/gvsig-devel.properties** is and what the loading order of these files is.


## Debugging in gvSIG throught Eclipse (linux)

It is possible to attach the debugger of eclipse to gvSIG to debug the developed plugin, which was installed in the gvSIG installation.

To do so the following steps are necessary:



* to be able to connect the debugger to check on the plugin, you will need to run gvSIG with 
  a few additional options:
  ```
      gvsig --debug --pause
  ```
  This will make sure that gvSIG will pause before starting, waiting for the debugger to attach 
  to the process. The console in which you launched it will also tell you the port at which the 
  debugger should connect. Something like:
  ```
      Listening for transport dt_socket at address: 8765
  ```
  From within Eclipse, from the **Run** menu, go into **Debug Configurations** and create a new **Remote Java Application**. The project to reference is the **org.gvsig.landregistryviewer.app.mainplugin**, the connection type **Standard**, the host is the **localhost** and the port is the one give us by running gvSIG in debug mode (in this case **8765**). The panel will look like:

![attach debugger](images/attach_debugger.png)
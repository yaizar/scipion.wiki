Scipion's next release will use plugins instead of the current packages. These plugins will be delivered as pip modules. This guide uses the package [grigoriefflab](https://github.com/I2PC/scipion/tree/master/pyworkflow/em/packages/grigoriefflab) to describe the steps to develop a pip-based plugin. It is assumed you have a working version of Scipion installed.
(ADD FOLDER STRUCTURE HERE)

# 1. Moving files & setting some terminal variables
* To make following this guide easier, export the path to the directory of Scipion as scipion_home:
```bash
$ export scipion_home="your/path/to/scipion"
```
* Copy the package folder as it is to a different directory (an empty folder outside of scipion):
```bash
$ mkdir grigoriefflab_plugin && cp $scipion_home/pyworkflow/em/packages/grigoriefflab grigoriefflab_plugin
```
* Export the new directory of the package as plugin_home:
```bash
$ export plugin_home="some/path/to/grigoriefflab_plugin/grigoriefflab"
```
* Remove the package from its original location inside scipion (or change its name):
```bash
$ rm -r $scipion_home/pyworkflow/em/packages/grigoriefflab 
```
* Move logo file (if any)
```bash
$ mv $scipion_home/pyworkflow/resources/brandeis_logo.png $plugin_home
```

# 1. Adding a plugin.py
We need to add a plugin.py file to our `$plugin_home`. This file is required to:
* Include a Plugin object stored in the variable _plugin
* Overwrite the `registerPluginBinaries` function
### 1. The Plugin() Object
### 1. registerPluginBinaries function


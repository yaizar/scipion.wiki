Scipion's next release will use plugins instead of the current packages. 
These plugins will be delivered as pip modules, and will have their own repository independent from Scipion. 
This guide uses 
[grigoriefflab](https://github.com/I2PC/scipion/tree/v1.2/pyworkflow/em/packages/grigoriefflab)
as an example to describe the steps to upload the plugin to pypi. 
It is assumed that you have a working version of Scipion installed.
You can see the finished plugin [here](https://github.com/yaizar/scipion_grigoriefflab).

Table of Contents
=================
* [0.Before you start](#0before-you-start)
    * [Folder structure](#folder-structure)
    * [Make a link to the plugin folder in pyworkflow/em/packages](#make-a-link-to-the-plugin-folder-in-pyworkflowempackages)
* [1. Adding plugin.py file](#1-adding-pluginpy-file)
     * [1.1 Default Environment Variables](#11-default-environment-variables)
     * [1.2 Installation of plugin binaries](#12-installation-of-plugin-binaries)
* [2. Pip packaging](#2-pip-packaging)
     * [2.1 Adding files](#21-adding-files)
     * [2.2 Installing via pip locally (development mode)](#22-installing-via-pip-locally-development-mode)
        * [2.2.1 Remove previous installation of the package from Scipion](#221-remove-previous-installation-of-the-package-from-scipion)
        * [2.2.2 Download json with list of plugins](#222-download-json-with-list-of-plugins)
        * [2.2.3 Installing the plugin](#223-installing-the-plugin)
        * [2.2.4 Testing](#223-testing)
        * [2.3 Create and upload distribution](#23-create-and-upload-distribution)
        * [2.4 Install from pip](#24-install-from-pip)
* [3. Wrapping up](#3-wrapping-up)


# 0.Before you start

* #### Folder structure

    Our structure starts as follows. We'll explain with detail the `plugin.py` file and the files required for pip packaging
    (those on the same level as grigoriefflab folder). The plugin's code itself are the files inside `grigoriefflab` folder
    
    <pre>
    scipion_grigoriefflab
    ├── CHANGES.txt  # pip file
    ├── grigoriefflab # plugin files inside here
    │   ├── bibtex.py
    │   ├── brandeis_logo.png
    │   ├── constants.py
    │   ├── convert.py
    │   ├── dataimport.py
    │   ├── grigoriefflab.py
    │   ├── __init__.py
    │   ├── <b>plugin.py</b>  # important pluginization file
    │   ├── protocol_unblur.py
    │   │
    │   [ . . . ]
    │   │ 
    │   ├── tests  # scipion test folder
    │   │   ├── __init__.py
    │   │   ├── test_protocols_grigoriefflab_magdist.py
    │   │   ├── test_protocols_grigoriefflab_movies.py
    │   │   ├── test_protocols_grigoriefflab.py
    │   ├── viewer.py
    │   ├── wizard.py
    ├── MANIFEST.in # pip file
    ├── README.rst # pip file
    └── setup.py # pip file
    </pre>

* #### Link plugin folder in pyworkflow/em/packages
    While developing the plugin, it is convenient to have it linked inside Scipion so that you can 
    test new features right away.

    * To make following this guide easier, open a terminal and export 
    the path to the directory of Scipion as scipion_home:
        ```bash
        export scipion_home="your/path/to/scipion/dir"
        ```
    * Export the directory of the package as plugin_home:
        ```bash
        export plugin_home="some/path/to/scipion_grigoriefflab"
        ```
    * Make a link to location of the plugin (we will remove this later):
        ```bash
        ln -s $PLUGIN_HOME/grigoriefflab $SCIPION_HOME/pyworkflow/em/packages/grigoriefflab
        ```
      Alternatively, if you're still at an early development phase, you can put your equivalent to the grigoriefflab
      folder directly into pyworkflow/em/packages.
    * We need the `requests` pip module, and it is only installed by default from the pluginization branch of Scipion,
    so it is possible that you don't have it.
        ```bash
        $SCIPION_HOME/scipion install requests --no-xmipp
        ```   
    
# 1. Adding plugin.py file

The goal of this file is to handle three main aspects: environment variables, installation and data such as the logo
 and references (if they exist). 

###  1.1 Default Environment Variables


In  **`plugin.py`**, we'll create a class that inherits from Plugin. We store the default environmnent variables 
in a dict and pass it as the `configVars` parameter in the `__init__` function. These values are the ones that Scipion
 will use by default - that is, if the
variables with the same name are not defined by the user in `~/.config/scipion/scipion.conf`.
Note how paths are built using `os.environ['EM_ROOT']`, which is where scipion installs binaries by default.
We'll also pass the rest of the plugin parameters to the parent class:

**`plugin.py`**:
``` python
from pyworkflow.plugin import Plugin
from bibtex import _bibtex  # Load bibtex dict with references

import os

MAGDIST_HOME_VAR = 'MAGDIST_HOME'
SUMMOVIE_HOME = 'SUMMOVIE_HOME'
UNBLUR_HOME = 'UNBLUR_HOME'
FREALIGN_HOME_VAR = 'FREALIGN_HOME'
CTFFIND4_HOME = 'CTFFIND4_HOME'
CTFFIND_HOME = 'CTFFIND_HOME'


class GrigoriefflabPlugin(Plugin):

    def __init__(self):
        configVars = {MAGDIST_HOME_VAR: os.path.join(os.environ['EM_ROOT'], 'mag_distortion-1.0.1'),
                      SUMMOVIE_HOME: os.path.join(os.environ['EM_ROOT'], 'summovie-1.0.2'),
                      UNBLUR_HOME: os.path.join(os.environ['EM_ROOT'], 'unblur-1.0.2'),
                      FREALIGN_HOME_VAR: os.path.join(os.environ['EM_ROOT'], 'frealign-9.07'),
                      CTFFIND4_HOME: os.path.join(os.environ['EM_ROOT'], 'ctffind4-4.1.8'),
                      CTFFIND_HOME: os.path.join(os.environ['EM_ROOT'], 'ctffind-3.6'),
                      }
        Plugin.__init__(self, 'grigoriefflab',
                              version="1.0.0a",
                              logo="brandeis_logo.png",  # this is the path relative to plugin.py
                              configVars=configVars,
                              bibtex=_bibtex)

```

### 1.2 Installation of plugin binaries
The next step is to add the code responsible of the installation of the binaries. 
The case of `grigoriefflab` is a particularly complex one, since there are many different 
binaries grouped in one plugin (it is common to find one binary per plugin). However the changes are very similar 
independently of the number of binaries contained by a single plugin.


We add a function `registerPluginBinaries` in our `GrigoriefflabPlugin` class **`plugin.py`**. 
Please note how we have added `default=True` to one of the ctffind4 options - this means that 
this binary will be installed automatically when we get this plugin (unless specified otherwise).

**`plugin.py`**:
```python

# this goes inside class GrigoriefflabPlugin(Plugin):
    def registerPluginBinaries(self, env):
        env.addPackage('ctffind', version='3.6',
                       tar='ctffind_V3.5.tgz')

        env.addPackage('ctffind4', version='4.0.15',
                       tar='ctffind_V4.0.15.tgz')

        env.addPackage('ctffind4', version='4.1.5',
                       tar='ctffind_V4.1.5.tgz')

        env.addPackage('ctffind4', version='4.1.8',
                       url="http://scipion.cnb.csic.es/downloads/scipion/software/em/ctffind_V4.1.8.tgz",
                       tar='ctffind_V4.1.8.tgz',
                       default=True  # Optional: install this binary by default
                       )

        env.addPackage('ctffind4', version='4.1.10',
                       tar='ctffind4-4.1.10.tgz')

        env.addPackage('summovie', version='1.0.2',
                       tar='summovie_1.0.2.tgz')

        env.addPackage('unblur', version='1.0.15',
                       url="http://scipion.cnb.csic.es/downloads/scipion/software/em/unblur_1.0_150529.tgz",
                       tar='unblur_1.0_150529.tgz',
                       )

        env.addPackage('unblur', version='1.0.2',
                       tar='unblur_1.0.2.tgz')

        env.addPackage('frealign', version='9.07',
                       tar='frealign_v9.07.tgz')

        env.addPackage('mag_distortion', version='1.0.1',
                       tar='mag_distortion-1.0.1.tgz')
```

The next **VERY IMPORTANT!!!** step is to instantiate our class and import it in the plugin's `__init__.py`. 
It is important to assign it to a variable called **`_plugin`** so that Scipion can find it.

**`plugin.py`**:
```python

_plugin = GrigoriefflabPlugin()

```

Now we'll have to import `_plugin` in `__init__.py` (again, **VERY IMPORTANT**). By doing this import,
we already initialize the default values of the environment variables that we stored in `configVars`.

**`__init__.py`**:
```python
"""
This sub-package contains data and protocol classes
wrapping Grigorieff Lab programs at Brandeis
"""
from plugin import _plugin  # import at the very top VERY IMPORTANT TO IMPORT THIS
from grigoriefflab import *

```
Here's the finished [plugin.py](https://github.com/yaizar/scipion_grigoriefflab/blob/master/grigoriefflab/plugin.py) file. 
You can see the possible parameters of the Plugin class [here](https://github.com/yaizar/scipion/blob/pluginization_install_config/pyworkflow/plugin.py).

# 2. Pip packaging

### 2.1 Adding files

We'll explain below the steps followed to convert the package into a pip module that we can
 upload to pypi. Many of these steps are not scipion-specific, so it is recommended to check an external source (like 
[this one](https://python-packaging.readthedocs.io/en/latest/index.html) or 
[this one](https://packaging.python.org/tutorials/distributing-packages/)) if you have doubts about pip packaging.

We add four files to the folder that contains grigoriefflab: 
`CHANGES.txt`, `setup.py`, `MANIFEST.in`, `README.rst`. 


* **`setup.py`**
    This is the most important one. It needs to call the setup function with, at least,
    the required arguments. Here we present a synthesized version, see 
    [this one](https://github.com/yaizar/scipion_grigoriefflab/blob/master/setup.py) for more
    detailed comments.
    **`setup.py`**:
    ```python
    from setuptools import setup, find_packages
    from codecs import open
    from os import path
    
    here = path.abspath(path.dirname(__file__))
    
    # Get the long description from the README file
    with open(path.join(here, 'README.rst'), encoding='utf-8') as f:
        long_description = f.read()
    
    setup(
        name='scipion_grigoriefflab',  # Required
        version='1.0.0a',  # Required
        description='A python wrapper to use Ctffind, Unblur & others in Scipion',  # Required
        long_description=long_description,  # Optional
        url='https://github.com/yaizar/scipion_grigoriefflab',  # Optional
        author='Probably Gregory',  # Optional
        author_email='some@human.com',  # Optional
        keywords='scipion cryoem imageprocessing scipion-1.2',  # Optional
        packages=find_packages(),
        package_data={  #!!!!!! Required if we have a logo!!!!!
           'grigoriefflab': ['brandeis_logo.png'],
        }
    
    )
    ```
    
* **`CHANGES.txt`**,  **`MANIFEST.in`** and `.gitignore` (All optional):

    We have added a `changes.txt` where we will add a summary of changes each time we 
    modify the plugin. The `MANIFEST.in` is needed so that our .txt file is included
    when we do the distribution. We also put our .gitignore here.
    
    **`changes.txt`**:
    ```text
    v1.0.0, 23/04/2018 -- First commit
    ```
    **`MANIFEST.in`**:
    ```text
    include *.txt
    ```
    **`.gitignore`**:
    ```text
    ### Python binaries
    *.pyc
    *.pyo
    
    # Other
    dist/
    /*.egg-info
    venv
    
    [. . . ]
    
    ```

### 2.2 Installing via pip locally (development mode)

#### 2.2.1 Remove previous installation of the package from Scipion

* Remove binaries - if it applies. If you didn't have a binary installation prior to pluginizing, 
go to next step. 
    ```bash
    rm -rf $SCIPION_HOME/software/em/ctffind*
    ```
* Remove symlink
    ```bash
    rm $SCIPION_HOME/pyworkflow/em/packages/grigoriefflab
        
    ```

#### 2.2.2 Download json with list of plugins
Scipion requests a json list of available plugins from `http://scipion.i2pc.es/getplugins` and uses metadata from pypi
 to filter which packages are available for the current Scipion version. Since we want to test our pip plugin before
 we upload it to pypi, we will read locally a file like the one provided in the website, with our plugin added.
 
* In a directory of your choice, add a `plugins.json` file with the appropriate info for your plugin - you can save
Scipion's [plugins.json](http://scipion.i2pc.es/getplugins) and add your plugin's data.

     **`plugins.json`**:
     ```json
     {
        "scipion_grigoriefflab": {
            "name":"grigoriefflab",
            "pipName": "scipion_grigoriefflab",
            "pluginSourceUrl":"/path/to/your/scipion_grigoriefflab"
        }
    }
    ```
    Note that when you add the key `pluginSourceUrl`, Scipion will use pip to install the plugin from 
    that directory. If this key is missing, Scipion will install from pypi.
 
* In the **`VARIABLES`** section of your **`~/.config/scipion/scipion.conf`**, add variable `SCIPION_PLUGIN_JSON`. If
you don't add this variable, Scipion will read the json from `http://scipion.i2pc.es/getplugins` instead of reading 
your local json copy. If you use pycharm to run Scipion, you can also add it as environment variable in your run
configuration. Remember to replace the example provided with the right path:
    <pre>
    [. . .]
    [VARIABLES]
    SCIPION_NOTES_PROGRAM =
    SCIPION_NOTES_ARGS =
    SCIPION_NOTES_FILE = notes.txt
    SCIPION_NOTIFY = False
    <b>SCIPION_PLUGIN_JSON=/home/desktop/yaiza/plugins.json</b>
    </pre>
    
#### 2.2.3 Installing the plugin

Scipion has a script to handle plugin installation / uninstallation. We have a few choices:

* Installing plugin and default binaries:
    ```bash
    $SCIPION_HOME/scipion install_plugin -p scipion_grigoriefflab
    ```
  This command does two things:
  1. Gets the package from pypi
  2. Installs the default binaries (those that had `default=True` in the `registerPluginBinaries` function).
  If no errors happen, we get an output similar to this one:
  ```
    /home/yaiza/git/scipion/software/bin/python /home/yaiza/git/scipion/scipion install_plugin -p scipion_grigoriefflab
    
    Scipion  pluginization_install_config (2018-04-11) 0ee533a
    
    python  /home/yaiza/git/scipion/install/install-plugin.py /home/yaiza/git/scipion/scipion install_plugin -p scipion_grigoriefflab
    Building scipion_grigoriefflab ...
    python /home/yaiza/git/scipion/software/lib/python2.7/site-packages/pip install /home/yaiza/git/scipion_grigoriefflab
    Processing /home/yaiza/git/scipion_grigoriefflab
    Installing collected packages: scipion-grigoriefflab
      Running setup.py install for scipion-grigoriefflab: started
        Running setup.py install for scipion-grigoriefflab: finished with status 'done'
    Successfully installed scipion-grigoriefflab-1.0a0
    You are using pip version 9.0.3, however version 10.0.1 is available.
    You should consider upgrading via the 'pip install --upgrade pip' command.
    Done (1.01 seconds)
    [. . .]
    Building ctffind4-4.1.8 ...
      Skipping command: wget -nv -c -O /home/yaiza/git/scipion/software/em/ctffind_V4.1.8.tgz.part http://scipion.cnb.csic.es/downloads/scipion/software/em/ctffind_V4.1.8.tgz
    mv -v /home/yaiza/git/scipion/software/em/ctffind_V4.1.8.tgz.part /home/yaiza/git/scipion/software/em/ctffind_V4.1.8.tgz
      All targets exist.
    cd /home/yaiza/git/scipion/software/em
    tar -xzf ctffind_V4.1.8.tgz
    cd /home/yaiza/git/scipion/software/em/
    Link 'ctffind4-4.1.8 -> ctffind_V4.1.8'
    Created link: 'ctffind4-4.1.8 -> ctffind_V4.1.8'
    Done (0.20 seconds)
    
    Process finished with exit code 0
  ```

* Uninstalling plugin and all binaries installed
    ```bash
    $SCIPION_HOME/scipion install_plugin -p scipion_grigoriefflab
    ```

* We can use the flag --noBin to both install and uninstall without binaries:
    ```bash
    $SCIPION_HOME/scipion install_plugin -p scipion_grigoriefflab --noBin
    ```
    
* Install specific plugin binaries (only works if we have done `install_plugin` first).
    ```bash
    $SCIPION_HOME/scipion install_bins scipion_grigoriefflab ctffind4 unblur-1.0.15
    ```
    
* Uninstall specific plugin binaries
    ```bash
    $SCIPION_HOME/scipion uninstall_bins scipion_grigoriefflab unblur-1.0.15
    ```

#### 2.2.4 Testing

* With your plugin and binaries installed, it is recommended to run some of your plugin's tests to check
everything is in order:
    ```bash
    scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab.TestBrandeisCtffind4
    ```
    
* The ouptut of the test tells us if test executed OK:
    ```bash
    [ RUN   OK ] TestBrandeisCtffind4.testCtffind4V22 (46.883 secs)
    
    [==========] run 2 tests (97.652 secs)
    [  PASSED  ] 2 tests
    
    ```
    
* Open the test project:
    ```bash
    scipion last
    ```
    First, inspect the protocol output to make sure there's nothing weird; then, open the
    protocol box to see if our logo and references are there. It's important to do this step because
    if we don't open the GUI we won't be able to detect logo related issues.

#### 2.2.5 Add your own DataSet
If you need an additional dataset you can do this and host it where ever you want /can.
Let's assume you need a new dataset...

* usually you work first locally until you are happy with your data set.
* Decide where to host it and upload it. For that scipion will:
 * Generate a MANIFEST file
 * rsync it to your server, you will need to provide a login info (like user@server.com, and a remote folder location.
 * type something like:
```` 
scipion testdata --upload myplugin123_testdata -l user@server.com -rf /path/at/the/server/for/your/datasets 
````
NOTE: dataset name must be unique, so better prefix it with the plugin name. -l is the login for your server and -rf is the remote folder where to rsync your files.

 * Refer to if in your tests, at you tests folder/__init__.py:
````
DataSet(name='myplugin123_testdata', 
        folder='myplugin123_testdata',
        files={
               'file1': 'file1.txt'
               ...},
        url='http://wwww.server.com/datasets')
````
NOTE: url parameter should be a valid url where your dataset is being published.
TIP: I haven't tried, but doing the upload you youself, to generate the MANIFEST and then adding your datasets + MANIFEST to github might also work if you later point to the gitraw url?? (disclaimer...I haven't tried it.)
#### 2.3 Create and upload distribution
To upload your distribution to pypi, you'll need to 
[create an account](https://packaging.python.org/tutorials/distributing-packages/#create-an-account).

* Install twine if you don't have it 
    ```bash
    pip install twine
    
    ```
    
* Create the source distribution (at least! You can also create a Built distribution. Read more in the official
[packaging guide](https://packaging.python.org/tutorials/distributing-packages/#setup-cfg))
    ```bash
    cd $PLUGIN_HOME
    python setup.py sdist
    ```
    It is convenient to check your `*egg-info/SOURCES.TXT` and see if you miss any file (pay special attention to
    non-python files that you might have forgot to include in `MANIFEST.in` or in your `setup.py`, like the logo).

* Upload the distribution **WITH EARLIEST COMPATIBLE SCIPION VERSION IN THE COMMENTS**. 
    ```bash
    cd $PLUGIN_HOME && twine upload dist/* -c "scipion-1.2"
    
    ```
    This means that this release we're uploading will be available for Scipion version 1.2 or higher. 
    The scipion version must follow the pattern used above (scipion-X.Y(.Z))
    Now our plugin is on [pypi](https://pypi.org/project/scipion-grigoriefflab/).
    
#### 2.4 Install from pip
* Uninstall plugin:
    ```bash
    $SCIPION_HOME/scipion uninstall_plugin -p grigoriefflab
    ```
* Remove `SCIPION_PLUGIN_JSON` from **`~/.config/scipion/scipion.conf`** (we exit development mode)
* Install
    ```bash
    $SCIPION_HOME/scipion install_plugin -p grigoriefflab
    ```    
* Test again
    ```bash
    scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab.TestBrandeisCtffind4
    ```
    
    If the test passed, the plugin is ready to go :)

# 3. Wrapping up
To finish, if this is the first version of your plugin you'll have to get in touch with Scipion team so that
we add it to the our list of available plugins. If this is not the first version, congrats! You're done :)
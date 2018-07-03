Scipion's next release will use plugins instead of the current packages. 
These plugins will be delivered as pip modules, and will have their own repository independent from Scipion. 
This guide uses the package 
[grigoriefflab](https://github.com/I2PC/scipion/tree/v1.2/pyworkflow/em/packages/grigoriefflab)
to describe the steps to migrate a package to a pip-based plugin. 
It is assumed that you have a working version of Scipion installed.
You can see the finished plugin [here](https://github.com/yaizar/scipion_grigoriefflab).

Table of Contents
=================

* [0. Before you start](#0-before-you-start)
* [1. Adding plugin.py file](#1-adding-pluginpy-file)
    * [1.1 Environment Variables](#11-environment-variables)
    * [1.2 Installation of plugin binaries](#12-installation-of-plugin-binaries)
     
* [2. Installing as pip module](#2-installing-as-pip-module)
    * [2.1 Adding files](#21-adding-files)
    * [2.2 Installing via pip locally (development mode)](#22-installing-via-pip-locally-development-mode)
        * [2.2.1 Remove previous installation of the package from Scipion](#221-remove-previous-installation-of-the-package-from-scipion)
        * [2.2.2 Download json with list of plugins](#222-download-json-with-list-of-plugins)
        * [2.2.3 Install plugin](#223-install-plugin)
    * [2.3 Create and upload distribution](#23-create-and-upload-distribution)
    * [2.4 Install from pip](#24-install-from-pip)
* [3. Wrapping up](#3-wrapping-up)



# 0. Before you start

* #### Communicate! :-)
    Make sure nobody is working on that package before you pluginize it (or coordinate with whoever is working on it so
    nobody has to do the work twice).
    Ask in our slack channel (scipion.slack.com) and/or open a github issue. 
    If you aren't part of our slack channel please
    ask for an invite by sending an email to scipion@cnb.csic.es .

* #### Move the package folder outside of Scipion

    * Fork Scipion repo (if you haven't already) and create your own branch starting from devel    

    * To make following this guide easier, open a terminal and export 
    the path to the directory of Scipion as scipion_home:
        ```bash
        export SCIPION_HOME="your/path/to/scipion/dir"
        ```
    * Use the pluginization script to move the package outside of scipion. You'll have to choose a non existing or
    empty directory where we will move the package. This will become the plugin repository:
        ```bash
        $SCIPION_HOME/scipion python scripts/pluginize_package.py grigoriefflab ~/scipion_grigoriefflab
        ```
        After this our `~/scipion_grigoriefflab` folder has a few new files - including the logo, which has been moved
        from its [original location](https://github.com/I2PC/scipion/blob/v1.2/pyworkflow/resources/brandeis_logo.png):
        <pre>
        scipion_grigoriefflab
        ├── <b>CHANGES.txt</b>
        ├── grigoriefflab
        │   ├── bibtex.py
        │   ├── <b>brandeis_logo.png</b>
        │   ├── constants.py
        │   ├── convert.py
        │   ├── dataimport.py
        │   ├── grigoriefflab.py
        │   ├── __init__.py
        │   ├── <b>plugin.py</b>
        │   ├── protocol_ctffind.py
        │   ├── protocol_frealign_base.py
        │   ├── protocol_import.py
        │   ├── protocol_magdist_correct_coords.py
        │   ├── protocol_magdist_correct.py
        │   ├── protocol_magdist_estimate.py
        │   ├── protocol_ml_classification.py
        │   ├── protocol_refinement.py
        │   ├── protocol_summovie.py
        │   ├── protocol_unblur.py
        │   ├── tests
        │   │   ├── __init__.py
        │   │   ├── test_protocols_grigoriefflab_magdist.py
        │   │   ├── test_protocols_grigoriefflab_movies.py
        │   │   └── test_protocols_grigoriefflab.py
        │   ├── viewer.py
        │   ├── wizard.py
        ├── <b>MANIFEST.in</b>
        ├── <b>README.rst</b>
        └── <b>setup.py</b>
        </pre>
        
    * Export the new directory of the package as plugin_home:
        ```bash
        export PLUGIN_HOME="~/scipion_grigoriefflab"
        ```
    * If you don't have them, install the package's binaries. In the case of grigoriefflab there are many binaries,
        but for the purpose of this guide we'll work with ctffind4:
        ```bash
        $SCIPION_HOME/scipion install ctffind4 --no-xmipp
        ```
    * We need the `requests` pip module, and it is only installed by default from the pluginization branch of Scipion,
    so it is possible that you don't have it.
        ```bash
        $SCIPION_HOME/scipion install requests --no-xmipp
        ```
    


# 1. Adding plugin.py file

The goal of this file is to isolate in the plugin three main aspects that are 
currently handled by Scipion: environment variables, installation and data such as the logo and references 
(if they exist). 

###  1.1 Environment Variables
These are now located in [`scipion.template` packages section](https://github.com/I2PC/scipion/blob/v1.2/config/templates/scipion.template#L19). We need to locate the ones that belong to our plugin, comment or remove them, and store them in a dictionary in `plugin.py`. 

Comment our package's variables in  
**[`scipion.template`](https://github.com/I2PC/scipion/blob/v1.2/config/templates/scipion.template)**:

```python
[PACKAGES]
EM_ROOT = software/em

BSOFT_HOME = %(EM_ROOT)s/bsoft-1.9.0
CRYOEF_HOME = %(EM_ROOT)s/cryoEF-1.1.0
CRYOEF_HOME = %(EM_ROOT)s/cryoEF-1.1.0
# CTFFIND_HOME = %(EM_ROOT)s/ctffind-3.6 ############## COMMENT THIS: now in plugin.py ########################
# CTFFIND4_HOME = %(EM_ROOT)s/ctffind4-4.1.8 ############## COMMENT THIS: now in plugin.py ########################
CCP4_HOME =  %(EM_ROOT)s/ccp4-6.5
[ . . . ]
ETHAN_HOME = %(EM_ROOT)s/ethan-1.2
# FREALIGN_HOME = %(EM_ROOT)s/frealign-9.07 ############## COMMENT THIS: now in plugin.py ########################
GAUTOMATCH_HOME = %(EM_ROOT)s/Gautomatch-0.53
[ . . . ]
LOCALREC_RELION_HOME = %(EM_ROOT)s/relion-1.4
# MAGDIST_HOME = %(EM_ROOT)s/mag_distortion-1.0.1  ############## COMMENT THIS: now in plugin.py #####################
MATLAB_BINDIR = None
MATLAB_LIBDIR = None
MOTIONCORR_HOME = %(EM_ROOT)s/motioncorr-2.1
[ . . . ]
SPIDER_HOME = %(EM_ROOT)s/spider-21.13/spider
# SUMMOVIE_HOME = %(EM_ROOT)s/summovie-1.0.2 ############## COMMENT THIS: now in plugin.py ########################
# UNBLUR_HOME = %(EM_ROOT)s/unblur-1.0.2 ############## COMMENT THIS: now in plugin.py ########################
XMIPP_HOME = %(EM_ROOT)s/xmipp
```

If you don't know which are the ones that belong to your package, you'll need to poke around to find them
(usually in `__init__.py` or in the .py file named after the package). In the case of grigoriefflab we have 
more variables than usual, but it is common to have just one `SOMEPACKAGE_HOME`. The name of these variables is stored in 
**[`grigoriefflab.py`](https://github.com/I2PC/scipion/blob/v1.2/pyworkflow/em/packages/grigoriefflab/grigoriefflab.py)**,
so it is recommended to move these to our plugin and import them here. In general, we consider it a good practice to
have the name of the environment variables in their own python variables, so we recommend to follow this approach
if your package's code is using directly the string to get env vars.

**`grigoriefflab.py`** :
```python
from plugin import * # Import everything from plugin.py - we'll need things that move there!

[. . .]
# MAGDIST_HOME_VAR = 'MAGDIST_HOME' # 'MAGDIST_HOME' is in scipion.template. Move this to plugin.py

#SUMMOVIE_HOME = 'SUMMOVIE_HOME' # 'SUMMOVIE_HOME' is in scipion.template. Move this to plugin.py

#UNBLUR_HOME = 'UNBLUR_HOME' # 'UNBLUR_HOME' is in scipion.template. Move this to plugin.py

#FREALIGN_HOME_VAR = 'FREALIGN_HOME' # 'FREALIGN_HOME' is in scipion.template. Move this to plugin.py

#CTFFIND4_HOME = 'CTFFIND4_HOME' # 'CTFFIND4_HOME' is in scipion.template. Move this to plugin.py
#CTFFIND_HOME = 'CTFFIND_HOME' # 'CTFFIND_HOME' is in scipion.template. Move this to plugin.py

CTFFIND3 = 'ctffind3.exe' # NOT a var in scipion.template. We do not need to move it.
[. . .]
```
Now we need to adapt the template provided in  **`plugin.py`**. We'll have a class that inherits from Plugin. 
We store the variables that we just removed in 
in a dict and pass it as the `configVars` parameter in the `__init__` function. Note how paths are now built using
 `os.path.join` and how we substitute `%(EM_ROOT)s` (used in `scipion.template`) with `os.environ['EM_ROOT']`. 
 We'll also pass the rest of the parameters to the parent class:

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
        Plugin.__init__(self, 'scipion_grigoriefflab', # this needs to be the pip name!!!!!
                              version="1.0.0a",
                              logo="brandeis_logo.png",
                              configVars=configVars,
                              bibtex=_bibtex)

```

### 1.2 Installation of plugin binaries
The next step is to isolate the code responsible of the installation of the binaries. 
The case of `grigoriefflab` is a particularly complex one, since there are many different 
binaries grouped in one plugin (it is common to find one binary per plugin). However the changes are very similar 
independently of the number of binaries contained by a single plugin.

We comment the code that is currently responsible of the installation in Scipion's install script 
[**`script.py`**](https://github.com/I2PC/scipion/blob/v1.2/install/script.py#L368) :

```python
#  ************************************************************************
#  *                                                                      *
#  *                       External (EM) Packages                         *
#  *                                                                      *
#  ************************************************************************

# 'commands' is a list of (command, [targets]) to run after installation.


[ . . . ]

#env.addPackage('ctffind', version='3.6',
#                tar='ctffind_V3.5.tgz')
# 
# env.addPackage('ctffind4', version='4.0.15',
#                tar='ctffind_V4.0.15.tgz')
# 
# env.addPackage('ctffind4', version='4.1.5',
#                tar='ctffind_V4.1.5.tgz')
# 
# env.addPackage('ctffind4', version='4.1.8',
#                tar='ctffind_V4.1.8.tgz')
# 
# env.addPackage('summovie', version='1.0.2',
#                tar='summovie_1.0.2.tgz')
# 
# env.addPackage('unblur', version='1.0.15',
#                tar='unblur_1.0_150529.tgz')
# 
# env.addPackage('unblur', version='1.0.2',
#                tar='unblur_1.0.2.tgz')

[ . . . ]

#env.addPackage('frealign', version='9.07',
#               tar='frealign_v9.07.tgz')
#
[ . . . ]

#env.addPackage('mag_distortion', version='1.0.1',
#               tar='mag_distortion-1.0.1.tgz')


```

And we put it in the function registerPluginBinaries in our `GrigoriefflabPlugin` class in the file **`plugin.py`**. 
Please note how we have added `default=True` to
one of the ctffind4 options - as we will see later, this means that this binary will be installed automatically when we
get this plugin unless told otherwise. We recommend you to set `default=True` to every last
version of your binaries. For the purpose of testing during development, we have set only ctffind4 as
default to make the installation quicker. 

**`plugin.py`**:
```python

# this goes inside class GrigoriefflabPlugin(Plugin):
    def registerPluginBinaries(env):
        env.addPackage('ctffind', version='3.6',
                       tar='ctffind_V3.5.tgz')
    
        env.addPackage('ctffind4', version='4.0.15',
                       tar='ctffind_V4.0.15.tgz')
    
        env.addPackage('ctffind4', version='4.1.5',
                       tar='ctffind_V4.1.5.tgz')
    
        env.addPackage('ctffind4', version='4.1.8',
                       tar='ctffind_V4.1.8.tgz',
                       default=True  # Optional: install this binary by default
                        )
    
        env.addPackage('summovie', version='1.0.2',
                       tar='summovie_1.0.2.tgz')
    
        env.addPackage('unblur', version='1.0.15',
                       tar='unblur_1.0_150529.tgz')
    
        env.addPackage('unblur', version='1.0.2',
                       tar='unblur_1.0.2.tgz')
    
        env.addPackage('frealign', version='9.07',
                       tar='frealign_v9.07.tgz')
    
        env.addPackage('mag_distortion', version='1.0.1',
                       tar='mag_distortion-1.0.1.tgz')
```

The last but **VERY IMPORTANT!!!** step is to instantiate our class and import it in the plugin's `__init__.py`. 
It is important to assign it to a variable called **`_plugin`** so that Scipion can find it.

**`plugin.py`**:
```python

_plugin = GrigoriefflabPlugin()

```

Finally, we'll have to take into account how the package uses the things that we've defined in _plugin.
In grigoriefflab, we'll have to import `_plugin` in `__init__.py` (again, **VERY IMPORTANT**) and remove `_logo` and 
`_bibtex`. By doing this import,
we already initialize the default values of the environment variables (see the `__init__` function from `Plugin`).
Please note that this step will likely be slightly different in each individual case - you'll probably have to import
 _plugin in `__init__.py` in every case, but the use of its environment variables needs to be carefully reviewed.

**`__init__.py`**:
```python
"""
This sub-package contains data and protocol classes
wrapping Grigorieff Lab programs at Brandeis
"""
from plugin import _plugin  # import at the very top VERY IMPORTANT TO IMPORT THIS
# from bibtex import _bibtex # Remove this
from grigoriefflab import *

# _logo = _plugin.logo  # Remove this
```
Here's the finished [plugin.py](https://github.com/yaizar/scipion_grigoriefflab/blob/master/grigoriefflab/plugin.py) file. 
You can see the possible parameters of the Plugin class 
[here](https://github.com/yaizar/scipion/blob/pluginization_install_config/pyworkflow/plugin.py).

At this point we can test if we didn't break anything (we probably did ;D) and our package is working in plugin mode.
For this, temporariliy remove the default variables of the plugin (those we defined in `configVars`)
from our `~/.config/scipion/scipion.conf`. Since we are testing with ctffind4, we remove CTFFIND4_HOME.


**`~/.config/scipion/scipion.conf`**:
```python
[PACKAGES]
BSOFT_HOME = %(EM_ROOT)s/bsoft-1.9.0
CCP4_HOME = software/em/ccp4-6.5
CHIMERA_HEADLESS_HOME = %(EM_ROOT)s/chimera_headless
CHIMERA_HOME = %(EM_ROOT)s/chimera-1.10.1
CRYOEF_HOME = software/em/cryoEF-1.1.0 
# CTFFIND4_HOME = %(EM_ROOT)s/ctffind4-4.1.8 # REMOVE THE VARS WE WANT TO TEST
CTFFIND_HOME = %(EM_ROOT)s/ctffind-3.6
DOGPICKER_HOME = %(EM_ROOT)s/dogpicker-0.2.1
```

Next, launch scipion and try to run one of the plugin's tests. 
Please note that for this step you need to have the protocol's binaries installed! 

* Open terminal and find tests
    ```bash
    $SCIPION_HOME/scipion test --show | grep grigorieff
    ```
* Locate your test in the ouptut:
    ```bash
     scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab_magdist
        scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab_magdist.TestMagDist
     scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab_movies
        scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab_movies.TestUnblur
        scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab_movies.TestSummovie
     scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab
        scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab.TestImportParticles
        scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab.TestFrealignRefine
        scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab.TestFrealignClassify
        scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab.TestBrandeisCtffind4
        scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab.TestBrandeisCtffind
    ```
* Paste in terminal:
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
    
    
# 2. Installing as pip module

### 2.1 Adding files

We'll explain below the steps followed to convert the package into a pip module that we can
 upload to pypi. Many of these steps are not scipion-specific, so it is recommended to check an external source (like 
[this one](https://python-packaging.readthedocs.io/en/latest/index.html) or 
[this one](https://packaging.python.org/tutorials/distributing-packages/)) if you have doubts about pip packaging.

There are four files related to pip packaging:
`CHANGES.txt`, `setup.py`, `MANIFEST.in`, `README.rst`

* **`setup.py`**
    This is the most important one. It needs to call the setup function with, at least,
    the required arguments.
    **`setup.py`**:
    ```python
    # Always prefer setuptools over distutils
    from setuptools import setup, find_packages
    # To use a consistent encoding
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
* Remove binaries
    ```bash
    rm -rf $SCIPION_HOME/software/em/ctffind*
    ```
* Remove symlink
    ```bash
    rm $SCIPION_HOME/pyworkflow/em/packages/grigoriefflab
        
    ```
* Launch scipion. Watch out for error messages that would indicate that other packages depend on our plugin. 
If this happens, we have two choices: duplicating the code that originates the dependency (for example, if it is
a script or a simple function), or specifying a pip
[install requirement](https://packaging.python.org/tutorials/distributing-packages/#install-requires) 
when we pluginize the dependent package. 
    ```bash
    $SCIPION_HOME/scipion last
        
    ```

#### 2.2.2 Download json with list of plugins
Scipion requests a json list of plugins from http://scipion.i2pc.es/getplugins and uses metadata from pypi
 to filter which packages are available for the current Scipion version. Since we want to test our pip plugin before
 we upload it to pypi, we will read locally a file like the one provided in the website, with our plugin added.
 
* In a directory of your choice, add a `plugins.json` file with the appropriate info for your plugin:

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
 
* In the **`VARIABLES`** section of your **`~/.config/scipion/scipion.conf`**, add variable `SCIPION_PLUGIN_JSON` with
the path to your `plugins.json`. If you don't add this variable, Scipion will read the json from 
`http://scipion.i2pc.es/getplugins` instead of reading your local copy. If you use pycharm to run Scipion, you can 
add it as environment variable in your run configuration instead. Remember to replace the example with the right path:
    <pre>
    [. . .]
    [VARIABLES]
    SCIPION_NOTES_PROGRAM =
    SCIPION_NOTES_ARGS =
    SCIPION_NOTES_FILE = notes.txt
    SCIPION_NOTIFY = False
    <b>SCIPION_PLUGIN_JSON=/home/desktop/yaiza/plugins.json</b>
    </pre>
    
#### 2.2.3 Install plugin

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
    $SCIPION_HOME/scipion uninstall_plugin -p scipion_grigoriefflab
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

* Test again:
    ```bash
    scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab.TestBrandeisCtffind4
    ```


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
    This means that the release we're uploading will be available for Scipion version 1.2 or higher. 
    The scipion version must follow the pattern used above (scipion-X.Y(.Z))
    Now our plugin is on [pypi](https://pypi.org/project/scipion-grigoriefflab/).
    
#### 2.4 Install from pip
* Uninstall plugin:
    ```bash
    $SCIPION_HOME/scipion uninstall_plugin -p scipion_grigoriefflab
    ```
* Remove `SCIPION_PLUGIN_JSON` from **`~/.config/scipion/scipion.conf`** (we exit development mode)
* Install
    ```bash
    $SCIPION_HOME/scipion install_plugin -p scipion_grigoriefflab
    ```    
* Test again
    ```bash
    scipion test em.packages.grigoriefflab.tests.test_protocols_grigoriefflab.TestBrandeisCtffind4
    ```
    
    If the test passed, the plugin is ready to go :)

# 3. Wrapping up
To finish, we need to create a pull request to Scipion repo with the old package removed.
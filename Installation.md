## Python
Unix users have python by default.  
Windows users have to install one of those:

* python2.7 https://www.python.org/download/releases/2.7/
* python3.6 https://www.python.org/downloads/release/python-362/ (recommended)

## SMBEdit

If you are fine with using a [command prompt](https://www.lifewire.com/how-to-open-command-prompt-2618089) installing SMBEdit requires nothing special.

### Install with zip file

Download the zip file on [release page](https://github.com/p-hofmann/SMBEdit/releases) and extract SMBEdit anywhere you want.
That's it, you can now use SMBEdit to modify your blueprint using a [command prompt](https://www.lifewire.com/how-to-open-command-prompt-2618089).  
The script has to be called with:
```
python ./smbedit.py -h
```

## SMBEdit GUI using [pip](https://pip.pypa.io/en/stable/installing/)

The graphical user interface version of SMBEdit has a few more features, but also requires more packages to install.  
The best way is to use [pip](https://pip.pypa.io/en/stable/installing/) to install SMBEdit directly from source.  
Windows users should have pip included in the python installation.

But since some libraries are installed from github, [git](https://git-scm.com/download/) may have to be installed.

#### Git for Ubuntu

```
sudo apt-get install git
```

#### Git for Windows / OSX

https://git-scm.com/download/

### Install using [pip](https://pip.pypa.io/en/stable/installing/)
There is no need to download the source code, pip will do it all for you.

Open a [command prompt](https://www.lifewire.com/how-to-open-command-prompt-2618089) and type:

```
pip install "git+https://github.com/p-hofmann/SMBEdit.git"
```

This is enough for the command prompt version.  
SMBEdit can now be called from anywhere as:

```
smbedit -h
```

### SMBEdit GUI
There is no need to download the source code, pip will do it all for you.

Using [pip](https://pip.pypa.io/en/stable/installing/) is required as is python3.6.  
Open a [command prompt](https://www.lifewire.com/how-to-open-command-prompt-2618089) and type:  

```
pip3 install numpy
pip3 install "git+https://github.com/p-hofmann/MeshReader.git"
pip3 install "git+https://github.com/p-hofmann/PyVoxelizer.git"
pip3 install pyqt5
pip3 install "git+https://github.com/p-hofmann/SMBEdit.git"
```

If the Ubuntu installation of [PyQt5](https://www.riverbankcomputing.com/software/pyqt/download5) fails, try:

```
sudo apt-get install python3-pyqt5
```

SMBEdit GUI can now be called from anywhere in a [command prompt](https://www.lifewire.com/how-to-open-command-prompt-2618089) as:

```
smbeditGUI
```

Better: Create a shortcut and use 'smbeditGUI' as location and not be bothered by a command prompt again.
If SMBEdit was installed using [pip](https://pip.pypa.io/en/stable/installing/), upgrading to a new version is simple.  
Open a [command prompt](https://www.lifewire.com/how-to-open-command-prompt-2618089) and type the following:

```
pip3.6 install -U "git+https://github.com/p-hofmann/MeshReader.git"
pip3.6 install -U "git+https://github.com/p-hofmann/PyVoxelizer.git"
pip3.6 install -U "git+https://github.com/p-hofmann/SMBEdit.git"
```

If you feel adventurous and can not wait for a new feature, you could try:

```
pip3.6 install -U "git+https://github.com/p-hofmann/MeshReader.git@develop"
pip3.6 install -U "git+https://github.com/p-hofmann/PyVoxelizer.git@develop"
pip3.6 install -U "git+https://github.com/p-hofmann/SMBEdit.git@develop"
```

If you regret that decision you can always get back to the previous version with this:

```
pip3.6 install -I "git+https://github.com/p-hofmann/MeshReader.git"
pip3.6 install -I "git+https://github.com/p-hofmann/PyVoxelizer.git"
pip3.6 install -I "git+https://github.com/p-hofmann/SMBEdit.git"
```

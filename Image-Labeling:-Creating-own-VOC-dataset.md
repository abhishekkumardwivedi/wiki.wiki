### Create annotation

[Youtube image labeling and annotation](https://www.youtube.com/watch?v=p0nR2YsCY_U) shows quick way to annotate the image. For this, let's install python based labelImg util.

```
$ sudo apt-get install pyqt5-dev-tools
$ sudo pip3 install lxml
$ git clone https://github.com/tzutalin/labelImg.git
$ cd labelImg
$ make qt5py3
$ python3 labelImg.py
// set default annotation directory and label in beginning to speedup 
```

### Other tool for image labeling
There are tools, such as [BBox ](https://github.com/puzzledqs/BBox-Label-Tool), which could also be used for image labeling.
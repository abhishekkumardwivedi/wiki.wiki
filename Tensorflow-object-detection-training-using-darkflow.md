### Tensorflow setup
Do install tensorflow as mentioned in [tensorflow install](https://www.tensorflow.org/install/install_linux).  
There are several way tensorflow environment could be used, I used _native pip_, with installed pip3, I was getting some errors later while running flow.
```
// Try with sudo if getting error station permission denied.
  
$ sudo apt-get install python-pip python-dev  # have pip  
$ pip install --upgrade pip  # better to have recent pip
$ pip install tensorflow     # Python 3.n; CPU support (no GPU support)  
$ pip install numpy          # numpy is needed for darkflow training  
$ pip install Cython         # Cython is needed for darkflow training  
```
Do check, if you want, with hello world example as shown in [tensorflow install](https://www.tensorflow.org/install/install_linux) page.  
  
### Darkflow setup  
```
$ git clone https://github.com/thtrieu/darkflow.git  # get darkflow
$ cd darkflow
$ pip install -e .                # Install it globally in dev mode
                                  # Installing other way should also be fine.
$ sudo pip install opencv-python  # Required by darkflow flow script
                                  # sudo permission might be needed.
$ flow -h                         # this should not give error if all is good.
```

### Begin with training on own datasets
```
$ cp cfg/tiny-yolo-4c.cfg cfg/tiny-yolo-lpc.cfg
$ vi cfg/tiny-yolo-lpc.cfg  
```
```
...
[region]
  ...
  classes=1
  ...
...
[convolutional]
  ...
  filters=30
  ...
...
```
  
```
$ echo "licenseplate" > ./labels.txt
$ cd bin && wget https://pjreddie.com/media/files/tiny-yolo-voc.weights && cd -  
$ mkdir -p train/Annotations && mkdir train/Images
$ flow \
  --model cfg/tiny-yolo-lpc.cfg \
  --load bin/tiny-yolo-voc.weights \
  --train \
  --annotation train/Annotations \
  --dataset train/Images
```

  

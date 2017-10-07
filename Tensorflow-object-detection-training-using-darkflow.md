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
Now everything is set to start training our model.

### Creating own dataset
We can either use ready available datasets or we can build our own dataset for our specific use case. In our use case we are building our own dataset. We will be building VOC dataset by using ImagNet utility. For this we need to have large number of images about 1000s in real scenario but here we will use about a hundred images as we are looking for specific class of object and that too very precise case this is to let us verify our 1st model after which we can expand it further. Check [this](https://github.com/tzutalin/labelImg) for creating own dataset. Basically by creating dataset we are taking all the images and showing object and its label. Link provides the GUI based tool to highlight the object and to label them in VOC format. Created VOC data set will be then transformed in tensorflow graph format which is protobuf(.pb).

### Training
Once label and annotations are created for the raw images, we will have all to train the model. Let's start training
```
$ flow --model cfg/tiny-yolo-lpc.cfg \
       --load bin/tiny-yolo-voc.weights \
       --train \
       --annotation ../rawImages/indialicenseplateAnnotation \
       --dataset ../rawImages/indialicenseplate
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
  --annotation ../rawImages/indialicenseplateAnnotation \
  --dataset ../rawImages/indialicenseplate

```

I did train with 70 images in Intel i7 system without GPU support and it took about 20 hours to complete the training and all four cores of my system were nearly 90% to 100% occupied throughout.  
  
### Do all of the above in Google Cloud  
  
Take install of google cloud and do all of the above training procedure at cloud at fraction of time taken. To create instance of google cloud refer [google cloud instructions](https://cloud.google.com/solutions/running-distributed-tensorflow-on-compute-engine).

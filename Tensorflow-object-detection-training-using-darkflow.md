### Tensorflow setup
Do install tensorflow as mentioned in [tensorflow install](https://www.tensorflow.org/install/install_linux).  
There are several way tensorflow environment could be used, I used _native pip3_  
```
$ sudo apt-get install python3-pip python3-dev  
$ pip3 install tensorflow     # Python 3.n; CPU support (no GPU support)  
$ pip3 install numpy          # numpy is needed for darkflow training  
$ pip3 install Cython         # Cython is needed for darkflow training  
```
Do check, if you want, with hello world example as shown in [tensorflow install](https://www.tensorflow.org/install/install_linux) page.  
  
### Darkflow setup  
```
$ git clone https://github.com/thtrieu/darkflow.git  # get darkflow
$ cd darkflow
$ pip3 install -e .                                  # Install it globally in dev mode
                                                     # Installing other way should also be fine.

```
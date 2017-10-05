### To train model
We have multiple options to train a model. We can use different platform such as yolo, mobilenet, caffee, etc and then translate the graph/model to tensorflow protobuf. For our use, [TensorBox](https://github.com/Russell91/TensorBox) looks appropriate for training. 

### How to read number plate  
We can use inception model along with tesseract to read the number plate.

### Training graph and saving to protobuf (.pb)

[Darkflow](https://github.com/thtrieu/darkflow) provides way to training new model with own datasets and saving created graph to protobuf file which can be then used in tensorflow based NN application.

### What is this mess?  
To understand what exactly we do while training then try to understand creating [yolo_pipeline.py](https://github.com/abhishekkumardwivedi/vehicle-detection/blob/master/yolo_pipeline.py)as starting point which will lead to many points to explore and a time saver. For understanding bit of theoretical clarity in minimum time, about what we actually do during DNN, [Deeplearning4j (D4J) for Android](https://deeplearning4j.org/android) give good insight. I really like the way D4J has explained many things such as in [neuralnet overview](https://deeplearning4j.org/neuralnet-overview)

### Approach in sequence
1. Object detection(vehicle/car) 
2. Object detection (number plate)-> using [darkflow](https://github.com/thtrieu/darkflow) to create number plate model
3. OCR (number)

### Object detection training
Using [mobilenet](https://github.com/Zehaos/MobileNet) for object detection training.

### Object detection training to find license plate
Follow [this](https://github.com/loicmarie/hands-detection) to see, how to train and use model.

### Dashboard application

[Node RESTful application](https://github.com/abhishekkumardwivedi/node-tutorial-2-restful-app) specifies the steps to build dashboard for receiving and updating camera events.
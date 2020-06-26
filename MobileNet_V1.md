Reference : https://github.com/tensorflow/models/tree/master/research/slim/nets/mobilenet

## MobileNet V1
* MobileNet : Efficient Convolutional Neural Networks for Mobile Vision Applications      

Mobilenet is a fast and light classification model that suitable for use in mobile environments. MobileNet is a CNN([Convolutional Neural Networks](https://cs231n.github.io/convolutional-networks/)) architecture designed for use in places where computer performance is limited or battery performance is important.         

![imagenet_accuracy](https://user-images.githubusercontent.com/34884287/85850407-b4fc8d80-b7e7-11ea-85a2-0d836a79fa72.png){: width="70%" height="70%"}

* * *

## Porting MobileNet V1
**1. Install tensorflow**

```
$ git clone https://github.com/tensorflow/tensorflow
```


**2. Download MobileNet_V1**
```
$ wget https://github.com/tensorflow/models/blob/master/research/slim/nets/mobilenet/mobilenet_v1.py
```


**3. Next, update more than 14 versions of NDK to build C++ Native Code.**


**4.Place the two files 'label.txt' and 'lite pre-preserved' models in "tensorflow/contrib/lite/java/demo/app/src/main/assets/" and build the APK.**   

* * *

## Tensorflow Lite
// Introduction
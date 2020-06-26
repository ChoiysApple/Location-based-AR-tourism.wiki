Reference : https://github.com/tensorflow/models/tree/master/research/slim/nets/mobilenet

## MobileNet V1
MobileNet : Efficient Convolutional Neural Networks for Mobile Vision Applications      


Mobilenet is a fast and light classification model that suitable for use in mobile environments. MobileNet is a CNN([Convolutional Neural Networks](https://cs231n.github.io/convolutional-networks/)) architecture designed for use in places where computer performance is limited or battery performance is important. MobileNet use **Depthwise Separable Convolution** to reduce computation of CNN.

Depthwise Separable Convolution is used to reduce the model size and complexity. It is particularly useful for mobile and embedded vision applications.
![1_aj1Ef3zcJy2Rlct3Z7oPHQ](https://user-images.githubusercontent.com/34884287/85852205-17a35880-b7eb-11ea-8a75-8dea1ed70490.png)

**1. Depthwise Separable Convolution**    


Depthwise separable convolution is a depthwise convolution followed by a pointwise convolution as follows:
![1_Voah8cvrs7gnTDf6acRvDw](https://user-images.githubusercontent.com/34884287/85852553-c9db2000-b7eb-11ea-9b9f-0710ef9e3bd9.png)


## Depthwise Separable Convolution Efficiency Comparison
![d10b1c2b9d68027b6df9deecb6d16cee63bb8081](https://user-images.githubusercontent.com/34884287/85851161-27ba3880-b7e9-11ea-9b3c-07ccc18ea232.jpg)
Depthwise convolution is the channel-wise DK×DK spatial convolution. Suppose in the figure above, we have 5 channels, then we will have 5 DK×DK spatial convolution.
Pointwise convolution actually is the 1×1 convolution to change the dimension.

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
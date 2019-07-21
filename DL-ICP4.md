### ``Name : Neeraj Padarthi``
### ``Class ID: 30``
### ``DL ICP: 4``

# Objective

* Adding layers and checking the accuracy
* Visualizing the graph and loss with TensorBoard
* predict the first 4 images of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not.


## Importing the necessary libraries. Here the most imp libraries are Keras, Numpy and matplotlib.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP4/Documentation/1.png)

## Reading the data
* Reading the cifar10 data.
* Splitting the data into test and train
* Converting into float type and dividing it by 255to normalize the data.
* Converting the categorical data to numerical data.
   
![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP4/Documentation/2.png)

## Running the existing model

* Initializing the deep learning sequential model.
* Adding Conv2D layer is activation: Relu 
* Adding dropout layer 0.2
* Adding Conv2D layer is activation: Relu 
* Adding MaxPooling2D layer of pool size (2,2)
* Flatting the layer
* No of neurons in the dense layer is 512, activation: Relu and dropout of 0.2
* Adding a final layer of softmax to generate the predicted outputs.
* No of epochs were given is 3, as per the system configurations constrains.
* The loss function used is categorical_crossentropy and LR is 0.01, a metric used is accuracy
* Accuracy is 54%

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP4/Documentation/3.png)
![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP4/Documentation/4.png)


## Adding layers

* Initializing the deep learning sequential model.
* Adding below layers to the existing model
* Adding Conv2D layer is activation: Relu output-shape 64 feature maps with a size of 3×3
* Adding dropout layer 0.2
* Adding Conv2D layer is activation: Relu output-shape 128 feature maps with a size of 3×3
* Adding MaxPooling2D layer of pool size (2,2)
* Flatting the layer
* No of neurons in the dense layer is 1024, activation: Relu and dropout of 0.2
* No of neurons in the dense layer is 512, activation: Relu and dropout of 0.2
* Adding a final layer of softmax to generate the predicted outputs.
* No of epochs were given is 1, as per the system configurations constrains.
* The loss function used is categorical_crossentropy and LR is 0.01, a metric used is accuracy
* Accuracy is 27%
* As of now, we can see that the accuracy is reduced and but if we increase the no of epochs on the both the cases the second case could yield more accuracy than the 1st.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP4/Documentation/5.png)
![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP4/Documentation/6.png)
![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP4/Documentation/7.png)

## Checking the model outputs

* Seeing the first 4 numerical labeled data in the test, and then do inferencing to check what the prediction of the fitted model.

* Check the same index value in the predicted values it should be highest compared to other 9 values then it is predicted correctly. The third image has 1 for the 9th class and see the values in the predicted values, it is the highest values.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP4/Documentation/8.png)

## Tensorboard plots

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP4/Documentation/graph.png)
![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP4/Documentation/7-2.png)


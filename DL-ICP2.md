### ``Name : Neeraj Padarthi``
### ``Class ID: 30``
### ``DL ICP: 2``

# Objective

* Using the history object in the source code, plot the loss and accuracy for both training data and validation data. (try to analyze if the model had the overfitting or not?)
* Plot one of the images in the test data, and then do inferencing to check what the prediction of the fitted model on that single image in the test data
* We had used 2 hidden layers and relu activation. Try to change the number of hidden layers and the activation to tanh or sigmoid and see what happens

# Importing

* Importing the necessary libraries. Here the most imp libraries are keras and matplotlib 

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP2/Documentation/1.png)

# Reading Data 

* Split the MINST data into train and test.
* Viewing of the train image 

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP2/Documentation/2.png)

# Reshaping the data

* Convert each image of shape 28*28 to 784 dimensional which we will feed it to the network as a single feature.
* We will do it for both test and train data splits.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP2/Documentation/4.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP2/Documentation/3.png)

# Pre-Processing

* Converting the data to float.
* Scaling the data to make sure that each is in the range between 0 and 1.
* Converting the train and test labels to categorical variables.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP2/Documentation/5.png)

# Modelling and adding layers to the model.

* Initializing the deep learning sequential model.
* Initial layer is activation: Relu and No of neurons are 512
* For the second activation layer is also Relu and No of neurons are 512
* Fro the 3rd layer added a new function which iterates for both Tanh and sigmoid. By seeing the accuracy for both the activation layers. We would take one of the activation layer. Here the best one is sigmoid and No of neurons is 512
* final layer is softmax layer to generate the predicted outputs and No of neurons are 10.
* Loss function used is categorical_crossentropy, metric used is accuracy, batch size is 256 and no of epochs is 20 
* Accuracy is 98.12
 
![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP2/Documentation/6.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP2/Documentation/7.png)

# Plotting the accuracy and loss 

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP2/Documentation/8.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP2/Documentation/9.png)

# Plotting the image and verification

* Plot one of the image in the test data, and then do inferencing to check what the prediction of the fitted model on that single image in the test data

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP2/Documentation/10.png)

#  Modelling deep learning model without scaling.

* Converting the train and test labels to categorical variables.
* Initializing the deep learning sequential model.
* Initial layer is activation: Relu and No of neurons are 512
* For the second activation layer is also Relu and No of neurons are 512
* Fro the 3rd layer added a new function which iterates for both Tanh and sigmoid. By seeing the accuracy for both the activation layers. We would take one of the activation layer. Here the best one is sigmoid and No of neurons is 512
* final layer is softmax layer to generate the predicted outputs and No of neurons are 10.
* Loss function used is categorical_crossentropy, metric used is accuracy, batch size is 256 and no of epochs is 20 
* Accuracy is 97

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP2/Documentation/12.png)


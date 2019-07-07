### ``Name : Neeraj Padarthi``
### ``Class ID: 30``
### ``ICP: 4``

# Objective

* Use the use case in the class:
  * Add a more dense layer to the existing code and check how the accuracy changes.
* Change the data source to Breast Cancer dataset 

# Adding Dense Layers

* Importing the necessary libraries in Python which are Pandas, Keras and Sklearn.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP1/Documentation/1.png)  

* Reading the CSV as a pandas data frame.
* Splitting the data into test and train.
* 25% of the dataset in test and remaining is training split.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP1/Documentation/2.png)

* Initializing the Sequential Model.
* Earlier we used only one hidden layer and one output layer.
* Hyperparameters used are Number of neurons: 20, Input Dim: 8, Activation: Relu and Activation for output: Sigmoid
* Accuracy with one hidden layer, we got around 67%

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP1/Documentation/3.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP1/Documentation/4.png)

* Initializing the Sequential Model.
* Later we used only 4 hidden layers and one output layer.
* Hyperparameters used are Number of neurons: 20,30,40,50 Input Dim: 8, Activation: Relu and Activation for output: Sigmoid.
* Iterated through the no of neurons list and added a new layer for each of it with Activation: Relu.
* Accuracy with one hidden layer, we got around 63%

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP1/Documentation/5.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP1/Documentation/6.png)
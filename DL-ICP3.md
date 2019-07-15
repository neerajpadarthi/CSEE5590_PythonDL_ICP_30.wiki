### ``Name : Neeraj Padarthi``
### ``Class ID: 30``
### ``DL ICP: 3``

# Objective

* In the code provided there are three mistakes which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run
* Add embedding layer to the model, did you experience any improvement?
* Apply the code on 20_newsgroup data set we worked in the previous classes


# Import

* Importing the necessary libraries. Here the most imp libraries are keras and matplotlib

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/1.png)

# Reading Data 

* Here we have read from 2 different datasets.
* One is IMDB review dataset and newsgroup20

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/2.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/11.png)

# Data Preprocessing, modeling and checking the accuracy and loss in the tensor board for Basic code without embedded layer.

* The dataset consists of huge data, For building the training data it's taking all of the time so we have reduced the dataset to 20000 records.
* Tokenizing the data and converting into the text to matrix form.
* Used the label encoder method to convert the text to digits and fit, transformed the data.
* Split data into train and test which is considering the 25% as the test data.
* Used the deep learning sequential model with 1 layer.
* 1st layer - No of neurons is 300 and activation function is relu.
* Output layer - No of neurons is 20 and activation function is softmax as the output layer
* No of the epoch is 5, Batch size is 256, callback is tensorboard and loss function used is sparse_categorical_crossentropy
* Initialized the tensor board and finding the accuracy, loss, and tensorboard graphs.
* Checking the sample in test data and then do inferencing to check what the prediction of the fitted model on that single image in the test data
* Accuracy is 87%

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/3.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/4.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/5.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/6.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/6-1.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/7.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/7-1.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/7-2.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/8.png)

 
# Data Preprocessing, modeling and checking the accuracy for code with embedded layer.

* The dataset consists of huge data, For building the training data it's taking all of the time so we have reduced the dataset to 20000 records.
* Tokenizing the data and converting into the text to matrix form.
* Used the label encoder method to convert the text to digits and fit, transformed the data.
* Split data into train and test which is considering the 25% as the test data.
* Used the deep learning sequential model with 2 layers.
* 1st layer used is Embedded layer which finds out the meaning and captures the semantic relationships within the data. It follows the default word2vec algorithm which looks at the bigrams relationship among the data 
* 2nd layer - No of neurons is 300 and activation function is relu.
* Output layer - No of neurons is 20 and activation function is softmax as the output layer
* No of the epoch is 5, Batch size is 256, callback is tensorboard and loss function used is sparse_categorical_crossentropy
* Accuracy is 62%

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/9.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/10.png)


# Data Preprocessing, modeling and checking the accuracy for code on newsgrpoup20

* The dataset consists of huge data, For building the training data it's taking all of the time so we have reduced the dataset to 20000 records.
* Tokenizing the data and converting into the text to matrix form.
* Used the label encoder method to convert the text to digits and fit, transformed the data.
* Split data into train and test which is considering the 25% as the test data.
* Used the deep learning sequential model with 1 layers.
* 1st layer - No of neurons is 300 and activation function is relu.
* Output layer - No of neurons is 20 and activation function is softmax as the output layer
* No of the epoch is 5, Batch size is 256, callback is tensorboard and loss function used is sparse_categorical_crossentropy
* Accuracy is 6.7%

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/11.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP3/Documentation/12.png)
### ``Name : Neeraj Padarthi``
### ``Class ID: 30``
### ``DL ICP: 6``

# Objective

* Add one more hidden layer to the autoencoder
* Visualize the input and reconstructed representation of the autoencoder using Matplotlib
* Visualize the input, noisy input and reconstructed representation(denoised output)of the Denosing_Autoencoder using Matplotlib
* Plot loss and accuracy using the history object


# Importing and reading Data

* Importing the necessary libraries Keras and Matplotlib significant ones.
* Loading the fashion MNIST data and split into test and train.
* Dividing the data by 255 to make it standardize and reshaping it into a single feature vector.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP6/Documentation/1.png)

# Hidden Layers

* To the existing model, we have added two hidden layers. One is added towards the encoder and one is towards the decoder layer.
* Activation is relu for the input layers and Activation is sigmoid for the output layer.
* Compiling the model with the optimizer adadelta and metric is acc

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP6/Documentation/2.png)

# Fit Model

* Fitting the model with the train splits. Here we will fit the data with both train data as x and y.
* Epochs is 10 and batch size is 256

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP6/Documentation/3.png)

# Visualize 

* Visualizing 10 input and reconstructed images from train set and the images which are reconstructed in decoded phase

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP6/Documentation/4.png)
  
# Loss and accuracy

* Plotting the accuracy and loss from the model fit.
* X-axis represents the number of epochs and y axis represents the accuracy and loss values 

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP6/Documentation/5.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP6/Documentation/6.png)

# Importing and reading Denoising Data 

* Importing the necessary libraries Keras and Matplotlib significant ones.
* Loading the fashion MNIST data and split into test and train.
* Dividing the data by 255 to make it standardize and reshaping it into a single feature vector.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP6/Documentation/2-1.png)

# Noise Factor

* Adding the noise factors to the train test splits.
* Noise factor controls the noisiness of the images.
* Making sure that the feature vector values are in between the range of 0 and 1

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP6/Documentation/2-2.png)

# Building Model

* Ran with the existing model
* Activation is relu for the input layers and Activation is sigmoid for the output layer.
* Compiling the model with the optimizer adadelta and metric is acc

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP6/Documentation/-3.png)

# Fit Model

* Fitting the model with the train splits. Here we will fit the data with train data and noisy-train data.
* Epochs is 10 and batch size is 256

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP6/Documentation/2-4.png)

# Visualize 

* Visualizing 10 input and reconstructed images from train set and the images which are reconstructed in decoded phase

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/DL%20ICP6/Documentation/4.png)
  
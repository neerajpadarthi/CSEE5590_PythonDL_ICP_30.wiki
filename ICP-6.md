### ``Name : Neeraj Padarthi``
### ``Class ID: 30``
### ``ICP: 6``

# Objective
* Apply K means clustering in this data set provided 
* Remove any null values by the mean.
* Use the elbow method to find a good number of clusters with the KMeans algorithm
* Calculate the silhouette score for the above clustering3. 
* Apply PCA on the same dataset.


* Importing the necessary libraries.
* Reading the dataset as the panda's data frame.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP6/Documentation/1.png)

* Finding out the null values present in the data frame
* We clearly see that Credit Limit and Minimum payments have the null values which are 1 and 313 respectively.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP6/Documentation/2.png)

* Using fillna() method we are replacing the null values with the mean of the column respectively.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP6/Documentation/3.png)

* Used the elbow method to identify the best idle cluster for cluster the data.
* We see that 3 is the best value which we can consider as the cluster number. Once after that line has become standard consistent. 

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP6/Documentation/4.png)

* Imported the K-Means Library
* Initializing the model
* Fitting the train data on it.
* FInding the accuracy using the silhouette_score


 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP6/Documentation/5.png)


* Preprocessed the data using the StandardScaler method.
* Fit the data and performed transformation on that.
* We have given 2 as the number of components and then converted as the dataframe.
* On this PCA data we have initialized the K-Means model and found out the accuracy.

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP6/Documentation/6.png)

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP6/Documentation/7.png)





### ``Name : Neeraj Padarthi``
### ``Class ID: 30``
### ``ICP: 5``

# Objective
* Delete all the outlier data for the garage area field (for the same data set in the use case: House Prices) and for this task, you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies.
* Create Multiple Regression for the “wine quality” dataset. In this data set, “quality” is the target label. Evaluate the model using RMSE and R2 score.

# Deleting the outlier data
* Importing the necessary libraries.
* Used box plot, IQR and Scatter plot techniques to identify the outliers in the dataset.
* Using box plot technique, We can clearly see that from greater than around 900 it shows as the outliers.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP5/Documentation/ICP5-1-1.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP5/Documentation/ICP5-1-2.png)

* Using IQR method - It is similar to the BOX plot method which is (Q3-Q1) 
* Over here we are segregating the data which is less than IQR'*'1.5 and greater than IQR'*'1.5 has the outliers.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP5/Documentation/ICP5-1-4.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP5/Documentation/ICP5-1-u.png)

* From the above plot we see that below 200 is also as the outlier so we can remove them as well.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP5/Documentation/ICP5-1-5.png)


# Multiple Linear Regression 

* Importing the necessary libraries
* Reading the CSV in DF format.
* Finding out the NULL values and deleting the NULL values from the data set.
* From the below screenshot we can clearly see that there are no null values present in the dataset 

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP5/Documentation/ICP5-2-1.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP5/Documentation/ICP5-2-2.png)

* Next finding out the correlation between the dependent and independent variables. Dependent variable over here is Quality
* Identifying the Number datatype values and finding out the correlation with the Quality variable.
* Displaying the first 3 highly correlated values with the Quality variable.
* plotting the same thing using the seaborn heat map

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP5/Documentation/ICP5-2-3.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP5/Documentation/ICP5-2-4.png)

* Now using the Multiple Linear Regression Model 
* Divided the dependent and independent variables.
* Applying the log and Split the data into Test and Train.
* Initializing the Linear Regression classifier
* Fitting the train data on it.
* Testing the trained model on the unseen observation which is the test data.
* Finding the R^2 and RMSE for the predicted data

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP5/Documentation/ICP5-2-5.png)
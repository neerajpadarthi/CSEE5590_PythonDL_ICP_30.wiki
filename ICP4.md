### ``Name : Neeraj Padarthi``
### ``Class ID: 30``
### ``ICP: 4``

# Objective
* Finding the correlation between the dependent and independent variables.
* Using the Naive Bayes, SVM, and SVM-RBF kernel ML model and finding the accuracy for each

# Finding the correlation 

* Imported the data using pandas and created a data frame.
* Selected the Sex and Survived columns from the data frame and grouped by Sex to find the mean in each category to find out the higher correlation. We can see that the Female category has a high value.
* Also used the ANOVA variance method to find whether there are significant differences between the two groups. So, we can clearly see that for these attributes it has the maximum F and small P values.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP4/Documentation/1.png)

# Implementing the Naive Bayes method

* Imported the necessary libraries which are naive_bayes, pandas, model_selection, and metrics.
* Read the data from CSV and created a DataFrame.
* Divided the dependent and independent variables.
* Split the data into Test and Train considering 20% test data and 80% train data.
* Initializing the GaussianNB classifier
* Fitting the train data on it.
* Testing the trained model on the unseen observation which is the test data.
* Finding the accuracy on the train and test data.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP4/Documentation/2.png) 

# Implementing the Linear SVM

* Imported the necessary libraries which are SVM, pandas, model_selection, and metrics.
* Read the data from CSV and created a DataFrame.
* Divided the dependent and independent variables.
* Split the data into Test and Train considering 20% test data and 80% train data.
* Initializing the LinearSVC classifier. Hyperparameters tol=1e-5
* Fitting the train data on it.
* Testing the trained model on the unseen observation which is the test data.
* Finding the accuracy on the train and test data.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP4/Documentation/3.png) 


# Implementing the Naive Bayes method

* Imported the necessary libraries which are naive_bayes, pandas, model_selection, and metrics.
* Read the data from CSV and created a DataFrame.
* Divided the dependent and independent variables.
* Split the data into Test and Train considering 20% test data and 80% train data.
* Initializing the SVC classifier. Hyperparameters kernel='rbf' 
* Fitting the train data on it.
* Testing the trained model on the unseen observation which is the test data.
* Finding the accuracy on the train and test data.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP4/Documentation/4.png) 


## Finally we can conclude that the RBF SVM model has got better accuracy compared to Linear SVM and Naive Bayers
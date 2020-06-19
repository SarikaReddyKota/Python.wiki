# **PYTHON AND DEEP LEARNING**

## **INTRODUCTION:**
Implementation of Classification Algorithms.

## **SOFTWARES REQUIRED:**
Pycharm; Github

## **IMPLEMENTATION:**

1.find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.Do you think we should keep this feature?

i)  Loading the train data file into train_df dataframe

ii) Printing both survived and sex columns from the train_df

iii)Now find the correlation between those two colunms using .corr function 

iv) As the correlation is positive, we should keep this feature

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP4/outputs/correlation.PNG)

2.Implement Naïve Bayes method using scikit-learn library
   Use train_test_split to create training and testing part
   Evaluate the model on testing part using score and classification report:

i)  Firstly import all the necessary libraries from scikit library

ii)  Loading the glass.csv file into train_df and test_df dataframes.

iii) Create X_train and Y_train datasets for the model.

iv)Split the data into test and train using train_test_spilt with the probability of test size 0.3 and with the random_state=0
   
      x_train, x_test, y_train, y_test = train_test_split(x_train, y_train, test_size = 0.3, random_state = 0)
Here, x_train and y_train are spiltted into train and test datasets with test_size =0.3, where test size is variable betweeen 0 and 1 and random_state is typically none, so assigned 0

v) Created GaussianNB() object to implement Naive Bayes algorithm.

vi)  Found predictions using X_Test data.

vii) Evaluated the model by finding the accuracy score for the test data.

viii)Got the classification report for the test and predicated data.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP4/outputs/nabasemethod.PNG)

3.Implement linear SVMmethodusing scikit library
 Use train_test_split to create training and testing part
 Evaluate the model on testing part using score and classification report

i)  Firstly import all the necessary libraries from scikit library

ii)  Loading the glass.csv file into train_df and test_df dataframes.

iii) Create X_train and Y_train datasets for the model.

iv)Split the data into test and train using train_test_spilt with the probability of test size 0.3 and with the random_state=0
   
      x_train, x_test, y_train, y_test = train_test_split(x_train, y_train, test_size = 0.3, random_state = 0)
Here, x_train and y_train are spiltted into train and test datasets with test_size =0.3, where test size is variable betweeen 0 and 1 and random_state is typically none, so assigned 0

v) Created SVC() object to implement Linear SVC algorithm.

vi)  Found predictions using X_Test data.

vii) Evaluated the model by finding the accuracy score for the test data.

viii)Got the classification report for the test and predicated data.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP4/outputs/Svm.PNG)
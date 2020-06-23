# **PYTHON AND DEEP LEARNING**

## **INTRODUCTION:**
 
Linear and Multiple Regression

## **SOFTWARE REQUIRED:**

Pycharm; Github

## **IMPLEMENTATION:**

**QUESTION 1:**

Delete all the outlierdata for the GarageArea field (for the same data set in the use case: House Prices).* for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies. 

 i) Firstly Import pandas and matplot library for plotting the scatter plot.

 ii)Read the given dataset and create a data frame

iii)Now printing the GarageArea data and the SalePrice data

iv)Now plot the scatter plot with the columns GarageArea and salePrice

 v)For deleting the outlier data, consider garage area with less than 1000 and greater than 200  and create new dataframe

vi)Plotted scatter plot with the filtered data frame after removing outlier data

vii)Here we are removing the outlier data, to remove unhelpful data and to get more precise points

Printing GarageArea Data:

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP5/output/house_1_output.PNG)

Printing salePrice Data:

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP5/output/house_1_output2.PNG)

Scatter plot of GarageArea and salePrice:

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP5/output/house_1_plot_1.PNG)

Scatter plot after filtering:

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP5/output/house_1_plot2.PNG)

**QUESTION 2:**

Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 score.
You need to delete the null values in the data set
You need to find the top 3 most correlated features to the target label(quality)

i)Import pandas, Numpy and also Train_test_spilt and Linear model from scikit library

ii)Create a dataframe called train by reading winequality.csv

iii)Get the numeric_features from the data frame

iv)Find the top three positive correlated values by taking quality column

v) To remove null values by using isnull() method
   
   Here we got all the Null values as zero.
   
vi)Now Handling the missing values using interpolate() method

vii)Create the model for linear regression

viii)Split the data as train and test data using train_test_split

ix)Trained the model with the train data

x)Calculated R2 score and RMSE score

![][(https://github.com/SarikaReddyKota/Python/blob/master/ICP5/output/Wine_2_output1.PNG)
![](https://github.com/SarikaReddyKota/Python/blob/master/ICP5/output/wine_2_output2.PNG)

As the R2 score is 0.34, we can say that the model is moderately close to the fitted line.








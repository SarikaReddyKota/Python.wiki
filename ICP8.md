# **PYTHON AND DEEP LEARNING**

## **INTRODUCTION:**

Deep learning programming on Keras.

## **SOFTWARE REQUIRED:**

Pycharm; Github

## **IMPLEMENTATION:**

## **QUESTION 1:**

**Add moreDense layersto the existing code and check howthe accuracy changes.**

i)Import the necessary libraries in Python which are NumPy, Pandas, Keras and Sklearn.

ii) Read the CSV as a pandas data frame.

iii)Split the data into test and train.

iv)Initialize the Sequential Model.

v)Hyperparameters used are Number of neurons: 20, Input Dim as 8 since there are 8 features, 1 output layer, Activation: Relu and Activation for output: Sigmoid.

vii)Added 2 Dense layers with Activation: Relu.

viii)Accuracy with 2 hidden layers, is 0.73

**INFERENCE:**

Accuracy is increased after adding dense layers.

### **OUTPUT:**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP8/Outputs/question_1_output.PNG)

## **QUESTION 2:**

**Change the data source to Breast Cancerdataset * available in the source folder and make required changes**

i)Read the Breastcancer.CSV as a pandas data frame

ii)Now Spilt the dataset into X and Y variables.

iii)In the given dataset Target Variable is the diagnosis. So the Y variable will be Diagnosis.

iv)Slice the features for x variables and y variable accordingly.

v)In the given dataset the target variable is in Categorical so using "Label encoder" we are converting into the numerical form in order to train the model. 

vi)Split the data into test and train.

vii)Initialize the Sequential Model.

viii)Used only one hidden layer and one output layer.

 ix)Hyperparameters used are Number of neurons: 30, Input Dim: 30, Activation: Relu and Activation for output: Sigmoid

x)Found out the binary_crossentropy Accuracy with one hidden layer, which is 0.90

### **OUTPUT:**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP8/Outputs/question_2_output.PNG)

## **QUESTION 3:**

**Normalize the data before feeding the data to the model and check how the normalization change your accuracy.**

i)Normalised the data before sending the trained and test data to model by creating standard scaler object and scaled the data using it.

ii)Initialised the sequential model and then calculated the accuarcy

iii)loss score is 0.13 and accuracy is 0.96

**INFERENCE:**

After scaling is done, Loss decreased and Accuracy score increased.

### **OUTPUT:**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP8/Outputs/Question_3_output.PNG)
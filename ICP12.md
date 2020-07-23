# **PYTHON AND DEEP LEARNING**

## **INTRODUCTION:**

ANNs and Recurrent Neural Network.

## **SOFTWARE REQUIRED:**

Python3;

Jupyter Notebook;

Github

## **IMPLEMENTATION:**

**QUESTION 1:**

**Save the model and use the saved model to predict on new text data**

Importing Libraries- Keras, Sklearn and numpy.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP12/Outputs/1.PNG)

Data Reading

i) Reading the CSV as a pandas data frame.

ii) Having only necessary two columns in the data frame.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP12/Outputs/2.PNG)

Data Preprocessing

i) Replacing the special characters and rt in the text data with empty space

ii)Maximum features taken is 2000.

iii)Converting the text data into lower case.

iv)Used the tokenizer API and performed fit to text and text to sequence methods on the text data.

v)No of neurons and embedded dimensions are 128 and 196

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP12/Outputs/3.PNG)

Model creation

i) Initialize the sequential layer

ii)Add the embedded layer, dropout is 0.2 and output layer is softmax.

iii)Loss used is categorical_crossentropy, the optimizer is Adam and Metrics is accuracy.

iv)Convert the categorical Y data to the numerical format and split it into test and train data.

v)Initialized the tensor board and finding the accuracy, loss, and tensor board graphs.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP12/Outputs/4.PNG)

Model execution

i)Called the model Fit on the train data to calculate accuracy and loss values.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP12/Outputs/5.PNG)

## **QUESTION 2:**

**Apply GridSearchCV on the source code provided in the class**

i) Use the grid search CV to find out the best hyperparameters to train the model.

ii)Batch sizes are taken are 32 and 64. No of epochs used is 1 and 2.

iii)Initialize the Grid Search Model with the above parameters while fitting the model on the train data.

iv)Best parameters chosen are batch_size 64, epochs 2.

v)Now found the accuracy for the tuned parameters.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP12/Outputs/6.PNG)

## **QUESTION 3:**

**Apply the code on spam dataset availablein thesourcecode**

i) Follow same steps of question 1.

ii)Used spam data set to create data frame.

iii)Remove the unnecessary columns.

iv)Remove special characters from text data.

v)Convert the text data into integer using Label Encoder.

vi)Split the data into train and test data.

vii)Initialized model and compiled.

viii)Found the accuracy and loss.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP12/Outputs/7.PNG)

## **Bonus Question:**

**Visualize Loss and Accuracy**

i)Plot loss and accuracy plots for both question 1 and 3.

ii) Get the history object by passing the train and test object to model.fit()

iii)Take accuracy and value_accuracy and plotted the graph.

iv)For loss, take loss and loss values using the history object from given code to plot object.

v)Plot graph for both loss and accuracy.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP12/Outputs/8.PNG)

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP12/Outputs/9.PNG)

1[](https://github.com/SarikaReddyKota/Python/blob/master/ICP12/Outputs/10.PNG)

## **VIDEO LINK:**

https://www.youtube.com/watch?v=MNAdDL2rlNI
# **PYTHON AND DEEP LEARNING**

## **INTRODUCTION:**

Neural Network, Backpropagation, Activation Function,Linear Regression, Cost/Loss Functions and Image Classification on the hand written digitsdata set.

## **SOFTWARE REQUIRED:**

Pycharm

Github

## **IMPLEMENTATION:**

### **QUESTION 1:**

1.using the history object in the source code, plot the loss and accuracy for both training data and validation data. 

i)Import necessary libraries keras and numpy.

ii)Read the data.

iii)Splitting the MINST dataset into both training and test data.

iv)Display the first image in training data.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/1.PNG)

v)Convert the data to float.

vi)Scale the data to make sure that each is in the range between 0 and 1.

Converting image of shape 28*28 to 784 dimensional and it is fed in to the network as a single feature.This is done both for the training and test data

vii)Convert the train and test labels to categorical variables.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/preprocessing%20and%20scale.PNG)

**Plotting the Loss:**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/loss_code.PNG)

**OUTPUT:**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/Loss.PNG)

**Plotting Accuracy:**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/accuracy_code.PNG)

**OUTPUT:**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/accuracy.PNG)

### **QUESTION 2:**

2.plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/display_test.PNG)

**OUTPUT:**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/3.PNG)

### **QUESTION 3:**

3.We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens

i) Initialize the deep learning sequential model.

ii)Initial layer is activation: Relu and No of neurons are 512

iii)2nd activation layer - Relu , No of neurons are 512

iv)3rd layer - both Tanh and sigmoid and 4th is sigmoid with No of neurons 512 gives better results

v)Final layer is softmax layer and No of neurons are 10.

vi)Loss function used is categorical_crossentropy, metric used is accuracy, batch size is 256.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/hidden_layers.PNG)

**OUTPUT:**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/3task.PNG)

### **QUESTION 4:**

4.Run the same code without scaling the images, how the accuracy changes?

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/withoutscaling_code.PNG)

**OUTPUT**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP9/outputs/after_scaling.PNG)

**## INFERENCE:**

After we run the code, without scaling the images, I infered that loss increased and accuracy has decreased.







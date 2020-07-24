# **PYTHON AND DEEP LEARNING**

## **INTRODUCTION:**

Simple and stacked encoders

## **SOFTWARE REQUIRED:**

Jupyter Notebook;

Python3

## **IMPLEMENTATION:**

### **1. Add one more hidden layer to autoencoder**

i)Create the autoencoder model.

ii)Add a hidden layer with "relu" activation and 512 neurons on the encoding side.

iii)Add this layer to the decoding side also.

iv)Then compile the model with x_test with the number of epochs set to 5 and batch size 256.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP13/Outputs/1.PNG)

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP13/Outputs/2.PNG)

### **2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib**

i)The autoencoder model that is created after adding the hidden layer is used for prediction on the test data.

ii)Then plot the reconstructed data as well as the original data.

### **Original Image**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP13/Outputs/3.PNG)

### **Reconstructed Image**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP13/Outputs/4.PNG)

## **3.Repeat the question 2 on the denoisening autoencoder**

i) Here we are introducing noise in the x_test data and fitting it to the autoencoder and creating a history object with 10 epochs and batch size 256.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP13/Outputs/5.PNG)

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP13/Outputs/6.PNG)

ii)Original Image in the x_test data

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP13/Outputs/7.PNG)

iii)Original Image with noise in the x_test data

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP13/Outputs/8.PNG)

iv)Reconstructed Image with noise in the x_test data

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP13/Outputs/9.PNG)

## **4.Plot the loss and accuracy using history object.**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP13/Outputs/10.PNG)

## **BONUS QUESTION:**

## **Visualize the compressed version of the input data in the middle layer**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP13/Outputs/11.PNG)

## **VIDEO LINK:**

https://www.youtube.com/watch?v=FWto1fX6MjI





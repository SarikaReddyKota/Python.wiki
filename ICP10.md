## **INTRODUCTION:**

Embedding layer in keras and Performing sentimental analysis on IMDB and fetch_20newsgroups datasets.

## **SOFTWARE REQUIRED:**

Python;

Jupyter notebook;

Github

## **IMPLEMENTATION:**

**1. In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run**

The three mistakes that are given in the code are:

i)Input dimensions or input_dim is not given the input dimension should be equal to the number of columns of the train dataset after performing train test split, which is 2000.

ii)The neurons in the output layer should be 3 as there are three classes [pos, neg, unsup] in the column(label) of dataset which is the target.

iii)The activation function in the output layer should be softmax as it works best for the multi class classification since there are different classifications in the target column.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP10/outputs/code1.PNG)

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP10/outputs/1.PNG)

iv)Calculate the data loss and accuracy

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP10/outputs/2.PNG)

v)Plot the loss and accuracy

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP10/outputs/3.PNG)

**2. Add embedding layer to the model, did you experience any improvement?**

i)Prepare the data for embedding layer by tokenizing it and performing the padding after the tokenization.Encode the data in the target column using label encoder and then split the data using train test split.

ii)Next step is adding the embedding layer. After embedding layer flatten is used to get a compatible dense layer as the output of an embedding layer is a two dimensional output

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP10/outputs/4.PNG)

iii)Now Plot the loss and accuracy

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP10/outputs/5.PNG)

**3. Apply the code on 20_newsgroup data set**

Here we are using 20newsgroup data and the change the output neurons to 20.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP10/outputs/6.PNG)

**Bonus Question 1:**

Plot loss and accuracy using History object

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP10/outputs/8.PNG)

**Bonus Question 2:**

Predicting the fourth sample

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP10/outputs/7.PNG)

## **VIDEO LINK:**

https://www.youtube.com/watch?v=k546ZXJhtms&t=66s


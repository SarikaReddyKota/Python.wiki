# **PYTHON AND DEEP LEARNING**

## **INTRODUCTION:**

Clustering using KMeans and Dimension reduction using PCA.

## **SOFTWARE REQUIRED:**

Pycharm; Github

## **IMPLEMENTATION:**

**QUESTION 1:**

1.Apply K means clustering in this data set provided below
 Remove any null values by the mean.
 Use the elbow method to find a good number of clusters with the KMeans algorithm

  i) Create data frame using the given data set.

 ii) To find null values in the columns use isnull() method.

iii) Now delete the null values using mean() method.

    data.loc[(data['MINIMUM_PAYMENTS'].isnull()==True),'MINIMUM_PAYMENTS']=data['MINIMUM_PAYMENTS'].mean()
    data.loc[(data['CREDIT_LIMIT'].isnull()==True),'CREDIT_LIMIT']=data['CREDIT_LIMIT'].mean()

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP6/outputs/nulls_output.PNG)

 iv) using input data and plot the graph with elbow method then find the number of clusters.

  v) Here we got 3 clusters.

 vi) Now print the WCSS output
  
![](https://github.com/SarikaReddyKota/Python/blob/master/ICP6/outputs/wcss_OUTPUT.PNG)

vii)Using the below plot, we can infer that there are 3 clusters.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP6/outputs/elbow_method_graph.PNG)

**QUESTION 2:**

Calculate the silhouette score for the above clustering

  i)create KMeans Algorithm model.

 ii)Now fit x data to into the model.

iii)Find prediction values passing x valuesand stored into Y_cluster_kmeans.

iv)Calculate score actual and predicted.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP6/outputs/Normal_score_output.PNG)

**QUESTION 3:**

Try feature scaling to see if it will improve the Silhouette score

   i)Apply scaling feature for the X data

   ii)Get x_scaler model from transform() method.

  iii)create KMeans Algorithm model.

  iv)Now fit x_scaler data to into the model.

  v)Find prediction values passing x_scaler values and stored into Y_cluster_kmeans.

 vi)Calculate score for the scaled dataset.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP6/outputs/scaling_score.PNG)

**QUESTION 4:**

Apply PCA on the same dataset.

  i) Initialized PCA object.

 ii) Get the X_pca data by fitting x into the model.

**Bonuspoints**

1.Apply kmeans algorithm on the PCA result and report your observation if the score improved or not?
a.You can try different variation like PCA+KMEANS , SCALING+PCA+KMEANS. 

**PCA+KMEANS:**

i) Applied KMeans to PCA  dataset and then calculated score.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP6/outputs/pca%2Bmeans_output.PNG)

**SCALING+PCA+KMEANS:**

i)Applied Kmeans to Scaled PCA dataset and then calculated the score.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP6/outputs/pca%2Bkmeans%2Bscaling_output.PNG)

**OUTPUT:**

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP6/outputs/output.PNG)

2.Visualize the clustering of first bonus question

 i)visualised the clustering with PCA+KMeans

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP6/outputs/bonus_without_scaled_visualization.PNG)

ii)visualised the clustering with PCA+KMeans+scaling

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP6/outputs/bonus_scaled_visualised_output.PNG)






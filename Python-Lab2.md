Done by

Naga Srividya Varanasi (Class ID-22)

Chandra Sekhar Pentakota (class ID-27)

Pujitha Koppanathi (class ID-12)

Github link:

https://github.com/srividyavn/Python-DL/tree/master/Lab/Lab2

Youtube Link:

https://youtu.be/u77GD0ugWlE

Introduction:

This report is about python programming using several concepts in python and machine learning.

Objective:

The main goal of the project is to get hands on experience on machine learning concepts like performing exploratory data analysis on the dataset like handling null values, along with the classification algorithm like Naïve Bayes, SVM and KNN, and also multiple regression techniques and finally evaluating model using RMSE and R2 score.

Question1:

Approach:

    a)Picking a dataset and performing exploratory data analysis.
    b) Applying the Naïve Bayes, SVM and  KNN classification algorithms.

Workflow: It consists of source code along with output and graph.

Source Code:

1)Reading data from text file.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/Classification1.png)

2) displaying first few rows of data

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/Classification2.png)

3)plotting the graph.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/Classification3.png)

4)Applying different classification techniques

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/Classification4.png)

5) Applying Kneighbours and guassian NB

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/Classification5.png)

6) Comparison between KNN, Naïve Bayes and SVM

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/Classification6.png)

Comparison:

As compared to KNN which is giving 50% accuracy, Naïve Bayes and SVM are better as they give better accuracy score of almost 60%.

 Question2:

Approach:

   a) Performing EDA on the dataset and applying K means on the dataset.
    b) And evaluating silhouette score.

Workflow: It consists of source code and the output.

Source Code:

1)Reading dataset and describing.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans1.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans2.png)

2)plotting heatmap to find correlation

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans3.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans4.png)

3)plotting different graphs

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans5.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans6.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans7.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans8.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans9.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans10.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans11.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans12.png)

4) Silhouette score

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans13.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans14.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeas15.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeans16.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/kmeas16.png)

Question3:

Approach:

1. Read the data from file
2. Tokenize text into words and apply lemmatization technique word.
3. Find all trigrams for words.
4. Extract top 10 of the most repeated trigrams based on count.
5. Go through text in file
6. Find all sentences with most repeated tri-grams
7. Extract those sentences and concatenate
8. Print concatenated result

Workflow: It consists of source code as well as output.

Source Code:

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/tokenize1.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/tokenize2.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/tokenize3.png)

Lemmatizing:

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/tokenize4.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/tokenize5.png)

Trigrams frequency in ascending order

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/tokenize6.png)

The concatinated result:

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/tokenize7.png)

Question4:

Approach:

1.To create multiple regression on the dataset
2. evaluate the model using RMSE and R2 

Workflow: It consists of source code as well as output screenshots.

Source Code:

A)Reading the data and finding the skewness of the data.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/regression1.png)

b)Before and after applying log on skewness

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/regression2.png)

c)Finding nulls and correlation on the dataset

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/regression3.png)

d)finding outliers

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/regression4.png)

e)evaluating using RMSE nad R2 after performing EDA

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/regression5.png)

f)Before performing EDA

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab2/Documentation/regression6.png)

Analysis:

RMSE is good after applying EDA on the dataset, and R2 is better before applying EDA.
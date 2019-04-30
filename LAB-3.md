Done by:

Team ID:7

Naga Srividya Varanasi (Class ID-22)

Chandra Sekhar Pentakota (class ID-27)

Pujitha Koppanathi (class ID-12)

GitHub Link:

https://github.com/srividyavn/Python-DL/tree/master/Lab/Lab3

Introduction:

This report is about the python and deep learning programming using several concepts like keras, linear regression, logistic regression, CNN, LSTM etc.

Objective:

The main goal of the lab work is to have hands on experience on some of the deep learning concepts:

•	To implement Linear and Logistic Regression.

•	changing Hyper-parameters to improve the efficiency and accuracy.

•	To plot the graph on the tensor board

•	Implementation of CNN and LSTM for text classification.

•	Comparing the results of LSTM and CNN.

1.Linear Regression

Approach:

a) Dataset: Boston_Housing dataset

b) model is sequential model.

c)used ‘sigmoid’ activation function

d)optimization functions used are – Adadelta, SGD

e) finally plotted graph on tensor board.

Workflow:

a) Initially loading the dataset and created the sequential model

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LinearRegcode1.png)

b)fit the model and plot the graph on tensor board.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LinearRegcode2.png)

c)changing different hyper-parameters like learning rate, optimizer, activation function and batch size.

Output:

a)Accuracy

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LinearReg_Accuracy.png)

b) Activation Function - tells whether neurons are active or not.

When activation function = tanh

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LinearReg(tanh).png)

When activation function = Sigmoid

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LinearReg(sigmoid).png)

c)Optimizers – used to update the model in response to the output of loss function.

When optimizer = SGD

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LinearReg(optimiser%3DSGD).png)

When optimizer = Adam

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LinearReg(optimiser%3DAdam).png)

d) Learning Rate -It is the parameter to decide the weight of the network. 

When learning rate=10

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LinearReg(lr%3D10).png)

When Learning Rate = 0.01

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LinearReg(lr%3D0.1).png)

e) Batch Size – it is the parameter to decide the amount of training data to be used in an iteration.

Batch size = 32


![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LinearReg(BatchSize%3D32).png)

Batch size = 1024

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LinearReg(BatchSize%3D1024).png)

2)Logistic Regression

Approach:

a) dataset = heart dataset

b) created sequential model

c) initially used sigmoid activation function

d) optimizers used are Adademax and SGD

e) finally plotted the graph on tensor board

workflow:

a)load the data and split the data into train and test, a sequential model is created.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LogisticRegression_code1.png)

b) fit the model and plot the graph.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LogisticRegression_code2.png)

Output:

a) showing all categories in the dataset.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LogisticRegression_output1.png)

b)showing tensor board link and different epochs.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LogisticRegression_output2.png)

c)showing accuracy.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LogisticRegression_Accuracy.png)

d)when Activation = sigmoid

      batch size = 32

      epochs = 20

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LogisticRegression_sigmoid.png)

e)when activation = tanh

     batch size = 32

     epochs = 10

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LogisticRegression_tanh(accuracy).png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LogisticRegression(tanh).png)

f)when activation = softplus.

    Batch size = 256

    Epochs = 50

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LogisticRegression_softplus(accuracy).png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LogisticRegression_softplus.png)

3)Image classification with CNN model.

Approach:

a) dataset = monkey species dataset

b) created sequential model and convolution layer is added.

c) model is fitted, and accuracy and loss are plotted.

Workflow:

a) load the dataset.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/ImageClassification_code1.png)

b) using image data generator, train and test generator are created. Also, a model is created to classify data

 using CNN classification.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/ImageClassification_code2.png)

c) plot the accuracy and losses.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/ImageClassification_code3.png)

Output:

a) Output showing train images and test images.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/ImageClassification_output1.png)

b) showing total params.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/ImageClassification_output2.png)

c)plotting the graph showing accuracy and losses.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/ImageClassification_graph.png)

4)Implementation of text classification on movie reviews dataset with CNN model.

Approach:

a) used movies dataset.

b) sequential model is created

c)convolution layer is added.

Workflow:

a) Dataset is loaded.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/CNN_code1.png)

b)Data is cleaned and a tokenizer is initialized.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/CNN_code2.png)

c)sequential model is created using keras CNN and added convolution layers- input layer,dropout layer, maxpool 

layer, dense layer and finally fit the model.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/CNN_code3.png)

output:

a)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/CNN_output.png)

b) Accuracy

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/CNN_graph.png)

5))Implementation of text classification on movies dataset using LSTM model.

Approach:

a) movies dataset is used.

b) sequential model is created 

c) LSTM layer is added.

Workflow:

a) movies data set is loaded and tokenized the dataset

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LSTM_code1.png)

b) Data is cleaned, and a tokenizer is initialized and also LSTM network need all inputs of the same length.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LSTM_code2.png)

c) Creating the sequential model using keras LSTM and fit the model.

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LSTM_code3.png)

Output:

a)total params

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LSTM_output.png)

b) plot and accuracy

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/LSTM_graph.png)

6)
Comparison between CNN and LSTM.

Based on the graphs, we can say that LSTM has good validation consistency, also CNN has better accuracy, but it is 

not same and is not constant. LSTM works well when the dataset is huge, by changing different parameters we can 

observe that tanh gives better accuracy results and adam optimizer gives better results. Learning rate can also be 

changed to improve efficiency and accuracy.   

Results: 

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/Comparision_1.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/Comparision_2.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/Comparision_3.png)

![](https://github.com/srividyavn/Python-DL/blob/master/Lab/Lab3/Documentation/Comparision_4.png)

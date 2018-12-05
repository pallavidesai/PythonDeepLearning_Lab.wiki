# PYTHON LAB ASSIGNMENT -4

**Submitted On 24/11/2018**

**Submitted by:**

**Pallavi Desai	      -  6**

**Harshini Medikonda   - 18**

**Mihir Manoj Pitale	- 25**

## Contents Of this wiki

1.	Introduction
2.	Objective
3.	Approaches
5.	Input/Output Screenshot
6.	Conclusion
7.	References

## Introduction

* This document here is done as part of LAB 4 Assignment.
* This document contains implementation of CNN and RNN text classification
* This document contains implementation of CNN image classification
* This document contains Comparison of results of CNN and RNN models for the text classification

## Objective

* To Implement the text classification with CNN model
* To Implement the text classification with RNN model
* To Compare the results of CNN and RNN models for the text classification
* To Implement the image classification with CNN model
* Making use of Spam dataset 
* Each model has epoch 10 
* Data set used: Spam Emails CSV and Cifar 100

## Approches

## Implement the text classification with CNN model

## Implementation

Import libraries:
Here in this code snippets i have imported all the libraries necessary for our model

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/Import.PNG) 

Dataset: We are making use of Spam.csv Dataset 
We are importing into our code as shown below

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/dataset.PNG)

Spam.csv contains spam or not class along with sample messages.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/dataset_csv.PNG)

Tokenizing Data:
Sentences which are taken from Spam.csv files are sent to the Tokenizer function as shown below   

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/dataset_token.PNG)

Adding CNN Layers:

We will add Convolution layers as shown in the below code snippet 

1. Convolutional input layer
2. Dropout layer at 20%
3. Max Pool layer
4. Convolutional input layer, 256 feature maps
5. Max Pool layer
6. Dense layer with 256 feature maps
7. Dropout layer at 20%
8. Dense layer with 1 feature maps

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/Cnnlayer.PNG)

Model fit: After adding CNN layer we will fit the model using model.fit

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/model.fit.PNG)

## Result

* Accuracy : 0.9987
* Loss : 0.0037

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/CNN_Result.PNG)

## Implement the text classification with RNN model

Import libraries:
Here in this code snippets i have imported all the libraries necessary for our model

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/RNNImport.PNG)

Dataset 

Dataset: We are making use of Spam.csv Dataset 
We are importing into our code as shown below

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/dataset.PNG)

Spam.csv contains spam or not class along with sample messages.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/dataset_csv.PNG)

Tokenizing Data:
Sentences which are taken from Spam.csv files are sent to the Tokenizer function as shown below  

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/dataset_token.PNG)

Adding RNN Layers:

* Model used : SimpleRNN
* Activation function : sigmoid
* Number of epochs : 10
* Number of neurons : 32
* optimizer : adam

Output dense layer has 1 neuron since we are predicting whether the message is is spam or not.
Hence only 1 class.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/rnn_nodel.PNG)

Model fit: After adding CNN layer we will fit the model using model.fit

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/model.fit.PNG)

## Result

* Accuracy : 0.9675
* Loss : 0.1151

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/RNN_Result.PNG)

# Comparison

## CNN

* Dataset : Spam.csv
* Epoch : 10
* Accuracy : 0.9987
* Loss : 0.0037

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/CNN_Result.PNG)

## RNN

* Dataset : Spam.csv
* Epoch : 10
* Accuracy : 0.9675
* Loss : 0.1151

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/RNN_Result.PNG)

### Our our model CNN Model proved to be more efficient 
### RNN model gave 0.9675 accuracy 
### CNN model gave 0.9987 accuracy

## Reason

* RNN is a more 'natural' approach, given that text is naturally sequential.
* For tasks where length of text is important, it makes sense to go with RNN variants. These types of tasks include question-answering, translation etc
* For tasks where feature detection in text is more important, for example, searching for angry terms, sadness, abuses, named entities etc Convnets work well
* Observing this hence for our model CNN worked the best
* Since we were using long sentences CNN worked best for us

## Implement the image classification with CNN model

Dataset: cifar100 

The cifar100 dataset contains 100 classes each containing several images. Applied the CNN model on the cifar-100 dataset to predict the test data. The images in test data belong to one of the classes in the cifar100 dataset

The output is as shown below:

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/4_output.PNG)

The code is as shown below in the screenshot:

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/4_code.PNG)

The accuracy and loss in tensor board for the new dataset are as shown:

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/4_tensorboard.PNG)


Added a dense layer with 100 nuerons for the new dataset as there are 100 classes

## Conclusion

* Our our model CNN Model proved to be more efficient 
* CNN model gave 0.9675 accuracy 
* RNN model gave 0.9987 accuracy

## References 

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab4/Documnet/references.PNG)


























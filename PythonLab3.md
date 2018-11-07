# PYTHON LAB ASSIGNMENT -2

**Submitted On 10/10/2018**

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

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Inroduction.PNG)

## Objective

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Objective.PNG)

We are given 4 problems to solve:
Problem 1:

Objective of Problem 1 is to

* Plot how many of each category is available in dataset.
* create one prediction model based on Naïve Bayes Classification and evaluate the model

Problem 2:

Objective of Problem 2 is to

* Apply SVC with kernel “poly” degree =4
* Apply SVC with “rbf” kernel
* Change gamma and C parameters in the model to see how the result may change and find which was accurate

Problem 3:

Objective of Problem 3 is to:

* Read a file as an input
* Apply lemmatization of the words in the text file
* Find the bigrams in the text
* calculate the frequeny of the bigrams in the text
* Choose five of all bigrams that have repeated most
* Find the lines of text that has the most common bigrams
* Concatenate and provide the summarization.

Problem 4:

Objective of Problem 4 is to figure out

* K nearest neighbour’s algorithm used and explained to find the necessary output when the value of k changes
* Description of accuracy provided and why the accuracy changes 
* Necessary to find right number of k value of better optimization

# Approaches

# Problem 1:

## To Plot how many of each category is available in loaddigits dataset

Step1: We will import libraries necessary like load_digits for dataset and matplotlib.pyplot for plotting

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1lib.PNG)

Step2: Target data which we got from load_digits dataset will be plotted as show below.After that plt.show() function will be called which will display chart.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1Plot.PNG)

### Output

This chart will show category is available in loaddigits dataset

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1output.PNG)

## And then to create one prediction model based on Naïve Bayes Classification and evaluate the model

We will have to divide given data set into test data and train data. Train data will be used to train our model and test data will be used for testing purpose.We will divide it using using train_test_split() function.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1init.PNG)

We will then use Naive Bayes to create a model and the will will fit the model using train data. The we compare using test data and will provide accuracy of ye model.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1acc.PNG)

# Output

This is output of accuracy of model.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1Out2.PNG)

# Problem 2:

## Apply SVC with kernel “poly” degree =4

Step1: We will import libraries and we will divide data into test data and train data which we got from loaddigit dataset.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/rbcinital.PNG)

Step2: Initialize the model degree 4 as show below.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/rbcdegree.PNG)

Step3:  Fit te model and calculate accuracy.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/accuracyRbf.PNG)

# OutPut

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/rbfOutput.PNG)

## Apply SVC with “rbf” kernel

Step1: We will import libraries and we will divide data into test data and train data which we got from loaddigit dataset.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/2inital.PNG)

Step2: Initialize the model degree 4 as show below.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/2model.PNG)

Step3:  Fit te model and calculate accuracy.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/2accu.PNG)

### OutPut

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/2output.PNG)


## What is C parameter:

C Parameter will give suggestion on how to make selection of data points it means will control the tradeoff of data given to us for training.

Larger value of C will have overfitting. Larger the C more values of data will be choosen and hence we will have overfitting.As shown in below picture.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/CValue1.PNG)

If we keep small then we will have under fitting as we will be choosing small set of data points.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Cvalue2.PNG)

## What is gamma Parameter.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Formula.PNG)

The gamma constant here tell us how much will be the influence of data point.

If its low points which are far away carry more weight and hence our analysis will be more like a straight line.

If its high then we will be concentrating only on central points and hence our algorithm become move vague.

## Accuracy of the model on both models separately.

Scenario 1:

When Gamma and C factors are high.

Gamma:2

C:3

Accuracy score came out to be around 0.933333

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/TooHigh.PNG)

Scenario 2:

When Gamma and C factors were low.

Gamma:0.1

C:0.02

Accuracy score came out to be around 0.8666

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/TooLow.PNG)

Scenario 3:

When appropriate value is given:

Gamma:0.1

C:1

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Best.PNG)

Final Conclusion :

We can conclude that 0.1 for gamma and 1 for C is best values.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Best.PNG)

# Problem 3:

Natural Language Processing

**Step 1:** Read the file 

Pasted text into the file and read the data 

**Step 2:** Apply lemmatization of words

Used nltk library to perform lemmatization. 

Tokenised the data using nltk.word_tokenize(raw) and performed lemmatization on each word.

**Step 3:** Apply bigrams on the text

Bigrams is set of 2 words that appear consequtively in a sentence. It would add more value when it is a bigram.
Extracted bigrams using nltk.bigrams(text)

**Step 4:** Calculated the bigram frequency of the words

Calculated the bigram frequency using nltk.FreqDist(bigrams)

**Step 5**: Plotted the bigrams that appeared most of the times

Printed the top 5 most frequent bigrams using freq_bi.most_common(5)
and plotted them using freq_bi.plot(5)

![Plotting most frequent bigrams](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/4_output.png)

**Step 6:** Extract the sentences that has the most common bigrams

For each line in the file, verified if the bigrams are present in the line.
If yes, printed the line.

This gives the summarization of the text in the input file. The input file name is data.txt

The code snippet is below:

![Code for NLP](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/3_code.png)

The output screenshots are provided below:

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1_output.png)

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/2_output.png)

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/3_output.png)


# Problem 4:

## k nearest neighbor algorithm Implementation 

Step 1:
Firstly, we import neighbours, datasets and metrics required and finally we import train_test_split to train and split our data

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/step1.PNG)

Step 2:
Secondly, we load the dataset and select the test size to 20%

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/step2.PNG)

Step3:
Thirdly, we use KNeighborsClassifier where we input value of neighbours = 1 and then 50

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/step3.PNG)

Step4
Then we fit the data to train via x and y
Finally, we predict the accuracy based on the metrics of the data.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/step4.PNG)

#  Output:

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/4Out.PNG)

## k nearest neighbor algorithm accuracy when we change the amount of K.

### Situation 1: When K=1

•First situation when is low as k=1, then the model will be overfit which gives us High Variance.

•K-Value will affect test data, variations in the accuracy accurs.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/4Out.PNG)

### Situation 2: When K=50

•Now, we see that 'K' which are the (nearest_neighbours) starts to increase, the model will fit better which  will give Low Variance.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/4Out.PNG)

# Conclusion

We implemented all these problems using python and machine learning concepts.We can lear from these problem set that that 0.1 for gamma and 1 for C is best values. We can also see that if 'K' starts to increase, the model will fit better which  will give Low Variance.We can come to conclusion from these problem sets solved.

# References:

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/references.PNG)



 


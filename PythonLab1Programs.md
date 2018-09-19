# PYTHON LAB ASSIGNMENT -1 

**Submitted On 09/19/2018**

**Submitted by:**

**Pallavi Desai	        6**

**Mihir Manoj Pitale	25**

## Contents Of this wiki

1.	Introduction
2.	Objective
3.	Approaches
4.	Configuration
5.	Input/Output Screenshots
6.	Workflow (Implementation)
7.      Conclusion
8.	References

## Introduction

This document is a part of Lab Assignment #1 submitted by Pallavi Desai(Class Id 6),Mihir Manoj Pitale(Class Id 25), graduate students at University of Missouri Kansas City. The lab assignment carried out under Python and Deep Learning course(CS5590) taught by Dr. Yungyug Lee along with Bharghavi, Saira and Shravanthi.

## Objective

The main aim of the lab work is to create an exposure to some basic concepts in Python language like:
* Lists
* Conditional Statements
* Loops
* File Operations
* Sets
* Object Oriented Classes
* Web Scrapping 

The assignment is divided into five tasks which focuses to make one familiar with basic python concepts listed above.

1. To search in a string and find the first non-repeated characters in that string

2. To remove everything in the File1 which is inside File2 if we have two files .

3. To find the list of students who are attending “python” classes but not “Web Application” if we are given You have a list of students who are attending class "Python" and another list of students who are attending class "Web Application".

4. To write a python program to create Hospital admission System using object oriented concepts.

5. To program a code which download a webpage contains a table using Request library, then parse the page using Beautifusoup library and save all the information of the table in a file.

## Approach

The features involved in each task are documented below.

### Task 1:

The task to write a python function which takes input string from user and prints

* first non-repeated characters in that string. 
* if there is space in the string we need to consider the whole as one string.
  So result cannot be white space.
* If there are no non-repeated characters print the same.

### Task 2:

Suppose you have two files the task is to remove everything in the File1 which is inside File2.

* Removing function should take care of case sensitivity. Removing should be case insensitive.

### Task 3:

The task to write a python function which takes input from user

* List of Python Students
* List of Web Application Students
* And prints students who are attending “python” classes but not “Web Application”.

### Task 4

The task to write a python function to create Hospital admission System.

* code should have at least five classes
* code should have _init_ constructor in all the classes.
* code should show inheritance at least once.
* code should have one super call
* Use of self is required
* Use at least one private data member in your code
* Use multiple Inheritance at least once
* Create instances of all classes and show the relationship between them

### Task 5

* download a webpage contains a table using Request library.
* parse the page using Beautifusoup library. 
* save all the information of the table in a file.

## CONFIGURATION

For executing the tasks given in the lab assignment, advanced version of Python 3.6.4 is used and the code is built in PYCHARM Software.

## INPUT/OUTPUT SCREENSHOTS

### Task1

As you can see input is "Deep learning D". Spaces are not taken into account.And hence "p" should be the output.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/NonRepeating_output%20-%20Copy.PNG)

### Task2

File 1 contents before running program

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/file1_before.PNG)

File1 contents after running program

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/file1_after.PNG)

### Task3

Input is taken by user 2 times. One for Python list and other for web application.
Output will be the difference of python and web application sets.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/setOperation_Output.PNG)

### Task4

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/classOut.png)

### Task5

Contents of TableContents.txt file after running program. It has table contents from given website.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/webScrappingFile.PNG)

## Workflow (Implementation)

### Task 1

Take input from user and put in a string. And remove all white spaces between them.
![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/NonRepeating1.PNG)

Create a dictionary put Character and its count into it.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/NonRepeating2.PNG) 

Find key whose value is one in dictionary. And that is non repeating character. If checker is 0 there is non non repeating character. 

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/NonRepeating3.PNG)

### Task 2

Open file ,read its contents and put it in string. Covert charters in string into lower to make it case insensitive.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/file_operation1.PNG)

Find common words between two sets. i.e contents of file 1 and file 2 common words.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/file_operation2.PNG)

Remove all common words from file 1 set and write it back to file.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/file_operation3.PNG)


### Task 3

Get list of python students and web application students from  user.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/setOperation_Output1.PNG)


Use .difference set operation to find only python students. Operation only returns elements which are in set1 and not in set2.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/setOperation_Output1.PNG) 

### Task 4

Hierarchy- person- employee, doctor, patient, medical intern student, student
Firstly, we created a class called patient defined by in-it constructors using name, number, age and day.
Then we called in get function to print name, age, number of the patient.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/class1.png)
 
Now, we have added a private member in class patient whose output is hidden.
 
![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/class2.png)

Similarly, we create a Doctor class as to know by which doctor name and department the patient is to be treated with.
We set the get functions to return the value to the class.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/class3.png)
 
Now, a class person is created which has a first name and last name common for all the classes.
We have also inherited class Employee with class person, so that it contains the properties of class Person. Inheritance of all other classes under class Person can also be done in the similar way as all other classes comes under category of Person, but since the task requires us to show one inheritance at first, we thereby show one inheritance.
Also, we have used the super call method to call parameters of person class.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/class4.png)
 
Now, we create an additional class student, thereby using multiple inheritance to create new class by merging Student class and Employee class.
Finally, we create objects to represent the classes and their parameters accordingly.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/class5.png)
  
Above, we call in the get functions by using object defined to get the data printed in the output.

https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/class6.png

### Task 5

Importing Beautifusoup libraries and downloading a webpage with url "https://www.fantasypros.com/nfl/reports/leaders/qb.php?year=2015".

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/webScrapping1.PNG)

Obtaining table contents using Request library then parse the page using Beautifusoup library and put it in file.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab1/documents/webScrapping2.PNG)


## Conclusion

We used concepts of python like Lists, Conditional Statements, Loops, File Operations, Sets, Object Oriented Classes ,Web Scrapping and wrote programs using these. Wrote above mentioned programs using these concepts.

## REFERENCES

https://stackoverflow.com/questions/8270092/remove-all-whitespace-in-a-string-in-python

https://stackoverflow.com/questions/6797984/how-to-convert-string-to-lowercase-in-python

https://stackoverflow.com/questions/4071396/split-by-comma-and-strip-whitespace-in-python
 






 










 


 







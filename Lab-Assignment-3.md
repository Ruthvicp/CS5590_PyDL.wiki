### Submitted By 
* Ruthvic Punyamurtula (Problems - 3,5)
* Sai Charan Kothapalli (problems - 1,2,4)

### Resources
* [youtube demo - 1,2,4](https://www.youtube.com/watch?v=Hwusq0wBG7A&feature=youtu.be)
* [youtube demo - 3,5](https://youtu.be/26qCL5X1cro)
* [Source Code](https://github.com/Ruthvicp/CS5590_PyDL/tree/master/Module2/Lab_Assignment/Lab3)

### Introduction
This is lab assignment 3 of CS5590 - python/Deep Learning class. This lab specifically consists of several deep learning tasks based on regression, CNN and LSTM.

### Objective

 In this assignment, we used Kaggle datasets & implemented 

* Linear Regression
* Logistics Regression
* Image Classification with CNN
* Text Classification with CNN
* Text classification with LSTM
* Compare Text Classification with CNN & LSTM

### Approaches/Methods

## 1.Linear Regression
![](https://github.com/Ruthvicp/CS5590_PyDL/blob/master/Module2/Lab_Assignment/Lab3/Documentation/Charan_Lab3_screenshots/Screen%20Shot%202019-05-05%20at%209.36.32%20PM.png)

![](https://github.com/Ruthvicp/CS5590_PyDL/blob/master/Module2/Lab_Assignment/Lab3/Documentation/Charan_Lab3_screenshots/Screen%20Shot%202019-05-05%20at%209.36.44%20PM.png)

### Tensorboard
![](https://github.com/Ruthvicp/CS5590_PyDL/blob/master/Module2/Lab_Assignment/Lab3/Documentation/Charan_Lab3_screenshots/Screen%20Shot%202019-05-05%20at%209.32.20%20PM.png)

## 2. Logistic Regression
![](https://github.com/Ruthvicp/CS5590_PyDL/blob/master/Module2/Lab_Assignment/Lab3/Documentation/Charan_Lab3_screenshots/Screen%20Shot%202019-05-05%20at%209.36.54%20PM.png)

![](https://github.com/Ruthvicp/CS5590_PyDL/blob/master/Module2/Lab_Assignment/Lab3/Documentation/Charan_Lab3_screenshots/Screen%20Shot%202019-05-05%20at%209.36.54%20PM.png)

### Tensorboard
![](https://github.com/Ruthvicp/CS5590_PyDL/blob/master/Module2/Lab_Assignment/Lab3/Documentation/Charan_Lab3_screenshots/Screen%20Shot%202019-05-05%20at%209.32.20%20PM.png)

## 3. Image Classification with CNN

The dataset used is - https://www.kaggle.com/slothkong/10-monkey-species
The initial data had 10 classes/species of monkeys. Due to laptop performance issues, we have reduced the dataset to 3 species of monkeys and loaded the data into /content of google colab - with runtime as GPU.

The code snippet describing the data size is given below

![](https://github.com/Ruthvicp/CS5590_PyDL/raw/master/Module2/Lab_Assignment/Lab3/Documentation/3_code.JPG)

The model used for classification is
![](https://github.com/Ruthvicp/CS5590_PyDL/raw/master/Module2/Lab_Assignment/Lab3/Documentation/3_model.JPG)

Because we had small data & training on 20 epochs the accuracy obtained is low (about 35%)
![](https://github.com/Ruthvicp/CS5590_PyDL/raw/master/Module2/Lab_Assignment/Lab3/Documentation/3_train.JPG)

The plots showing accuracy & loss for train & validation data is shown below
![](https://github.com/Ruthvicp/CS5590_PyDL/raw/master/Module2/Lab_Assignment/Lab3/Documentation/3_plots.JPG)

## 4. Text Classification with CNN
![](https://github.com/Ruthvicp/CS5590_PyDL/blob/master/Module2/Lab_Assignment/Lab3/Documentation/Charan_Lab3_screenshots/CNNutput.png)

![](https://github.com/Ruthvicp/CS5590_PyDL/blob/master/Module2/Lab_Assignment/Lab3/Documentation/Charan_Lab3_screenshots/2CNN.png)

### Tensorboard
![](https://github.com/Ruthvicp/CS5590_PyDL/blob/master/Module2/Lab_Assignment/Lab3/Documentation/Charan_Lab3_screenshots/Screen%20Shot%202019-05-05%20at%209.37.24%20PM.png)

5. Text Classification with LSTM

The dataset used is - https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data
As it is a text data, we used the original dataset and uploaded the content to google colab with runtime as GPU.

The code snippet describing the data is given below

![](https://github.com/Ruthvicp/CS5590_PyDL/raw/master/Module2/Lab_Assignment/Lab3/Documentation/5_data.JPG)

The LSTM model used for Text classification is
![](https://github.com/Ruthvicp/CS5590_PyDL/raw/master/Module2/Lab_Assignment/Lab3/Documentation/5_model.JPG)

We trained the model for 5 epochs, with a batch size of 256 for faster training and got an accuracy of 66%
![](https://github.com/Ruthvicp/CS5590_PyDL/raw/master/Module2/Lab_Assignment/Lab3/Documentation/5_train.JPG)

The plots showing accuracy for train & validation data is shown below
![](https://github.com/Ruthvicp/CS5590_PyDL/raw/master/Module2/Lab_Assignment/Lab3/Documentation/5_plots.JPG)

## 6. Comparisons on CNN and LSTM models
We can clearly see that by comparing the accuracy and the tensorboard results
CNN text classification has obtained an accuracy of 71.47%
CNN image classification has obtained an accuracy of 31.34%
LSTM has obtained a validation accuracy of 61.29%

CNN text classification though is run on 5, 10, 15 epochs has produced different learning rates with a better accuracy for each epoch with an improving accuracy each time it is feed more data.
LSTM is a slow learner for which it gives varying accuracies for each time the text is given as input, where it learns for each continuous text data feed.

We can conclude by these accuracies that CNN outperforms LSTM for text classification.

 

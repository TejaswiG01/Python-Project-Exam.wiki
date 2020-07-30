## Python and Deep Learning Project Exam2 Wiki
### Submission By: 
#### Team 4:
* Pooja Reddy Gopu – 16
* Tejaswi Guturu – 18
* Mounika Rachamadugu – 37
* Pujitha Sakhavarapu - 40

### Objective:
The objective of this project is to gain basic understanding of Deep Learning concepts such as CNN, RNN, LSTM, Autoencoders and apply this knowledge so as to get optimal solution for each program that requires to do the below 5 Tasks:

* Implementing text classification on the review’s sentiment dataset using CNN model.
Including Embedding layer in the design of the models and report if that leads to a better performance
Plotting  loss of the model and report if any overfitting problem. 
What techniques can be applied to fix overfitting model.

* Implementing text classification on the 20news_group dataset using LSTM model.
	    a. Including Embedding layer in the design of your models and report if that leads to  
 	        Better performance.
              b. Plotting loss of the model and report if you see any overfitting problem

* Implementing Image Classification with CNN. Report this with and without scaling. Saving the model and predicting test data. Report the prediction and check if it a correct prediction or not.

* Training a text generation language model which can be used to generate News Headlines when a sample headline or word is passed.
Finding the accuracy and loss in two models and then plotting a graph and make comparisons. and find out which has better accuracy.

* Apply  Autoencoder  on  theCifar_10dataset and  then  pass  the  result  of  Autoencoder  to CNN or LSTM or three layers model to classify data
a.Repeat the same thing with PCA (apply PCA on the dataset and then pass the result to CNN or LSTM or three layers model)
b.Compare the result of both approach.

### Workflow: 
The workflow is common across all the tasks:
* Importing the required Libraries
* Reading the Dataset
* Data Pre-processing
* Model Creation
* Model Execution 
* Model Evaluation

### Datasets
1. https://umkc.app.box.com/s/nfaji3a8c86yfy5f4f9pzidmurvj82dz
2. https://umkc.app.box.com/s/qhtpjz7hdb8vdzmwscp7alvs6ilt0zf2
3. https://www.kaggle.com/slothkong/10-monkey-species
4. https://umkc.app.box.com/s/v9d6l40pmqsu4x4h6edhvgxx8yn8h47d
5. Cifar_10dataset


### Task1:

Implement text classification on the review’s sentiment datasetusing CNN model.

a. Include Embedding layer in the design of your models and report if that leads to a better performance

b. Plot loss of the model and report if you see any overfitting problem

c. What techniques you can apply to fix overfitting model

#### Implementation with Code & Output:

Importing  all the required libraries.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task1_Screenshots/1a.PNG]]
	
Reading training and testing data.
Displaying  the content in train and test data.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task1_Screenshots/1b.PNG]]
	
Dropping multiple columns in pandas dataframe.
Specifying maximum number of features to be considered.
Applying tokenizer for train data, to obtain top maximum number of features and filters remaining.
Repeating the for test data.
Applying label encoder.
Fitting the model.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task1_Screenshots/1c.PNG]]

Splitting  the data into train and test data and displaying the content.
Importing  embedding from keras layers.
Adding embedding hidden layer.
Fitting the data and compiling the model.
Calculating  accuracy and print accuracy value.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task1_Screenshots/1d.PNG]]

Plotting loss and accuracy.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task1_Screenshots/1e.PNG]]

Adding hidden embedding layers reduces this overfitting problem.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task1_Screenshots/1f.PNG]]

#### Conclusion:
Loss has increased and hence it is an overfitting model.


### Task2:

Implement text classification on the 20news_group dataset using LSTM model.

a. Include Embedding layer in the design of your models and report if that leads to a better performance

b. Plot loss of the model and report if you see any overfitting problem

#### Implementation with Code & Output:
Importing the required libraries
Preparing training and testing data from the given dataset.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task2_Screenshots/1.PNG]]
	
Applying tokenization and printing unique tokens.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task2_Screenshots/2.PNG]]	

Applying to_categorial encoding to convert categorial data to numerical data.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task2_Screenshots/3.PNG]]

Splitting to train and test data.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task2_Screenshots/4.PNG]]

Creating sequential model and adding embedding layer to it.
Compiling the model and display the summary.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task2_Screenshots/5.PNG]]

Displaying the size of splitted train and test data.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task2_Screenshots/6.PNG]]

Creating a history object by model fitting.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task2_Screenshots/7.PNG]]
	
Plotting the accuracy and loss.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task2_Screenshots/8.PNG]]

#### Conclusion:
Performance increased after adding embedding layer.


### Task3:

Implement image classification with CNN model, using one of the below datasets:

https://www.kaggle.com/slothkong/10-monkey-species

https://www.kaggle.com/prasunroy/natural-images

a. Report your classification result with and without doing scaling

b.Save the model and then predict on one of the test data. Report the prediction and check if it has been predicted correctly or not


#### Implementation with Code & Output:
Installing scikit-image and opencv-python libraries.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/1.PNG]]
            
Importing all other required libraries.
Read training and the testing data.
From labels.txt, add the label names to the column.
Printing the content in 'common name' column to check.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/2.PNG]] 
[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/3.PNG]]           

Now Print the images with the different labels.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/4.PNG]]  
[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/5.PNG]]
        
Importing tqdm and then append all the folder names to read the image data and store in array.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/6.PNG]]          

Using hot encoder, convert categorical columns to numerical columns.
Creating the sequential model.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/7.PNG]]          

Compiling the model and get the summary.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/8.PNG]]

Applying the history object and predicting the accuracy and loss.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/9.PNG]]

Plotting the loss and accuracy.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/10.PNG]]  
         
Fitting  it to the standard scaler and  initializing the model.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/11.PNG]]	

Applying the history object and Predicting the loss and accuracy.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/12.PNG]]

Plotting the loss and accuracy.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/13.PNG]]

Saving the model and displaying the actual and predicted values for images.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task3_Screenshots/14.PNG]]	


#### Conclusion:
Accuracy has been changed before scaling and after scaling. The predicted value is different from the actual value.


### Task4:

The  purpose  of  this  question  is  to  learn  about  text  generation.  Use New  York  Times Comments and Headlinesto train a text generation language model which can be used to generate News Headlines

a.Pass a sample headline or word to the model and predict the generated headline

#### Implementation with Code & Output:

In this program, first we import the required libraries and load the dataset of news headlines.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task4_Screenshots/4a.PNG]]
[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task4_Screenshots/4b.PNG]]

Next, we move on to Dataset preparation where we perform text cleaning of the data which includes removal of punctuations and lower casing all the words.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task4_Screenshots/4c.PNG]]

Then, we apply N-gram Tokenization where we convert data to sequence of tokens.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task4_Screenshots/4d.PNG]]

Next, we use pad_sequence function to pad the sequences of the obtained tokenized data. To input this data into a learning model, we need to create predictors and label. We create N-grams sequence as predictors and the next word of the N-gram as label.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task4_Screenshots/4e.PNG]]


We now create a LSTM model for our program where we add three layers: input (Takes the sequence of words as input), lstm layer with 100 neurons and dropout 10% and output layer that uses softmax activation function. We compile the model and fit it with 100 epochs.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task4_Screenshots/4f.PNG]]


Next we write the function to predict the next word based on the input words. When we give the input, it first tokenizes it and pads the sequence and then passes it into the trained model to get the predicted word.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task4_Screenshots/4g.PNG]]

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task4_Screenshots/4h.PNG]]


#### Conclusion:
The model has produced a fine output for given seed text US, India and Coronavirus.

### Task5:

Apply  Autoencoder  on  theCifar_10dataset and  then  pass  the  result  of  Autoencoder  to CNN or LSTM or three layers model to classify data

a.Repeat the same thing with PCA (apply PCA on the dataset and then pass the result to CNN or LSTM or three layers model)

b.Compare the result of both approach

#### Implementation with Code & Output:
First import all the necessary libraries.
Normalize train and test data and then reshape.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/1.jpeg]]

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/2.jpeg]]

![](https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/1.jpeg)

Add the encoding layer with padding same.
Also add the decoding layer with activation sigmoid.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/3.jpeg]]
             	
Now compile the autoencoder and print the summary.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/4.jpeg]]

 
Plot the history object and then predict the loss and accuracy.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/5.jpeg]] 

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/7.jpeg]] 

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/8.jpeg]]

Creating the Sequential model and finding the accuracy

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/8.jpeg]]

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/9.jpeg]]

a) Repeat the same thing with PCA (apply PCA on the dataset and then pass the result to CNN or LSTM or three layers model)

Import the necessary libraries.
Read the train and the test data.
Reshape the train and the test data into two dimensional to fit into PCA.
Now import PCA and then fit x_train_flat and x_test_flat into PCA
Initialize the sequential model with the convolutional layers.
Compile the model
Plot the history object and then predict the loss and accuracy.

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/10.jpeg]]

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/11.jpeg]]

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/12.jpeg]]

[[https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Task5_Screenshots/13.jpeg]]


#### Conclusion:
The accuracy is high in  PCA+CNLN than AutoEncoding+CNN

### Overall Conclusion:
We have successfully applied the concepts and obtained the required accurate outputs to all the programs. This project Exam has enabled us to gain deeper understanding on the working of Deep Learning methods in practice.


#### [Click here for Source Code](https://github.com/TejaswiG01/Python-Project-Exam/tree/master/Exam%202/SourceCode)
#### [Click here for Report](https://github.com/TejaswiG01/Python-Project-Exam/blob/master/Exam%202/Documentation/Project-Exam2%20Report.docx)
#### [Click here for Video ](https://github.com/TejaswiG01/Python-Project-Exam/tree/master/Exam%202/Video)
# Lab Assignment-3

###Name: Sandeep Pabolu

###Class Id : 35

##Objective:
•	Prediction using LDA
•	Applying rbf kernel on SVM
•	Applying lemmatization and bigram
•	K nearest neighbors

##Features:
1.	The images have the graphical representation of the outputs 
2.	The values are compared and plotted on the graphs so that it makes best for the comparisons of the various results between the two types of the processes/ ways.

##Configuration:
Pycharm
Python: 3.7

##Outputs:
1)	Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination with Linear Discriminant Analysis*.
Code for the problem is:

![](https://github.com/pabolusandeep1/python/blob/master/lab3/documentation/1code.JPG)


The probable output for this code is:

![](https://github.com/pabolusandeep1/python/blob/master/lab3/documentation/1.1.JPG)

 
a.	Difference between logistic regression and Linear Discriminant Analysis.


![](https://github.com/pabolusandeep1/python/blob/master/lab3/documentation/diff.JPG)


2)	Implement Support Vector Machine classification, 
	* Choose one of the dataset using the datasets features in the scikit-learn
	Load the dataset
 
![](https://github.com/pabolusandeep1/python/blob/master/lab3/documentation/2.01.JPG)

	* According to your dataset, split the data to 20% testing data, 80% training data(you can also use any other number)
![](https://github.com/pabolusandeep1/python/blob/master/lab3/documentation/2.02.JPG)
 
	* Apply SVC with Linear kernel
![](https://github.com/pabolusandeep1/python/blob/master/lab3/documentation/2.03.JPG)
 
	* Apply SVC with RBF kernel

![](https://github.com/pabolusandeep1/python/blob/master/lab3/documentation/2.04.JPG)
 
	* Report the accuracy of the model on both models separately and report their differences if there is 
![](https://github.com/pabolusandeep1/python/blob/master/lab3/documentation/2.05.JPG) 

	* Report your view how can you increase the accuracy and which kernel is the best for your dataset and why

Basically I have applied both the methods but the result  for the linear is more promising when compared to that of the  rbf so I have selected linear for my data set.

3)	Write a program  
Take an Input file. Use the simple approach below to summarize a text file:
Input file is regarding the current president Mr.Trump . The input file data was collected from the Wikipedia.
* Read the file

with open('input.txt' , 'r') as f:

    lines = f.readlines()

print("lines",lines)

* Using Lemmatization, apply lemmatization on the words

lemmatizer = WordNetLemmatizer()

fr_lemma = []

for word in fr_word:

    fr_lema = lemmatizer.lemmatize(word.lower())

    fr_lemma.append(fr_lema)

* Apply the bigram on the text
n = 2

gram=[]

bigrams = ngrams(fr_lemma, n)

for grams in bigrams:

    gram.append(grams)

print(gram)

* Calculate the word frequency (bi-gram frequency) of the words (bi-grams)
fdist1 = nltk.FreqDist(gram)

top_fiv = fdist1.most_common()

top_five = fdist1.most_common(5)

* Choose top five bi-grams that has been repeated most

fdist1 = nltk.FreqDist(gram)

top_fiv = fdist1.most_common()

top_five = fdist1.most_common(5)

* Go through the original text that you had in the file, Find all the sentences with those most repeated bi-grams , Extract those sentences and concatenate Enjoy the summarization
for sent in sent1:

    for word,words in gram:

        for ((c,m), l) in top_five:

            if (word,words == c,m):

                rep_sent1.append(sent)  

print ("\n Sentences with top five Bigrams")

print(max(rep_sent1,key=len))

The output of the program is
![](https://github.com/pabolusandeep1/python/blob/master/lab3/documentation/2.1.JPG)

 
4)	Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification about the changes of the accuracy when we change the amount of K.
For example: compare the accuracy when K=1 and K is a big number like 50, why the accuracy will change

Code snippet: 
![](https://github.com/pabolusandeep1/python/blob/master/lab3/documentation/4.1.JPG)
Output:


## Deployment:
Its deployed in the python interpreter using pycharm’s environment and the outputs are collected in the pyCharm’s console.

## Limitations:

The code works perfectly fine for all the questions though the times of operations is not considered.

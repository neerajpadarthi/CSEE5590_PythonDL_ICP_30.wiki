### ``Name : Neeraj Padarthi``
### ``Class ID: 30``
### ``ICP: 7``

# Objective

1.Extract the following web URL text using BeautifulSoup https://en.wikipedia.org/wiki/Google
Save it in input.txt

2.Apply the following on the text and show output:
* Tokenization
* POS
* Stemming
* Lemmatization
* Trigram and Named Entity Recognition

3. Change the classifier in the given code to 
* KNeighborsClassifier and see how accuracy changes
* Change the TFIDF vectorizer to use bigram and see how the accuracy changes TfidfVectorizer(ngram_range=(1,2))
Put argument stop_words='english'and see how accuracy changes.


# Web Scrapping

* Imported BeautifulSoup and urllib to web scrape the data from wiki
* Added a function to web scarp the data by passing the given URL
* Parsing the HTML file to get the text for the class mw-parser-output
* Writing the content to a file called googletext.txt

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/1.png)

# Performing NLP Tasks

## Tokenization

* Imported the necessary libraries which is nltk sent_tokenize and word_tokenize and downloading the pre-packages for it.
* Sent_tokenize which tokenize at the sentence level.
* word_tokenize which tokenize at the word level for each sentence passed to the function.

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/2.png)

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/3.png)

## Stemming 

* Imported the necessary libraries which are nltk PorterStemmer, LancasterStemmer, and SnowballStemmer.
* Initializing all the imported functions.
* Iterating the word tokens and printing the stemming for each function for the first 7 words.
* We can clearly see the difference for the below words

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/4.png)

## Lemmatization

* Imported the necessary libraries which are nltk WordNetLemmatizer.
* Initializing the imported WordNetLemmatizer function.
* Iterating the word tokens and printing the Lemma for the first 7 words.
* We can clearly see the difference for the below words between the original and lemma word

![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/5.png)

## N-gram

* Imported the necessary libraries which are nltk.util ngrams.
* Created 2 ngrams which are bigram and trigram by converting to a list by iterating the stokens.
* printing the first 2 sentences using the bigram and trigram functions.

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/6.png)

## POS & NER

* Imported the necessary libraries which are nltk pos_tag, ne_chunk.
* Iterating the sentences present in the doc and tokenizing the words and passing it to the ps_tog which clearly displays the whether it belongs to a noun, verb or prep along with the named entity

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/7.png)


## TFIDF and Classifier - Level 1

* Imported the necessary libraries from sklearn to perform TFIDF, MultinomialNB and KNN models.
* Used the dataset fetch_20newsgroups and divided the data into train and test.
* Initialized the TFIDF vector and performed the fit and transformed in a single step on the train data.
* Observed that there are 11314x130107 rows and columns respectively.
* Used getfeature names on the vector to display all the features present in the dataset.
* Converted the transformed TFIDF to see the values for the columns. Also, converted to pandas data frame to get a better view of the columns and its data.
* Initialized the Navie Bayes and KNN models.
* Fitted the above models on the tfidf train data.
* Performed the only TFIDF transform function on the test data to vectorize the data and predicted the ML models on the same vectorized data.
* Observed the accuracy by both the models which are Navie Bayes and KNN models.

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/8.png)

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/9.png)

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/10.png)

  

## TFIDF and Classifier - Level 2(ngram_range=(1, 2))

* Imported the necessary libraries from sklearn to perform TFIDF, MultinomialNB and KNN models.
* Used the dataset fetch_20newsgroups and divided the data into train and test.
* Initialized the TFIDF vector with ngram_range=(1, 2) and performed the fit and transformed in a single step on the train data.
* Observed that there are 11314x1181803 rows and columns respectively.
* Used get feature names on the vector to display all the features present in the dataset.
* Converted the transformed TFIDF to see the values for the columns. Also, converted to pandas data frame to get a better view of the columns and its data.
* Initialized the Navie Bayes and KNN models.
* Fitted the above models on the tfidf train data.
* Performed the only TFIDF transform function on the test data to vectorize the data and predicted the ML models on the same vectorized data.
* Observed the accuracy by both the models which are Navie Bayes and KNN models.

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/11.png)

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/12.png)

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/13.png)


## TFIDF and Classifier - Level 3(ngram_range=(1, 2),stop_words='english'))

* Imported the necessary libraries from sklearn to perform TFIDF, MultinomialNB and KNN models.
* Used the dataset fetch_20newsgroups and divided the data into train and test.
* Initialized the TFIDF vector with ngram_range=(1, 2) and stop_words='english' and performed the fit and transformed in a single step on the train data.
* Observed that there are 11314x118654 rows and columns respectively.
* Used get feature names on the vector to display all the features present in the dataset.
* Converted the transformed TFIDF to see the values for the columns. Also, converted to pandas data frame to get a better view of the columns and its data.
* Initialized the Navie Bayes and KNN models.
* Fitted the above models on the tfidf train data.
* Performed the only TFIDF transform function on the test data to vectorize the data and predicted the ML models on the same vectorized data.
* Observed the accuracy by both the models which are Navie Bayes and KNN models.
* We can see that accuracy gradually increased over the levels

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/14.png)

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/15.png)

 ![](https://github.com/neerajpadarthi/CSEE5590_PythonDL_ICP_30/blob/master/ICP7/Documentation/16.png)
  


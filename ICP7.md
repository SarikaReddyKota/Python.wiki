# **PYTHON AND DEEP LEARNING**

## **INTRODUCTION:**

Text processing techniques like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction.

## **SOFTWARE REQUIRED:**

Jupyter Notebook; Github

## **IMPLEMENTATION:**

**QUESTION 1:**

Change the classifier in the given code to

a.  SVM and see how accuracy changes

b. change the tfidf vectorizer to use bigram and see how the accuracy changes
    
c. Set argument stop_words='english' and see how accuracy changes

  i)Creates train and test data from "fetch_20newsgroups" dataset by identifying the categories using pprint and select some of the categories to save time.

 ii)Created SVM model.

iii)Now Pass the trained data to fit into the model.

iv)Then find the predicted data.

v)Calculate the accuracy score.

## **change the tfidfvectorizer to use bigram**

 i)First transform the vector into bigram by setting nggram range(1,2).

ii)Now Pass the trained data to fit into the created model.

iii)Find predicated score on the test data

iv)Calculate the score.

## **Set argument stop_words='english'**

i)Setting the argument 'stop_words=english'
***
.

ii)Create SVM model.

iii)Now Pass the trained data to fit into the created model.

iv)Find predicated score on the test data

v)Calculated score after setting the argument stop_words to english

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP7/Screenshots/Question_1_output.PNG)

## **QUESTION 2:**

## **2. Extract the following web URL text using BeautifulSoup**

i) First Hit the google wiki url with urllib.request.urlopen() method.

ii)Now Modify the source content with html parser using BeautifulSoup library.

## **QUESTION 3:**

## **3. Save it in input.txt**

i)Save the wiki page content into a text file

ii) Now Create a file called 'input.txt' and written the content of the wiki page.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP7/Screenshots/Question_2_output.PNG)

## **QUESTION 4:**

## **Apply the following on the “input.txt”**

--- Import nltk library and required packages.

## **Tokenization**
 
Apply word_tokenization and sentence_tokenization on the file.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP7/Screenshots/word_tokenization.PNG)

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP7/Screenshots/sentence_tokenization.PNG)

## **Stemming**

Apply PorterStemmer, LancastersStemmer and SnowballStemmer algorithms.

pStemmer = PorterStemmer()

lStemmer = LancasterStemmer()

sStemmer = SnowballStemmer('english')

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP7/Screenshots/stemming.PNG)

## Lemmatization

Apply POS using nltk.pos_tag() method after tokenization.

Apply Lemmatization on the tokenized content using wordnet.

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP7/Screenshots/POS_Lemmatization.PNG)

## **Trigram**

Apply ngrams with count 3 on the tokenized content.

trigrams = list(ngrams(token, 3))

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP7/Screenshots/Trigram.PNG)

## **Named Entity Recognition**

ne_chunk(pos_tag(word_tokenize(s)))

![](https://github.com/SarikaReddyKota/Python/blob/master/ICP7/Screenshots/Name_entity.PNG)


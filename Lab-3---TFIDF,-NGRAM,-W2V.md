<h1 align="center"><b>Lab Assignment 3</b></h1>
<hr>

<i> Name : Sadanand Kallakuri<br>
    Class id : 9<br></i>
<hr><br>
<h3><b><u>Task 1</u></b><br></h3>
<h3><b>Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.</h3></b><br><br>

<h><b>a. Find out the top TF-IDF words for the above input.<br><br></b></h3>
(The,1.32456)(in,2.15233)(a,2.11231)(John.,2.45122),(started,1.22135),(fat,1.44305),(saw,1.98980),(fine,1.23170),(fish,1.87210)(park,1.32285),(caught,1.23625),(little,2.51115),(The,1.52320),(the,1.11240),(bear,1.23130),(chasing,2.00028),(trout,2.12375),(John,1.22220),(dog,1.32188),(rocky,2.99230),(brook,1.25332)<br><br>
<h3><b>b.Find out the top TF-IDF words for the lemmatized input.<br><br></b></h3>
(dog,1.32128),(see,1.94980),(The,1.12456),(a,1.11231),(John.,1.45122),(start,2.22135),
(fat,1.48305),(fine,1.31270),(fish,1.85210),(park,1.32285),(in,2.15233),
(catch,1.23625),(bear,1.23130),(little,2.51115),(the,1.11240),(chase,2.00028),(trout,2.12375)
,(John,1.22220),(rocky,2.99230),(brook,1.25332)<br><br>
<h3><b>c.Find out the top TF-IDF words for the n-gram based input.<br><br></b></h3>
(The,1.11456),(dog,2.32188)(a,1.11231)(saw,1.33980)(John,2.65122),(started,1.22135),
(fat,1.44305),(little,2.51115),(fine,1.23170),(park,1.32285),(caught,1.23625),(fish,1.87210)
,(the,1.11240),(in,2.15233),(bear,1.23130),(chasing,2.00028),(trout,2.12375),
,(rocky,2.99230),(brook,1.25332)<br>
<h3><b>Draw Map-Reduce Diagram for the TF-IDF and W2V (similar to Lab2)</h3><u><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/mp1.JPG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/mp2.JPG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/mp3.JPG" width=650/><br><br>
<h2><b><u>Task 2</u></b><br>

Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words.<br>
<h3><b><u>Term Frequency-Inverse Document Frequency</u></b><br>

In information retrieval, tf–idf, short for term frequency–inverse document frequency, is a numerical statistic that is intended to reflect how important a word is to a document in a collection or corpus.<br>
<h3><b><u>Word2Vector</u></b><br>

Word2vec is a two-layer neural net that processes text. Its input is a text corpus and its output is a set of vectors: feature vectors for words in that corpus. While Word2vec is not a deep neural network, it turns text into a numerical form that deep nets can understand.<br>
<h3><b><u>Without NLP</u></b><br>

A dataset has been chosen, in which the highest frequency words have been foundusing TFIDF. These words are passed to the Word2Vector for finding synonyms of those words using cosine similarity.<br>
<h3><b><u>Performing TFIDF on the chosen dataset</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/tfidf.JPG" width=650/><br><br>
<h3><b><u>Top TFIDF Words from the dataset</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/tfidfwords.JPG" width=650/><br><br>
<h3><b><u>Performing Word2Vector on TFIDF words</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/wv.JPG" width=650/><br><br>
<h3><b><u>Synonyms found by W2Vec</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/wvout.JPG" width=650/><br><br>
<h3><b><u>With Lemmatization</u></b><br><br></h3>
Here the datset is lemmatized and then passed to TFIDF and W2V.<br>
<h3><b><u>TFIDf After Lemmatizing the dataset</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/lemma.JPG" width=650/><br><br>
<h3><b><u>Lemmatized Words from the dataset</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/lemmatf.JPG" width=650/><br><br>
<h3><b><u>Performing Word2Vector on the Lemmatized Words</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/lemmawv.JPG" width=650/><br><br>
<h3><b><u>W2Vec Lemmatized TFIDF Words</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/lwvout.JPG" width=650/><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab3-TFIDF-NGRAM-W2VEC/Documentation/lemmw2vec1.PNG" width=650/><br>
<h3><b><u>Ngram</u></b><br>

In the fields of computational linguistics and probability, an n-gram is a contiguous sequence of n items from a given sequence of text or speech. The items can be phonemes, syllables, letters, words or base pairs according to the application. The n-grams typically are collected from a text or speech corpus. When the items are words, n-grams may also be called shingles<br>
<h3><b><u>With NGRAM</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/ng.JPG" width=650/><br><br>

<h3><b><u>Finding W2Vec</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/ngout.JPG" width=650/><br><br>
<h3><b><u>Comparing the Results</u></b><br><br></h3>
While performing the set of tasks with NLP, without NLP,NGRAM, it is observed that system was unable to find synonyms for particular words.<br>
<h3><b><u>With NLP Approach</u></b><br></h3>
When we used NLP, the model was not able to find synonyms for the word priests.<br>

<h3><b><u>With Lemmatization</u></b><br></h3>
Here, we were able to find synonyms for priest but failed to retrieve synonyms for chief as above screenshots indicated.<br>

<h3><b><u>With NGRAM(n=2)</u></b><br></h3>
When n=2 is considered , the system was unable to retrieve any synonyms satisfactorily.<br>

<h2><b><u> Task 3</u></b><br>
<h3><b><u> Question Answering system</u></b><br>

Based on the given dataset a simple QA system is built which answers the questions using NLP operations,TF-IDF,Ngram,W2Vec.<br>
<h3><b><u> Question1</u></b><br></h3>

The first question displays the trending words in the given dataset.<br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/ques1.png" width=650/><br><br>
<h3><b><u>Answer</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/ques1.1.png" width=650/><br><br>
<h3><b><u>Question2</u></b><br><br>

The given question answer the missing word to a given part of the word using ngram approach.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/ques2.2.png" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%203-%20TFIDF-%20NGRAM-%20W2V/documentation/ques2.png" width=650/><br><br>







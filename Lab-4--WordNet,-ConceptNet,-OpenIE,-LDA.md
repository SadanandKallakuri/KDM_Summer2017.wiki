<h1 align="center"><b>Lab Assignment 4</b></h1>
<hr>

<i> Name : Sadanand Kallakuri<br>
    Class id : 9<br></i>
<hr><br>

<h3><b><u>Write a simple spark program to read a dataset and do the following tasks.</b><br></h3>
<h3><b><u>a.Extract Triplets using OpenIE</u></b><br></h3>
<h3><b>OpenIE:</b><br></h3>
Open information extraction (open IE) refers to the extraction of relation tuples, typically binary relations, from plain text. The central difference is that the schema for these relations does not need to be specified in advance; typically the relation name is just the text linking two arguments. For example, Barack Obama was born in Hawaii would create a triple (Barack Obama; was born in; Hawaii), corresponding to the open domain relation was-born-in(Barack-Obama, Hawaii).<br>
Here we are passing the whole dataset(i.e "a.txt" in this case)to OpenIE, to extract all the triplets with their corresponding weights.<br>
<h3><b>Code:</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/oie.JPG" width=650/><br><br>
The output of passing the chosen dataset to openie is shown below:<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/oieop.JPG" width=650/><br><br>
<h3><b><u>b.Extract Semantic Meaning using ConceptNet</u></b><br></h3>
<h3><b>ConceptNet:</b><br></h3>
ConceptNet is a freely-available semantic network, designed to help computers understand the meanings of words that people use.
ConceptNet originated from the crowdsourcing project Open Mind Common Sense, which was launched in 1999 at the MIT Media Lab. It has since grown to include knowledge from other crowdsourced resources, expert-created resources, and games with a purpose.<br>
Here we are using the ConceptNet5 API, in which we are mentioning the relationship and the related object. Then we get the desired sentences with the object and their relationship.<br><br>
The API used in our code is<br>
HttpGet httpGetRequest = new HttpGet("http://conceptnet5.media.mit.edu/data/5.4/search?rel=/r/IsA&end=/c/en/phone&limit=10");<br>
<h3><b>Code:</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/conc.JPG" width=650/><br><br>
<h3><b>Output:</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/concop.JPG" width=650/><br><br>
<h3><b><u>c.Extract Synonyms using WordNet</u></b><br></h3>
<h3><b>WordNet:</b><br></h3>
WordNet® is a large lexical database of English. Nouns, verbs, adjectives and adverbs are grouped into sets of cognitive synonyms (synsets), each expressing a distinct concept. Synsets are interlinked by means of conceptual-semantic and lexical relations. The resulting network of meaningfully related words and concepts can be navigated with the browser.<br>
Here we are passing the whole dataset(i.e "a.txt" in this case)to WordNet, and also providing a word for which we want to extract the synonyms from the chosen dataset.<br>
<h3><b>Code:</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/word.JPG" width=650/><br><br>
<h3><b>Output:</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/wordop.JPG" width=650/><br><br>
<h3><b><u>What is LDA?</u></b><br>

In natural language processing, latent Dirichlet allocation (LDA) is a generative statistical model that allows sets of observations to be explained by unobserved groups that explain why some parts of the data are similar.<br>
<h3><b>LDA-->TF</b><br>

Here the LDA is performed on the given dataset.<br>
<h3><b>Code</b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/lda-tf1.PNG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/lda-tf2.PNG" width=650/><br>
<h3><b>Output</b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/lda_tf%20output.PNG" width=650/><br>
<h3><b>LDA-->NLP</b><br>

Here the LDA is performed on the chosen dataset after performing Lemmatization using NLP core operations.<br>
<h3><b>Code</b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/lda-nlp1.PNG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/lda-nlp2.PNG" width=650/><br>
<h3><b>Output</b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/lda_nlp_output.PNG" width=650/><br>
<h3><b>LDA-->NLP-->Stopwords</b><br>

Here, LDA is performed on the given dataset by performing lemmatization using NLP,then detecting the stop wordsand then performing tf.<br>
<h3><b>Code</b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/lda-nlp-stop1.PNG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/lda-nlp-stop2.PNG" width=650/><br>
<h3><b>Output</b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/lda_nlp_stop_output.PNG" width=650/><br>
<h3><b>LDA-->NLP-->Stopword-->LDA</b><br>

Here, LDA is performed on the given dataset by performing lemmatization at first using NLP,then deteting stop words and finally performing the tfidf.<br>
<h3><b>Code</b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/ldatfidf1.PNG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/ldatfidf2.PNG" width=650/><br>
<h3><b>Output</b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/ldatfidfout.PNG" width=650/><br>
<h3><b>Observations:</b><br></h3>

On performing just the TF instead of TFIDF, it has been observed that some of the categories in the given topic are scattered among different groups.It looks similar to kmeans clustering where we can get better result based on the chosen k-size and the number of iterations. It has been observed that the results obtained are best when LDA is performed on the dataset after Lemmatization being performed and stopwords been detected.<br>







<h3><b><u>Create a simple question answering system as an extension of the dataset and tasks done in (1).Continuation from Tutorial 3.</u></b><br></h3>
Based on the given dataset a simple QA system is built which answers the questions using NLP operations,TF-IDF,WordNet,ConceptNet, OpenIE.<br>
<h3><b><u> Question1</u></b><br></h3>

In the first question, it asks the user to give a object and then also asks for the relationship based on these we retrieve the relationships using the conceptnet5 API.<br><br>
<h3><b>Code:</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/qa1.JPG" width=650/><br><br>
<h3><b>Output:</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/COFFE1.PNG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/COFFE2.PNG" width=650/><br><br>
<h3><b><u> Question2</u></b><br></h3>

In the second question, we find the synonyms for a user given word from our dataset using WordNet.<br><br>
<h3><b>Code:</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/qa2.JPG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/qa22.JPG" width=650/><br><br>
<h3><b>Output:</b><br></h3>

<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/wordnetqa(sadanand).PNG" width=650/><br><br>


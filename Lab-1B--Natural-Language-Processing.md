<h1 align="center"><b>Lab Assignment 1B</b></h1>
<hr>

<i> Name : Sadanand Kallakuri<br>
    Class id : 9<br></i>
<hr><br>
<h2><b><u>Task 1</u></b></h2>
<b>1. Generate the following NLP tasks for the following sentence manually.<br><br></b>
<b>a. The dog saw John in the park.</b><br>
<b>i)Part-of-speech (POS) tagger.</b><br>
The:DT, dog:NN, saw:VBD, John:NNP, in:IN, the:DT, park:NN, .:.<br>
<b>ii) Named entity recognizer (NER).</b><br>
John- PERSON.<BR>
<b>iii) Co-reference resolution system</b><br>
Dog--->John in the park<br><br>
<b>b. The little bear saw the fine fat trout in the rocky brook.</b><br>
<b>i)Part-of-speech (POS) tagger.</b><br>
The:DT, little:JJ, bear:NN, saw:VBD, the:DT, fine:JJ, fat:JJ, trout:NNS, in:IN, the:DT, rocky:JJ, brook:NN, .:.<br>
<b>ii) Named entity recognizer (NER).</b><br>
None<br>
<b>iii) Co-reference resolution system</b><br>
The little bear--->trout.<br><br>
<hr>
<h2><b><u>Task 2</u></b></h2>
<b>2. Create a NLP project for the following tasks using CoreNLP<br><br></b>
<b>CoreNLP</b>:<br>
Stanford CoreNLP provides a set of natural language analysis tools. It can give the base forms of words, their parts of speech, whether they are names of companies, people, etc., normalize dates, times, and numeric quantities, mark up the structure of sentences in terms of phrases and word dependencies, indicate which noun phrases refer to the same entities, indicate sentiment, extract particular or open-class relations between entity mentions, get quotes people said, etc.<br>
In this task we need to perform NLP operations on the text from any dataset.<br>  
<b>Chosen Dataset:</b> Premier league 143 in wikiref150 from wikiRef dataset.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/dataip.JPG" width=650/><br>
To apply NLP annotators we need to parse the text from the dataset we chose, the below code snippet shows how this is accomplished.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/data1.JPG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/data2.JPG" width=650/><br><br>
<b>i)Part-of-speech (POS) tagger.</b><br>
The below snip shows the code required for POS tagging.<br><br>
 <img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/datapos.JPG" width=650/><br><br>
<b>ii) Named entity recognizer (NER).</b><br>
The below snip shows the code required for POS tagging.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/dataner.JPG" width=650/><br><br>
<b>iii) Co-reference resolution system</b><br>
The below snip shows the code required for POS tagging.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/datacor.JPG" width=650/><br><br>
The output screens for all these operations are shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/dataop1.JPG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/dataop2.JPG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/dataop3.JPG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/cor.JPG" width=650/><br><br>
<b>iv) Sentiment Analysis</b><br>
The below snip shows the code required for sentiment analysis of the text present in the given dataset.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/sent1.JPG" width=650/><br><br>
 <img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/sent2.JPG" width=650/><br><br>

The output screens for all this operation is shown below.<br><br>
 <img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%201-%20Project%20Management%20and%20NLP/1B/Documentation/sentop.JPG" width=650/><br><br>
<hr>
<h2><b><u>Task 3</u></b></h2>
<b>2. Create a simple question answering system as an extension of the dataset and tasks done in  Task 2.<br><br></b>
The given dataset is compared with NER and based on the category they are saved in a string array.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/compareperson%2Cmisc.PNG" width=650/><br>
<h3><b><u>Performing POS on Questions</u></b><br>

Parts Of Speech is performed on the questions and they are stored as string.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/posques1.PNG" width=650/><br>
<h3><b><u>Comapring the POS and NER and Answerinhg</u></b><br>

<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/comparing%20ques%20and%20pos.PNG" width=650/><br>
<h3><b><u>Question1-What</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/comparing%20ques%20and%20pos.PNG" width=650/><br>
<h3><b><u>Question1-What</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/ques1%20ans.PNG" width=650/>
<h3><b><u>Question2-How</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/Ques2.PNG" width=650/><br>
<h3><b><u>Question3-Which</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/ques3.PNG" width=650/><br>
<h3><b><u>Question3-Which</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/ques3ans.PNG" width=650/><br>


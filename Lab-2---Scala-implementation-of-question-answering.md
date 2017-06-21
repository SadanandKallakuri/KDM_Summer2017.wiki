<h1 align="center"><b>Lab Assignment 2</b></h1>
<hr>

<i> Name : Sadanand Kallakuri<br>
    Class id : 9<br></i>
<hr><br>
<h2><b><u>Task 1</u></b><br>

Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.<br>
<h3><b><u>Input</u></b><br>

The dog saw John in the park.<br>The little bear saw the fine fat trout in the rocky brook.<br>
<h2><b><u>Task 2</u></b><br>

Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).<br>
<h3><b><u>Spark Transformation And Actions</u></b><br>

<b>Transformations</b>  create new RDD from existing RDD like map, reduceByKey and filter we just saw. Transformations are executed on demand. That means they are computed lazily. We will see lazy evaluations more in details in next part.<br>
<b>Actions</b>  return final results of RDD computations. Actions triggers execution using lineage graph to load the data into original RDD, carry out all intermediate transformations and return final results to Driver program or write it out to file system.<br>
<h3><b><u>Dataset</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab2-Spark%20Actions%20-%20Transformations%20Using%20NLP/Spark%20NLP-Group%20By%20Starting%20Letters/Documentation/dataset.PNG" width=650/><br>
<h3><b><u>Java Function Thar Returns Lemmatized Words</u></b><br>

The below java class take the textile from scala class,performs lemmatization,and returns lemmatized words.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab2-Spark%20Actions%20-%20Transformations%20Using%20NLP/Spark%20NLP-Group%20By%20Starting%20Letters/Documentation/groupby1.PNG" width=650/><br>
<h3><b><u>Scala Class Performing GroupBy Starting letter Using Transformations(Map) & Actions (Save As Text File)</u></b><br>

The below scala class read the data set,pass the input to the java class,take the returned lemmatized words and performs group by starting letter using map function.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab2-Spark%20Actions%20-%20Transformations%20Using%20NLP/Spark%20NLP-Group%20By%20Starting%20Letters/Documentation/groupby2.PNG" width=650/><br>
<h3><b><u>Output</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab2-Spark%20Actions%20-%20Transformations%20Using%20NLP/Spark%20NLP-Group%20By%20Starting%20Letters/Documentation/output.PNG" width=650/><br>
<h2><b><u>Task3</u></b><br><br>

Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.<br>
<h3><b><u>Dataset</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/Dataset.PNG" width=650/>
<h3><b><u>Scala Class</u></b><br>

The given class takes the input performs NER as map and passes to the java functions which performs comparsion and stores 
save as lists.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab2-Spark%20Actions%20-%20Transformations%20Using%20NLP/Spark%20NLP%20Question%20Answeing/Documentation/scal12class.PNG" width=650/>
<h3><b><u>Transformations Used</u></b><br><br>

<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab2-Spark%20Actions%20-%20Transformations%20Using%20NLP/Spark%20NLP%20Question%20Answeing/Documentation/transformations.PNG" width=650/>
<h3><b><u>Actions Used</u></b><br><br>

<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab2-Spark%20Actions%20-%20Transformations%20Using%20NLP/Spark%20NLP%20Question%20Answeing/Documentation/actions.png" width=650/><br>
The given dataset is compared with NER and based on the category they are saved in a string array.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/compareperson%2Cmisc.PNG" width=650/><br>
<h3><b><u>Performing POS on Questions</u></b><br>

Parts Of Speech is performed on the questions and they are stored as string.<br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/posques1.PNG" width=650/><br>
<h3><b><u>Comapring the POS and NER and Answerinhg</u></b><br>

<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/comparing%20ques%20and%20pos.PNG" width=650/><br>
<h3><b><u>Question1-What</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/ques1.PNG" width=650/><br>
<h3><b><u>Question1-What</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/ques1%20ans.PNG" width=650/>
<h3><b><u>Question2-How</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/Ques2.PNG" width=650/><br>
<h3><b><u>Question3-Which</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/ques3.PNG" width=650/><br>
<h3><b><u>Question3-Which</u></b><br><br>
<img src="https://github.com/nikky4222/Knowledge-Discovery-Management-Summer-2017/blob/master/Lab1-%20Project%20Management%20-%20CoreNLP%20-Natural%20Language%20Processing/Lab1B-NLP%20with%20Dataset-Question-%20Answering/Documentation/ques3ans.PNG" width=650/><br>









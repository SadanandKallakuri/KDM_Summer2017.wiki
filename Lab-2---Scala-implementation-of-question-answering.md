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
a)Map vs Flat Map.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/mapvs%20flatmap.PNG" width=650/><br><br>
<h3><b><u>Groupby Starting letter using Map Reduce</u></b><br>

<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/mapreduce.PNG" width=650/><br><br>
Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).<br>
<h3><b><u>Spark Transformation And Actions</u></b><br>

<b>Transformations</b>  create new RDD from existing RDD like map, reduceByKey and filter we just saw. Transformations are executed on demand. That means they are computed lazily. We will see lazy evaluations more in details in next part.<br>
<b>Actions</b>  return final results of RDD computations. Actions triggers execution using lineage graph to load the data into original RDD, carry out all intermediate transformations and return final results to Driver program or write it out to file system.<br>
<h3><b><u>Dataset</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/dataset.JPG" width=650/><br><br>
Below code snippet shows the java code, which takes the input file from scala and performs lemmatization of each word in the text and returns the lemmatized words to scala.
 <img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/javagroup.JPG" width=650/><br><br>
<h3><b><u>Groupby Starting Letter</u></b><br><br>
The below scala class read the data set,pass the input to the java class,take the returned lemmatized words and performs group by starting letter using map function.<br>
Code snip<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/scalagroup.JPG" width=650/><br><br>
<h3><b><u>Output showing words grouped by Starting Letter</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/outgroup.JPG" width=650/><br><br>
<h2><b><u>Task 3</u></b><br>
Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.<br><br>
<h3><b><u>Dataset</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/dataset1.jpg" width=650/><br><br>

<h3><b><u>Main Class(Scala Class)</u></b><br><br>
The given class takes the input performs NER as map and passes to the java functions which performs comparsion and stores save as lists.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/scalaqa.JPG" width=650/><br><br>
<h3><b><u>Transformations and Actions</u></b><br><br>
Below are the transformations used<br><br>
1) val b = data1.toLocalIterator.mkString.split(" ").map(f=>(f,Lemma.NER(f).toString))<br><br>
2) val person= b.groupBy(_._2)<br><br>
Below are the actions used<br><br>
1) val data1 = sc.textFile("data/input.txt")<br><br>
2) val v=b.take(4)<br><br>
The given dataset is compared with NER and based on the category they are saved in a string array.Also the pos is performed on the question asked by the user and the answer is produced accordingly.<br><br>
Code Snippets:<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/qa1.jpg" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/pos1.jpg" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/pos2.jpg" width=650/><br><br>
<h3><b><u>Question1-How many organizations listed in the dataset??</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/que1.JPG" width=650/><br>
<h3><b><u>Question2-What are locations mentioned in the dataset??</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/que2.JPG" width=650/>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/que22.JPG" width=650/>
<h3><b><u>Question3-Which are the miscellaneous items listed in the dataset??</u></b><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%202/Documentation/que3.JPG" width=650/><br>




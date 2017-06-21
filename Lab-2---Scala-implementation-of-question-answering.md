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






<h1 align="center"><b>Lab Assignment 4</b></h1>
<hr>

<i> Name : Sadanand Kallakuri<br>
    Class id : 9<br></i>
<hr><br>

<h3><b><u>Write a simple spark program to read a dataset and do the following tasks.</b><br></h3>
<h3><b><u>a.Extract Triplets using OpenIE</u></b><br></h3>
Here we are passing the whole dataset(i.e "a.txt" in this case)to OpenIE, to extract all the triplets with their corresponding weights.<br>
<h3><b>Code:</b><br></h3>
<img src="<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/oie.JPG" width=650/><br><br>" width=650/><br><br>
The output of passing the chosen dataset to openie is shown below:<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/oieop.JPG" width=650/><br><br>
<h3><b><u>b.Extract Semantic Meaning using ConceptNet</u></b><br></h3>
Here we are using the ConceptNet5 API, in which we are mentioning the relationship and the related object. Then we get the desired sentences with the object and their relationship.<br><br>
The API used in our code is<br>
HttpGet httpGetRequest = new HttpGet("http://conceptnet5.media.mit.edu/data/5.4/search?rel=/r/IsA&end=/c/en/phone&limit=10");<br>
<h3><b>Code:</b><br></h3>
<img src="<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/conc.JPG" width=650/><br><br>" width=650/><br><br>
<h3><b>Output:</b><br></h3>
<img src="<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/concop.JPG" width=650/><br><br>" width=650/><br><br>
<h3><b><u>c.Extract Synonyms using WordNet</u></b><br></h3>
Here we are passing the whole dataset(i.e "a.txt" in this case)to WordNet, and also providing a word for which we want to extract the synonyms from the chosen dataset.<br>
<h3><b>Code:</b><br></h3>
<img src="<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/word.JPG" width=650/><br><br>" width=650/><br><br>
<h3><b>Output:</b><br></h3>
<img src="<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%204-%20WordNet-%20ConceptNet5-%20OpenIE-%20LDA/Documentation/wordop.JPG" width=650/><br><br>" width=650/><br><br>
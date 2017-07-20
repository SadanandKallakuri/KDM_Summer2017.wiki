<h1 align="center"><b>Lab Assignment 6</b></h1>
<hr>

<i> Name : Sadanand Kallakuri<br>
    Class id : 9<br></i>
<hr><br>
<b><u>Task 1</u></b><br></h2><br>

Complete the family Ontology as explained in tutorial in the following manner.<br>
<h2><b><u>What is Protega?</u></b><br></h2><br>

A free, open-source ontology editor and framework for building intelligent systems
Protégé is supported by a strong community of academic, government, and corporate users, who use Protégé to build knowledge-based solutions in areas as diverse as biomedicine, e-commerce, and organizational modeling.<br>
<h3><b><u>Creating Classes</u></b><br></h3><br>
For this assignment three classes have been created.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/classes.JPG" width=650/><br>
<h3><b><u>Ontology View</u></b><br></h3><br><br>
Based on the classes created the Ontology looks like the below diagram
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/classop.JPG" width=650/><br>
<h3><b><u>SubClasses Creation</u></b><br></h3><br>
Based on the classes I have created a couple of subclasses.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/subc1.JPG" width=650/>
<h3><b><u>Ontology View</u></b><br></h3><br>
Based on the classes created the Ontology looks like the below diagram.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/subcop1.JPG" width=650/>
<h3><b><u>Creating Object Properties</u></b><br></h3><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/obj1.JPG" width=650/><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/obj4.JPG" width=650/><br>
<h3><b><u>Ontology View</u></b><br></h3><br><br>
<img src="<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/objop.JPG" width=650/><br>" width=650/>
<h3><b><u>Individuals Creation</u></b><br></h3><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/ind.JPG" width=650/><br>
<h3><b><u>Ontology View</u></b><br></h3><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/indop1.JPG" width=650/><br>
<h3><b><u>SPARQLQueries</u></b><br></h3><br><br>
Based on the above created ontology queries are execute to get the appropriate answers.The below queries are written in Spark SQL.<br>
<h3><b><u>What is Spark SQL?</u></b><br></h3><br>
Spark SQL is a Spark module for structured data processing. Unlike the basic Spark RDD API, the interfaces provided by Spark SQL provide Spark with more information about the structure of both the data and the computation being performed.<br><br>
<h3><b><u>Query 1</u></b><br></h3><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/que1.JPG" width=650/><br>
<h3><b><u>Query 2</u></b><br></h3><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/que2.JPG" width=650/><br>
<h3><b><u>Query 3</u></b><br></h3><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/que3.JPG" width=650/><br>
<h3><b><u>Query 4</u></b><br></h3><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/que4.JPG" width=650/><br>
<h2><b><u>Task 2</u></b><br></h2><br>
Design your own ontology (classes, hierarchy, object and data properties) based one of categories from 
<h3><b><u>WikiRef Dataset</u></b><br></h><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/dat.JPG" width=650/><br>
<h3><b><u>Triplet Extraction</u></b><br></h><br>

The above program is sent to OpenIE and triplets are extracted.Based on the triplet extarction the classes,the subclasses and relationships are identified.<br>
<h3><b><u>Program</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/tripletprogram.PNG" width=650/><br>
<h3><b><u>Output</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/tripketop.PNG" width=650/><br>
<h3><b><u>Program for Ontology Creation</u></b><br></h><br>

The below program takes the classes,subclasses,relationships from the textfile and the owl file is created.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/ont%20program.PNG" width=650/><br>
<h3><b><u>Succesful Program Execution</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/intfinal.JPG" width=650/>
<h3><b><u>Data Properties</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/s1.JPG" width=650/><br><br>
<h3><b><u>Triplets</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/s2.JPG" width=650/><br>
<h3><b><u>Query1</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/q3.JPG" width=650/><br> 
<h3><b><u>Query2</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/q5.JPG" width=650/><br> 
 <h3><b><u>Query3</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/q8.JPG" width=650/><br>  
<h3><b><u>Query4</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/q2.JPG" width=650/><br>  
<h3><b><u>Query5</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/q4.JPG" width=650/><br>  
<h3><b><u>Ontology Representation</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/ontt.PNG" width=650/>
<h3><b><u>Yahoo Dataset</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/yahoodata.PNG" width=650/><br>
<h3><b><u>Yahoo Triplet</u></b><br></h><br>

Based on the above program triplets are generated via openie.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/yahootrip.PNG" width=650/><br>
<h3><b><u>Query 1</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/y3.JPG" width=650/><br> 
<h3><b><u>Query 2</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/y2.JPG" width=650/><br> 
<h3><b><u>Query 3</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/y5.JPG" width=650/><br> 
<h3><b><u>Query 4</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/y1.JPG" width=650/><br> 
<h3><b><u>Query 5</u></b><br></h><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%206-%20Knowledge%20Graph(Semantic%20Web)/Documentation/y4.JPG" width=650/><br> 


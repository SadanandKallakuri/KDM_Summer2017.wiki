<h1 align="center"><b>Lab Assignment 5</b></h1>
<hr>

<i> Name : Sadanand Kallakuri<br>
    Class id : 9<br></i>
<hr><br>
<h2><b><u>Task 1</u></b><br></h2>
<h3><b>Write a simple spark program to conduct clustering and classification techniques with the datasets (questions and answers) as part of your question answering system.</b><br></h3>
<h3><b>a)Choose your dataset</b><br></h3>
The news dataset and the Yahoo health has been chosen for this assignment.<br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/news.JPG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/yahoo.JPG" width=650/><br><br>
<h3><b>b)Conduct  and compare K-Means vs LDA</b><br></h3>
<h3><b>K-Means:</b><br></h3>
k-means clustering is a method of vector quantization, originally from signal processing, that is popular for cluster analysis in data mining. k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells.<br>
<h3><b>Output :</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/kmallop.JPG" width=650/><br><br>
<h3><b>LDA :</b><br></h3>
In natural language processing, latent Dirichlet allocation (LDA) is a generative statistical model that allows sets of observations to be explained by unobserved groups that explain why some parts of the data are similar.<br><br>
<h3><b>Output :</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/ldaop.JPG" width=650/><br><br>
<h3><b>c)Conduct and compare Different Feature Vectors</b><br></h3>
<h3><b>1)FV1: Data => NLP => TF==> Feature Vector:</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/tfnlp.JPG" width=650/><br><br>
<h3><b>2)FV2: Data => NLP => TFIDF => Feature Vector :</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/nlptfidf.JPG" width=650/><br><br>
<h3><b>3)FV3: Data => TFIDF  => Feature Vector</b><br></h3>
Here we are choosing our dataset, on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/tfidf.JPG" width=650/><br><br>
<h3><b>d)Conduct and compare the followingClassification Algorithms using different feature vectors (FV1, FV2, FV3)</b><br></h3>
<h3><b>1)Random Forest:</b><br></h3>
Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. Random decision forests correct for decision trees' habit of overfitting to their training set.<br>
<h3><b>a)FV1: Data => NLP => TF==> Feature Vector:</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/rftf.JPG" width=650/><br><br>
<h3><b>b)FV2: Data => NLP => TFIDF => Feature Vector :</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/rf.JPG" width=650/><br><br>
<h3><b>c)FV3: Data => TFIDF  => Feature Vector</b><br></h3>
Here we are choosing our dataset, on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/rfnonlp.JPG" width=650/><br><br>
<h3><b>2)Naïve Bayes </b><br></h3>
In machine learning, naive Bayes classifiers are a family of simple probabilistic classifiers based on applying Bayes' theorem with strong (naive) independence assumptions between the features.
Naive Bayes has been studied extensively since the 1950s. It was introduced under a different name into the text retrieval community in the early 1960s, and remains a popular (baseline) method for text categorization, the problem of judging documents as belonging to one category or the other (such as spam or legitimate, sports or politics, etc.) with word frequencies as the features. With appropriate pre-processing, it is competitive in this domain with more advanced methods including support vector machines. It also finds application in automatic medical diagnosis.<br>
<h3><b>a)FV1: Data => NLP => TF==> Feature Vector:</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/nbtf.JPG" width=650/><br><br>
<h3><b>b)FV2: Data => NLP => TFIDF => Feature Vector :</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/nb.JPG" width=650/><br><br>
<h3><b>c)FV3: Data => TFIDF  => Feature Vector</b><br></h3>
Here we are choosing our dataset, on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/nbnonlp.JPG" width=650/><br><br>
<h3><b>3)Decision Tree</b><br></h3>
A decision tree is a decision support tool that uses a tree-like graph or model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility. It is one way to display an algorithm.
Decision trees are commonly used in operations research, specifically in decision analysis, to help identify a strategy most likely to reach a goal, but are also a popular tool in machine learning.<br>
<h3><b>a)FV1: Data => NLP => TF==> Feature Vector:</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/dttf.JPG" width=650/><br><br>
<h3><b>b)FV2: Data => NLP => TFIDF => Feature Vector :</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/dt.JPG" width=650/><br><br>
<h3><b>c)FV3: Data => TFIDF  => Feature Vector</b><br></h3>
Here we are choosing our dataset, on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/dtnonlp.JPG" width=650/><br><br>
<h3><b>Take Home Question</b><br></h3>
<h3><b>a.Using two datasets 1)Your own data2)Yahoo! Answer data (The training datacontains 2,698 questions, already labeled with one of the following 7 categories. The test datacontains 1,874 questions that are unlabeled) Questions into one of the following 7 categories:1)Business&Finance2)Computers&Internet3)Entertainment&Music4)Family&Relationships5)Education&Reference6)Health7)Science&Mathematics</b><br></h3>
<h3><b>a)Choose your dataset</b><br></h3>
The news dataset and Yahoo dataset has been chosen for this assignment.<br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/news.JPG" width=650/><br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/yahoo.JPG" width=650/><br><br>
<h3><b>b)Conduct  and compare K-Means vs LDA</b><br></h3>
<h3><b>K-Means:</b><br></h3>
k-means clustering is a method of vector quantization, originally from signal processing, that is popular for cluster analysis in data mining. k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells.<br>
<h3><b>Output :</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/kmallop.JPG" width=650/><br><br>
<h3><b>LDA :</b><br></h3>
In natural language processing, latent Dirichlet allocation (LDA) is a generative statistical model that allows sets of observations to be explained by unobserved groups that explain why some parts of the data are similar.<br><br>
<h3><b>Output :</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/ldaop.JPG" width=650/><br><br>
<h3><b>c)Conduct and compare Different Feature Vectors</b><br></h3>
<h3><b>1)FV1: Data => NLP => TF==> Feature Vector:</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/tfidf.JPG" width=650/><br><br>
<h3><b>2)FV2: Data => NLP => TFIDF => Feature Vector :</b><br></h3>nlptfidf
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/tfnlp.JPG" width=650/><br><br>
<h3><b>3)FV3: Data => TFIDF  => Feature Vector</b><br></h3>
Here we are choosing our dataset, on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/nlptfidf.JPG" width=650/><br><br>
<h3><b>d)Conduct and compare the followingClassification Algorithms using different feature vectors (FV1, FV2, FV3)</b><br></h3>
<h3><b>1)Random Forest:</b><br></h3>
Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. Random decision forests correct for decision trees' habit of overfitting to their training set.<br>
<h3><b>a)FV1: Data => NLP => TF==> Feature Vector:</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/rfnonlp.JPG" width=650/><br><br>
<h3><b>b)FV2: Data => NLP => TFIDF => Feature Vector :</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/rftf.JPG" width=650/><br><br>
<h3><b>c)FV3: Data => TFIDF  => Feature Vector</b><br></h3>
Here we are choosing our dataset, on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/rf.JPG" width=650/><br><br>
<h3><b>2)Naïve Bayes </b><br></h3>
In machine learning, naive Bayes classifiers are a family of simple probabilistic classifiers based on applying Bayes' theorem with strong (naive) independence assumptions between the features.
Naive Bayes has been studied extensively since the 1950s. It was introduced under a different name into the text retrieval community in the early 1960s, and remains a popular (baseline) method for text categorization, the problem of judging documents as belonging to one category or the other (such as spam or legitimate, sports or politics, etc.) with word frequencies as the features. With appropriate pre-processing, it is competitive in this domain with more advanced methods including support vector machines. It also finds application in automatic medical diagnosis.<br>
<h3><b>a)FV1: Data => NLP => TF==> Feature Vector:</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/nbnonlp.JPG" width=650/><br><br>
<h3><b>b)FV2: Data => NLP => TFIDF => Feature Vector :</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/nbtf.JPG" width=650/><br><br>
<h3><b>c)FV3: Data => TFIDF  => Feature Vector</b><br></h3>
Here we are choosing our dataset, on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/nb.JPG" width=650/><br><br>
<h3><b>3)Decision Tree</b><br></h3>
A decision tree is a decision support tool that uses a tree-like graph or model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility. It is one way to display an algorithm.
Decision trees are commonly used in operations research, specifically in decision analysis, to help identify a strategy most likely to reach a goal, but are also a popular tool in machine learning.<br>
<h3><b>a)FV1: Data => NLP => TF==> Feature Vector:</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/dtnonlp.JPG" width=650/><br><br>
<h3><b>b)FV2: Data => NLP => TFIDF => Feature Vector :</b><br></h3>
Here we are choosing our dataset then performing CoreNLP operations on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/dttf.JPG" width=650/><br><br>
<h3><b>c)FV3: Data => TFIDF  => Feature Vector</b><br></h3>
Here we are choosing our dataset, on that we are calculating term frequency and inverse document frequency to extract the feature vectors.<br><br>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/dtn.JPG" width=650/><br><br>
<h3><b>NaiveBayes Vs RandomForest Vs DecisionTree</b><br></h3>
Decision Tree Easy to interpret and explain. They easily handle feature interactions and they’re non-parametric, so you don’t have to worry about outliers or whether the data is linearly separable (e.g., decision trees easily take care of cases where you have class A at the low end of some feature x, class B in the mid-range of feature x, and A again at the high end). One disadvantage is that they don’t support online learning, so you have to rebuild your tree when new examples come on. Another disadvantage is that they easily overfit, but that’s where ensemble methods like random forests (or boosted trees) come in.<br>
Random Forest The random forest starts with a standard machine learning technique called a “decision tree” which, in ensemble terms, corresponds to our weak learner. In a decision tree, an input is entered at the top and as it traverses down the tree the data gets bucketed into smaller and smaller sets. For details see here, The random forest (see figure below) takes this notion to the next level by combining trees with the notion of an ensemble.<br>
NaiveBayes Super simple, you’re just doing a bunch of counts. If the NB conditional independence assumption actually holds, a Naive Bayes classifier will converge quicker than discriminative models like logistic regression, so you need less training data. And even if the NB assumption doesn’t hold, a NB classifier still often does a great job in practice. A good bet if want something fast and easy that performs pretty well. Its main disadvantage is that it can’t learn interactions between features (e.g., it can’t learn that although you love movies with Brad Pitt and Tom Cruise, you hate movies where they’re together).<br>

<h3><b>Accuracy Comparsion</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/comp.PNG" width=650/><br><br>
<h3><b>Q&A System</b><br></h3>
<h3><b>Question 1</b><br></h3>
<h3><b>We have used kmeans algorithm to group similar elements together and the ngram approach has been integrated to get the full name of the person.</b><br></h3>
<h3><b>Program</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/ques1.PNG" width=650/><br><br>
<h3><b>Output</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/ques1ans.PNG" width=650/><br><br>
<h3><b>Question 2</b><br></h3>
<h3><b>In the given dataset, clustering is done and based on the question clustering is performed.</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/ques2.PNG" width=650/><br><br>
<h3><b>Output</b><br></h3>
<img src="https://github.com/SadanandKallakuri/KDM_Summer2017/blob/master/Lab%20Assignment%205-%20Machine%20Learning(Clustering%20and%20Classification%20)/Documentation/ques2ans.PNG" width=650/><br><br>

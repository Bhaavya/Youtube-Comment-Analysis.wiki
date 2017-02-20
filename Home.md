
Abstract:
VidRank is a unique video ranking engine that ranks a list of 600 videos, by using sentiment analysis of video comments. VidRank ranks videos based on relevance and the overall sentiment of viewers to the videos. Our engine is dependent on the comments provided by viewers. We extracted approximately 40000 comments for around 600 videos on Youtube and for each of the 600 videos, we did a sentiment analysis on every comment.  Then we would assign a score for that comment and compute the total sentiment score for a particular video with the scores of all the comments for that video. The comments provided by viewers allows us to develop an algorithm to rank the overall sentiment of viewers towards a video. Users can use our engine to search for a videos in a specific categories. First, we will use relevance to rank the relevant videos and then assign boosts to videos based on their respective sentiment scores. We will then re-rank the videos accordingly and return the result.

Introduction:
The idea of the VidRank comes from our interest in sentiment analysis. We would like to extend our interest into a something applicable. Therefore we decided to analyze the sentiments of various youtube comments and use the results to predict whether the user likes the video. If many user likes the video, then it is  strong indication that the video is very good. Therefore it is a video that we would recommend a user to watch. Therefore our system returns a ranked list of videos according to relevance and our recommendation based on the comments of viewers of those videos. Right now, there isn’t really a video ranking system that returns videos ranked based on relevance and the sentiment of viewers to those videos.

Related work:
There are some existing websites out there that ranks videos by topic. A popular website would be the youtube ranking system. Youtube is one of the most popular video database. Users go onto youtube and search for videos by using the keywords, that include genre, or title of interested videos. Then youtube would rank the videos that match the keywords by relevance coupled with the number of views, number of likes, and the number of comments. However, this could be misleading as videos that have a higher number of views might not be better. Videos might have more views because it was uploaded much longer, or because the video has a lot of links on other websites that redirect to the video. This could be a limitation to Youtube’s search engine. Our engine, like youtube’s search engine, requires users to enter a certain keyword before it can recommend videos for the user and the most of the videos returned are already organized into predefined categories like Genres. However, what sets our system apart from Youtube search engine is that we assign boosts to videos based on the overall attitude/sentiment of viewers towards the video. We extract relevant videos from the relevant categories and rank them by relevance boosted with the overall sentiment of viewers to those videos.

Problem Definition:

Youtube Search engine ranks videos without taking into consideration the sentiment of viewers towards the videos. A video that received my positive feedbacks from viewers might not make it to the top of the ranked list as it might not have as many views, likes, or comments compared to others. However, it is problematic to simply discount that particular video. Thus it would be ideal if we can take into account the overall attitude of the viewers towards a video. Thus, this results in ranking the videos more qualitatively, rather than quantitatively.

Methods:

Populating Database:
Our first step would be finding an efficient way to crawl comments for a variety of Youtube videos and populate our database of videos and comments.We used php based scripts and Tubekit toolkit for crawling. We basically crawled roughly 600 videos in different categories, like tutorials, music videos, vlogs, funny videos, for a total of approximately 40000 comments for these videos from Youtube. Then we created an index for this dataset. We had 2 SQL tables to store our crawled data. We had a table that has the video’s url as the key. For each key, we stored the videos’ title, description,  rating and number of comments. In the other table, the url and comment forms a tuple. Therefore, for each video, we might have multiple tuples in the table, one tuple for each comment. For example 1 tuple might look like <https://www.youtube.com/watch?v=5L1qemKyUKA, “waste of my time”> and another tuple might look like <https://www.youtube.com/watch?v=5L1qemKyUKA, “This tutorial is good”>. Another dataset that we need for our project is a dictionary of words. We created 2 text files, one for words that has a positive sentiment and another for words that has a negative sentiment. We found many dictionaries online that include a list of positive and negative words like Wordnet and Bing Liu’s resources. We would combine these dictionaries to build our own dictionary that includes terms frequently used on social media. We basically wrote a python script that went through each dictionary, and If we encounter a word that is not in our own dictionary then we would add the word to our own dictionary. For example, if our dictionary consists of <“good”, “great”, “well”> and we encounter the word “great” again, we would not add it to the dictionary, since it is already included in the dictionary. However, if the next word that we  encounter is “best”, then we would add it to the dictionary of positive words.We only considered adjectives and adverbs while building this dictionary.

Implementing sentiment analyzer:

The next step is to assign a score to each videos. For the list of videos, we want to predict the overall sentiment of the viewers towards that video. Thus, the higher the assigned score, the higher the video should be ranked. The approach that we adopted is to calculate the number of occurrence of positive and negative words that appeared in the comments for a video. For each comment, we would assign a score to it. The way we assign a score to a comment to that we go through each word in the comment and look up that specific word in the dictionary. If the word is found in the list of positive words, we would add 1 to the score, else if it is found in the list of negative words, we would deduct 1 from the score. We also take care of the negation phrases; if a sentiment word is preceded by a ‘not’, we reverse the sign of count to be added. We initially thought of stemming the words to produce its “root” form. For example if we encounter the word “computing” in a comment, we would look for the stemmed form, “compute”, in the dictionary. However we realized that almost all of the positive/negative sentiment words in our dictionary are adjectives, like “good”, “bad”, and “great”.  Adjectives do not often appear in other derived forms. Therefore, we did not stem the words in the comments before looking it up in our dictionary.

Therefore, the score for each comment is generated by this formula:
score of comments = number of positive sentiment words - number of negative  sentiment words
After generating a score for each comments, we would calculate the overall score for the video, by summing the score of each comment for that particular video. However there possesses a major flaw in this method of calculation. For example, consider 2 videos, video A and video B. If A has 10 comments that say it is good, where each comment as a score of 1, then the overall score of video A would be 1+1+1+1+1+1+1+1+1+1=10. Whereas if B has 1 single comment like “This video is very good. Trust me it is good good good good good good good good good!!!”, then video B would also have a score of 10. However, it would be reasonable to assume that video A should be ranked higher than video B as more people agree that video A is good. Therefore we decided to boost the score of videos that has more viewers agreeing that the video is good. Therefore we would compute the number of comments that has a positive sentiment towards the video and take the inverse of that. This would also apply to videos where viewers have an overall negative sentiment towards it.

Therefore to compute the overall score of the video, we will compute that using this formula:
	score of video = ∑ scores of positive comments / (1/countp) + 
  ∑ scores of negative comments for that video / (1/countn) 
countp= number of positive comments and countn = number of negative comments
If count is big, there are many comments that agreeing that the video is good/bad, then 1/count will be small. Therefore the sum divided by (1/count) will be smaller than 1. Therefore we are boosting the scores of videos that have more comments agreeing that the video is good and further lowering the scores of videos that have more comments agreeing that the video is bad. As you can see from this formula, the scale that we boost/reduce the score of each video by is entirely dependent on the number positive/negative comments. Therefore the higher the number of positive comments, the higher the score of that video, and the higher the number of negative comments, the lower the score of that video.

We then  further normalize the score by dividing the score of a video by the total number of comments for that video. Our reasoning was to assign a higher score to videos that have a larger percentage of the viewers agreeing that it is a good video and a lower score to videos that have a larger percentage of the viewers agreeing that it is a bad video. Consider the case where video A has 5 comments and 1 viewer has a positive sentiment towards the video, while video B has 10000 comments and only 1 viewer has a positive sentiment. Therefore even though both videos have the same score, 1/(1/1) = 1, video A should probably rank higher as a higher percentage of viewers has a positive sentiment towards A. Therefore after normalizing the score by the total number of comments, video A would have a score of 1/(5/1) = ⅕, while video B would have a score of 1/(10000/1) = 1/10000. Thus A would rank higher than B. This is based on the assumption that the number of views is proportional to the the number of comments. Therefore we divided the the score by len, which is the total number of comments for a video.
score of video = (∑ score of positive comments) / (len/countp) +    
  (∑ score of negative comments) / (len/countn) 
Even the score that we obtain for each video might be greater than 1, it allows us the rank the videos according to the overall sentiment of viewers towards them.

We also tried sentiment analysis with the python textblob library. We analyzed each sentence in each comment and then took an average of all the sentence sentiment polarities to determine the sentiment of the comment. We then took the average of all the comment sentiment polarities for a video to determine the sentiment polarity of the video.
We stored this information in another SQL table.

Evaluation
We indexed all the videos along with their sentiment scores in ElasticSearch. We used the english analyzer for title and description fields of the videos. Using both the sentiment analysis frameworks, we evaluated the NDCG@10 scores for 10 queries. 
We tried several queries. First we generated the results using normal elasticsearch scoring. Then we sorted the result using relevance and sentiment polarity in descending order. Then we used a bool query with should clause providing a positive boost to results with sentiments greater than a threshold value, and a negative boost to results with sentiments lesser than a threshold value. A high positive boost was also provided to ensure that the results as relevant.
Highest polarity achieved using textblob was about 0.6 and lowest was -0.3.For our dictionary based analysis, highest score was about 110 and lowest score was -15. Giving a too high/low threshold value generates results similar to the query without any boost as there are either too many or too little documents that satisfy the should clauses.
Query used:
{
 "query":
 {
   "bool" : {
    
     "should" : [
       {
         
       "match": {
         "title":{“query”: "php AND tutorial"
	“boost”:6}
        
     }},
      {"match": 
         {"description":{“query ": “php AND tutorial", 
	“boost”:6}
       
       
     }},
        { "range" : {
           "sentiment" : {
             "boost" : 5,
             "gte" : "0.4"
           }
         }
       },
       {
         "range" : {
           "sentiment" : {
             "boost" : 4,
             "gte" : "0.3"
           }
         }
       },
       {
         "range" : {
           "sentiment" : {
             "boost" : 3,
             "gte" : "0.2"
           }
      }},
       "range" : {
           "sentiment" : {
             "boost" : 3,
             "lte" : "-0.2"
           }}

     ]
   }}}








NDCG@10 for scores assigned using textblob library 

Query	Without boost	Boost videos having more positive sentiment score
php tutorial	0.768	0.836
taylor swift songs	0.861	0.955
funny videos	0.617	0.784
zoella vlogs	0.754	0.693

NDCG@10 for scores assigned using our dictionary

Query	Without any boost	Boost videos having more positive  sentiment score
php tutorial	0.768	0.883
taylor swift songs	0.861	0.741
funny videos	0.617	0.696
zoella vlogs	0.754	0.780

Conclusion and future works

We noticed that neither of the two analysers performed better in every category. However, both the systems did well on tutorial videos because we found that there were much less spams on tutorials. Thus, it can be a highly useful tool to for learners to judge the quality of youtube tutorials. The textblob analyzer works better on songs and entertainment videos because it uses Naive Bayes classifier trained on a dataset of movie reviews. This suggests that if use machine learning methods on trained youtube comments in each category like music, sports, and vlogs we can provide better results depending on the category of videos.

There are a few other considerations: 
With our sentiment analysis, there exists false positives comments like
“I wasted my time watching this video where I could be enjoying the sunshine of this great countryside” This is a false positive as a positive sentiment word “great” appeared in the comment, even though it is not really referring to the video.

Our sentiment analyser also does not catch phrases like “wasted my time ”. Since wasted is not really a negative sentiment word, it does not exist in my dictionary of positive and negative sentiment words. Therefore if we encounter a comment like “I wasted my time watching his video”, our analyzer would treat this as a neutral comment when in fact it has a negative sentiment.

Some of the comments are actually commenting on others’ comments rather than the video itself. However, our analyzer isn’t able to differentiate between comments to a video and comments replying to others’ comments. For example:
“I like this video. It is great. Another tutorial would be "PHP Tutorial 1 - Introduction (PHP For Beginners)” ”
		“Ya, I like that video too”
In the example above, our analyzer finds 2 positive sentiment comments. However the second comment should not count as a positive sentiment comment as itis commenting on other’s comment. Therefore, we also need to perform natural language processing to infer the context of the comments. Comments might be commenting on comments and be irrelevant to the videos and we would not want to include that in our video score. Another reason why we need NLP is that people easily diverges off topics in their comments. It is often the case where people diverges off to a discussion that is not relevant to the video. Therefore we need to infer the context of their comments to provide an accurate prediction of the sentiment.

We also didn’t take the popularity of comment into consideration while counting the scores. Popular comments (i.e. comments with a lot of likes) could voice the opinion of a greater audience. However it could potentially be a spam too. Identifying spam is another area of development. 
We also weighted our scores based on the percentage of positive/negative comments and did not consider other factors. We assumed that if all comments are positive out of a few number of comments, the video should be considered relevant, while in reality, number of comments is also an estimate of the quality of the video.
Also, dictionary based method does not handle context-dependent words well e.g. a long tutorial could be boring whereas a long entertaining video could be desirable. Again, machine learning based analyser for each category of videos will help solve this problem. Also, capturing the tone and expression of the comment depends on a lot of other things like emoticons, punctuation marks and common knowledge (to identify sarcasm). Sarcasm like “This video is so good ….” isn’t catched by our sentiment analyzer. There is a high chance that this comment is sarcastic and it actually meant that the video was bad, but our analyzer would actually classify this comment as positive and give it a score of 1.

We can also add a feedback system to evaluate our results continuously and improve the results. On such social media platforms, it is important that we upgrade our systems periodically to analyse the sentiments based on the latest lingo and trends.

Task Division:
Bhavya: Crawled roughly 600 Youtube videos and approximately 40000 video comments
	 Indexing crawled data into SQL tables. This provided easy access to data
	 Scored videos with existing python library
	 Scored videos with dictionary 
 Experimented with different Elastic Search queries to boost scores of videos based       
 on their respective sentiment score. 
	 Researched Machine learning techniques to classify sentiments of comments 
	 Wrote report

Henry: Generated Dictionary of positive and negative words
	Experimented with existing python sentiment analysis libraries
	Scored videos with dictionary
	Indexed data (indexed our own collection of pages into Elastic Search)
	Experimented with different Elastic Search queries to boost scores of videos based on 		their respective sentiment score. 
Generated NDCG scores for 4 test queries 
	Researched Machine learning techniques to classify sentiments of comments
	Wrote report

Citations:
1.	Douglas R.Rice, Christopher Zorn:
Corpus Based Dictionaries for Sentiment Analysis of Specialized Vocabularies
http://www.kenbenoit.net/pdfs/NDATAD2013/Rice-Zorn-LSE-V01.pdf
    2.  Stefan Siersdorfer, Sergiu Chelaru, Wolfgang Nejdl, Jose San Pedro :
How useful are your comments?- Analyzing and Predicting Youtube Comments and Comment Ratings
http://www.l3s.de/~siersdorfer/sources/2010/wfp0542-siersdorfer.pdf
     3. Smitashree Choudhary, John G.Breslin :
User Sentiment Detection: A Youtube use Case
http://www.johnbreslin.org/files/publications/20100831_aics2010.pdf
      4. Tubekit Documentation:
http://www.tubekit.org/tools.php 
       5.Textblob documentation:
http://textblob.readthedocs.org
     6.Bing Liu: Sentiment Analysis and Opinion Mining
http://www.cs.uic.edu/~liub/FBS/SentimentAnalysis-and-OpinionMining.pdf



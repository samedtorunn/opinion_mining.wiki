
What Opinion Miner does is to get posts about a keyword(s) queried by the user from Reddit. And rate the content of the post according to its polarization score as **positive, neutral or negative**. 

# Methodology

Until a post is fetched and scored by the Opinion Miner, it simply passes through the steps mentioned below in summary,

1. Using Reddit API, necessary credentials and PRAW, a query (user-defined) is made in Reddit. This involves the search for the keyword in all the subreddits, checking if a subreddit exists on that keyword, and get the posts on that query.
2. Opinion Miner gets the post titles and post content to rate. However, if there is no sentence in the content of a post, it is not included in rating since it may create noise on the overall analysis and distort the accuracy in favor of opposite sentiment.
3. After the post title and content is fetched, data is preprocessed by the Opinion Miner's functions. Here, before starting the analysis, Opinion Miner corrects the spelling mistakes in the content using TextBlob. Then, it splits the sentences into array of noun phrases, via the noun phrase extraction function that is provided by spaCy. Plus, emojis in the content are extracted and scored to be added in the overall sentiment analysis of the post.
4. In the fourth step, extracted noun phrases are scored by TextBlob depending on their polarization scores. However, here, to prevent noisy and inaccurate scoring, subjectivity score criteria is applied. If the score comes with a low subjectivity, it may not be easy to determine its tone. Therefore, high subjectivity (greater than 0.7) in the posts are searched. After a sentiment score array is created, emoji scores are added into this array, and the average score in the list is calculated.
5. Depending on the average score being negative, positive or zero, the sentiment score is given for each post. Posts are labeled as their sentiments.



# MVP
1. Single screen iOS application with text input field for Twitter handle input.
2. Application returns recent (100 tweets) word usage data for the requested twitter handle, given a valid input.
* strip stopwords
* impactful keywords only with counts (dictionary, csv)
* total distinct word count

# Product Backlog
### High Priority
* MeanTweets API <> Twitter API
  * GET request endpoint in Flask
  * If request returns None, alert user to invalid handle, other wise return: 
    * Tweet count
    * Distinct word count
    * Word usage dictionary
* Mobile Application that consumes data from MeanTweets API GET endpoint
* AWS hosting with persistent storage (s3)

### Medium Priority
* Purchase MeanTweets domain (meantweets.com)
* Dynamic searchbar dropdown to autofill handles
* Improved data processing 
  * Sentiment Analysis
  * hashtag usage
  * retweet count
* Containerize application
* Implement SSL for API
* Pull queried user's image for display

### Low Priority
* Research scalable architecture for high availability 
* Word Cloud
* MeanTweets Website
  * User stories and demos
* Use additional data from Twitter (other than text) to inform characterizations
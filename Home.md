- [Terminologies]()
    - [Review]()
    - [Channel]()
    - [Sentiment]()
    - [Category]()
    - [Parsed Review]()
    - [Processed Review]()
- [Fawkes Pipeline]()
    - [Fetching Data]()
    - [Parsing Data]()
    - [Run algorithms]()
    - [Storing Data]()
    - [Data Viz]()
- [Fetching Data]()
    - [Twitter]()
    - [App. Store]()
    - [Play Store]()
    - [Google Sheets]()
    - [Salesforce]()
- [Parsing Data]()
- [Running Algorithms]()
    - [Sentiment Analysis]()
    - [Categorization]()
    - [Summarization]()
- [Storing Data]()
    - [Elastic Search]()
    - [S3]()
- [Data Viz]()
    - [Kibana]()


# Terminologies

[Fawkes] is primarily designed around user reviews and the analysis on the user reviews. The terminologies therefore revolve around that. That being said, [Fawkes] can be used on any text based data set which require sentiment analysis, categorization or summarization.

## Review

Any piece of feedback that the user leaves behind is what we call as a [review]. The most basic form of a [review] is a JSON object with a [`message`]() and a [`time-stamp`]()

Below is an example of how a user [review] might look like. Here the field **content** is the [`message`]() and **updated** is the [`time-stamp`]()

```json
{
    "updated": "2020-03-15 14:13:17",
    "rating": 5,
    "version": "7.1.0",
    "content": "I just heard about this budgeting app. So I gave it a try. I am impressed thus far. However I still can\u00e2\u20ac\u2122t add all of my financial institutions so my budget is kind of skewed. But other that I can say I\u00e2\u20ac\u2122m more aware of my spending"
}
```

A [review] can have as many additional fields and [Fawkes] doesn't care much about them.

**NOTE:** The additional fields are however preserved throughout the life cycle of a [review] so that the data is not lost.

- [`message`]() - Any string
- [`time-stamp`]() - Any date-time or date object. Supported formats include:
    - [ISO Date Time Format]
- [`rating`]() (Optional) - Number/Decimal

## Channel

A [channel] is any source from where a bunch of user review's can be obtained. Most channels integrated into [Fawkes] have an API endpoint exposed through which data is fetched. The currently supported channel in [Fawkes] are:

- [App. Store]
- [Play Store]
    - [Reviews: List API]
- [Twitter]
    - [Twitter Search API]
- [Salesforce]
- [Splunk]
- Raw CSV files (No API required)
- Raw JSON files (No API required)

## Sentiment

Sentiment of a [review] tells us what was the user emotion which is embedded in text. We use the popular Natural Language Processing library, [NLTK Vader] to do the sentiment analysis.

Sentiment output returned looks like this:

```json
{
    "neg": 0.0,
    "neu": 0.928,
    "pos": 0.072,
    "compound": 0.4767
}
```

The compound value tells us the overall sentiment.
- Compound > 0 means Positive Review 😊
- Compound < 0 means Negative Review 🙁
- Compound = 0 means Neutral Review 😐

## Category

A [review] can be classified/bucketed/grouped into different categories based on what the user is talking about. This is one of the core elements of analyzing user reviews as it helps to get insights on what pain points the users have and the current trend of the application itself.

## Parsed Review

Fawkes starts with a [review] in the raw format and then goes through a series of transformations. The first step is to parse the user review and convert it to a single format.

For eg. the a review becomes:

```diff
--- a/data/sample-mint-appstore-raw-feedback.json
+++ b/processed-data/sample-mint-parsed-integrated-review.json
@@ -1,8 +1,15 @@
 [
     {
-        "updated": "2020-03-15 14:13:17",
-        "rating": 5,
-        "version": "7.1.0",
-        "content": "I just heard about this budgeting app. So I gave it a try. I am impressed thus far. However I still can\u00e2\u20ac\u2122t add all of my financial institutions so my budget is kind of skewed. But other that I can say I\u00e2\u20ac\u2122m more aware of my spending"
+        "app": "sample-mint",
+        "timestamp": "2020/03/15 14:13:17",
+        "message": "I just heard about this budgeting app. So I gave it a try. I am impressed thus far. However I still cant add all of my financial institutions so my budget is kind of skewed. But other that I can say Im more aware of my spending",
+        "channel-type": "appstore",
+        "properties": {
+            "updated": "2020-03-15 14:13:17",
+            "rating": 5,
+            "version": "7.1.0",
+            "content": "I just heard about this budgeting app. So I gave it a try. I am impressed thus far. However I still can\u00e2\u20ac\u2122t add all of my financial institutions so my budget is kind of skewed. But other that I can say I\u00e2\u20ac\u2122m more aware of my spending"
+        },
+        "hash-id": "bd488c4c04431bdd8fb7ddb5dcf84d7a8b0479e2"
     }
 ]
```

## Processed Review

# Fawkes Pipeline

## Fetching Data
## Parsing Data
## Run algorithms
## Storing Data
## Data Viz

# Fetching Data

## Twitter
## App. Store
## Play Store
## Google Sheets
## Salesforce

# Parsing Data

# Running Algorithms

## Sentiment Analysis
## Categorization

# Storing Data

## Elastic Search
## S3

# Data Viz

## Kibana

[Fawkes]: #
[review]: #review
[channel]: #channel
[sentiment]: #sentiment

[ISO Date Time Format]: https://en.wikipedia.org/wiki/ISO_8601
[App. Store]: https://www.apple.com/ios/app-store
[Play Store]: https://play.google.com/store
[Twitter]: https://twitter.com
[Salesforce]:https://www.salesforce.com
[Splunk]: https://www.splunk.com/

[NLTK Vader]: https://www.nltk.org/_modules/nltk/sentiment/vader.html

[Twitter Search API]: https://developer.twitter.com/en/docs/tweets/search/overview
[Reviews: List API]: https://developers.google.com/android-publisher/api-ref/reviews/list

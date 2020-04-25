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
- [Fawkes Config]()
    - [Top Level Configs]()
    - [Channel Related Configs]()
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
    - [Slack]()
- [Data Viz]()
    - [Kibana]()


# Terminologies

[Fawkes] is primarily designed around user reviews and the analysis on the user reviews. The terminologies therefore revolve around that. That being said, [Fawkes] can be used on any text based data set which require sentiment analysis, categorization or summarization.

## Review

Any piece of feedback that the user leaves behind is what we call as a [review]. The most basic form of a [review] is a JSON object with a [`message`] and a [`time-stamp`]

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

Fawkes starts with a [review] in the raw format and then goes through a series of transformations. The first step is to parse the user review and convert it to a single format ([`unified json`]).

## Processed Review

After a review is parsed and converted to [`unified json`] its ready to be run through different algorithms like:
- Sentiment analysis
- Categorization
- Summarization

All the algorithms run only on the processed-data.

# Fawkes Config

[Fawkes] requires a configuration file to tell it about the different levers which can be configured. Below is the list of all configuration items.

## Top Level Configs

Top Level Configs are configurations for the entire application.

<table>
    <tr>
        <th>Config Key Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>app</code></a></td>
        <td>App. Name</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>elastic-search-index</code></a></td>
        <td>The elastic search index to upload data to.</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>lifetime-rating-elastic-search-index</code></a></td>
        <td>The elastic search index to upload the lifetime ratings. It needs to uploaded to a different index because it does not follow the lifecycle of a normal REVIEW.</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>app-logo</code></a></td>
        <td>The URL for the logo of the app.</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>email-time-span</code></a></td>
        <td>The time filter in days to use for sending summary emails.</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>bug-feature-file</code></a></td>
        <td>The file which contains the weight and keywords for categorizing the user feedback to bugs/features.</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>topic-keywords-file</code></a></td>
        <td>The file which contains the weight and keywords for categorizing the user feedback to different categories.</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>algorithm-days-filter</code></a></td>
        <td>The filter in days to apply to filter out the feedbacks. This will be applied while parsing, running algorithms etc.</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>email-subject-name</code></a></td>
        <td>The subject name for the summary emails.</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>email-list</code></a></td>
        <td>The list of email addresses to send the summary email.</td>
    <tr>
        <td><a href="#app-level-configs"><code>sendgrid-api-key</code></a></td>
        <td>We use <a href="https://sendgrid.com/">Sendgrid</a> to send emails. The API key goes here.</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>slackbot-run-interval</code></a></td>
        <td>The time interval to filter the feedbacks to send to the slack channel.</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>slack-hook-url</code></a></td>
        <td>The slack web-hook used to send the slack notifications.</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>slack-channel</code></a></td>
        <td>The name of the slack channel</td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>jira</code></a></td>
        <td>
            <pre lang="json">
{
  "project-id": "project-id",
  "story-issue-type": "12",
  "bug-issue-type": "1",
  "base-url": "base-url"
}
            </pre>
        </td>
    </tr>
    <tr>
    <td>
    </td>
    <td>
    <pre lang="json">
        {
            "category": {
                "Notification": []
            },
            "keywords": {
                "crash": ["@slack-user-name"]
            }
        }
    </pre>
    </td>
    </tr>
    <tr>
        <td><a href="#app-level-configs"><code>review-channels</code></a></td>
        <td>List of channel configs.</td>
    </tr>
</table>

## Channel Related Configs

# Fawkes Pipeline

## Fetching Data

## Parsing Data

For eg. below a review gets parsed from:

```diff
--- a/data/sample-mint-appstore-raw-feedback.json
+++ b/processed-data/sample-mint-parsed-integrated-review.json
@@ -1,8 +1,15 @@
 [
     {
-        "updated": "2020-03-15 14:13:17",
-        "rating": 5,
-        "version": "7.1.0",
-        "content": "I just heard about this budgeting app..."
+        "app": "sample-mint",
+        "timestamp": "2020/03/15 14:13:17",
+        "message": "I just heard about this budgeting app...",
+        "channel-type": "appstore",
+        "properties": {
+            "updated": "2020-03-15 14:13:17",
+            "rating": 5,
+            "version": "7.1.0",
+            "content": "I just heard about this budgeting app..."
+        },
+        "hash-id": "80fef64b36bd5e33df7686ab9e362bda04a646df"
     }
 ]
```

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

[`unified json`]: #
[`message`]: #
[`time-stamp`]: #

[ISO Date Time Format]: https://en.wikipedia.org/wiki/ISO_8601
[App. Store]: https://www.apple.com/ios/app-store
[Play Store]: https://play.google.com/store
[Twitter]: https://twitter.com
[Salesforce]:https://www.salesforce.com
[Splunk]: https://www.splunk.com/

[NLTK Vader]: https://www.nltk.org/_modules/nltk/sentiment/vader.html

[Twitter Search API]: https://developer.twitter.com/en/docs/tweets/search/overview
[Reviews: List API]: https://developers.google.com/android-publisher/api-ref/reviews/list

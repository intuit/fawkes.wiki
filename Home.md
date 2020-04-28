- [Terminologies](#terminologies)
    - [Review](#review)
    - [Channel](#channel)
    - [Sentiment](#sentiment)
    - [Category](#category)
    - [Parsed Review](#parsed-review)
    - [Processed Review](#processed-review)
- [Fawkes Config](#fawkes-config)
    - [Top Level Configs](#top-level-configs)
    - [Channel Related Configs](#channel-related-configs)
- [Fawkes Pipeline](#fawkes-pipeline)
    - [Fetching Data](#fetching-data)
    - [Parsing Data](#parsing-data)
    - [Run algorithms](#run-algorithms)
    - [Storing Data](#storing-data)
    - [Data Viz](#data-viz)
- [CircleCI Integration]()
- [Glossary](#glossary)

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

All the algorithms run only on the parsed-data.

# Fawkes Config

[Fawkes] requires a configuration file to tell it about the different levers which can be configured. Below is the list of all configuration items.

**Kindly look at the [Sample Mint Config File](https://github.com/intuit/fawkes/blob/master/app/sample-mint-config.json)**

## Top Level Configs

Top Level Configs are configurations for the entire application.

<table>
    <tr>
        <th>Config Key Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>app</code></a></td>
        <td>App. Name</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>elastic-search-index</code></a></td>
        <td>The elastic search index to upload data to.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>lifetime-rating-elastic-search-index</code></a></td>
        <td>The elastic search index to upload the lifetime ratings. It needs to uploaded to a different index because it does not follow the lifecycle of a normal REVIEW.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>app-logo</code></a></td>
        <td>The URL for the logo of the app.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>email-time-span</code></a></td>
        <td>The time filter in days to use for sending summary emails.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>categorization-algorithm</code></a></td>
        <td>The categorization algorithm to use. Can be `text-match` for [Text Match] or `lstm-classifier` for [Deep Learning based Classification].</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>bug-feature-file</code></a></td>
        <td>The file which contains the weight and keywords for categorizing the user feedback to bugs/features.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>topic-keywords-file</code></a></td>
        <td>The file which contains the weight and keywords for categorizing the user feedback to different categories.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>algorithm-days-filter</code></a></td>
        <td>The filter in days to apply to filter out the feedbacks. This will be applied while parsing, running algorithms etc.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>email-subject-name</code></a></td>
        <td>The subject name for the summary emails.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>email-list</code></a></td>
        <td>The list of email addresses to send the summary email.</td>
    <tr>
        <td><a href="#top-level-configs"><code>sendgrid-api-key</code></a></td>
        <td>We use <a href="https://sendgrid.com/">Sendgrid</a> to send emails. The API key goes here.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>slackbot-run-interval</code></a></td>
        <td>The time interval to filter the feedbacks to send to the slack channel.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>slack-hook-url</code></a></td>
        <td>The slack web-hook used to send the slack notifications.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>slack-channel</code></a></td>
        <td>The name of the slack channel</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>jira</code></a></td>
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
    <td><a href="#top-level-configs"><code>slack-tags</code></a></td>
    <td>
    <pre lang="json">
{
  "category": {
    "Notification": ["@slack-user-name-1", "@slack-user-name-2"]
  },
  "keywords": {
    "crash": ["@slack-user-name-2"]
  }
}
    </pre>
    </td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>env-keys</code></a></td>
        <td>List of values to take from the environment variables. This will find and replace these keys in the configs with the values preesent in the corresponding environment variables.</td>
    </tr>
    <tr>
        <td><a href="#top-level-configs"><code>review-channels</code></a></td>
        <td>List of channel configs.</td>
    </tr>
</table>

## Channel Related Configs

There are a number of [channel]'s that can be added to [Fawkes]. Refer to those in the [channel] section. Each [channel] has a specific set of configuration that it needs and they are specified in [this section](#fetching-data)

# Fawkes Pipeline

## Fetching Data

In this section we will walkthrough on how to add different data sources to [Fawkes]. Each data source is specified by a JSON configuration object and has properties specific to the [channel] that we are fetching the [review] from.

There are some common configuration keys applicable for every channel. Those are listed below:

<table>
    <tr>
        <th>Config Key Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>
            <a href="#fetching-data">
                <code>
                    message-key
                </code>
            </a>
        </td>
        <td>The key in which the user review is present</td>
    </tr>
    <tr>
        <td>
            <a href="#fetching-data">
                <code>
                    timestamp-key
                </code>
            </a>
        </td>
        <td>The key in which timestamp is present</td>
    </tr>
    <tr>
        <td>
            <a href="#fetching-data">
                <code>
                    channel-type
                </code>
            </a>
        </td>
        <td>The type of the channel</td>
    </tr>
    <tr>
        <td>
            <a href="#fetching-data">
                <code>
                    channel-name
                </code>
            </a>
        </td>
        <td>A friendly name for the channel</td>
    </tr>
    <tr>
        <td>
            <a href="#fetching-data">
                <code>
                    timezone
                </code>
            </a>
        </td>
        <td>The timezone for the timestamp</td>
    </tr>
    <tr>
        <td>
            <a href="#fetching-data">
                <code>
                    file-type
                </code>
            </a>
        </td>
        <td>Can be either csv or json</td>
    </tr>
    <tr>
        <td>
            <a href="#fetching-data">
                <code>
                    weekly-summary
                </code>
            </a>
        </td>
        <td>Whether the reviews from the channel should be present in the weekly summary</td>
    </tr>
    <tr>
        <td>
            <a href="#fetching-data">
                <code>
                    is-channel-enabled
                </code>
            </a>
        </td>
        <td>Whether the channel is enabled for fetching, parsing etc.</td>
    </tr>
</table>

### Twitter

- Create a developer account in [Twitter]: https://developer.twitter.com/en/apply-for-access
- After creating the account you will get 4 things:
    - consumer-key
    - consumer-secret
    - access-token-key
    - access-token-secret

Add the above items to the configuration JSON.

The [Twitter] configuration file looks something like this:

```json
{
  "channel-type": "twitter",
  "channel-name": "twitter",
  "file-type": "json",
  "is-channel-enabled": true,
  "weekly-summary": true,
  "timestamp-key": "created_at",
  "timezone": "UTC",
  "message-key": "text",
  "consumer-key": "",
  "consumer-secret": "",
  "access-token-key": "",
  "access-token-secret": "",
  "twitter-handle-list": ["mint"],
  "twitter-handle-blacklist": ["@some-twitter-handle"]
}
```

### App. Store

Onboarding to [App. Store] is super simple and require only the App. Id in the [App. Store].

- Add your App. Id to the [`app-id`] field
- Change the country as applicable

The configuration for [App. Store] looks something like this:

```json
{
  "channel-type": "ios",
  "channel-name": "appstore",
  "file-type": "json",
  "is-channel-enabled": true,
  "weekly-summary": true,
  "timestamp-key": "updated",
  "timezone": "UTC",
  "message-key": "content",
  "app-id": "300238550",
  "country": "us"
}
```

### Play Store

Work in Progress!

### Google Sheets

- We fetch the google sheets given spreadsheet id and sheet id and then dump it into CSV
- Extract the `spreadsheetId` and the `sheet_id` from the URL
    - https://docs.google.com/spreadsheets/d/spreadsheetId/edit#gid=sheet_id
- Enable google drive API and Google Sheets API in google developer console. Check these APIs in OAuth consent screen
    - This will enable you to download a `client-secrets.json` file
    - Download and store it for future use. Specify the path in the `path-to-client-secrets` key in the config

The configuration for [Google Sheets] looks something like this:

```json
{
  "channel-type": "spreadsheet",
  "channel-name": "web",
  "file-type": "csv",
  "is-channel-enabled": true,
  "weekly-summary": true,
  "timestamp-key": "Timestamp",
  "timezone": "US/Pacific",
  "message-key": "Feedback",
  "spreadsheet-id": "abcdefgh",
  "sheet-id": 123456789,
  "path-to-client-secrets": "app/client-secrets.json",
}
```

### Salesforce

Work in Progress!

## Parsing Data

Parsing converts the raw data to a single format consumed by all further steps. We call it [`unified json`]. See the below `diff` to understand what happens in the parsing step:

- [data/sample-mint-appstore-raw-feedback.json](https://github.com/intuit/fawkes/blob/master/data/sample-mint-appstore-raw-feedback.json) is the raw data
- [processed-data/sample-mint-parsed-integrated-review.json](#parsing-data) is the parsed output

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

Things to note:
- [`message`] and [`time-stamp`] have been added. This is the most important thing.
- Since the review came from [App. Store], the [`channel-type`] key has been added
- A unique hash of (message + timestamp) has been added


## Run algorithms

Post Parsing, one can run a number of algorithms in Fawkes. The 2 which run by default are:
- Sentiment Analysis
- Categorization

See the below diff to understand what happens in the algorithms step:

```diff
--- a/processed-data/sample-mint-parsed-integrated-review.json
+++ b/processed-data/sample-mint-processed-integrated-review.json
@@ -10,6 +10,25 @@
+        "derived-insight": {
+            "sentiment": {
+                "neg": 0.0,
+                "neu": 0.928,
+                "pos": 0.072,
+                "compound": 0.4767
+            },
+            "extra-properties": {
+                "category-scores": {
+                    "User Experience": 0,
+                    "sign-in/sign-up": 0,
+                    "Notification": 0,
+                    "Application": 1,
+                    "ads": 0
+                },
+                "bug-feature": "feature"
+            },
+            "category": "Application"
+        }
```

Things to note:
- [sentiment] has been added
- [category] has been added
    - The score of the [review] against each category also is present
- The [review] has been classified as a bug/feature/user-experience

### Configuring Categorization

Fawkes provides categorization in 2 variants.
- [Text Match]
- [Deep Learning based Classification]

#### Text Match

[Text Match] uses keywords to determine which [review] gets categorized into which [category]. See the [app-keywords.json] of how a keywords file looks like for a generic application.

- Add your own categories and their related keywords
- Add the file name to the [`topic-keywords-file`](https://github.com/intuit/fawkes/blob/master/app/sample-mint-config.json#L10) in [app-keywords.json]
- Run the script [src/algorithms/text_match/generate_keywords_weights.py](https://github.com/intuit/fawkes/blob/master/src/algorithms/text_match/generate_keywords_weights.py)
- It will generate the [app/sample-mint-keywords-with-weight.json](https://github.com/intuit/fawkes/blob/master/app/sample-mint-keywords-with-weight.json) which has the weight associated with each of the keywords for each category

Now you are ready to have your reviews to your custom categories.

#### Deep Learning based Classification

The problem with user reviews is that its incredibly difficult to get labelled data. [Text Match] is an easy way to generate labelled data. Once we have enough labelled data, we can use [src/algorithms/lstm_classifier/lstm_classifier.py](https://github.com/intuit/fawkes/blob/master/src/algorithms/lstm_classifier/lstm_classifier.py)

The module `lstm_classifier.py` can be used to train data using the LSTM's. Use [this blog](https://towardsdatascience.com/multi-class-text-classification-with-lstm-using-tensorflow-2-0-d88627c10a35) as a reference.

To use the trained models from the above step, modify the `categorization-algorithm` in the config file.

## Storing Data

After parsing and running algorithms, all the data is pushed to [Elastic Search] for advanced searching and indexing capabilities.

## Data Viz

For visualizing and running queries on the data we use [Kibana].

- For easier onboarding of [Fawkes] we are working a pre-built dashboard that you can import
    - Issue: https://github.com/intuit/fawkes/issues/7
- We are also working on creating a live dashboard with sample data
    - Issue: https://github.com/intuit/fawkes/issues/6

# CircleCI Integration

# Glossary

[Fawkes]: #
[review]: #review
[channel]: #channel
[sentiment]: #sentiment
[category]: #category
[Text Match]: #text-match
[Deep Learning based Classification]: #deep-learning-based-classification

[`unified json`]: #glossary
[`message`]: #glossary
[`time-stamp`]: #glossary
[`channel-type`]: #glossary
[`app-id`]: #glossary

[ISO Date Time Format]: https://en.wikipedia.org/wiki/ISO_8601
[App. Store]: https://www.apple.com/ios/app-store
[Play Store]: https://play.google.com/store
[Twitter]: https://twitter.com
[Salesforce]:https://www.salesforce.com
[Splunk]: https://www.splunk.com/
[Google Sheets]: https://www.google.com/sheets/about/
[Elastic Search]: https://www.elastic.co/enterprise-search
[Kibana]: https://www.elastic.co/kibana

[NLTK Vader]: https://www.nltk.org/_modules/nltk/sentiment/vader.html
[Twitter Search API]: https://developer.twitter.com/en/docs/tweets/search/overview
[Reviews: List API]: https://developers.google.com/android-publisher/api-ref/reviews/list

[app-keywords.json]: https://github.com/intuit/fawkes/blob/master/app/app-keywords.json

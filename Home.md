- [Terminologies]()
    - [Review]()
    - [Channel]()
    - [Sentiment]()
    - [Category]()
    - [Parsed Review]()
    - [Processed Review]()
- [[Fawkes] Pipeline]()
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

Any piece of feedback that the customer leaves behind is what we call as a [review]. The most basic form of a [review] is a JSON object with a [`message`]() and a [`time-stamp`]()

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
## Sentiment
## Category
## Parsed Review
## Processed Review

# [Fawkes] Pipeline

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


[review]: #review
[Fawkes]: #

[ISO Date Time Format]: https://en.wikipedia.org/wiki/ISO_8601

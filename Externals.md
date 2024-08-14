#  Introduction
The externals (quick reminder 2 * 3 credits each), are a DCAT (digital test at school and held in 2 months time.). My experience is that students can do this very successfully. The topic we are doing is **Big Data**. The external that you do about your project is very straightforward - I will cover this in just one lesson before the end of term.

## Assessment dates

Week of 16 October 2023

## 91908 Big Data

### Introduction

Big data is the collection and analysis of massive amounts of digital data from a range of sources. Big data presents its own challenges and opportunities. This topic is of interest and concern for everyone. We will cover:
1. What is big data?
1. The three V's of big data and how to overcome them
1. Data types and analyzing big data
1. Ethical considerations
1. Future implications of big data

### What is big data

A great introduction to big data can be found in this [Kenneth Cukier: Big data is better data](https://www.youtube.com/watch?v=8pHzROP1D-w) (16 minutes) - watch this as we will refer to it in a moment.

### The three V's of big data and how to overcome them

Big data is often characterised by the three V's, which are:
1. Volume  - there is a huge amount of data, often millions of individual data points
1. Velocity - data is continually being created at a great rate
1. Variability - there are many types of data - text, numbers, files, images etc



> For you to do:
> 1. Read this page  - a general introduction to big data [What's the big picture](https://www.csfieldguide.org.nz/en/chapters/big-data/whats-the-big-picture/) and then this page [Big Data and The Three Vs](https://www.csfieldguide.org.nz/en/chapters/big-data/the-three-vs/)
> 1. Watch the youtube video above - while watching it spot where the three V's are.
> 1. Find a parent/friend and explain to them what big data is - include the 3 V's as well as any opportunities and challenges and things you found interesting - you will need to do this in the external!

### Sources of Data

Sources of data include:
* Social media platforms (Facebook, Twitter/X, Reddit, Tik Tok etc)
* Purchasing data (Amazon, Aliexpress, Uber, Spotify etc)
* Cellphone data (Geolocation)
* Search engine data
* Medical data
* Internet of Things (IoT) data (examples include Fit Bit, Ring Security Devices, Appliances - Fridges, irrigation devices, weather stations etc)
* Sensors (environmental data - weather/geo/waves/atmospheric)

Think of the 3 V's in the context of the above list - the volume, variety and velocity of data is difficult to imagine!

The above data sources can be grouped into 3 categories:
* Machine data - automatically generated in a structured format
* Social Data - eg.from social networks - often unstructured
* Transactional data - purchasing/investment data

Can you spot which is which from our list of data sources?

Overview of [ Sources of Big Data ](https://www.youtube.com/watch?v=a_MqK13eg6I) (9 min)

and [ Sources of Big Data: Where does it come from? ](https://www.youtube.com/watch?v=4yYsQw4ampc) (1 min)

### Challenges of Big Data
#### Bias

What data you choose to collect and how you analyse it is subject to human bias. This means that the conclusions you draw from the data may not be valid, or accurate in all contexts.

Algorithms - often hidden analyse the data based on the past (the data - as all data is about the past) and success criteria. How do we know that the algorithms can successfully predict the future?

This great TED Talk explains this in more detail [The era of blind faith in big data must end | Cathy O'Neil](https://www.youtube.com/watch?v=_2u_eHHzRto) (13 min) - It is a must watch. Other examples include where medical data has not been collected across multiple ethnic groups or where economic deprivation means that purchasing data has in-built bias towards the economically better off.

To help prevent bias:
* Data integrity check - is the data complete and consistent with similar data?
* Definition of success check - what is an unbiased definition of success?
* Data accuracy check - consider the errors in data
* Long-term effect of algorithms - what are the feedback loops?

#### Storing data
Storing these vast amounts of data can be a problem - cloud storage is the obvious answer. Alongside this security and privacy must also be considered.

#### Structured vs unstructured data
Data can also be categorised in to how structured it is. Structured data has definite fields of a particular type and range that describe the 'item' e.g. name, age, gender etc. Unstructured data is much more variable, e.g. an audio recording of some one talking. Unstructured data will need processing before it can be analysed.

### Analysing Big data

So how are we able to find out what the data means? To do this we have to analyse it using a variety of techniques.
#### Association Rule Learning
This is where correlations between sets of data are noted. For example it might be that certain things happen at particular times or locations - e.g. car accidents at particular times of the day.

Algorithms such as [Apriori](https://en.wikipedia.org/wiki/Apriori_algorithm) can analyse big datasets of retail transactions for frequent and important item sets and generate these association rules. A famous example of such a retail market basket analysis is a study that discovered that between 5:00 and 7:00 p.m. customers of a convenience store often [bought beer and diapers together](http://canworksmart.com/diapers-beer-retail-predictive-analytics/).

Of course in big data the amount of data that needs to be analysed is huge. Amazon and Spotify will use association rules to find patterns in what people buy or listen to.

Just remember that correlation does not equal causation.

#### Sentiment Analysis
This aims to categorise how people feel (their opinion) about something. This can be done by analysing the words used in response to something, as some words are recognised to be positive and others negative.

#### Network Analysis
This looks at the connections between individual data points, for example:
* Social Network Analysis -who is friends with who or friends of friends etc - or who comments on who etc
* Webpage Network analysis - this is used by search engines to rank pages for search results. It includes how pages link to each other, with links from 'good' pages being weighted more than links from 'bad' pages.

#### Parallel Computing
To make the analysis of big data faster, parallel computing is used. This allows multiple calculations to be made at the same time, by multiple processors.

#### Data Stream Analysis
Rather than analysing data of older/historical events, data stream analysis analyses data as it is happening - while the data is still a datastream. For example, fine tuning the advertising on a webpage as you are browsing the actual site.


# Project

## Introduction

For this assessment you need three images - to be provided to your school beforehand:
* An image of your development process (Kanban board or github commits summary)
* An image of some sample code
* An image of you programme GUI (or output if non-gui based)

The past papers give a good guide to what is expected in the assessment. Some tips are below:


## Making decisions and using tools and techniques

You will have made decisions during your project that affect both the outcome (your final'thing'),**and** the development process itself (how you went about managing your project). You also will have made decisions about the tools and techniques used as you made your outcome.

The development process includes:
* Planning with your stakeholder to find their needs
* Programming sprints
* Meeting with your stakeholder to get feedback
* Testing
* Improvements

Tools include:
* Github Kanban board
* Github code repository
* Replit
* Any other programme

Techniques include:
* Using csv file storage or serialization or hashmaps
* Making objects and classes
* Error correction
* Using the GUI editor
## Possible questions
The questions have previously asked:
* For a brief description of your outcome and what it's purpose/function is
* How decisions you have made (referring to tools and techniques) have affected/are linked/can be seen in the final outcome.
* How decisions you have made (referring to tools and techniques) have affected/are linked/can be seen in the development process.
* What changes you made to any of these decisions as you developed your outcome, and why
* The contribution of stakeholder feedback to the outcome and the process.
* What you have learned during the process.
* What you would do differently - for both the development process and the outcome, if given the chance.
* How your outcome addressed relevant implications/end user considerations.

These questions may ask you to:
* Describe
* Explain (with reasons - I did this because)
* Evaluate/Analyse (positives and negatives, include some judgements - ie better worse)

### Tips
* Read through the whole paper first - the questions are not long so this will not take too much time.
* Refer to specific examples of your work.
* Imagine you are explaining this to your Y7/8 homeroom teacher (i.e. smart enough to understand but knows very little about the subject)
* Use: because, this means that, so that - this is an easy step up from A to M


# Past Papers
For the project external

[2022](https://www.nzqa.govt.nz/nqfdocs/ncea-resource/exams/2022/91909-exm-2022.pdf)

[2021](https://www.nzqa.govt.nz/nqfdocs/ncea-resource/exams/2021/91909-exm-2021.pdf)

[2020](https://www.nzqa.govt.nz/nqfdocs/ncea-resource/exams/2020/91909-exm-2020.pdf)

[2019](https://www.nzqa.govt.nz/nqfdocs/ncea-resource/exams/2019/91909-exm-2019.pdf)

[NZQA page including past reports and exemplars](https://www.nzqa.govt.nz/ncea/assessment/view-detailed.do?standardNumber=91909)

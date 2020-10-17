# ML Pipeline

Business Problem > Data Ingestion > Data Cleaning > Data Validations > Model Training > Model Testing > Model Deployment > Model Scoring > Test against business problem

https://app.diagrams.net/#G11wBrj4EdPwjNcw_r1GpUczatilTYAkRG

Conceptually, I am thinking of an ML pipeline as consisting of multiple discrete pipelines.

Data pipeline
* Ingests data, cleans data, validates data, serves data to model training pipeline

Model training pipeline
* Takes the cleaned/validated data and trains the model and serves it to the model scoring pipeline

Model scoring pipeline
* Uses the trained model to score some output and give results to customers

#### What is a machine learning pipeline?

A machine learning pipeline generally refers to an automated (or partially automated) solution to deploying and vending a machine learning model. It's similar in concept to a code deployment pipeline.

#### Why do we want to use a machine learning pipeline? This seems like a lot of work.

Many ML projects tend to be run out of jupyter notebooks or are adhoc experiments. An ML pipeline is an attempt to bring software engineering concepts of code reviews, code deployment, data deployment, data validations, integration tests, alarms, metrics, and rollbacks to our ML models/training.

# Machine Learning Engineering

I see this job as a number of different things coming together. It feels like being a 1/5 data engineer + 3/5 software engineer + 1/5 research scientist. The vast majority of it is software engineering and building a pipeline, but it is important to understand the data we're trying to ingest/clean, and the system we're trying to build around the machine learning.

So the job is similar to normal software engineering:

* Software engineering for your day to day work
* Business understanding to know if what you're doing makes sense for your customers
* Learning team stack/language

Then adding on top of that:

* ML understanding to make sense of the ML model/parameters/tuning. Depends on the team/particular week you may need varying levels of this.
* Math/statistics to make sense of the data/results
* Understanding the data your business has available and making sure you're using the data in the correct way
* Presenting the data in a comprehensible way for non technical people and making sure they understand

# Best practices

* Add performance monitoring at each step so we can monitor latency changes, success/failure by region/type, etc.
* Making the steps logically separated makes it easier to test and find "breakpoints" in your system when you can reuse/validate/test things.
* Testing each discrete step allows the tests to catch problems earlier, and allows the tests to be simpler because your data validations are decoupled from the model validations.
* In general, try to do the simplest, fastest thing you possibly can, see if the results are worth anything, and iterate.

## Data

* Talk to the data owners and make sure you're using the data in a reasonable way
* Sanity and spot check your data and make sure it isn't garbage.
* Don't skip data validations/tests early on. If you only discover things breaking when you're trying to serve your results to a customer, it's incredibly difficult to find the error.
* Understand the impact of dropping rows or adding NaN/zeroes before you do it.

# Must read. Read these, and think about them when doing your pipeline designs

* [Google rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml)
* [Google ML Test Score](https://ai.google/research/pubs/pub46555)
* [Google MLOps](https://cloud.google.com/solutions/machine-learning/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
* [Hidden tech debt Google](https://papers.nips.cc/paper/5656-hidden-technical-debt-in-machine-learning-systems.pdf)
* [Data validation for machine learning](https://research.google/pubs/pub47967/)

# Things to read

https://blogs.oracle.com/bigdata/7-machine-learning-best-practices
* Assemble the right data, and talk with the people who understand the data the best

https://towardsdatascience.com/architecting-a-machine-learning-pipeline-a847f094d1c7

https://martinfowler.com/articles/cd4ml.html
* Data + model + code
* Can we emit more metrics about the training/validation?
* Different types of testing and quality
  * Validating data
  * Validating component integration
  * Validating model quality
  * Validating model bias/fairness
* Different types of models
  * Multiple models
  * Shadow models
  * Competing models
  * Online learning models
* Model monitoring/observability
  * Model inputs
  * Model interpretability outputs
  * Model outputs and decisions
  * User action and rewards
  * Model fairness

https://news.ycombinator.com/item?id=19712465
* Test and try to make it take <1 minute
* Measure accuracy of model in 1 command
* Testing of models before deployment into production (how?)

https://news.ycombinator.com/item?id=13821217

https://news.ycombinator.com/item?id=21516311
* Models are structured as python packages, each model inherits a base class
* base class has define how to train, and how to predict (as well as a few other more specific things)
* Have a service that centralizes all score requests, finds correct current endpoint for a model, emits score events to kinesis, track health of model endpoints
* Versioning

[Best Practices for ML Engineering from Google](https://news.ycombinator.com/item?id=13414776)
* do machine learning like the great engineer you are, not like the great machine learning
expert you aren’t.

https://towardsdatascience.com/rendezvous-architecture-for-data-science-in-production-79c4d48f12b

https://blog.maiot.io/12-factors-of-ml-in-production/

https://towardsdatascience.com/devops-for-ml-and-other-half-truths-processes-and-tools-for-the-ml-life-cycle-b642ece2d6c0

## Acolyer summaries
* [Data Validation for Machine Learning](https://blog.acolyer.org/2019/06/05/data-validation-for-machine-learning/)\
  * Validate with a schema
  * TBD this is a good paper, read the whole thing
* [6 lessons learned at Booking.com](https://blog.acolyer.org/2019/10/07/150-successful-machine-learning-models/)
  * Model performance is not the same as business performance
  * Be clear about the problem you're trying to solve
* [Software Engineering for Machine Learning](https://blog.acolyer.org/2019/07/08/software-engineering-for-machine-learning/)

# Papers

https://ai.google/education/responsible-ai-practices

https://research.google/pubs/

# Pipeline examples

https://aws.amazon.com/blogs/machine-learning/build-end-to-end-machine-learning-workflows-with-amazon-sagemaker-and-apache-airflow/

https://towardsdatascience.com/architecting-a-machine-learning-pipeline-a847f094d1c7

https://github.com/EthicalML/awesome-production-machine-learning

https://docs.microsoft.com/en-us/azure/machine-learning/concept-ml-pipelines

https://developers.google.com/machine-learning/crash-course/production-ml-systems

https://docs.microsoft.com/en-us/azure/machine-learning/concept-ml-pipelines

# Testing/Validation

https://intothedepthsofdataengineering.wordpress.com/2019/07/18/testing-your-machine-learning-ml-pipelines/

Different kinds of tests:
* Data validation
* Model performance tests
* Model validation
* Unit tests
* Integration tests
* Full end to end test suites

# Extra

* Mechanical turk to create a layer of ground truth labelled data?

# Courses to take

[Google Crash Course HN Discussion](https://news.ycombinator.com/item?id=16493489)

[Coursera ML](https://www.coursera.org/learn/machine-learning)

[Coursera Deep Learning](https://www.coursera.org/specializations/deep-learning)

# Additional Resources

## Papers

http://www.arxiv-sanity.com/

https://paperswithcode.com/

## Blogs

https://ai.googleblog.com/

## Videos

https://www.reddit.com/r/MachineLearning/comments/jaxr3z/d_looking_for_youtube_channels_that_review_or/

## Newsletters

https://jack-clark.net/

https://www.deeplearning.ai/thebatch/

## Misc

Data drift https://docs.microsoft.com/en-us/azure/machine-learning/how-to-monitor-datasets?WT.mc_id=Azure-content-ruyakubu

https://stackoverflow.blog/2020/10/12/how-to-put-machine-learning-models-into-production/
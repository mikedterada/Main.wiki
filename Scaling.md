# Code

TODO: The one where we called s3 index for every item

# Design

![](https://github.com/mikedterada/Main/blob/master/Images/System.drawio.png)

Background information:

1. AWS lambda that has a hard runtime cap of 15 minutes.
1. Service call 2 takes 400 millisecond.

We created a design which had a lambda that would retrieve a list of items, then call another service for each of those items then write the result to ddb.

This wasn't an optimal design because with >2250 items in the list, the lambda would time out, and if there were errors in the lambda, we would attempt to retry every call.

A better design would be to have 1 lambda that gets the list, then delegates the work to another lambda by dropping messages into sqs. Having a second lambda pulling items out of sqs also gives us retries (we can redrive the messages from a dead letter queue in sqs), and we can selectively redrive failures without having to rerunning all messages. This does have scaling issues eventually, but will last us a very long time since each sqs call from aws lambda takes <20 ms, so we'd expect this to work for 40,000+ items.
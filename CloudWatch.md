# CloudWatch
## Overview
![CloudWatch Overview](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/images/CW-Overview.png)

* **Namespace**
  * isolated from each other
  * AWS namespaces typically use the convention: AWS/service. Eg: AWS/RDS, AWS/EC2, AWS/DMS etc
* **Metrics**
  * set of data points that are published to CloudWatch.
  * Metrics cannot be deleted, but they automatically expire after 15 months
  * Each metric data point **_must_** be associated with a _time stamp_. The time stamp can be up to **two weeks in the past** and **up to two hours into the future**. If no time stamp is provided, CloudWatch creates a time stamp based on when the data point was received.
  * **Metrics Retention**
    * less than 60 seconds --> 3 hrs
    * 60 seconds (1 minute) --> 15 days
    * 300 seconds (5 minute) --> 63 days
    * 3600 seconds (1 hour) --> 455 days (15 months)
    * Data points that are initially published with a shorter period are aggregated
  * Metrics are uniquely defined by a name, a namespace, and zero or more dimensions.
  * Each data point in a metric has a time stamp, and (optionally) a unit of measure.
* **Dimensions**
  * a name/value pair that is part of the identity of a metric. 
  * Upto 10 Dimensions can be assigned
  * Example, statistics for a specific EC2 instance by specifying the _InstanceId_ dimension
  * Dimension Combinations - CloudWatch treats each unique combination of dimensions as a separate metric.
    * Eg:- For metric -- `Dimensions: Server=Prod, Domain=Frankfurt, Unit: Count, Timestamp: 2016-10-31T12:30:00Z, Value: 105`, you can't retrieve statistics for `Server=Prod`
  * **Alarms**
    * An alarm watches a single metric over a specified time period, and performs one or more specified actions, based on the value of the metric relative to a threshold over time
    * The action is a notification sent to an Amazon SNS topic or an Auto Scaling policy


## Cloudwatch Alarms
  * Define thresholds for the metrics
  * States - OK, ALARM, INSUFFICIENT DATA
  * Actions can be SNS or Autoscaling

## Cloudwatch Logs
  * **Log groups**
    * groups of log streams that share the same retention, monitoring, and access control settings
    * Each log stream has to belong to one log group
    * Helps with access control and defining parameters to similar log streams
  * **Log Stream** - log stream is a sequence of log events that share the same source
  * Log Event - Each line of a log [timestamp + a String message]
  * Metric Filter - Define a metric based on the pattern from the log.
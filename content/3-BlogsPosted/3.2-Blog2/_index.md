# Understanding AWS Serverless: Beyond Building Systems – Monitoring and Troubleshooting Matter Too

While exploring Serverless architecture on AWS, I realized one important thing: not having to manage servers does not mean that a system will operate perfectly on its own.

In an architecture consisting of multiple services such as API Gateway, Lambda, SQS, and DynamoDB, a single request may pass through several components before it is successfully completed.

So, what happens when an API suddenly becomes slow, a Lambda function starts generating errors, or data is not processed as expected? How can developers identify where the problem actually occurs?

This is why **Observability** and **Debugging** play such important roles in building and operating Serverless applications.

## 1. Metrics – Understanding System Performance

Metrics help developers monitor system health through measurable indicators, such as:

- Number of requests and Lambda invocations.
- Execution time and latency.
- Error rate.
- Number of Lambda throttling events.
- Memory utilization and resource consumption.

For example, if an API's response time increases unexpectedly, metrics can help identify the issue before it significantly affects users.

## 2. Logs – Understanding What Happened

Logs record events that occur during application execution.

Instead of simply writing basic error messages, developers should consider using **Structured Logging (JSON)** and categorizing log levels into DEBUG, INFO, WARN, and ERROR.

In particular, using a Request ID or Trace ID helps associate logs with the same request. This makes it easier to reconstruct the execution flow and investigate problems when an incident occurs.

## 3. Distributed Tracing – Following the Request Journey

A single request may travel through multiple services:

**API Gateway → Lambda → SQS → Lambda → DynamoDB**

When examining logs separately, identifying which component causes delays can be difficult.

Distributed Tracing helps developers follow the entire request journey, identify which service consumes the most time, and locate where errors occur.

By combining Metrics, Logs, and Traces, developers can investigate issues more systematically and identify their **Root Cause**.

## 4. Alerting – Detecting Problems Proactively

Developers should not wait until users report an issue before checking the system.

Alerts can be configured to trigger when:

- The Error Rate exceeds an acceptable threshold.
- Lambda functions experience repeated throttling.
- API latency becomes unusually high.
- Request volume increases unexpectedly.

On AWS, **Amazon CloudWatch** provides Metrics, Logs, Dashboards, and Alarms, while **AWS X-Ray** supports Distributed Tracing.

These services help developers monitor system health and respond to potential incidents more proactively.

## 5. Chaos Engineering – Testing System Resilience

One particularly interesting concept I have learned about is **Chaos Engineering**.

Instead of waiting for real failures to occur, developers can deliberately simulate abnormal conditions in a controlled testing environment, such as:

- A third-party API responding slowly.
- A database becoming temporarily unavailable.
- Lambda functions experiencing throttling.
- A service within the processing pipeline becoming interrupted.

These experiments help evaluate the system's Timeout, Retry, Fallback, and recovery mechanisms.

The goal is to identify weaknesses before they affect real users.

## 6. Security – Serverless Applications Still Need Protection

Not having to manage servers does not automatically make an application secure.

Several important security principles should be considered:

- Apply **IAM Least Privilege**, granting only the permissions required.
- Avoid hardcoding API Keys or credentials in source code.
- Store and manage secrets securely.
- Control and validate Event Trigger sources.
- Monitor unusual requests and potential resource abuse.

Security is also directly related to operational costs because unexpected or malicious requests may cause resources to be consumed beyond expectations.

## What I Have Learned

After exploring Monitoring and Debugging in Serverless architecture, I realized that getting a system to run successfully is only the first step.

A reliable system should also be able to:

- Provide visibility into its current operating condition.
- Detect abnormalities as early as possible.
- Identify the root cause when errors occur.
- Handle failures and recover effectively.
- Maintain appropriate security controls.

Especially in Serverless architecture, where multiple services depend on and communicate with one another, Observability is no longer just an additional feature. It should be considered from the system design stage.

These are the concepts I am continuing to explore while learning AWS and Cloud Architecture. Perhaps the most important lesson is that developers should not only know how to deploy a system, but also understand how to operate it and troubleshoot problems when things do not go as expected.

Blog Link:https://www.facebook.com/groups/660548818043427/user/100026475854984/
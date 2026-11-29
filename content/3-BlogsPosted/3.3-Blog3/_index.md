---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Amazon Cognito Multi-Region Replication: Can Users Still Log In When an AWS Region Fails?

Authentication is one of the most important components of modern applications. When an authentication system experiences a failure, users may be unable to log in, token refresh operations may fail, and services that depend on the authentication system may also be disrupted.

Amazon Cognito Multi-Region Replication (MRR) is an AWS solution designed to improve the availability of authentication systems by replicating a User Pool to another AWS Region and supporting failover when the primary Region experiences a failure.

### Overview of Amazon Cognito Multi-Region Replication

Typically, an Amazon Cognito User Pool is deployed in a specific AWS Region. With Multi-Region Replication, AWS allows a replica of the User Pool to be created in a second Region.

This architecture consists of two main components:

- **Primary Region**
  - Hosts the primary User Pool.
  - Manages user accounts, configurations, and user data updates.
  - Processes authentication requests under normal operating conditions.

- **Replica Region**
  - Hosts a replica of the User Pool.
  - Handles authentication requests when the Primary Region experiences a failure.
  - Helps maintain login and token issuance capabilities.

Data between the two Regions is synchronized in near real time using an Eventual Consistency model, including user information, authentication credentials, user groups, and related configurations.

Both User Pools share the same User Pool ID, helping maintain token and session compatibility across Regions.

### Automatic Failover Mechanism

AWS allows Amazon Cognito to be integrated with Amazon Route 53 Health Checks and Amazon CloudWatch to automatically switch the Region serving authentication requests when a failure is detected.

The process consists of the following steps:

- **CloudWatch Synthetics**
  - Periodically runs a Canary to verify authentication availability in the Primary Region.

- **CloudWatch Alarm**
  - Monitors the health check results.
  - Transitions to the ALARM state when the number of failed checks exceeds the configured threshold.

- **Route 53 Health Check**
  - Monitors the state of the CloudWatch Alarm.
  - Transitions to an Unhealthy state when a failure is detected.

- **Cognito Failover**
  - Redirects Managed Login and OAuth 2.0 traffic to the Replica Region.
  - Can redirect traffic back to the Primary Region after the system recovers.

This mechanism helps maintain a unified login endpoint without requiring users to manually select an AWS Region.

However, this Automatic Failover mechanism applies to Managed Login and OAuth endpoints. Applications that authenticate directly through the AWS SDK require additional failover or retry mechanisms across Regions.

### Architecture Models

AWS introduces three common architecture models for implementing Amazon Cognito Multi-Region Replication:

- **Managed Login & Federation**
![Managed Login & Federation](../../images/3-Blogs/3v3-Managed-Login-Federation.jpg)

  - Suitable for applications that use Cognito-managed login interfaces or external Identity Providers.
  - Uses Route 53 Health Checks to control the failover process between the two Regions.

- **Machine-to-Machine (M2M)**
![Machine-to-Machine (M2M)](../../images/3-Blogs/3v3-m2m.jpg)

  - Supports authentication between backend services through the OAuth 2.0 Client Credentials Grant.
  - Allows the token endpoint to continue serving requests in the Replica Region when the Primary Region experiences a failure.

- **SDK-based Authentication**
![SDK-based Authentication](../../images/3-Blogs/3v3-sdk-based-authen.jpg)

  - Suitable for applications that use custom login interfaces and directly call Cognito APIs through the AWS SDK.
  - Can use API Gateway as a proxy to support routing authentication requests between Regions.
  - Requires developers to implement additional failover logic.

### Implementation Limitations and Requirements

Although Multi-Region Replication improves the availability of Amazon Cognito, the functionalities available in the Primary Region and Replica Region are not entirely identical.

Several important limitations and requirements should be considered:

- **Write Operations**
  - The Replica Region supports authentication, token issuance, and reading user information.
  - Operations that update user data or User Pool configurations must still be performed in the Primary Region.

- **Multi-Factor Authentication (MFA)**
  - TOTP MFA is not supported in the Replica Region.
  - Suitable alternative authentication methods should be considered.

- **Service Dependencies**
  - Dependent services such as Lambda Triggers, AWS WAF, Amazon SNS, and Amazon SES are not fully replicated automatically.
  - Developers need to configure the necessary components in the Replica Region.

- **AWS Key Management Service (KMS)**
  - Requires a symmetric multi-Region customer managed KMS key.

- **Multi-Region OIDC Issuer**
  - Helps maintain access to OIDC Discovery and JWKS endpoints.
  - Supports applications in verifying JWT signatures when a Region experiences a failure.

- **Cognito Feature Plans**
  - The User Pool must use the Cognito Essentials or Plus feature plan to implement Multi-Region Replication.

### Authentication Failover and Full-stack Failover

Implementing Amazon Cognito Multi-Region Replication does not necessarily mean that the entire application can remain operational when an AWS Region experiences a failure.

If the authentication system has successfully switched to the Replica Region but services such as API Gateway, AWS Lambda, or Amazon DynamoDB remain unavailable, users may be able to log in but cannot access other application functionalities.

AWS distinguishes between two failover strategies:

- **Authentication-only Failover**
  - Switches only the authentication system to the backup Region.
  - Helps maintain login and token issuance capabilities.

- **Full-stack Failover**
  - Switches all necessary application components, including Authentication, API, Compute, and Database, to the backup Region.
  - Can use Amazon Application Recovery Controller (ARC) to coordinate the recovery process across multiple components.

The appropriate strategy should be selected based on the application architecture, budget, Recovery Time Objective (RTO), and Recovery Point Objective (RPO) requirements.

### What I Learned

Through researching and writing this blog post, I realized that authentication systems are also important components to consider when designing highly available architectures.

Some key lessons I learned include:

- Authentication can become a Single Point of Failure without an appropriate redundancy strategy.
- Multi-Region Architecture involves not only data replication but also failure detection, Failover, and Failback mechanisms.
- Understanding dependencies between services is essential before designing a Disaster Recovery architecture.
- Ensuring the availability of a single service does not necessarily guarantee the availability of the entire application.
- High Availability always involves trade-offs in terms of cost, operational complexity, and monitoring requirements.
- Architecture decisions should be based on practical requirements, available budgets, and RTO and RPO objectives.

This knowledge helps me better understand how to build resilient authentication systems and can be applied to the design of highly reliable Cloud applications on AWS.

### References

This blog post was compiled and developed based on an article published on the **AWS Security Blog**:

- **Architecting resilient authentication with Amazon Cognito multi-Region replication**

  https://aws.amazon.com/blogs/security/architecting-resilient-authentication-with-amazon-cognito-multi-region-replication/

### Blog Post Link:

https://www.facebook.com/groups/awsstudygroupfcj/permalink/2345154296249529/
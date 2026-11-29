---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS Amplify Gen 2: Building a Backend Without Manually Creating Each AWS Service?

When building a full-stack application on AWS, developers often need to work with multiple services to implement features such as user authentication, data storage, APIs, and business logic processing.

Manually creating, configuring, and connecting each service can be time-consuming and increase the complexity of application development.

AWS Amplify Gen 2 introduces a code-first development approach, allowing developers to define backend resources using TypeScript and automatically deploy the corresponding AWS services.

### Overview of AWS Amplify Gen 2

AWS Amplify Gen 2 is the next generation of AWS Amplify, focusing on building full-stack applications through a code-first approach.

Instead of manually configuring the entire infrastructure through the AWS Console, developers can define backend components directly within the application's source code.

Some notable features of AWS Amplify Gen 2 include:

- **Code-first Development**
  - Define backend resources using TypeScript.
  - Manage backend configurations as part of the application's source code.

- **Automated Infrastructure Deployment**
  - Automatically create and configure AWS resources based on declared definitions.
  - Reduce manual deployment tasks.

- **Full-stack Development**
  - Support frontend and backend development and integration.
  - Integrate with Amplify Hosting to establish CI/CD pipelines for full-stack applications.

### How AWS Amplify Gen 2 Works

To better understand how Amplify Gen 2 works, consider a simple Todo List application where users can log in and manage their personal tasks.

The application requires two main backend components:

- **Authentication**
  - Allows users to register, log in, and authenticate their identities.
  - Developers declare authentication configurations using the `defineAuth()` function.
  - Amplify deploys and configures the necessary Amazon Cognito resources.

- **Data**
  - Allows the application to store task information and completion statuses.
  - Developers define the Data Model using the `defineData()` function.
  - Amplify deploys the corresponding Amazon DynamoDB and AWS AppSync resources.

Amplify Data also provides several capabilities:

- Automatically provides a GraphQL API for data access.
- Supports Create, Read, Update, and Delete (CRUD) operations.
- Supports real-time subscriptions based on the Data Model.
- Configures access permissions based on declared authorization rules.

This approach allows developers to focus more on application functionality rather than manually building and configuring the entire backend infrastructure.

### AWS Services Behind Amplify Gen 2

AWS Amplify Gen 2 does not replace AWS backend services. Instead, it helps automate the process of defining, deploying, and integrating these services.

Depending on the declared features, Amplify can deploy the following services:

| Component | Corresponding AWS Service |
|---|---|
| Authentication | Amazon Cognito |
| Data | AWS AppSync and Amazon DynamoDB |
| Storage | Amazon S3 |
| Functions | AWS Lambda |

These resources still exist within the developer's AWS Account and can be managed and monitored using appropriate AWS tools.

The main difference is that developers do not necessarily need to manually create and configure each resource through the AWS Console.

### Infrastructure as Code in Amplify Gen 2

One of the notable benefits of Amplify Gen 2 is the ability to manage backend configurations through source code. This approach is directly related to the concept of Infrastructure as Code (IaC).

Implementing Infrastructure as Code provides several benefits:

- **Version Control**
  - Store backend definitions in a Git repository.
  - Track the history of infrastructure configuration changes.

- **Reproducibility**
  - Redeploy infrastructure using the same set of definitions.
  - Reduce inconsistencies caused by manual configurations across environments.

- **Collaboration**
  - Allow team members to develop both frontend and backend components within a shared repository.
  - Support Code Review for infrastructure-related changes.

- **Environment Isolation**
  - Amplify Gen 2 supports Cloud Sandbox to create isolated backend development environments.
  - Reduce the risk of affecting other developers' resources during development.

When combined with Amplify Hosting, shared environments can also be associated with individual Git branches to support CI/CD pipelines for full-stack applications.

### Security in AWS Amplify Gen 2

Although Amplify Gen 2 helps automate resource deployment, developers must still ensure that resources are configured according to the application's security requirements.

Several important security considerations include:

- **Authentication**
  - Define how users register, log in, and authenticate their identities.

- **Authorization**
  - Control which users are permitted to access or modify data.
  - Ensure that users can only access resources within their authorized scope.

- **Least Privilege**
  - Grant resources and functions only the permissions necessary to perform their intended operations.

- **Input Validation**
  - Validate input data before performing processing operations.

- **Monitoring**
  - Monitor system activities.
  - Detect errors and unusual behavior during operation.

For applications with complex business logic, developers may still need to deploy additional AWS Lambda functions or customize resources using the AWS Cloud Development Kit (CDK).

Amplify Gen 2 reduces deployment complexity but does not eliminate the responsibility of designing and securing the system architecture.

### Cost Management When Using Amplify Gen 2

Using Amplify Gen 2 to automatically deploy backend infrastructure does not mean that the generated resources are completely free.

The underlying AWS services may still incur costs based on actual usage:

- **Amazon DynamoDB**
  - Costs associated with data storage and access operations.

- **AWS Lambda**
  - Costs based on the number of requests and execution duration.

- **Amazon Cognito**
  - Costs based on its pricing model and the features being used.

- **Amazon S3**
  - Costs associated with data storage and requests.

Therefore, developers still need to monitor deployed resources, manage resource usage, and use AWS Budgets to track costs and configure appropriate budget alerts.

### What I Learned

Through researching and writing this blog post, I gained a better understanding of how AWS Amplify Gen 2 supports full-stack application development by automating backend infrastructure deployment.

Some key lessons I learned include:

- Code-first development simplifies the process of defining and managing backend resources.
- Infrastructure as Code helps track changes, reproduce infrastructure, and improve team collaboration.
- Cloud Sandbox helps create isolated development environments and reduce conflicts during development.
- AWS Amplify does not replace AWS services but helps automate their deployment and integration.
- Automating infrastructure deployment does not automatically guarantee that the entire system is secure.
- Automatically deployed resources still require monitoring and cost management.
- Understanding the underlying AWS services remains an essential skill when using full-stack development tools.

This knowledge helps me better understand Infrastructure as Code, Serverless Architecture, and how to build efficient, secure, and scalable full-stack applications on AWS.

### Illustration

![AWS Amplify Gen 2 Architecture](../../images/3-Blogs/3v2.jpg)

AWS Amplify Gen 2 architecture and the AWS services deployed based on backend definitions written in TypeScript.

### References

This blog post was compiled and developed based on official AWS documentation:

- **AWS Amplify Gen 2 – Concepts**

  https://docs.amplify.aws/react/how-amplify-works/concepts/

- **AWS Amplify Gen 2 – Quickstart**

  https://docs.amplify.aws/react/start/quickstart/

- **AWS Amplify – Set up Amplify Data**

  https://docs.amplify.aws/react/build-a-backend/data/set-up-data/

- **AWS Amplify – Project Structure**

  https://docs.amplify.aws/react/reference/project-structure/

### Blog Post Link:

https://www.facebook.com/groups/awsstudygroupfcj/permalink/2341899573241668/
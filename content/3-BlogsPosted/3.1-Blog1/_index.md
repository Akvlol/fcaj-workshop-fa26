---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Just Git Push and Your Website Updates Automatically: How Does AWS Amplify Make It Possible?

During web application development, developers frequently need to modify source code, rebuild applications, and deploy new versions. Performing this entire process manually can be time-consuming and prone to errors.

AWS Amplify Hosting provides the ability to automate the build and deployment process through direct integration with Git repositories. With a single Git Push, developers can trigger the entire deployment process for a new website version without having to manage servers directly.

### Overview of AWS Amplify Hosting

AWS Amplify Hosting is a service that supports building, deploying, and hosting web applications on AWS. It is compatible with several popular frameworks, including React, Vue, Angular, and Next.js.

One of the most notable features of this service is its CI/CD integration:

- **Continuous Integration (CI)**
  - Integrates source code changes into a shared repository.
  - Automatically installs dependencies and builds the application.
  - Performs testing steps if configured.

- **Continuous Deployment (CD)**
  - Automatically deploys new versions after the pipeline requirements are satisfied.
  - Reduces manual deployment tasks.
  - Simplifies the application update process.

### How Git Push Triggers Automatic Deployment

When a Git repository is connected to AWS Amplify Hosting and Automatic Build is enabled, each change to the monitored branch can trigger an automated deployment process.

This process consists of the following steps:

- **Source Code Update**
  - The developer performs a Git Push to update the source code on GitHub.

- **Webhook Notification**
  - GitHub sends a notification to AWS Amplify when a new commit is detected on the monitored branch.

- **Build Pipeline**
  - Amplify retrieves the source code from the repository.
  - Installs the required dependencies.
  - Executes the configured build commands.
  - Collects build artifacts in preparation for deployment.

- **Application Deployment**
  - After a successful build, the application is deployed to AWS-managed hosting infrastructure.
  - Website content is distributed through a CDN.

- **Website Update**
  - Users can access the new version once the deployment process is completed.

The entire process can be performed automatically without requiring developers to log in to servers or manually update individual files.

### Error Handling and Security in CI/CD

A successful Git Push does not necessarily mean a successful deployment. If the source code contains errors or the build configuration is incorrect, the deployment process on AWS Amplify may still fail.

Furthermore, a successful build does not guarantee that the application is completely free of logical errors or security vulnerabilities.

Several practices can help improve the reliability of a CI/CD pipeline:

- **Automated Testing**
  - Integrate testing steps into the build pipeline.
  - Detect errors before deploying the application.

- **Pull Request Previews**
  - Create preview environments for changes in Pull Requests when the feature is configured.
  - Support testing and reviewing changes before merging them into the main branch.

- **Environment Separation**
  - Separate Development, Staging, and Production environments.
  - Minimize the impact of unverified changes.

- **Security and Access Control**
  - Avoid storing API keys, passwords, or secrets directly in Git repositories.
  - Control access and deployment permissions for the Production environment.

### The Role of AWS Amplify in DevOps

AWS Amplify Hosting significantly reduces the workload associated with building and managing deployment pipelines. However, it does not completely replace DevOps responsibilities.

Developers still need to consider several factors:

- Source code quality and security.
- Environment configuration and access management.
- Application monitoring after deployment.
- Cost management for builds, hosting, and related resources.

In addition, the automated deployment capabilities of Amplify Hosting do not necessarily mean that all external Backend APIs or databases are automatically updated. The deployment scope depends on the architecture and configuration of each application.

### What I Learned

Through researching and writing this blog post, I gained a better understanding of how AWS Amplify Hosting integrates with Git repositories to automate web application deployment, as well as the role of CI/CD in modern software development.

Some key lessons I learned include:

- Automating deployment processes helps save time and reduce errors caused by manual operations.
- A successful Git Push does not necessarily mean a successful deployment.
- Testing, Code Review, and access control should be incorporated into CI/CD pipelines.
- Separating environments helps reduce risks when updating applications.
- Using AWS managed services helps developers reduce the workload associated with infrastructure management.

This knowledge can be applied to real-world Cloud projects to build efficient, secure, and scalable application development and deployment processes.

### Illustration

![AWS Amplify Hosting CI/CD Workflow](../../images/3-Blogs/3v1-amplify-cicd.jpg)

The automated application build and deployment process from a Git repository through AWS Amplify Hosting.

### References

This blog post was compiled and developed based on official AWS documentation:

- **AWS Amplify Hosting – User Guide**

  https://docs.aws.amazon.com/amplify/latest/userguide/

- **AWS Amplify – Unified Webhooks for Git Repositories**

  https://docs.aws.amazon.com/amplify/latest/userguide/unified-webhooks.html

- **AWS Amplify – Web Previews for Pull Requests**

  https://docs.aws.amazon.com/amplify/latest/userguide/pr-previews.html

- **AWS Amplify – Build Settings**

  https://docs.aws.amazon.com/amplify/latest/userguide/build-settings.html

### Blog Post Link:

https://web.facebook.com/groups/awsstudygroupfcj/permalink/2341800933251532/?rdid=qgDeCqz5pDsK8buV#
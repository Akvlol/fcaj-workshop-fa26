---
title: "Week 7 Worklog"
date: 2026-10-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Research potential approaches to optimizing project operating costs.
* Refine the business model and expand the functional scope of the system.
* Begin implementing the database and customer-facing functionalities.
* Learn about and implement staff authentication using Amazon Cognito.

### Tasks completed this week:

| Day | Tasks | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 2 | Explore cost optimization approaches using external services: <br> - Research Cloudflare <br> - Explore other external services such as GitHub, Firebase, etc. | 26/10/2026 | 26/10/2026 | <https://www.cloudflare.com/plans/> |
| 3 | - Research and revise the system's business processes: <br> + Add a workflow that allows customers to interact directly with the system <br> + Expand the project scope and objectives <br> - Revise the architecture diagram | 27/10/2026 | 27/10/2026 | |
| 4 | - Create DynamoDB tables for business operations <br> - Add default items to DynamoDB <br> - Begin implementing the customer workflow: <br> + Create a Lambda function to retrieve menu data, configure permissions, and perform testing | 28/10/2026 | 28/10/2026 | |
| 5 | - Continue implementing the customer workflow: <br> + Create a CloudFront distribution <br> + Create an S3 bucket to host the customer web interface <br> + Integrate CloudFront with API Gateway <br> + Add API methods for the customer workflow <br> + Test menu retrieval through the web interface | 29/10/2026 | 29/10/2026 | |
| 6 | - Learn about Amazon Cognito <br> - Create staff user accounts <br> - Integrate Cognito with the frontend hosted through CloudFront and configure authentication | 30/10/2026 | 30/10/2026 | |

### Week 7 Achievements:

* Updated the business model and architecture diagram, incorporating a workflow that allows customers to interact directly with the system.
* Completed the creation of DynamoDB tables and initialized default data.
* Successfully implemented menu retrieval and display through the web interface.
* Integrated CloudFront, S3, API Gateway, Lambda, and DynamoDB to support the customer workflow.
* Implemented Amazon Cognito, created staff user accounts, and configured the system's login functionality.
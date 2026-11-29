---
title: "Event 4"
date: 2026-11-14
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# CLOUDMASTERY

## 1. Event Information

- **Event name:** CloudMastery
- **Time:** 09:00 - 12:00, November 14, 2026
- **Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Sai Gon Ward, Ho Chi Minh City
- **Role:** Participant

## 2. Event Content and Main Activities

The CloudMastery event focused on building and deploying AI systems on cloud computing platforms, from the experimental stage to production environments.

The speakers shared insights into the challenges of implementing AI in businesses, the role of AWS services, and how to build secure, reliable, and scalable systems.

### 2.1. From Prototype to Production

The opening session introduced the differences between developing AI in academic and enterprise environments.

In academic environments, AI projects often focus on model accuracy and use predefined datasets. However, in enterprise environments, systems must handle constantly changing data, serve multiple users, and deliver practical business value.

Important factors when bringing an AI system into production include:

- **Security:** Protecting data and controlling access permissions.
- **Scalability:** Scaling according to usage demands.
- **Reliability:** Ensuring stable system operation.
- **Cost:** Managing and optimizing operational costs.

Through this session, I realized that a system that performs well during the experimental stage may not necessarily meet the requirements of a production environment.

### 2.2. The Role of AWS in Building AI Systems

The speaker introduced how AWS services can be used to address challenges when deploying AI applications.

Some of the services discussed included:

- **AWS Lambda:** Executes event-driven tasks without requiring server management.
- **Amazon Bedrock:** Allows applications to access AI models through APIs.
- **Amazon Bedrock AgentCore:** Supports the deployment and operation of AI Agents.
- **AWS KMS:** Supports data encryption and protection.
- **AWS IAM:** Manages identities and access permissions.
- **Amazon Bedrock Guardrails:** Establishes content controls and reduces risks associated with AI usage.

This session helped me understand how different AWS services can be combined to build a complete AI system, rather than focusing solely on selecting an AI model.

### 2.3. Case Study – Cox Automotive

The event presented a real-world case study of Cox Automotive and its efforts to scale the adoption of AI Agents across the enterprise.

With a large workforce and billions of online interactions each year, the company faces several challenges in managing, deploying, and securing AI Agents.

Some of the challenges discussed included:

- Controlling access permissions for individual AI Agents.
- Protecting customer data and internal information.
- Building a standardized deployment environment.
- Ensuring system scalability as the number of AI Agents increases.
- Monitoring and evaluating AI Agent performance.

Through this case study, I realized the importance of considering architecture and security from the beginning, especially when building large-scale systems.

### 2.4. Building AI Agents with Strands Agents SDK

The speaker introduced Strands Agents SDK, a toolkit that helps developers build AI Agents capable of interacting with external tools and data sources.

The example presented was an AI Agent that assists customers in looking up order information. Instead of relying solely on the model's existing knowledge, the AI Agent can use lookup tools to retrieve the necessary information and respond to customers.

Through this example, I gained a better understanding of how AI Agents combine language models with external tools to perform specific real-world tasks.

### 2.5. Security and Identity Management with AgentCore Identity

This was one of the topics I was most interested in because it is directly related to my major in Information Security.

The speaker explained two access control mechanisms in Amazon Bedrock AgentCore:

- **Inbound Authentication:** Authenticates users or applications when they send requests to an AI Agent.
- **Outbound Authentication:** Authenticates AI Agents when they access external APIs, tools, or resources.

In addition, the presentation introduced authorization mechanisms in AgentCore Gateway and the use of OAuth 2.0, JWT, Workload Identity, and Amazon Cognito to control interactions between AI Agents and other systems.

Through this session, I understood that securing AI Agents involves not only authenticating users but also controlling which resources the agents can access and which actions they are allowed to perform.

### 2.6. Amazon Bedrock AgentCore Memory

The next session focused on how AI Agents store information and maintain context during interactions with users.

AgentCore Memory supports two main types of memory:

- **Short-term Memory:** Stores information and context from the current interaction session.
- **Long-term Memory:** Stores useful long-term information for future interactions.

Memory allows AI Agents to maintain context, reduce the need for users to repeatedly provide the same information, and improve the overall interaction experience.

However, storing information also introduces additional requirements related to security, privacy, and user data management.

## 3. Outcomes and Key Takeaways

After attending the event, I:

- Understood the differences between developing AI in academic and enterprise environments.
- Gained awareness of the requirements for bringing a system from prototype to production.
- Expanded my knowledge of Amazon Bedrock and Amazon Bedrock AgentCore.
- Learned about building AI Agents using Strands Agents SDK.
- Gained a better understanding of Inbound Authentication and Outbound Authentication.
- Strengthened my knowledge of OAuth 2.0, JWT, and identity management.
- Learned more about how AI Agents store information and maintain context.
- Understood the importance of considering security, scalability, and cost optimization from the initial design stage.
- Improved my ability to understand and analyze real-world system architectures.
- Had more opportunities to learn from the experiences of the speakers and the AWS community.

## 4. Event Photos

My participation in the event:

![My participation in the event](../../images/4-Event/E4-Photo.jpg)
![Another photo of my participation](../../images/4-Event/E4-Photo-again.jpg)

Other event photos:

![From Prototype to Production](../../images/4-Event/E4-Prototype.jpg)

![Building an Agent with Strands](../../images/4-Event/E4-Strands.jpg)

![Authorization in Bedrock AgentCore Gateway](../../images/4-Event/E4-Authorization.jpg)

![Amazon Bedrock AgentCore Memory](../../images/4-Event/E4-Memory.jpg)

Through the CloudMastery event, I gained a better understanding that building a technology product involves more than just completing its functional requirements. A system deployed in a real-world environment must also ensure security, reliability, scalability, and reasonable operational costs.
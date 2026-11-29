---
title: "Blog 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# Why Does AWS Return Access Denied Even When an IAM Policy Allows Access?

When working with AWS Identity and Access Management (IAM), developers often use IAM policies to grant IAM users or roles permission to access AWS resources.

However, in some cases, even when an IAM policy contains an `Effect: Allow` statement for a specific action, AWS may still return an `Access Denied` error.

This happens because AWS does not evaluate just a single IAM policy. Instead, it evaluates multiple layers of security policies before deciding whether to allow or deny a request. This process is known as IAM Policy Evaluation Logic.

### Overview of AWS Identity and Access Management

AWS Identity and Access Management (IAM) is a service that helps manage identities and control access to AWS resources.

When an IAM principal, such as an IAM user or IAM role, sends a request to a service, AWS evaluates the policies applicable to that request.

The access evaluation process depends on several factors:

- **Principal:** The identity making the request.
- **Action:** The requested action or API operation.
- **Resource:** The resource that the principal attempts to access.
- **Condition:** The conditions that must be satisfied.
- **Request Context:** The actual context of the request.

Depending on the system architecture and configuration, access permissions may be affected by different types of policies.

### Policy Types That Affect Access Permissions

Four common policy types involved in the AWS access evaluation process include:

- **Identity-based Policy**
  - Attached to an IAM user, IAM group, or IAM role.
  - Defines which actions an IAM identity is allowed or denied to perform on AWS resources.

- **Resource-based Policy**
  - Attached directly to a resource, such as an Amazon S3 bucket policy.
  - Defines which principals are allowed to access the resource and under what conditions.
  - Can contain Explicit Deny statements to enforce mandatory security rules.

- **Permissions Boundary**
  - Defines the maximum permissions that identity-based policies can grant to an IAM user or IAM role.
  - Does not directly grant access permissions.
  - Helps control the scope of permissions available to IAM identities.

- **Service Control Policy (SCP)**
  - A feature of AWS Organizations.
  - Defines permission limits for principals within member AWS accounts.
  - Does not directly grant permissions but limits the scope of available permissions.
  - Can also restrict the permissions of root users in member accounts.

Each policy type serves a different purpose, allowing AWS to establish multiple layers of access control rather than relying solely on permissions granted to individual IAM identities.

Within the same AWS account, access can generally be granted through either an identity-based policy or a resource-based policy. However, for direct cross-account access, both the principal side and the resource side generally need to allow the request.

Additionally, certain cases in which resource-based policies grant permissions directly to IAM users or role sessions within the same account have specific evaluation rules regarding permissions boundaries.

### IAM Policy Evaluation Logic

AWS applies two important security principles when evaluating access permissions:

- **Implicit Deny**
  - By default, a request is denied unless a valid Allow exists under the applicable policy evaluation rules.
  - An Explicit Deny statement is not required for every action that has not been granted permission.
  - Helps enforce the principle of Least Privilege.

- **Explicit Deny**
  - An `Effect: Deny` statement applicable to a request takes precedence over Allow statements.
  - A request is denied even when other policies allow the corresponding action.
  - Ensures that mandatory security rules cannot be overridden simply by granting additional permissions.

For example, if an identity-based policy allows the `s3:GetObject` action but an S3 bucket policy contains an Explicit Deny for requests that do not use HTTPS, the application still cannot read the data unless the security condition is satisfied.

In addition to the four common policy types, the access evaluation process may also be affected by other control mechanisms:

- Session Policies.
- Resource Control Policies (RCP).
- VPC Endpoint Policies.

Therefore, the access evaluation result depends on all applicable policies and the actual context of the request.

### The Roles of Permissions Boundaries and SCPs

Permissions Boundaries and Service Control Policies are both used to restrict permissions, but they differ in their scope.

| Criteria | Permissions Boundary | Service Control Policy |
|---|---|---|
| Scope | IAM user or IAM role | Member AWS accounts within AWS Organizations |
| Purpose | Limits the maximum permissions that identity-based policies can grant | Restricts permissions at the organizational level |
| Directly grants permissions | No | No |
| Example use case | Prevents a role from using data deletion permissions granted through an identity-based policy | Restricts resource deployment in unauthorized AWS Regions |

For example, an IAM role is granted `s3:GetObject` and `s3:DeleteObject` permissions through an identity-based policy. However, its Permissions Boundary only allows `s3:GetObject`.

In this case, the permissions granted through the identity-based policy only allow the role to read objects, not delete them.

Similarly, if an SCP restricts the creation of Amazon EC2 instances in certain AWS Regions, developers cannot perform the `ec2:RunInstances` action in those restricted Regions, even when their IAM policies allow it.

### Practical Example of an Access Denied Error

Consider an application running on Amazon EC2 that uses an IAM role to read data from Amazon S3.

The IAM role has been granted permission to perform the `s3:GetObject` action. However, the application still receives an Access Denied error when attempting to access the data.

After further investigation, the cause is identified as an S3 bucket policy containing a rule that denies requests that do not use HTTPS, while the application's request does not satisfy this condition.

The policy evaluation process can be described as follows:

- **Identity-based Policy**
  - Allows the `s3:GetObject` action.

- **S3 Bucket Policy**
  - Denies requests that do not use HTTPS.

- **Policy Evaluation Result**
  - Explicit Deny takes precedence over Allow.
  - AWS returns an Access Denied error.

To resolve the issue, developers need to modify how the application connects to Amazon S3 to satisfy the security requirements rather than disabling the resource protection rule.

This example demonstrates that an Access Denied error is not always caused by insufficient IAM permissions. In some cases, it indicates that a security control layer is functioning as intended.

### Troubleshooting Access Denied Errors

When encountering an Access Denied error, developers should not immediately grant AdministratorAccess permissions to an IAM user or IAM role.

Instead, they can follow these troubleshooting steps:

1. **Identify the Principal**
   - Verify the actual identity making the request.
   - Determine whether the request is made by an IAM user, IAM role, or assumed role session.

2. **Verify the Action and Resource**
   - Check the requested API action.
   - Determine whether the resource ARN and conditions specified in the IAM policy are appropriate.

3. **Review Resource-based Policies**
   - Determine whether the resource contains Explicit Deny statements or specific access conditions.

4. **Review Permissions Boundaries and SCPs**
   - Identify permission restrictions applied at the IAM identity or AWS Organizations level.

5. **Examine the Request Context**
   - Check the AWS Region, IP address, HTTPS connection, condition keys, and relevant dependent permissions.

6. **Use Supporting Tools**
   - IAM Policy Simulator.
   - IAM Access Analyzer.
   - AWS CloudTrail.

AWS also provides additional details in certain Access Denied error messages, helping developers identify the policy type or reason responsible for denying the request.

A systematic troubleshooting approach helps identify the exact cause of an error without granting unnecessary permissions.

### What I Learned

Through researching and writing this blog post, I gained a better understanding of how AWS IAM evaluates access permissions through multiple layers of security policies rather than relying solely on permissions directly granted to IAM users or roles.

Some key lessons I learned include:

- An IAM policy containing an Allow statement does not guarantee that a request will be accepted.
- Explicit Deny always takes precedence over Allow statements when they apply to the same request.
- Permissions Boundaries and SCPs restrict permissions rather than directly granting access.
- Resource-based policies provide an additional layer of security control directly at the resource level.
- All applicable policies and the request context should be considered when troubleshooting Access Denied errors.
- AdministratorAccess should not be used as a default solution for permission-related errors.
- IAM Policy Simulator, IAM Access Analyzer, and AWS CloudTrail are useful tools for reviewing and analyzing access permissions.
- Combining multiple layers of access control helps build systems that follow the principles of Least Privilege and Defense in Depth.

This knowledge helps me better understand AWS IAM while improving my ability to troubleshoot permission-related issues and design secure architectures on AWS.

### Illustration

![AWS IAM Policy Evaluation Logic](../../images/3-Blogs/3v4.jpg)

The AWS IAM policy evaluation process and the interactions between different policy types when determining whether to allow or deny a request.

### References

This blog post was compiled and developed based on official AWS documentation:

- **AWS Security Blog – IAM Policy Types: How and When to Use Them**

  https://aws.amazon.com/blogs/security/iam-policy-types-how-and-when-to-use-them/

- **AWS Documentation – Policy Evaluation Logic**

  https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html

- **AWS Documentation – Permissions Boundaries for IAM Entities**

  https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html

- **AWS Documentation – Troubleshoot Access Denied Error Messages**

  https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied.html

### Blog Post Link:

https://www.facebook.com/groups/awsstudygroupfcj/permalink/2345908409507451/
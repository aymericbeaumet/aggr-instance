---
title: 'Introducing Cloud Workload Security: A policy check before cloud changes'
link: https://blog.cloudflare.com/introducing-cloud-workload-security/
source: blog-cloudflare-com
published: 2026-12-10T14:00:00Z
updated: 2026-12-10T14:00:00Z
first_seen: 2026-12-11T01:55:14.121272709Z
authors:
- Neil Brown
- Vernon Jefferson
- Noelle Kagan
labels:
- aws
- cloud security
- cloud workload security
- cloudflare one
- data loss prevention
- data protection
- google cloud
summary: Most tools find cloud misconfigurations after they're live. Cloud Workload Security prevents them, blocking risky AWS, Google Cloud, and Cloudflare API calls before they take effect.
content: extracted
html: 2026-12-10-introducing-cloud-workload-security-a-policy-check-before.html
remote_preview:
  url: https://blog.cloudflare.com/_emdash/api/media/file/01M9BK9H1XS7D0JPHFYMCA8ECB.png
---

Most cloud security tools detect misconfigurations *after* deployment. Whether it is a database left public or an overly permissive IAM policy, by the time an alert fires, the risky resource is already live — adding to a backlog of issues for security teams to investigate, and developers to fix retroactively. Beyond the operational drag, this reactive approach leaves a window of exposure, and particularly for teams under strict compliance requirements, that window of exposure is simply not acceptable.

Cloud Workload Security (CWS) takes a different approach by moving the security check directly into the API request path. Today, we are introducing CWS in beta with support for AWS, Google Cloud, and Cloudflare APIs.

Bringing [Kivera’s technology](https://blog.cloudflare.com/cloudflare-acquires-kivera) to Cloudflare, CWS operates as a proxy deployed locally within your environment, ensuring you maintain full ownership of your data and logs. It evaluates the API calls made by developers, CI/CD pipelines, or workloads against your defined guardrails. If a request breaks policy, it is blocked inline, returning actionable feedback to the caller. Developers get immediate feedback to fix their deployment code before the infrastructure is ever created, stopping misconfigurations at the source. Meanwhile, security teams can forward all event data directly to SIEMs like Splunk for centralized auditing.

## Different tools, the same cloud APIs

There are countless ways a developer can deploy to the cloud. They might run a set of CLI commands, apply a Terraform template, write code with a cloud SDK, or deploy through an enterprise CI/CD pipeline. Whatever the tooling choice, each deployment results in many API calls being executed by the cloud provider.

An API call can pass every native authorization check and still create an unsafe resource. An unencrypted database, a publicly accessible function, or missing resource tags are just a few common examples of the thousands of possible misconfigurations. CWS introduces a control point into the API call path to ensure the resource being created or modified complies with policy.

## Stop risky deployments before they take effect

Take a cluster in Amazon Redshift, a popular data warehousing service. If a developer accidentally sets the `PubliclyAccessible` parameter to `true`, the cloud provider will create the cluster exactly as requested, potentially making the company’s data warehouse publicly reachable. A later security scan may detect the misconfiguration as a breach of policy, but only after the risky resource is already live. CWS moves that decision into the request path instead. It checks the API calls before they reach the cloud provider, blocks the risky create request, and returns feedback so the developer can correct the parameter and redeploy. The misconfigured cluster is never deployed publicly, so there’s no exposed resource to remediate.

The diagram below shows this example with CWS in the workflow. On the first attempt, CWS identifies that the request enables public access — a breach of policy. It blocks the create request and tells the developer why. The developer now updates their deployment code and redeploys. The corrected request passes CWS’s policy evaluation and continues to AWS for execution. The cluster is created without any public exposure, in line with policy.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01M9BK9PYE1XVS1AVEG5ZPGE76.png&w=1430&h=686&f=webp&fit=cover&position=center)

The Redshift create request is blocked when public access is enabled in the first attempt, and allowed once the configuration is corrected.

While detection still has an important role in a layered security model, CWS reduces alert and remediation toil by preventing the misconfiguration in the first place. Developers receive immediate feedback so they can fix the problem in their deployment code. Those fixes carry forward into future deployments, improving security posture beyond the initial blocked request.

## Apply policy to the request, not the tool

Permission to change a resource doesn’t necessarily constrain how it can be configured. An AWS identity and access management (IAM) policy can grant a deployment pipeline permission to add security group rules without restricting the ports or source IP ranges those rules allow.

The diagram below shows the same change made through Terraform and Boto3, the AWS SDK for Python. Both attempt to open Secure Shell (SSH) access on port `22` from any IPv4 address (`0.0.0.0/0`). CWS maps both attempts to the same AWS operation, `ec2:AuthorizeSecurityGroupIngress`, and evaluates the request parameters against the same policy. It blocks both requests containing the public range. If the private range `10.0.0.0/8` were specified instead, the request would pass the CWS policy check and continue to AWS, where AWS’s own permissions still apply.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01M9BK9RNAABPXFYRVB7DGVSCF.png&w=1430&h=838&f=webp&fit=cover&position=center)

Different tools, the same CWS policy. CWS blocks SSH access from 0.0.0.0/0 but would allow the same change using 10.0.0.0/8.

The same policy could be extended to block the IPv6 equivalent range `(::/0)` and protect against later changes through `ec2:ModifySecurityGroupRules`. With the checks applied at the API request level, developers can use the tools that fit their workflows without security teams having to reimplement the guardrails for each one.

The same approach applies to Cloudflare APIs. For example, a team with EU data residency requirements can configure a CWS policy to block R2 bucket-creation requests that do not specify the EU jurisdiction. CWS checks that setting in requests made through the Cloudflare REST API, before the bucket is created.

## Check the destination, not just the endpoint

The same checks extend beyond deployments to the API calls workloads make at run time. An application running on an Amazon EC2 instance might send customer records to an AWS Lambda function for processing. If the application is compromised, an attacker could try to send those records to a function in their own AWS account, using their own credentials. A network rule that allows access to the Lambda API endpoint does not distinguish between trusted and untrusted destination accounts.

With CWS in the request path, a policy checks the destination account against a list of approved corporate accounts. As shown in the diagram below, a request to a function in a corporate account is allowed, while a request to a function in an unapproved account is blocked before the records are sent.

![](https://blog.cloudflare.com/_image?href=https%3A%2F%2Fblog.cloudflare.com%2F_emdash%2Fapi%2Fmedia%2Ffile%2F01M9BK9MQYHVPVXRTHRB8ZW3AT.png&w=1430&h=608&f=webp&fit=cover&position=center)

Both requests use the same Lambda API endpoint. CWS allows requests targeting an approved account and blocks those targeting an unapproved account.

This risk isn’t unique to any particular cloud provider. A core principle of Cloud Workload Security is that allowing access to a cloud service doesn’t mean *every* account or tenant for that service is a trusted destination.

## Define the policy, choose how it applies

Different applications and teams have different risk profiles. You might require sensitive production workloads to remain private while allowing public access for your public website. CWS uses filters to apply the right policies to each, rather than imposing the same restrictions on every request.

Filters can match customizable identities, known as “workloads" in CWS, built from the caller’s cloud account, credentials, source network, or other request attributes. These identities let you apply controls to particular individuals, teams, or workloads. CWS also uses an operation map (discussed below) to let you target specific cloud services and API operations, so a policy can cover a single action or a broader set of related changes.

When a request matches a policy’s filters, Rego determines whether it’s allowed. Rego is the powerful policy language used by Open Policy Agent, with a wide range of [built-in functions](https://www.openpolicyagent.org/docs/policy-reference/builtins). You can combine these functions into reusable rules that express your organization’s security requirements, from checking a single parameter to evaluating complex combinations of request values.

```
package policy.redshift_public_access

default valid := false

# CreateCluster must explicitly disable public access.
valid if {
  input.application.operation == "CreateCluster"
  input.http.request.body.PubliclyAccessible == false
}

# ModifyCluster must not enable public access.
valid if {
  input.application.operation == "ModifyCluster"
  not input.http.request.body.PubliclyAccessible
}
```

The policy above enforces the Redshift guardrail from our earlier example. It only allows requests for Redshift `CreateCluster` when `PubliclyAccessible` is explicitly set to `false`. Any subsequent `ModifyCluster` requests can update other settings or reapply `false`, but cannot change it to `true`. This prevents public access from being enabled both during creation and through later updates all within a single policy.

The same approach applies to Cloudflare APIs. For workloads that must store data in the European Union, CWS can require R2 bucket-creation requests to explicitly select the EU jurisdiction. Requests that omit the jurisdiction or select another value are blocked before the bucket is created. This check is particularly useful at creation time because an R2 bucket’s jurisdiction cannot be changed later.

```
package policy.cloudflare_r2_jurisdiction

default valid := false

# Require new R2 buckets to use the EU jurisdiction.
valid if {
  input.http.request.headers["cf-r2-jurisdiction"] == "eu"
}
```

## How Cloud Workload Security works

Because CWS runs in your own cloud account, you control where it sits and which traffic passes through it. You may start by routing requests from deployment tools through CWS, extend enforcement to cloud API calls made by workloads, or make it the required path for cloud API traffic leaving your environments. The choice is yours.

When a request reaches the proxy, CWS maps it to a recognizable cloud-provider operation, such as the AWS IAM action `redshift:CreateCluster` from our earlier example. You can scope policies using familiar actions rather than matching HTTP methods, hosts, and paths yourself. Together with workload scoping, these mappings help CWS select the relevant policies for each request, avoiding unnecessary policy evaluation.

When cloud providers introduce new features and services, they update their SDKs to support the corresponding API changes. Those SDK releases automatically trigger updates to CWS’s operation map, keeping coverage closely in step with provider releases so you can apply guardrails to new capabilities as you adopt them. Mapping updates are distributed independently of the proxy software, so extending coverage does not require redeploying the proxy.

The proxy pulls configuration, policies, and the latest operation mappings from the Cloudflare control plane, then uses those local copies to evaluate requests within your environment. Policy decisions happen on the proxy, directly in the request path.

## Get started with Cloud Workload Security

Cloud Workload Security is available in open beta to all Cloudflare customers. Set up a [Cloudflare One account](https://developers.cloudflare.com/cloudflare-one/setup/), [deploy the CWS proxy](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/), and start applying policies.

---
title: Technical analysis of the November 2026 security incident
link: https://1password.com/blog/security-incident-technical-analysis-nov-2026
source: hnrss-org
published: 2026-12-17T17:40:40Z
updated: 2026-12-17T17:40:40Z
first_seen: 2026-12-17T19:15:14.371200452Z
authors:
- wondersky
content: extracted
html: 2026-12-17-technical-analysis-of-the-november-2026-security-incident.html
extra:
  comments_url: https://news.ycombinator.com/item?id=50939388
  num_comments: 74
  points: 111
---

## Executive summary

On November 17, a threat actor began using a stolen GitHub token to access and download 1Password source code and data. On November 19, they used the same token to push malicious code that our release process deployed to a backend service. The threat actor used the compromised backend service to download certain data. **Your vault data, the items in them, and the keys that protect them were not downloaded and are safe.**

1Password took immediate action, disabling the compromised GitHub account, revoking the stolen token, and removing the access the threat actor had created, which prevented any further attempts to make unauthorized changes to our infrastructure and data. We also engaged CrowdStrike for a full independent investigation and advise on our containment efforts. Should any of the conclusions within this report change, we will provide an update.

We’re sharing what we learned from our investigation so other security teams can learn from what happened and take proactive steps to reduce their own risk. This analysis answers four questions:

- What happened?

- What information did the threat actor obtain?

- Why did customer vault contents and the keys that protect them remain secure?

- How did we break the attack chain, and what remediation have we completed?

## What happened?

The goal of this section is to describe the threat actor’s techniques and capabilities. Detection and response activities are included only where necessary for context.

### Stage zero: Fraudulent interview

In early November 2026, a “recruiter” approached a 1Password developer on LinkedIn about a backend development role for a large European fintech company. The developer agreed to participate in the application process and a “live coding challenge." On November 14, they downloaded a repository onto their personal computer and completed the coding challenge. That download also included the threat actor’s malicious code.

While exploitation occurred on a personal device, our investigation indicates that the threat actor leveraged an established SSH connection to pivot to the developer’s 1Password Linux device which only had partial security tooling deployed.\* This compromise enabled the threat actor to steal the developer’s 1Password GitHub CLI OAuth token for our internal GitHub organization.

*\*See ‘*[*How we’ve broken the attack chain*](https://1password.com/blog/security-incident-technical-analysis-nov-2026#attack-chain)*’ for more information*

### Stage one: Permission discovery & repository collection

*Start: November 17, 20:35:39 UTC*

Initial access with the stolen GitHub CLI OAuth token began on November 17. Appearing from 45\[.\]155\[.\]39\[.\]82, the threat actor used their own device and began investigating access:

`GET /user
GET /user/orgs
GET /user/repos?affiliation=owner,collaborator,organization_member
User-Agent: credential-audit/1.0`

With permissions  `gist`, `read:org`, `read:packages`, `repo`, `workflow`, the threat actor paged through repositories:

`GET /organizations/{org_id}/repos?type=private
GET /organizations/{org_id}/repos?type=all
User-Agent: repo-inventory/1.0`

Then, the threat actor completed initial `git clone` operations, downloading their first repositories in less than nine minutes from initial access. After a cooldown period of about two days, the threat actor returned on November 19 to clone additional repositories.

### Stage two: Testing credentials in files

*Start: November 19, 04:23:14 UTC*

The threat actor exploited a credential hard-coded in one of the stolen repositories.\* The credential, an AWS service account access key, did not belong to the compromised developer. Logs demonstrated the threat actor tested the credential. This key held very limited permissions. The key could only list file names in one non-production bucket:

`sts:GetCallerIdentity             success
tagging:GetResources              AccessDenied
s3:ListBuckets                    AccessDenied
lambda:ListFunctions              AccessDenied
ec2:DescribeInstances             UnauthorizedOperation
ec2:DescribeRegions               UnauthorizedOperation
iam:GetUser                       AccessDenied
iam:ListAttachedUserPolicies      AccessDenied
iam:ListUserPolicies              AccessDenied
s3:ListObjects (one bucket)       success`

*\*See ‘*[*How we’ve broken the attack chain*](https://1password.com/blog/security-incident-technical-analysis-nov-2026#attack-chain)*’ for more information*

### Stage three: Targeting list creation & defense evasion

*Start: November 19, 12:31:33 UTC*

The threat actor returned to GitHub with a new user agent, `repository-audit-readonly`, and completed broad REST API requests.

`GET /repositories/{id}/environments
GET /repositories/{id}/environments/{environment}/secrets
GET /repositories/{id}/environments/{environment}/variables
GET /repositories/{id}/actions/secrets
GET /repositories/{id}/actions/workflows`

The threat actor then narrowed their focus to infrastructure repositories. Under the user agent `dump-assessment`, the threat actor listed each repository’s secret names and read their rulesets in detail.

`GET /repositories/{id}/actions/secrets
GET /repositories/{id}/rulesets
GET /repositories/{id}/rulesets/{ruleset_id}`

We concluded that the threat actor was building a target list: which repositories held deployment credentials, under what names, and which branches and tags were protected.

Reading rulesets first allowed the threat actor to avoid protected branches and tags, limiting failed attempts in logs. Combined with the tool-like user agent names, we assessed this activity as deliberate defense evasion.

### **Stage four: Secrets stealing via poisoned GitHub pipeline**

*Start: November, 19 13:40:28 UTC\**

Within minutes of gathering the targeting list from Stage Three, the threat actor used three steps to steal the repository’s secrets:

#### Step one: Read the target workflow

The threat actor downloaded the existing workflow (e.g. `deploy.yml`) to acquire the SHA of the workflow file being replaced. The workflow did not contain any hard-coded credentials, only secret names discovered in Stage Three.

`GET /repositories/{id}/contents/.github/workflows/{existing}.yaml    200`

#### Step two: Create a new branch, overwrite the workflow, and let CI run it

The threat actor created a new branch, `audit-<repo>-<number>`, from the latest commit on main. Branch protection only covered main and release branches, so the new branch was unprotected.

On the new branch, the threat actor replaced the workflow with their own version. The new version encoded the workflow’s secrets and printed them to the job log.

`POST /repositories/{id}/git/refs                          201   new branch`

`PUT  /repositories/{id}/contents/.github/workflows/{existing}.yaml   200   overwrite`

The threat actor then triggered the workflow using two techniques:

- **Technique 1 (Manual run**): Where the workflow could be started manually, the threat actor ran it from the new branch with an API call. `POST /repositories/{id}/actions/workflows/{existing}.yaml/dispatches   204`

- **Technique 2 (Pull Request):** Where the workflow only ran on pull requests, the threat actor opened a pull request from the new branch into main. Because the branch was in our own repository rather than a fork, GitHub treated it as trusted. `POST /repositories/{id}/pulls    201`

In both cases, GitHub passed the workflow’s secrets to the job, and the threat actor’s code printed them in an encoded form. GitHub’s secret masking does not detect encoded secrets.

#### Step three: Collect the log

The threat actor polled the workflow’s run until the run completed and downloaded the log archive containing the encoded secrets.

`GET /repositories/{id}/actions/workflows/{existing}.yaml/runs   200   (repeated)`

`GET /repositories/{id}/actions/runs/{run_id}/logs               302   (redirect to the log archive)`

\*Stages Four to Seven overlap. The threat actor began the production deployment (Stage Six) seconds after creating their first branch to steal secrets. The threat actor tested the stolen secrets (Stage Five) while the code was already running in production and exporting data (Stage Six and Seven).

### Stage five: Stolen secrets acquired & leveraged

*Start: November 19 13:40:50 UTC*

The stolen secrets from Stage Four enabled the threat actor to test and expand access.

#### Failed

- **Bot account token**: The threat actor tried a bot account's personal access token against several repositories. All repositories returned `404`, and the threat actor never tried the token again. Earlier in 2026 we disabled GitHub classic personal access token for this organization access in favor of fine‑grained access tokens.

#### Successful (but not useful):

- **Second AWS access key:** The threat actor used this key two seconds after downloading the encoded secret from the workflow log (Stage Four). The threat actor ran the same checks as in Stage Two. The threat actor could assume one read-role, all other actions were denied.

  `sts:AssumeRole    session name: read-only-inventory         success
  ec2:DescribeInstances                         UnauthorizedOperation
  lambda:ListFunctions                                   AccessDenied`

The threat actor did not use the second AWS Key again.

#### Successful

- **Three GitHub App Private Keys**: Exposed as a result of Stage Four (not used or tested until Stage Eight) the keys gave the threat actor write access to code and releases.

### Stage six: Production code deployment

*Start: November 19, 13:40:41 UTC*

The threat actor targeted production directly in our internal GitHub organization. In a backend service’s repository, dubbed Repository 1, the threat actor pushed a tag that matched the release pattern, which our pipeline built into a container image and deployed to production:

`Author:  dump-bot <dump-bot[@]localhost>     `

`Tag:     release/2026.11.19.dump-git`

`Message: Add streaming offline dump`

Misconfigured tag protection rules allowed the bypassing of our deployment and approval processes and let the threat actor's code reach production.\* The commit added a database export and altered an existing API path to retrieve it. The commit also rewrote the service’s release workflow, stripping out steps not needed to deploy, such as tests.

The first release failed. The threat actor downloaded the failed job’s logs and 30 seconds later, pushed a fix that restored a supporting container the deployment needed. The next build was successfully deployed to production.

The threat actor continued pushing releases to optimize the export and fixed each failure. Overall, within 21 minutes the threat actor pushed code to this repository five times with three successful deployments.

The threat actor’s deployments were built to export data (Stage Seven). The code ran only on our servers. The deployments did not change any 1Password apps or browser extensions or modify customer data.

*\*See ‘*[*How we’ve broken the attack chain*](https://1password.com/blog/security-incident-technical-analysis-nov-2026#attack-chain)*’ for more information*

### Stage seven: Staging & exfiltration

*Start: November 19, 13:46:50 UTC*

The threat actor never connected to the database or the storage directly. The code ran inside the production service and used that service's own cloud role.

1. **Deploy**: The threat actor deployed their modified code to production (Stage Six).

2. **Read**: The modified code ran \`SELECT \*\` on database tables, using the service’s own production database credentials.

3. **Stage**: It wrote the rows in chunks as files into the customer file-attachments bucket. Each file went under its own made-up account ID.

4. **Serve**: The code took over an existing route (GET /api/v2/template/default/{uuid}) and returned 24-hour TTL download links. The links were signed with the service’s own CDN signing key.

5. **Request**: The threat actor polled that route from 45\[.\]155\[.\]39\[.\]82 and received the signed links.

6. **Download**: The threat actor never accessed the bucket directly. Every file came through the CDN in front of it ([f.1passwordusercontent.com](http://f.1passwordusercontent.com)). The threat actor downloaded staged files holding user records and file-reference rows.\*

 *\*See ‘*[*The Data Taken and What It Means’*](https://1password.com/blog/security-incident-technical-analysis-nov-2026#data-means) *for more information*

### Stage eight: Rollback & attempted re-releases

*Start: November 19, 14:11 UTC*

24 minutes after the malicious version went live responders rolled back the service and suspended our continuous delivery tool. Therefore, no further releases were able to make it to production. The following were failed attempts by the threat actor to re-deploy the code from Stage Six to production.

- **Repository 1**: The threat actor retried the same technique in Stage Six. The workflow ran successfully, but because of the suspension, it had no impact on production.

- **Repository 2:** The threat actor authored and pushed a workflow in another repository (Repository 2). This attempted lateral movement workflow was designed to re-tag a previous malicious release of the original service for production.

- **Repository 3**: The threat actor added the Stage Six service’s release to Repository 3’s Kubernetes manifests in an attempt to deploy across namespace boundaries.

As responders revoked access, the threat actor pivoted from the GitHub OAuth token (Stage One) to the GitHub App private keys (exposed in Stage Four and listed in Stage Five). The threat actor also tried to restore access, attempting to unsuspend one of the Apps eleven times in under two minutes.

### Stage nine: Credential replay & re-entry attempts

*Start: November 20 18:25 UTC*

In the following days, the threat actor continued attempting access across the environment.

Examples include:

1. Probing the removed dump route, including encoded variants

   `GET /api/v2/template/default/offline/
   GET /api/v2/template/default/off%256cine`

2. Polling dead routes with repeated user agents

   `offline-mail-monitor/1.0
   offline-direct-mail-monitor/1.0
   offline-slack-email-monitor/1.0
   offline-lcl-monitor/1.0
   offline-dump-downloader`

3. Attempting credentials, keys, tokens and accounts already blocked or rotated across our environment

Sign-in attempts to API endpoints and visits to our blog site included the user agents `OpenCode/1.0.0` and `OpenCode-User/1.0`. These user agents are associated with OpenCode, an AI coding agent.

The last evidence of the threat actor’s access attempt was on November 26.

### Timeline

| **Time (UTC)**                    | **Stage** | **Event**                                                                                                           |
| --------------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------- |
| November 14                       | Zero      | Malicious coding challenge executed on a personal computer                                                          |
| November 17, 20:35:39             | One       | First use of the stolen token                                                                                       |
| November 17, 20:42:04             | One       | Repositories listed                                                                                                 |
| November 17, 20:43:32             | One       | First repositories cloned                                                                                           |
| November 19, 04:23:14             | Two       | First AWS key tested                                                                                                |
| November 19, 09:55:40             | One       | Second round of repositories cloned                                                                                 |
| November 19, 12:31:33             | Three     | Broad REST API requests begin                                                                                       |
| November 19, 13:27:06 to 13:31:05 | Three     | Repositories' secret names and rulesets read                                                                        |
| November 19, 13:40:28             | Four      | First workflow overwritten and run to steal secrets                                                                 |
| November 19, 13:40:41             | Six       | First malicious release pushed                                                                                      |
| November 19, 13:40:50 to 13:55:41 | Five      | Secrets acquired from workflow runs                                                                                 |
| November 19, 13:43:02 to 13:43:47 | Six       | First release fails; fix pushed                                                                                     |
| November 19, 13:46:49             | Six       | First deployment live in production                                                                                 |
| November 19, 13:46:50             | Seven     | First export files written to storage                                                                               |
| November 19, 13:47:45 to 14:04:18 | Six       | Pushing optimized releases and fixing failures                                                                      |
| November 19, 13:53                | Seven     | First export files downloaded through the CDN                                                                       |
| November 19, 13:54:04             | Five      | Second AWS key tested                                                                                               |
| November 19, 14:11                | Eight     | Service rolled back (24 minutes after going live, 4 of the 24 minutes were related to the propagation over the CDN) |
| November 19, 14:17:10 to 14:32:59 | Eight     | Repository 1: threat actor pushes more releases that don't reach production                                         |
| November 19, 14:18:38             | Four      | Second round: pull requests opened in more repositories to steal secrets                                            |
| November 19, 14:19:13 to 14:23:28 | Five      | Final workflow logs with secrets downloaded                                                                         |
| November 19, about 14:22          | Five      | Bot account token tested                                                                                            |
| November 19, 14:50:28             | Eight     | Repository 2: workflow pushed to re-tag a previous malicious release                                                |
| November 19, 15:09:30 to 15:36:13 | Eight     | Repository 3: service release added to Kubernetes manifests                                                         |
| November 19, 15:41:44 to 15:43:33 | Eight     | Threat actor attempts to unsuspend an App 11 times                                                                  |
| November 20, 18:25                | Nine      | Probed removed dump route                                                                                           |
| November 21                       | Nine      | Polling dead routes with repeated user agents                                                                       |
| November 21 to November 23        | Nine      | Attempting blocked or rotated credentials, tokens and accounts                                                      |
| November 26, 13:58:41             | Nine      | Last evidence of threat actor(OpenCode-User/1.0)                                                                    |

## The threat actor and IOCs

### Threat profile

Several aspects of the attack suggest it was AI-assisted:

- **User agents**: The threat actor used unique, descriptive user agents for each task. While possibly an attempt at defense evasion, the naming conventions are also consistent with AI generation. The threat actor’s sign-in attempts and web fetches also included user agents related to OpenCode, an AI coding agent.

- **Speed**: Within seconds, the threat actor would steal and use credentials or assess failures and deploy a fix. These tasks required rapid problem solving and support the plausibility of AI assistance.

- **Descriptive commit messages**: The threat actor included hyper-specific and verbose commit messages, a pattern consistent with AI-generated code.

- **Single IP & repetitive actions**: The threat actor operated almost entirely from a single IP address while reattempting failed routes and rejected credentials. This activity is disparate from sophisticated operators who rotate to other IP addresses or change their approach.

### Indicators of compromise

| **Type**                    | **Value(s)**                                                                                                                 | **Context**                                        |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| IPv4 address                | 45\[.\]155\[.\]39\[.\]82                                                                                                     | Threat actor IP (Commercial UK hosting provider)   |
| User agent                  | credential-audit/1.0                                                                                                         | Token validation                                   |
| User agent                  | repo-inventory/1.0                                                                                                           | Repository listing                                 |
| User agent                  | repository-audit-readonly                                                                                                    | Secrets reconnaissance and theft                   |
| User agent                  | dump-assessment, offline-dump-assessment                                                                                     | Ruleset and secrets review                         |
| User agent                  | offline-dump, dump-monitor, dump-log                                                                                         | Malicious release preparing and monitoring         |
| User agent                  | credential-inventory, credential-check, commit-check                                                                         | GitHub App identity use                            |
| User agent                  | {service}-dump-rescue, direct-db-offline                                                                                     | Dump tool rebuild                                  |
| User agent                  | direct-db-offline                                                                                                            | Dump tool deployment                               |
| User agent                  | offline-dump-downloader                                                                                                      | Dump route requests                                |
| User agent                  | offline-mail-monitor/1.0, offline-direct-mail-monitor/1.0, offline-slack-email-monitor/1.0                                   | Dump route polling                                 |
| User agent                  | vector-check                                                                                                                 | Route probing                                      |
| User agent                  | read-only-credential-check                                                                                                   | GitHub App token test                              |
| User agent                  | OpenCode/1.0.0, OpenCode-User/1.0                                                                                            | Sign-in attempts and web fetches (legitimate tool) |
| User agent                  | aws-cli/1.46.0 & Boto3/1.43.101 on Linux 6.1.0-52-amd64 with Python 3.11.2; git/2.39.5; Python-urllib/3.11; curl/7.88.1      | Threat actor host tooling (common software)        |
| Git commit author           | dump-bot \<dump-bot\[@\]localhost>                                                                                           | Malicious release commits                          |
| Git ref pattern             | audit-{repo}-{number}, audit-identity-{repo}-{number}                                                                        | Rewritten workflow branches                        |
| Git ref pattern             | release/{YYYY.MM.DD}.dump-git, .dump-git2 to .dump-git8                                                                      | First dump tool releases                           |
| Git ref pattern             | rescue/{service}-001                                                                                                         | First dump tool redeployment                       |
| Git ref pattern             | v0.0.0-rescue-{service}-001, v0.0.0-offline-code-001, v0.0.0-offline-dump-001                                                | Second dump tool releases                          |
| Workflow title              | "Read-only credential probe"                                                                                                 | Rewritten workflows                                |
| Commit message              | "Add streaming offline dump", "Persist dump chunks every fifty thousand rows", "Import database rows driver for dump chunks" | Malicious release commits                          |
| File name                   | offline.go                                                                                                                   | Second dump tool source                            |
| URL path                    | /api/v2/template/default/offline, /offline, /offline/table?table={table}                                                     | Dump routes added by threat actor code             |
| Cloud session name          | read-only-inventory                                                                                                          | AssumeRole session name                            |
| TLS fingerprint (JA4 / JA3) | t13d3113h1\_e8f1e7e78f70\_d339722ba4af / 46531b76d4d69e9c86d481cf71fa4933                                                    | Most scripted web traffic (not unique)             |
| TLS fingerprint (JA4 / JA3) | t13d3112h2\_e8f1e7e78f70\_b26ce05bbdd6 / 0149f47eabf9a20d0893e2a44e5a6323                                                    | curl and CLI probing (not unique)                  |

### MITRE ATT&CK techniques

| **Tactic**           | **Technique**                                                                                                                    | **Reference**                                                |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Resource Development | Obtain Capabilities: Artificial Intelligence ([T1588.007](https://attack.mitre.org/techniques/T1588/007/))                      | Stage Nine; Threat Profile                                   |
| Initial Access       | Valid Accounts: Cloud Accounts ([T1078.004](https://attack.mitre.org/techniques/T1078/004/))                                    | Stage One                                                    |
| Credential Access    | Steal Application Access Token ([T1528](https://attack.mitre.org/techniques/T1528/))                                            | Stage Zero; Stage Four                                       |
| Credential Access    | Unsecured Credentials: Credentials In Files ([T1552.001](https://attack.mitre.org/techniques/T1552/001/))                       | Stage Two; Stage Nine                                        |
| Credential Access    | Credentials from Password Stores: Cloud Secrets Management Stores ([T1555.006](https://attack.mitre.org/techniques/T1555/006/)) | Stage Four                                                   |
| Credential Access    | Brute Force ([T1110](https://attack.mitre.org/techniques/T1110/))                                                               | Stage Nine                                                   |
| Discovery            | Account Discovery: Cloud Account ([T1087.004](https://attack.mitre.org/techniques/T1087/004/))                                  | Stage One; Stage Two; Stage Five                             |
| Discovery            | Cloud Service Discovery ([T1526](https://attack.mitre.org/techniques/T1526/))                                                   | Stage One; Stage Three                                       |
| Discovery            | Cloud Infrastructure Discovery ([T1580](https://attack.mitre.org/techniques/T1580/))                                            | Stage Two; Stage Five                                        |
| Discovery            | Cloud Storage Object Discovery ([T1619](https://attack.mitre.org/techniques/T1619/))                                            | Stage Two                                                    |
| Collection           | Data from Information Repositories: Code Repositories ([T1213.003](https://attack.mitre.org/techniques/T1213/003/))             | Stage One                                                    |
| Collection           | Data from Information Repositories: Databases ([T1213.006](https://attack.mitre.org/techniques/T1213/006/))                     | Stage Seven                                                  |
| Collection           | Automated Collection ([T1119](https://attack.mitre.org/techniques/T1119/))                                                      | Stage One; Stage Seven                                       |
| Collection           | Archive Collected Data: Archive via Library ([T1560.002](https://attack.mitre.org/techniques/T1560/002/))                       | Stage Seven                                                  |
| Collection           | Data Staged: Remote Data Staging ([T1074.002](https://attack.mitre.org/techniques/T1074/002/))                                  | Stage Seven                                                  |
| Collection           | Data from Cloud Storage ([T1530](https://attack.mitre.org/techniques/T1530/))                                                   | Stage Seven                                                  |
| Execution            | User Execution: Malicious File ([T1204.002](https://attack.mitre.org/techniques/T1204/002/))                                    | Stage Zero                                                   |
| Execution            | Poisoned Pipeline Execution ([T1677](https://attack.mitre.org/techniques/T1677/))                                               | Stage Four; Stage Six                                        |
| Execution            | Software Deployment Tools ([T1072](https://attack.mitre.org/techniques/T1072/))                                                 | Stage Six; Stage Eight                                       |
| Execution            | Deploy Container ([T1610](https://attack.mitre.org/techniques/T1610/))                                                          | Stage Six; Stage Eight                                       |
| Defense Evasion      | Use Alternate Authentication Material: Application Access Token ([T1550.001](https://attack.mitre.org/techniques/T1550/001/))   | Stage One; Stage Eight; Stage Nine                           |
| Defense Evasion      | Masquerading ([T1036](https://attack.mitre.org/techniques/T1036/))                                                              | Stage Three; Stage Four; Stage Six; Stage Seven; Stage Eight |
| Persistence          | Account Manipulation ([T1098](https://attack.mitre.org/techniques/T1098/))                                                      | Stage Eight                                                  |
| Privilege Escalation | Valid Accounts: Cloud Accounts ([T1078.004](https://attack.mitre.org/techniques/T1078/004/))                                    | Stage Five; Stage Seven                                      |
| Exfiltration         | Exfiltration Over Web Service ([T1567](https://attack.mitre.org/techniques/T1567/))                                             | Stage Seven                                                  |

## The data taken and what it means

The threat actor downloaded account records for a subset of our users. We’ve analysed access logs for evidence that encrypted vault contents were accessed and found that **no vault data was accessed or downloaded**. We also engaged CrowdStrike for a full independent investigation and advise on our containment efforts. Should any of the conclusions within this report change, we will provide an update. With the process described above in [Stage Seven](https://1password.com/blog/security-incident-technical-analysis-nov-2026#stage-7), the threat actor downloaded rows from two database tables: the main `users` table and a `file_references` table. The data came from our U.S. environment (1Password.com). 1Password regions are intentionally kept on separate infrastructure, so the Canadian (1Password.ca), European (1Password.eu), or other environments were not affected. Your vaults, the items in them, and the keys that protect them are encrypted with a key derived from your Account Password and your [Secret Key](https://support.1password.com/secret-key-security/), which is a random key generated on your device. For SSO users, the [Device Key](https://1password.com/blog/unlock-sso-deep-dive) serves the same purpose. Our servers never have access to Account Passwords, Secret Keys, and Device Keys. This is an architectural safeguard that protects users in the event that encrypted vaults are ever stolen by a threat actor. After reviewing access logs, threat actor activity, and the malicious code, we have concluded that encrypted vaults were not exfiltrated.

### The file references table

The `file_references` table holds metadata of which file belongs to which item. Each row associates a file (e.g. Document, or Attachment) to a version of an item, using internal identifiers. It holds the account information and whether the link is the current one. The data in this table does not include file names, or contents, as shown below.

| **Field**     | **What it means**                     |
| ------------- | ------------------------------------- |
| item\_id      | An internal item identifier           |
| item\_version | An item version marker                |
| account\_id   | An internal account identifier        |
| account\_uuid | An account unique identifier          |
| vault\_id     | An internal vault identifier          |
| is\_active    | Whether the association is the latest |
| created\_at   | When the association was created      |

### The users table

The `users` table has entries for each 1Password.com user. Not all rows were downloaded and if your account’s data was included, you have received an email with these details. The `users` table contains no vault information or keys.

Below, we describe each field in the dataset and group related fields together:

- Internal identifiers and account metadata

- User metadata

- Profile and contact details

- SRP and sign-in metadata

#### Internal identifiers and account metadata

| **Field**                                                                                                                                                                | **What it means**                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id and uuid                                                                                                                                                              | A table-internal row identifier and your unique identifier.                                                                                                                                                                                                          |
| account\_id                                                                                                                                                              | The internal identifier of the account you belong to.                                                                                                                                                                                                                |
| external\_guid                                                                                                                                                           | An optional external system identifier when you have one.                                                                                                                                                                                                            |
| on\_legal\_hold                                                                                                                                                          | An internal status marker for whether we keep your data for legal reasons.                                                                                                                                                                                           |
| Timestamps and counters (created\_at, updated\_at, confirmed\_at, archived\_at, last\_auth\_at, mp\_last\_changed\_at, email\_optin\_at, attr\_version, keyset\_version) | Various timestamps for account creation, updates, state transitions, and activity. This includes when you last changed your account password. Prior to early 2023, it also included when you last successfully authenticated. We no longer track auth activity here. |

#### User metadata

| **Field**             | **What it means**                                                                                             |
| --------------------- | ------------------------------------------------------------------------------------------------------------- |
| state                 | The user’s status within the account, such as active or suspended.                                            |
| type                  | A value representing a regular user, a guest, or a service account, among other types.                        |
| combined\_permissions | A bitmask representing your permissions on your account.                                                      |
| preferences           | A bitmask representing some of your settings including Travel Mode, dismissed banners, and telemetry choices. |
| newsletter\_prefs     | Whether you agreed to receive newsletter emails.                                                              |
| avatar                | The filename of your avatar image.                                                                            |

#### Profile and contact details

| **Field**               | **What it means**                                                             |
| ----------------------- | ----------------------------------------------------------------------------- |
| first\_name, last\_name | Your name                                                                     |
| email                   | Your email address                                                            |
| normalized\_email\_hash | An irreversible hash of the email addressed, with some normalization applied. |
| language                | The language you use in 1Password.                                            |

#### Secure Remote Password (SRP) and sign-in metadata

The downloaded data does not include your Account Password, [Secret Key](https://support.1password.com/secret-key-security/), or [Device Key](https://1password.com/blog/unlock-sso-deep-dive). Your Account Password, Secret Key, and [Device Key](https://1password.com/blog/unlock-sso-deep-dive) are never available to our servers.

When you set up a 1Password account with an account password, your device generates a Secret Key. The app combines your Account Password and Secret Key with a random value called a salt. For SSO users, the [Device Key](https://1password.com/blog/unlock-sso-deep-dive) serves the same purpose as the Secret Key. From the result, it creates a verifier and sends the verifier, salt, and public protocol settings to our server. Only the server retains a copy of the verifier.

When you sign in, the app and server exchange a fresh set of messages to authenticate you. The app will prove it knows a value derived from your Secret Key and Account Password or Device Key, and the server will use the verifier to check that proof. The app never sends your Account Password,Secret Key, or Device Key to 1Password: that’s the advantage of SRP. To learn more, see how we use [SRP to protect your account](https://1password.com/blog/developers-how-we-use-srp-and-you-can-too).

The verifier is non-reversible and, on its own, cannot be used to guess your Secret Key or Account Password. Possessing the verifier does not give a threat actor a way to sign in as you or read your vault.

Let’s walk through the SRP and sign-in metadata fields.

| **Field**            | **What it means**                                                                                                                                                                                                                        |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| account\_key\_format | The two-character format identifier at the start of your Secret Key. `A3` is the current format, `A2` existed before. This also shows whether you sign in with SSO or a passkey instead of an account password + Secret Key combination. |
| account\_key\_uuid   | The identifier that follows the format at the start of your secret key, such as `A3-ABC123`. The format and identifier are structural, non-secret parts of your Secret Key.                                                              |
| SRP parameters       | The SRP verifier, salt, algorithm, and iteration count                                                                                                                                                                                   |
| verification\_token  | A random value used in some flows alongside a confirmation code we email to you.                                                                                                                                                         |
| pub\_key             | Your non-secret public key. Only your private key can decrypt values encrypted with this key—other users will encrypt with this key to provide you access to a vault.                                                                    |

##### With the SRP verifier and parameters, can someone get access to your account?

No, the threat actor would need both your Secret Key and your Account Password.

1Password does not know or store your account password. The Secret Key is a random 128-bit key, so guessing a Secret Key would take about 2 quintillion years using a dedicated hardware setup of 128 NVIDIA RTX 5090 GPUs, extrapolated from [one published benchmark](https://gist.github.com/Chick3nman/09bac0775e6393468c2925c1e1363d5c). This is why we generate a Secret Key on your device and [why it’s an important part of our security model](https://1password.com/blog/what-the-secret-key-does).

##### Verification tokens in confirmation flows

Some emails we send you contain a link with a token in it, including account recovery emails and provisioning invitations. A provisioning invite is specifically used for automated provisioning when 1Password is connected to an Identity Provider such as Okta or Entra ID. When present, the `verification_token` field is that 13-character value.

The token itself does not give a threat actor access to your account and cannot be used to complete recovery or provisioning. Anyone using this link must also provide the confirmation code we send to your email address. The confirmation code was a six-digit numeric code, and our servers allow up to six attempts to enter it correctly.

We have no evidence of any attempts to guess or otherwise abuse flows that require a confirmation code. Out of an abundance of caution we notified any relevant customers and changed the confirmation codes from six numeric digits to 10 alphanumeric characters. This reduced the theoretical possibility of a threat actor guessing the confirmation code.

## How we've broken the attack chain

### The gaps

After moving from a developer's compromised personal computer onto their 1Password work device, the threat actor [took a GitHub CLI token](https://1password.com/blog/security-incident-technical-analysis-nov-2026#stage-0). The developer last used the token legitimately on November 16, and the [threat actor first used it](https://1password.com/blog/security-incident-technical-analysis-nov-2026#stage-1), from their own infrastructure, on November 17.

Three gaps contributed to the threat actor gaining access to the token and using it.

- Our endpoint controls did not prevent other devices from opening remote sessions on corporate laptops, which left a path from a personal device onto a corporate one.

- This Linux device did not run the full security tooling stack. Our other endpoints ran the full stack, but this Linux device was able to reach company resources without it.

- The GitHub CLI token could be used on its own. Like most tokens, it worked from any network once copied, without the original device or additional sign‑in steps.

A gap in our tag protection rules enabled the threat actor to bypass our intended deployment processes. Our deployment workflows were adapted for GitHub when we moved from our self-hosted GitLab instance, a migration we finished in mid-2026. Our primary GitHub organization is under a private enterprise instance. Our policy requires human approval before PRs can be merged into repositories or deployed to customer-facing environments. In the intended process, that approval happens during PR review, before the change is merged.

We enforce required approvals and reviews using organization-level Rulesets in GitHub, ensuring that the author of a commit cannot merge that change without peer review. The intended release and deployment path centers around these rulesets to gate code merges into protected branches. The trust boundary was the merge itself: code that reached a default branch had been reviewed.

Deployment workflows, however, were not properly tied to that gated path. One of the threat actor's early actions was [surveying rulesets across repositories](https://1password.com/blog/security-incident-technical-analysis-nov-2026#stage-3) to identify deployment pathways. The threat actor found and exploited gaps in our organization-level and repository-level rulesets around tags and releases. This allowed the threat actor to create tags pointing directly to their own unreviewed commits. Deployment workflows assumed release tags could only point to merged and approved code.

During the incident, the threat actor [pushed a commit of their own](https://1password.com/blog/security-incident-technical-analysis-nov-2026#stage-6) and directly tagged it `release/2026.11.19.dump-git`. In our normal flow, release automation creates these tags after a change is merged. The write permission that lets someone contribute to a repository also lets them create tags, so repositories that accept contributions across teams need an explicit tag rule to keep release tags restricted. The threat actor's tag matched the repository's release pattern, so the pipeline built and deployed it.

Code-related workflows across the organization are standardized, making organization-level enforcement of merge approvals straightforward. Deployment, however, varies more widely across several patterns. Consequently, protections around tags and releases were historically implemented at the repository level rather than the organization level, which resulted in some variation in how those protections were configured across repositories.

Repository-level secrets were available to workflows running on any branch, not only reviewed ones. Branch protection covered only main and release branches, so the threat actor could [create a new branch](https://1password.com/blog/security-incident-technical-analysis-nov-2026#stage-6), rewrite an existing workflow on it, and run it with the repository's secrets. The rewritten workflows printed the secrets to the run log in an encoded form that log masking didn't catch. Those logs exposed GitHub App private keys, which the threat actor later used to [regain access after their stolen token was revoked](https://1password.com/blog/security-incident-technical-analysis-nov-2026#stage-8).

### Remediation and breaking the chain

We started where the attack started: inbound remote access to corporate devices was already against our policy, and we now enforce that with a technical control that blocks it. A Linux device can sign into sensitive company resources only if it’s running the full and mandated security tooling stack. We have also rotated or revoked every credential the threat actor obtained, from cloned repositories or from workflow logs. We already scanned our repositories for known secret types, such as cloud and API keys. The first AWS access token was detected by secret scanning, but was not rotated. The key gave the threat actor no useful access, but we have used this incident as an opportunity to review our security safeguards and further enhance how we handle secret scanning alerts. During the incident, we enabled additional detection logic to also catch secrets that don't follow a known format, such as passwords and private keys, and rotated them.

We focused our efforts on our primary internal GitHub EMU organization: Publishing credentials are now issued per job by our CI runners, isolated from anything a workflow can alter. Credentials are issued strictly to reviewed code on a repository's default branch or to a release tag created by approved release automation, and they can only access that specific repository's container images.

Release tag names are also now reserved. An organization-level tag rule blocks the creation, modification, or deletion of any tag under the `release/` prefix for all users except approved release automation the workflow teams use to cut a release.

When someone with write access requests a release, the automation creates the tag, but only on a commit that has already merged through a reviewed pull request, and anything built from that tag can publish only to that repository’s own images. Repositories with custom tag patterns protect them using the same rule structure, restricted to their respective release automation. Organization-level rules like this one can be changed only by a short list of administrators whose roles require that access.

Whichever automation creates a tag, it only tags code that has successfully completed review:

- The commit must be on the repository's default branch or a protected release tag, which can only change through a reviewed pull request.

- The person requesting the release must have write access to the repository.

During remediation, we also hardened other areas to further enhance our security framework where possible and prevent a similar incident from occurring in the future:

- **Build inputs**: Shared build caches and the base images used in CI are now written only by reviewed code in the owning repository, the same rule that applies to container builds. This prevents unreviewed code from tampering with a cache or base image that a later, legitimate build relies on.

- **Credential scope:** We deleted old CI roles with broad access and moved long‑lived release tokens out of repository-wide secrets into protected environments. This limits what any single compromised credential can reach.

- **Secure defaults**: The service template now uses the release tag pattern, and teams have a documented, standard release workflow to follow. Builds that fail under the new rules explain why and how to fix them.

- **Maintainer access:** We removed unnecessary maintainer access to repositories.

- **Detections:** We improved detections for changes to rulesets, environments, and repository secrets in critical repositories.

### Existing protections

Several protections were already in place before this incident. Some narrowed what the threat actor could do with the credentials they found. Others guard against how a similar attack could arrive through the software supply chain.

- **Golden images**: Many of our services are built on minimal base images from a vendor that maintains and regularly rebuilds them, instead of larger general purpose images. These base images are pinned to an exact version, so the image a service builds from cannot change without a recorded update in its repository.

- **Secrets delivered by 1Password:** Many of our workflows don't keep their secrets in GitHub. Instead, they hold a 1Password Connect token and fetch secrets at runtime from vaults scoped to that workflow. When tokens were exposed, each token's vault scope showed us exactly which secrets it could reach, so we knew what to treat as exposed. Revoking a token cut off its access at once, and rotating a secret meant updating one vault item instead of every repository that used it.

- **Service isolation:** In our Kubernetes platform, each service runs in its own namespace, managed by its own GitHub repository. Access is denied by default and capabilities are limited. When the threat actor tried to access or change a namespace from another repository, the change was rejected.

- **Short-lived registry credentials:** Many of our package write flows in GitHub use short-lived tokens via OIDC (through our internal package registry).

- **Classic personal access tokens retired:** Classic personal access tokens (PATs) were already retired across our primary GitHub organization and several others. Classic PATs are long-lived and carry access to every organization and repository their owner can reach, so we moved people and automation to OAuth tokens, fine-grained tokens, and short-lived CI credentials, then blocked classic tokens at the organization level. After the incident, we extended that block to the remaining organizations where classic tokens were still enabled.

## Conclusion

We're sharing what we learned so our customers understand what happened, and other organizations can protect against similar attacks. The incident began with a fraudulent job interview targeting one of our developers. This allowed the threat actor to steal a GitHub token, which they later used to deploy code that downloaded customer data.

The data included names, email addresses, SRP verifiers, and some invitation and recovery tokens. **This data cannot give someone access to your account or vault data**, and we found no evidence of account takeover using the data.

We reviewed our access logs and found no evidence that the threat actor accessed or downloaded encrypted customer vault data. With 1Password’s zero-knowledge architecture, your device encrypts your vault contents before they reach our servers, and we do not hold the keys needed to decrypt them. Even if a threat actor had accessed an encrypted vault, they would not be able to decrypt it.

To contain the incident we disabled the compromised account, revoked the stolen token, and rotated every internal credential that may have been exposed. We removed the threat actor’s access, blocking their subsequent attempts to regain it. We also tightened GitHub, CI/CD, and endpoint controls, and added detections for this type of attack.

You trust us with the most sensitive information you have. We remain committed to transparency with our customers and the broader security community, and we will keep working to maintain the trust you place in us.

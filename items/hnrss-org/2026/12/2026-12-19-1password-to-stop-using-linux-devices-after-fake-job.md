---
title: 1Password to stop using Linux devices after fake job interview led to breach
link: https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662
source: hnrss-org
published: 2026-12-19T15:15:45Z
updated: 2026-12-19T15:15:45Z
first_seen: 2026-12-19T22:00:13.822469100Z
authors:
- taubek
labels:
- cybercrime
- password
- password management
- security
content: extracted
html: 2026-12-19-1password-to-stop-using-linux-devices-after-fake-job.html
extra:
  comments_url: https://news.ycombinator.com/item?id=50965782
  num_comments: 171
  points: 192
---

[security](https://www.theregister.com/tag/security)

Password manager's postmortem reveals holes in endpoint security and software release controls

1Password is retiring Linux computers from its internal device fleet after a developer's encounter with a bogus recruiter led to the theft of customer data and the password manager's private source code.

The Canadian security biz, which [disclosed the breach last month](https://www.theregister.com/security/2026/11/26/hackers-help-themselves-to-1passwords-source-code-and-customer-data/5312317), published its [root cause analysis](https://1password.com/blog/security-incident-root-cause-remediation-nov-2026) and a [technical breakdown of the intrusion](https://1password.com/blog/security-incident-technical-analysis-nov-2026) on Thursday, revealing a series of security shortcomings that allowed the intruder to get as far as its production environment.

The trouble began when a 1Password developer was approached on LinkedIn by a bogus recruiter purporting to be hiring for a backend engineering role at a major European fintech firm. On November 14, the developer ran a malicious coding exercise supplied by the recruiter on their personal computer.

REG AD

The company's investigation indicates that the attacker used an existing SSH connection to move from the compromised personal computer to the developer's corporate Linux machine, which lacked the full suite of mandatory security tools.

REG AD

Having pinched the developer's GitHub authentication token, the intruder began downloading private source code repositories on November 17. Two days later, they got their own code running in production.

While 1Password required code changes to be reviewed before they could be merged, its release process allowed code to be tagged for deployment without going through those same checks. The attacker was also able to get their hands on repository-level secrets through workflows running on unreviewed branches.

The malicious code was live for 24 minutes before 1Password rolled back the affected backend service. That was enough time for the intruder to make off with customer names, email addresses, account metadata, and tokens used in some account recovery and invitation emails.

1Password still hasn't put a figure on the number of customers affected, although it confirmed the stolen records came exclusively from its US environment. Its European and Canadian environments run on separate infrastructure.

The company says its investigation found no evidence that encrypted password vaults were accessed or downloaded and that none of the stolen data, including the recovery tokens, is sufficient on its own to access customer accounts.

Recovery and provisioning also require a separate confirmation code sent by email, 1Password says. It has increased those codes from six numeric digits to ten alphanumeric characters.

Until its corporate Linux machines are retired, 1Password says they must run the full mandatory security tooling stack to access sensitive company resources.

Inbound remote connections to corporate devices, previously prohibited by company policy, are now technically blocked. 1Password has also tightened its release controls and restricted access to publishing credentials.

REG AD

The use of bogus job interviews to compromise developers' machines [is a well-worn tactic among North Korean hackers](https://www.theregister.com/security/2026/03/18/north-koreans-100k-fake-it-workers-net-500m-a-year-for-kim/5224468), notably those behind the Contagious Interview campaign, although 1Password has not publicly attributed the intrusion.

The password manager says its own investigation is complete, but has enlisted CrowdStrike to independently verify its findings and the effectiveness of its remediation efforts. That work is ongoing. ®

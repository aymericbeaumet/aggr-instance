---
title: 'Redis confirms breach: 8.4 MB of backups from 26 customer databases taken'
link: https://redis.io/blog/security-incident-redis-development-systems-122026/
source: hnrss-org
published: 2026-12-16T18:45:47Z
updated: 2026-12-16T18:45:47Z
first_seen: 2026-12-17T00:52:37.931924375Z
authors:
- wondersky
content: extracted
html: 2026-12-16-redis-confirms-breach-8-4-mb-of-backups-from-26-customer.html
remote_preview:
  url: https://cdn.sanity.io/images/sy1jschh/production/bda4a9c6461b0d88c3f1e02386debdc8627e0725-1200x628.png?w=1200&h=630&fit=crop
---

## Updates

**December 16, 2026, 18:00 UTC: Redis Open Source package signing update**

None of the official Redis client libraries were affected.

As part of our response to this incident, we replaced the previous Open Source Redis signing key and created separate signing keys for APT and RPM. We are improving our security posture further by generating signatures in AWS Key Management Service (AWS KMS), which keeps the private signing keys out of GitHub Actions.

We re-signed the APT repository metadata and the RPM packages currently available at packages.redis.io.

**If you install or update Redis from packages.redis.io, remove the old key and configure the replacement before your next install or update.**

**December 16, 2026, 16:14 UTC: Original post**

We are sharing the details of a recent incident affecting our development systems and software releases: what happened, what we've done, and what you should do next. Some of our reviews are still in progress. We are publishing what we've confirmed now, rather than waiting for every answer, and we'll update this post as we verify more.

On December 14, an attacker used compromised GitHub tokens to add malicious workflows to public and internal Redis repositories. The workflows ran in internal repositories and exposed a limited number of credentials. We also confirmed that the attacker retrieved 8.4 MB of backup data from a small set of 26 entry level Redis databases purchased through third-party services in Redis-managed storage.

To date, we have no confirmed tampering of Redis packages or container images in the distribution logs and Docker Hub activity we reviewed. Our release review continues. We revoked the GitHub tokens on December 14. Rotation of the Redis APT repository signing key is underway.

## What happened

On December 13, the attacker gained access to a service we use to manage software test results. Later that day, the attacker used a compromised access key to read stored credentials. On December 14, the attacker used GitHub Actions to run unauthorized code on Redis build and test systems.

**Internal repositories.** We confirmed that malicious workflows exposed credentials in job output and, in some repositories, wrote them to files. We disabled GitHub Actions across the affected repositories and used audit logs to identify the credentials passed to those jobs. We have mitigated the risk of exposed credentials.

**Public repositories.** We disabled GitHub Actions in all nine public repositories where we found malicious workflow files. These repositories include projects that provide Redis Search, RedisJSON, and Redis Time Series features in Redis 8 and Redis Stack. The workflows were designed to expose credentials through job logs or files committed to temporary branches. We reviewed GitHub audit records for deleted runs and rotated credentials at risk.

## What we have done

We isolated affected development and test systems, restricted automated deployments, and disabled the access key used to access backup storage. By December 15, we had confirmed that GitHub Actions was disabled across 208 repositories in our incident inventory.

We replaced three GitHub App keys used for releases in Redis JSON, Redis Time Series, and Redis Bloom. We revoked the old keys and verified that each app had only its new key registered. Our broader credential review covers cloud access keys, AI service credentials, and the crates.io publishing token for jsonpath\_rs.

## What we verified about software releases

**Software distribution.** The attacker read files in storage we use to distribute Redis Software. In the December 14 audit records we examined for that storage, we found no writes or deletions by the attacker.

**Container images.** We reviewed Docker Hub activity for the redis and redislabs organizations through December 15 at 04:55 UTC. We found no confirmed attacker activity in those records.

**Redis Cloud Terraform provider.** We published version 2.21.0 on December 14. Our GitHub audit confirmed that the malicious workflow was not pushed to the provider repository. We are reviewing the temporary branch activity separately. Verification of version 2.21.0 against its source and build records is pending.

**APT signing key.** We successfully tested a new signing process for the Redis APT repository. The rotation includes deploying a replacement key and signing packages again. We will provide an update with instructions to update current APT keys.

## Customer data

We have identified a limited number of exposed customer database backups on our entry-level tier for third-party services. The exposure affects 26 databases and does not extend to any other tier. We have contacted the owners of all affected databases directly.

## Guidance for customers

**Planned upgrades.** For questions about automatic updates, version pinning, or a planned upgrade, contact [Redis Support](https://redis.io/support/) with your current and target versions. Include the package, container image, Helm chart, or Terraform provider you use. As precautionary measures, keep APT signature verification enabled.

**Redis Cloud backups.** For help checking your account, include your subscription and database IDs in your support request.

We appreciate your patience while our investigation continues. If you installed or updated Redis Software on or after December 14, please follow the guidance above.

---
title: 'Redis confirms GitHub breach: Hijacked accounts hit signing key'
link: https://knoxcall.com/blog/article/redis-github-breach-package-signing-key
source: hnrss-org
published: 2026-12-18T20:56:56Z
updated: 2026-12-18T20:56:56Z
first_seen: 2026-12-18T23:33:20.993076668Z
authors:
- MadrasThorn
content: extracted
html: 2026-12-18-redis-confirms-github-breach-hijacked-accounts-hit-signing.html
remote_preview:
  url: https://knoxcall.com/blog/images/share/redis-github-breach-package-signing-key.png
  alt: Redis GitHub Breach
---

Breach Report December 18, 2026 5 min read

Two Redis engineers' GitHub accounts were hijacked to push secret-dumping CI workflows that reached the packages.redis.io signing key. Here's the confirmed timeline and what to check.

Redis confirmed on December 16, 2026 that stolen GitHub credentials, not a leaked API key in a repo, let an attacker push secret-dumping CI workflows into its build pipelines. Two Redis engineers' GitHub accounts were used to plant the workflows, and one compromised build environment held the private key that signs the Redis APT repository, the key apt-get checks on every Debian and Ubuntu box that installs Redis from packages.redis.io. Anyone running Redis from that repo, or maintaining a CI pipeline with human accounts holding write access, should read the timeline below.

9

public repos, including RediSearch, RedisJSON and RedisTimeSeries, got malicious workflow files

26

entry-level customer databases had backup data copied by the attacker

8.4MB

of backup data exfiltrated from those 26 databases, per Redis's own disclosure

## The timeline Redis has confirmed

#### 1 · Dec 13 - entry point

The attacker reached a third-party service Redis uses to manage software test results, then used a compromised access key to read credentials stored there.

#### 2 · Dec 14, 18:45-19:00 UTC - GitHub Actions pushed

Using stolen tokens for two Redis engineers' GitHub accounts, the attacker pushed 27 commits across at least nine public repositories: one harmless probe workflow that just ran `echo hi`, followed by 26 secret-dumping payloads, according to [SOCRadar](https://socradar.io/blog/redis-github-breach-ci-secrets/)'s timeline. Branches were deleted right after each push.

#### 3 · Dec 15 - containment

Redis disabled GitHub Actions across 208 repositories in its incident inventory while it reviewed what the workflows had reached.

#### 4 · Dec 16 - confirmation and key rotation

Redis's CISO published a statement confirming the attack, the exposed credentials, and the customer backup theft. At 18:00 UTC the same day, Redis replaced its Open Source signing key and issued separate new APT and RPM keys, generated in AWS Key Management Service so the private material no longer lives inside a CI runner.

#### 5 · Dec 17 - downstream breakage

Docker base images and CI pipelines that pinned the old key started failing `apt-get update` with `NO_PUBKEY` errors, a side effect visible in public GitHub issues from unrelated projects within hours of the rotation.

## What the workflows actually did

The malicious jobs used GitHub Actions' `toJSON(secrets)` expression, which serializes every secret available to the job into a single string. [Aikido](https://www.aikido.dev/blog/redis-github-accounts-compromised), the firm that found the activity and reported it to Redis on December 16, says the first version of the workflow printed the dumped secrets straight into the job log. That is a dump-everything approach, not a targeted pull of one named secret, which is why the exposure list grew: AWS and EC2 credentials, GitHub App private keys, AI API tokens, a crates.io publishing token, and the environment holding the APT signing key all showed up in scope at different points as researchers went repo by repo.

Redis has not confirmed whether the signing key itself was copied out. It rotated anyway, which is the correct call when you cannot prove a key wasn't read. Redis also says it found no tampered release: no modified package, no altered client library, no poisoned container image. That is good news, but it rests on log review, not on a cryptographic guarantee, since a bad artifact signed with a compromised key would look legitimate to every downstream check.

## Why hijacked accounts are a different problem than a leaked key

A leaked API key in a repo has one fix: rotate the key, done. Two engineers with legitimate push access to CI is a different shape of problem, because the attacker inherits whatever that human was trusted to do. They can target a specific repo, time a push for a low-traffic window, delete the branch afterward, and look, for a few minutes, like a normal commit from a normal account. Nothing in a secret scanner catches that, because there is no secret sitting in a diff to catch. The thing that failed here is the assumption that a build environment can hold a signing key and be reachable by ordinary engineer credentials at the same time.

## The third CI-secrets incident this month, not the first

Redis is not isolated. On December 5, two HashiCorp GitHub bot accounts were hijacked and used to push secret-stealing workflows into a dozen HashiCorp repositories, including Vault, Consul and Packer, which led HashiCorp to suspend HCP Terraform days later. On December 15, a separate attack on the open-source bex-co/bex repository wrote production credentials and Kubernetes secrets straight into public GitHub Actions logs, with no outbound network call needed at all. [Phoenix Security](https://phoenix.security/redis-ci-compromise-2026-12-github-actions-signing-key/) put it plainly in its write-up of the Redis incident: it called the Redis compromise the third CI compromise at a major vendor in the same month. Three unrelated projects, three different entry points, the same end state: a CI job with write access to a secret an attacker wanted.

## What to check now

- If you install Redis from packages.redis.io, remove the old signing key and add the replacement before your next `apt-get update` or `yum` install. Redis's updated docs list separate fingerprints for the new APT and RPM keys.
- If a build is failing with `NO_PUBKEY` on a Redis package source, that is the old key, not a broken mirror.
- Check whether any of your own CI jobs still use `toJSON(secrets)`, a wildcard secrets dump, or similarly broad secret scoping in a workflow triggered by a branch push rather than a protected environment.
- Review whether CI write access is scoped per-repo and per-job, or whether a single human account can push a workflow that reaches every secret in the organization.

None of this is specific to Redis. The pattern across HashiCorp, Bex and Redis is that CI secrets and signing keys sat in environments reachable by a push, from an account, with no additional check at the moment the workflow ran.

KnoxCall is built for a narrower version of this problem: it sits between an application or CI runner and the third-party APIs it calls, so the runner holds a routing token rather than the AWS, cloud or AI credentials Redis's own workflows exposed. It would not have stopped an attacker from reaching a build environment's signing key; that is a CI-isolation problem, not a runtime key problem, and we're not claiming otherwise.

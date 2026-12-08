---
title: Security Update Regarding HashiCorp CI Systems
link: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844
source: hnrss-org
published: 2026-12-08T12:57:15Z
updated: 2026-12-08T12:57:15Z
first_seen: 2026-12-08T19:43:47.334185737Z
authors:
- Arqu
content: extracted
html: 2026-12-08-security-update-regarding-hashicorp-ci-systems.html
remote_preview:
  url: https://global.discourse-cdn.com/hashicorp/original/1X/154331ed085112b536f7a0c4c5355c17a57e53c1.png
---

December 7, 2026, 6:51pm 1

**Bulletin ID:** HCSEC-2026-64\
 **Publication Date:** December 7, 2026

On December 5, 2026, HashiCorp identified potentially malicious activity involving our continuous integration (CI) systems. We initiated an investigation and took steps to contain the activity. Our investigation includes assessing potential unauthorized access to credentials used in our software build, signing, and distribution processes, as well as any potential impact on published software releases.

We are continuing to investigate the scope of unauthorized activity, identify and rotate affected credentials, and assess potential impacts on our products and software distribution processes.

**Based on our investigation to date, we have not identified evidence that published community or enterprise releases of HashiCorp products have been compromised.** Our investigation and validation activities remain ongoing, and we will update this assessment as additional information becomes available.

As a precaution, we are implementing restrictions on new software releases while we continue our investigation and complete appropriate security validation and credential remediation activities.

**Recommended Precautions**

While our investigation continues, we recommend that customers and users take the following precautions:

- **Review activity logs** for suspicious or unauthorized activity, including activity associated with the indicators of compromise listed below.
- **Pin Terraform dependencies** using HashiCorp dependency lock files to help prevent unintended changes to provider versions. Additional guidance is available in the [Terraform Dependency Lock File documentation](https://developer.hashicorp.com/terraform/language/files/dependency-lock).
- **Use official distribution channels** when obtaining Terraform providers, including the [Terraform Registry](https://registry.terraform.io/).
- **Temporarily avoid automated upgrades** of Terraform, providers, and other HashiCorp software while we complete our investigation and rotate potentially affected signing credentials.

**Indicators of Compromise**

The following indicators have been identified in connection with the investigation:

- 154.192.25\[.\]245
- 32.197.127\[.\]15
- 84.75.40\[.\]249
- euploading\[.\]com
- app.lhr\[.\]life

**Ongoing Investigation**

We recognize the importance of the security and integrity of HashiCorp products and the trust our customers and community place in us.

We are continuing to investigate this incident, implement appropriate protective measures, and assess potential impacts. We will provide further updates as more information becomes available.

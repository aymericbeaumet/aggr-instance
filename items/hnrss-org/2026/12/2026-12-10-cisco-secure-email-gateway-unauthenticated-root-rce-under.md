---
title: 'Cisco Secure Email Gateway: unauthenticated root RCE under active exploitation'
link: https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW
source: hnrss-org
published: 2026-12-10T00:10:33Z
updated: 2026-12-10T00:10:33Z
first_seen: 2026-12-10T08:11:58.140291815Z
authors:
- wondersky
content: extracted
html: 2026-12-10-cisco-secure-email-gateway-unauthenticated-root-rce-under.html
remote_preview:
  url: https://sec.cloudapps.cisco.com/security/center/images/cisco-alert.svg
---

- ### On-Premises Physical Devices

  If exploitation is suspected on a **physical** appliance, Cisco recommends contacting the [Cisco Technical Assistance Center (TAC)](https://www.cisco.com/c/en/us/support/index.html) for further support. To expedite Cisco's investigation into the potential compromise, ensure that remote access is enabled on the affected appliances. For more guidance, see [FAQ for Remote Access on Cisco ESA/WSA/SMA](https://www.cisco.com/c/en/us/support/docs/security/email-security-appliance/117873-faq-esa-00.html).

  ### On-Premises Virtual Devices

  If exploitation is suspected on a **virtual** appliance, Cisco strongly recommends the following actions to restore a device to a secure configuration, when possible:

  1. Maintain forensics information, as described in the customer policies for handling incidents. **Important**: Record forensics information before continuing to any of the following steps. Upgrading, rebooting, or reloading a compromised instance may destroy forensic data and logs.
  2. Deploy a new virtual machine.
  3. Update the Anti-Spam engine version as described in the [Fixed Software](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW#fs) section of this advisory.
  4. Rebuild the product configuration.
  5. Renew credentials and any cryptographic materials that are installed on the appliance.
  6. Continue to monitor the system for anomalous behavior.

  **Note**: Cisco Secure Email Gateway appliances can be part of clusters. SSH key pairs are used for authentication purposes between cluster members. Upon successful exploitation of this vulnerability, private SSH keys that were used for this communication could be accessed on a compromised appliance. Access to these keys may allow the attacker to compromise other cluster members. For this reason, Cisco strongly recommends restoring each member of a cluster (that contains at least one compromised appliance) to a secure configuration.

  If restoring the appliance is not possible, Cisco recommends contacting the Cisco TAC for further support.

  ### Cisco Secure Email Cloud

  Cisco has conducted a thorough threat intelligence investigation on devices that belong to Cisco Secure Email Cloud. Cisco has directly contacted customers who own Cisco Secure Email Cloud devices where indicators of possible compromise were identified. Cisco is engaged in remediation and recovery operations. Cisco has already deployed mitigations that are within Cisco's management.

  Additionally, Cisco strongly recommends that customers who have been contacted restore a device to a secure configuration by renewing credentials and any cryptographic materials that are installed on the appliance, when possible.

  In addition, Cisco strongly recommends restricting access to the appliance and implementing robust access control mechanisms.

  ### General Recommendations For Hardening

  - Upgrade the appliance to the latest version of Cisco AsyncOS Software.
  - Prevent access from the internet to the appliance. If internet access to the appliance is required, restrict appliance access to only known, trusted hosts on ports and protocols that are included in the user guides.
  - For Cisco Secure Email Gateway, separate mail and management functionality onto individual network interfaces. This reduces the chance of unauthorized users accessing the internal management network. For more information, see the device user guides.
  - Protect Cisco Secure Email Gateway and Cisco Secure Email and Web Manager appliances behind a filtering device such as a firewall, and filter management traffic to and from the appliances while allowing only known, trusted hosts to send traffic to the appliances. Using a two-layer firewall can provide flexibility in network planning so that end users do not connect directly to the outer DMZ. See the Deployment sections of the User Guides for [Cisco Secure Email Gateway](https://www.cisco.com/c/en/us/td/docs/security/esa/esa16-5/user_guide/b_ESA_Admin_Guide_16-5.html) and [Cisco Secure Email and Web Manager](https://www.cisco.com/c/en/us/td/docs/security/security_management/sma/sma16-5/user_guide/b_sma_admin_guide_16_5.html).
  - Regularly monitor log traffic for any unexpected traffic to or from appliances. Logging should be sent to an external server, if possible, and kept for a long enough duration so that post-event investigations can be performed with sufficient log data.
  - Disable HTTP for the main administrator portal.
  - Disable any network services that are not required, including HTTP and FTP. For more information about specific service functionality, see the Cisco Secure Email Gateway and Cisco Secure Email and Web Manager user guides.
  - Use a strong form of end-user authentication to the appliances, such as SAML or Lightweight Directory Access Protocol (LDAP). For more secure methods of authentication, see [Authentication Options for End Users Accessing Spam Management Features](https://www.cisco.com/c/en/us/td/docs/security/esa/esa16-5/user_guide/b_ESA_Admin_Guide_16-5/b_ESA_Admin_Guide_12_1_chapter_0100000.html#con_1623537).
  - Change the default administrator password to a more secure variant. Restrict access to the administrator account by creating user accounts based on necessary access requirements. In addition, create operator accounts for all administrators.
  - Using SSL/TLS, obtain an SSL certificate from a certificate authority (CA) or create a self-signed certificate.
  - Implement Strong Recipient Validation, see [How to use LDAP Accept Query to validate the recipients of inbound messages using Microsoft Active Directory (LDAP)?](https://www.cisco.com/c/en/us/support/docs/security/email-security-appliance/118218-configure-esa-00.html)

  ### Useful Resources

  The following resources can help restore an affected appliance to a secure state. Some of the documents are related to a specific product, but the procedures are mostly interchangeable. If customers have specific questions about a procedure, contact [Cisco TAC](https://www.cisco.com/c/en/us/support/index.html).

  To download replacement virtual appliances, see the relevant Cisco Software Download page:

  - [Cisco Secure Email Gateway](https://software.cisco.com/download/home/284900944/type/282975113/release/16.5.0)
  - [Cisco Secure Email and Web Manager](https://software.cisco.com/download/home/286283259/type/286283388/release/16.5.0)

  The [User Guide for AsyncOS 16.5 for Cisco Secure Email and Web Manager](https://www.cisco.com/c/en/us/td/docs/security/security_management/sma/sma16-5/user_guide/b_sma_admin_guide_16_5.html) provides more information. See the following sections:

  - For information about exporting reporting data from an appliance, see [Working with Reports](https://www.cisco.com/c/en/us/td/docs/security/security_management/sma/sma16-5/user_guide/b_sma_admin_guide_16_5/b_NGSMA_Admin_Guide_chapter_010.html).
  - For information about how to purge messages in the quarantine, see [Spam Quarantine](https://www.cisco.com/c/en/us/td/docs/security/security_management/sma/sma16-5/user_guide/b_sma_admin_guide_16_5/b_NGSMA_Admin_Guide_chapter_0101.html).
  - For additional information, see [Centralizing Policy, Virus, and Outbreak Quarantines](https://www.cisco.com/c/en/us/td/docs/security/esa/esa16-5/user_guide/b_ESA_Admin_Guide_16-5/b_ESA_Admin_Guide_12_1_chapter_0101011.html#con_1158787).

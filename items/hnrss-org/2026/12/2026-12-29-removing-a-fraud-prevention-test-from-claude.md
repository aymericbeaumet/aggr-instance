---
title: Removing a fraud prevention test from Claude
link: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
source: hnrss-org
published: 2026-12-29T01:18:53Z
updated: 2026-12-29T01:18:53Z
first_seen: 2026-12-29T10:44:44.313840065Z
authors:
- matthieu_bl
content: extracted
html: 2026-12-29-removing-a-fraud-prevention-test-from-claude.html
remote_preview:
  url: https://downloads.intercomcdn.com/i/o/lupk8zyo/792494/717b10d3ebd874823db64841659b/76f3062d78ebbb04863fb1de3ef9cca0.png
---

We've updated Claude Desktop to remove a recent fraud prevention test we ran across fewer than 10% of Free, Pro, Max, and Ultra accounts. We did not run this test on Team or Enterprise accounts. The test did not read your chats, documents, or anything you typed. Additionally, we are deleting the information collected as part of this test.

This test has been turned off for all users. Additionally, to remove the inactive code, update Claude Desktop to the [latest version](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude#h_aced00771d).

Claude Desktop will automatically update, unless you use Linux or your organization manages your updates. If you use Linux and installed Claude with apt, run “sudo apt update && sudo apt upgrade” to get the latest version. If your organization manages your updates, ask your IT team to install it. You can also download updates at [claude.ai/download](https://claude.ai/download).

## **About this update**

In recent months we observed a spike in account abuse, including concerted efforts to create fake accounts in bulk and resell them to people who've been banned or live in regions we don't support. In December 2026, we ran a test designed to help us better identify the accounts behind this activity and help keep your account secure.

We've ended the test for everyone, are deleting the data we collected as part of it, and are removing the code from the app.

Preventing fraud is important, but with this test we added code to our app that led to confusion about what data we were collecting, and why. While our intention was only to gather limited data that would help us prevent abuse, this code was broader than the test required, and could have allowed for access to data that we **did not** collect. We will find ways to be more transparent with users when conducting similar tests in the future.

## **What this means for you**

The test ran in Claude Desktop from December 15 to 27 and reached fewer than 10% of Free, Pro, Max and Ultra accounts using the app. It never ran on Team or Enterprise plans, API accounts, or Claude Code in the terminal. You may have been included if you used a personal plan, even on a work device.

**What we collected as part of this test**

The details varied by device, but included:

**What we did not collect:** As part of this test, we did not read your chats, your documents, or anything you typed.

Updating your desktop app removes the inactive code from your device and we are deleting the data we collected during this test.

## **FAQ**

### **Was my account included?**

The test ran on fewer than 10% of Free, Pro, Max and Ultra accounts using Claude Desktop between December 15 and 27. We are deleting the data collected as part of this test.

### **What version of Claude Desktop includes the reversal of the test code?**

Version 20.3155.2 on the “stable” [release channel](https://support.claude.com/en/articles/10065433-install-claude-desktop#h_ac219b3bde) (the default channel). For the “latest” release channel, use version 20.9373.0 or higher. For the “[staggered](https://claude.com/docs/third-party/claude-desktop/updates#switch-to-a-slower-release-channel)” release channel, use 19.39161.8 or higher.

### **Were Team or Enterprise accounts included?**

No. The test didn't run on Team, Enterprise, or API accounts. If you used a personal account on a work device, that personal account may have been included. The data collected as part of this test is being deleted.

### **Does this affect third-party installs or Claude for Government?**

### **Did you read my chats or documents?**

No. The check didn't read your chats or the contents of your documents.

### **Could this be used to control my computer?**

No. The check only collected the information described above. It couldn't control your device.

### **How do I make sure my data is deleted?**

You don't need to do anything. We're deleting the data collected during this test, except in limited circumstances where we're legally required to keep it, in accordance with our [Privacy Policy](https://www.anthropic.com/legal/privacy).

### **Does this affect the Claude app on my phone?**

Our iOS and Android apps also included code related to a similar test. Those are also turned off and no longer collecting data. We’re also deleting the associated data collected. Upcoming iOS and Android app updates will remove the related code from our mobile apps. You don't need to do anything right now. When the update is available, install it from the App Store or Google Play, or your phone will install it for you if automatic updates are on.

### **If I see a file named Umber Finch, is that a sign that my data has been collected?**

No. Having this file on your computer does not mean that the device check ran or that any data was collected. Claude Desktop created it when it asked our servers for permission to run the check, before collecting anything. For Team and Enterprise plans the check did not run. This test ran across fewer than 10% of Free, Pro, Max, and Ultra accounts.

## Related Articles

- [Claude in Chrome troubleshooting](https://support.claude.com/en/articles/12902405-claude-in-chrome-troubleshooting)
- [Claude Haiku 4.5 was removed from the model selector](https://support.claude.com/en/articles/17444146-claude-haiku-4-5-was-removed-from-the-model-selector)
- [Move from Claude Enterprise to Claude Desktop on a cloud provider](https://support.claude.com/en/articles/18426225-move-from-claude-enterprise-to-claude-desktop-on-a-cloud-provider)
- [Claude Sonnet 4.6 was removed from the model selector and model list](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-was-removed-from-the-model-selector-and-model-list)

---
title: Hot-Swappable Orbs
link: https://ampcode.com/news/orb-cleanup
source: ampcode-com
published: 2026-12-03T00:00:00Z
updated: 2026-12-03T00:00:00Z
first_seen: 2026-12-03T18:44:29.692894986Z
summary: We're making orbs hot-swappable and temporary, for flexibility and security. Hot-swappable means you can switch a thread to a different orb size or provider mid-flight, one of our biggest requests. Temporary means Amp deletes an orb's file system after 7 days of inactivity. Either way, Amp saves your Git changes and the files the agent needs before deleting the old orb. On your next message, Amp starts a fresh orb and restores your saved workspace so the agent picks up right where it left off. Swapping an Orb Need a bigger machine mid-flight, or want to move a thread between Amp and your own infrastructure? Open the thread's Orb menu and choose Change Orb…, or ask the agent to swap it for you. Your uncommitted Git changes and the files in .amp/in/orb-backup/ are restored into the new orb. Everything else (running servers, installed packages, and files outside your repository or ignored by git) is not kept. Read Swapping an Orb for the details. Orb Cleanup An orb holds a copy of your repository and the secrets your setup put on it. When a vulnerability hits, patching an old orb means booting it up on the vulnerable image first, and only 2% of orbs are woken after 7 days anyway. Cleaning up idle orbs means your threads always land on fresh, patched environments instead of aging disks. Three days before an idle orb expires, the thread shows a notice above the message box. Send a message (or let a scheduled automation run) to keep the orb. After 7 days, Amp deletes it and restores your workspace on your next message, the same way as a swap. Read When an Orb Is Deleted for the full details. Self-Hosted Orbs Self-hosted orbs are not cleaned up by default. To delete idle self-hosted orbs too, turn on Idle Orb Cleanup in your workspace or personal settings, and Amp will send your dispatch program a delete job for each idle orb.
content: extracted
html: 2026-12-03-hot-swappable-orbs.html
remote_preview:
  url: https://ampcode.com/og?_template=news&_version=7&title=Hot-Swappable+Orbs&date=December+3%2C+2026&tagline=Orbs+are+now+temporary+and+hot-swappable%2C+for+security+and+flexibility.&screenshot=%2Fnews%2Fhot-swappable-orbs-diagram-light.avif&sig=9edc046fc1b854d780adc838d26f19969fecee2cb3be891461e84393174f5bd3
---

We're making orbs hot-swappable and temporary, for flexibility and security.

**Hot-swappable** means you can switch a thread to a different orb size or provider mid-flight, one of our biggest requests. **Temporary** means Amp deletes an orb's file system after 7 days of inactivity.

Either way, Amp saves your Git changes and the files the agent needs before deleting the old orb. On your next message, Amp starts a fresh orb and restores your saved workspace so the agent picks up right where it left off.

![Your thread stays untouched across the timeline while its orb swaps underneath. 1. When you swap an orb or after 7 days of inactivity, Amp saves your Git changes and .amp/in/orb-backup/ into a saved workspace and deletes the old orb. 2. On your next message, Amp starts a new orb (such as a1.large or self-hosted) and restores your saved workspace into it.](https://ampcode.com/news/hot-swappable-orbs-diagram-light.avif) ![Your thread stays untouched across the timeline while its orb swaps underneath. 1. When you swap an orb or after 7 days of inactivity, Amp saves your Git changes and .amp/in/orb-backup/ into a saved workspace and deletes the old orb. 2. On your next message, Amp starts a new orb (such as a1.large or self-hosted) and restores your saved workspace into it.](https://ampcode.com/news/hot-swappable-orbs-diagram-dark.avif)

## Swapping an Orb

Need a bigger machine mid-flight, or want to move a thread between Amp and your own infrastructure? Open the thread's **Orb** menu and choose **Change Orb…**, or ask the agent to swap it for you.

![The Change Orb dialog with Provider set to our-k8s-orbs (Self-hosted) and Size set to large (8 CPU, 16GB memory).](https://ampcode.com/news/change-orb-dialog-light.avif) ![The Change Orb dialog with Provider set to our-k8s-orbs (Self-hosted) and Size set to large (8 CPU, 16GB memory).](https://ampcode.com/news/change-orb-dialog-dark.avif)

Your uncommitted Git changes and the files in `.amp/in/orb-backup/` are restored into the new orb. Everything else (running servers, installed packages, and files outside your repository or ignored by git) is not kept. Read [Swapping an Orb](https://ampcode.com/docs/orbs/sizes-and-costs#swapping-an-orb) for the details.

## Orb Cleanup

An orb holds a copy of your repository and the secrets your setup put on it. When a vulnerability hits, patching an old orb means booting it up on the vulnerable image first, and only 2% of orbs are woken after 7 days anyway. Cleaning up idle orbs means your threads always land on fresh, patched environments instead of aging disks.

Three days before an idle orb expires, the thread shows a notice above the message box. Send a message (or let a scheduled [automation](https://ampcode.com/docs/orbs/automations) run) to keep the orb. After 7 days, Amp deletes it and restores your workspace on your next message, the same way as a swap.

![The warning above the message box, opened. Its title is Orb expires in 2d 5h. Below, it says how long the orb has been inactive, that Git changes and the files in .amp/in/orb-backup are saved before deletion, and to send a message in the thread to prevent deletion.](https://static.ampcode.com/docs/sizes-and-costs-orb-expiry-notice-light.png) ![The warning above the message box, opened. Its title is Orb expires in 2d 5h. Below, it says how long the orb has been inactive, that Git changes and the files in .amp/in/orb-backup are saved before deletion, and to send a message in the thread to prevent deletion.](https://static.ampcode.com/docs/sizes-and-costs-orb-expiry-notice-dark.png)

Read [When an Orb Is Deleted](https://ampcode.com/docs/orbs/sizes-and-costs#when-an-orb-is-deleted) for the full details.

## Self-Hosted Orbs

Self-hosted orbs are not cleaned up by default. To delete idle self-hosted orbs too, turn on [Idle Orb Cleanup](https://ampcode.com/docs/orbs/self-hosted#idle-orb-cleanup) in your [workspace](https://ampcode.com/workspace/orbs) or [personal](https://ampcode.com/settings/orbs) settings, and Amp will send your dispatch program a [`delete` job](https://ampcode.com/docs/orbs/self-hosted#dispatch-contract) for each idle orb.

![The Idle Orb Cleanup setting of an orb provider, turned on and set to delete orbs after 7 days of inactivity](https://ampcode.com/news/orb-idle-cleanup-setting-light.avif) ![The Idle Orb Cleanup setting of an orb provider, turned on and set to delete orbs after 7 days of inactivity](https://ampcode.com/news/orb-idle-cleanup-setting-dark.avif)

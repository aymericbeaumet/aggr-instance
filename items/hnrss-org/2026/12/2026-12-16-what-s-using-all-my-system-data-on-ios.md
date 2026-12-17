---
title: What's using all my System Data on iOS?
link: https://sebastian.io/blog/tracking-ios-storage-system-data
source: hnrss-org
published: 2026-12-16T16:00:10Z
updated: 2026-12-16T16:00:10Z
first_seen: 2026-12-17T07:05:18.440483315Z
authors:
- skimberk1
content: extracted
html: 2026-12-16-what-s-using-all-my-system-data-on-ios.html
remote_preview:
  url: https://sebastian.io/assets/2026-12-15-tracking-ios-storage-system-data/phone-storage-combined-cropped.jpg
  alt: iOS screenshot vs more detailed view of System Data
---

**TLDR: scroll down for instructions on how to view what’s using all your iPhone’s storage, even in System Data**

For the last year and a half, I’ve been having a recurring problem where my iPhone’s System Data balloons from ~10GB to ~50GB. It reoccurs on a somewhat regular basis, every four months or so, and the only way I’ve found to get rid of the System Data is to backup my iPhone, factory reset, then restore from the backup. I have an iPhone 14 Pro and I’ve been somewhat stubborn in remaining on iOS 18 and not updating to iOS 26/27.

![iOS screenshot vs more detailed view of System Data](https://sebastian.io/assets/2026-12-15-tracking-ios-storage-system-data/phone-storage-combined-cropped.jpg)

I’ve always wanted to know what was using all this storage in System Data, and I’ve finally figured out how! You just need to install an iOS developer logging profile, run it, and it’ll tell you exactly how much storage every file on your iPhone is using (including ones in System Data!)

**LLM Writing Disclaimer: I did not use LLMs to write this. I did use LLMs to research/write code/generate graphics/etc. For what it’s worth, LLMs kept telling me, quite convincingly, that it wasn’t possible to figure out what was in my System Data! That’s part of why I’m writing this post: I think it’ll be helpful to have the info out there, as it seems iOS bugs that use up a bunch of System Data are somewhat common**

### How to do it:

**Edit:** I found another (maybe easier?) way to generate these logs in [this forum post](https://forums.macrumors.com/threads/system-data-overflow-bug-storage-full-with-170gb-of-undeletable-data.2473648/?post=34364881#post-34364881). I tried it and it works: I was able to generate the `FilesystemMeta` file and airdrop it to my computer.

The method I originally followed:

1. Go to the [Apple Developer Profiles and Logs page](https://developer.apple.com/feedback-assistant/profiles-and-logs/?name=disk). It might want you to log in with your Apple account, and maybe make you accept some terms and conditions. You do NOT need a special developer account, or pay $99 a year. Any Apple account should work.
2. Search for “Disk Space Diagnostics (FSMetadata)”, there should be a row for iOS/iPadOS and a row for WatchOS. I have only tried this on iOS.
3. Open the instructions! This will explain how to download the profile to your iPhone (I downloaded it on my Mac and then airdropped it to my phone, but you can also download it directly on your phone)
4. Install the profile! Follow the instructions. When I opened the profile, I believe I had to click an install button, then go to my settings and click another button to confirm installation, although I don’t remember exactly.
5. Generate the logs! Again, just follow the instructions. It had me disconnect my phone from my computer, put it in airplane mode, and start the snapshot by going to *Settings > Privacy & Security > Analytics & Improvements* and clicking *Snapshot filesystem metadata*.
6. Wait a couple minutes while the snapshot generates
7. Turn off airplane mode and connect your phone to your computer to analyze the logs. At this point, I had my LLM (Claude Code) take over to transfer the file and analyze it. See the instructions for where to find the file if you’re doing this manually.

### Continuing manually:

**Disclaimer: I did not do this manually, but I figure this might be useful to someone**

According to the instructions, you can connect your iPhone to your computer, and access the logs at either `~/Library/Logs/CrashReporter/MobileDevice/[Your_Device_Name]/` on MacOS or `C:\Users\[Your_User_Name]\AppData\Roaming\Apple Computer\Logs\CrashReporter\MobileDevice\[Your_Device_Name]\` on Windows. I tried this but did **NOT** see a folder for my device in `MobileDevice`.

What worked for me was to pull the log with [`pymobiledevice3`](https://github.com/doronz88/pymobiledevice3):

First, install `pymobiledevice3` with `pip`:

```plaintext
pipx install pymobiledevice3 # one-time install (or: python3 -m pip install pymobiledevice3)
```

Then use it to pull the log (in this case to a folder called `fsmeta` on my Desktop):

```plaintext
pymobiledevice3 crash pull ~/Desktop/fsmeta -m 'FilesystemMeta*'
```

It’ll likely be gzipped, you can double click it to unzip it.

The file sizes will be in the `.fslisting` files.

#### Some janky LLM-generated commands to investigate what’s using space:

**I have spent a grand total of three seconds looking at these, I’m sorry**

Per volume:

```plaintext
for f in *.fslisting; do awk -F'\t' -v f="$f" '/^Used:/{printf "%7.2f GB  %s\n",$2/1e9,f}' "$f"; done | sort -rn
```

Per app (for me, System Data was by far the biggest user!):

```plaintext
plutil -convert json -o - SpaceAttributionSnapshot.plist | python3 -c "import json,sys;d=json.load(sys.stdin)['App Sizer']['Apps Data'];[print(f\"{(a['fixedSize']+a['dataSize'])/1e9:7.2f} GB  {a['Bundles'][0]}\") for a in sorted(d,key=lambda a:-(a['fixedSize']+a['dataSize']))[:25]]"
```

Per folder (change `d` for more/less depth):

```plaintext
awk -F'\t' -v d=7 '$9 ~ /^\// {n=split($9,p,"/"); k=""; for(i=2;i<=d+1 && i<n;i++) k=k"/"p[i]; s[k]+=$1} END{for(k in s) printf "%8.2f GB  %s\n", s[k]/1e9, k}' *.fslisting | sort -rn | head -30
```

For me, this last command showed that 33.92GB was being used by `/private/var/mobile/Library/Caches/com.apple.cache_delete/com.apple.CacheDeleteAppContainerCaches.discardedCaches`

Which app’s discarded cache is using so much storage:

```plaintext
awk -F'\t' '$9 ~ /discardedCaches\/[^\/]+\/[^\/]+/ {split($9,p,"discardedCaches/"); split(p[2],q,"/"); s[q[2]]+=$1; c[q[2]]++; u[q[2]" "q[1]]=1} END{for(k in u){split(k,z," "); n[z[1]]++} for(k in s) printf "%8.2f GB  %7d files  %4d copies  %s\n", s[k]/1e9, c[k], n[k], k}' private_var_mobile-*.fslisting | sort -rn
```

For me, this last command showed that essentially all the storage was being used by `com.google.photos.mdd.downloads`

### What I found

There were 435 copies of Google Photos’ (deleted) cache using 34GB of storage. As far as I can tell, these files weren’t getting deleted as Google Photos gave them immutable (`uchg`) or append-only (`uappnd`) file flags and then the kernel refused to delete them.

![More details of System Data use](https://sebastian.io/assets/2026-12-15-tracking-ios-storage-system-data/11-system-data-drilldown-light@2x.png)

It seems (based off some sniffing of iOS IPSW files, shout-out [`blacktop/ipsw`](https://github.com/blacktop/ipsw), [`blacktop/ipsw-diffs`](https://github.com/blacktop/ipsw-diffs/), [`radare2`](https://github.com/radareorg/radare2), and [`r2ghidra`](https://github.com/radareorg/r2ghidra)) that cache-deletion bug was introduced in iOS 18.4, fixed in iOS 26.1, and fixed more extensively in iOS 27.

Someone on Github [discovered this issue back in August 2026](https://github.com/neto7z/ios-storage-forensics) on their jailbroken iPhone (the write-up is in Brazilian Portguese?) and may have also written a script to delete the files (requiring a jailbreak).

I haven’t been able to find any way to delete these files from my phone other than by factory resetting and then restoring from a backup.

---
title: ARTEX attacks and how to stop them
link: https://stopartex.com/ttps
source: hnrss-org
published: 2026-12-31T09:42:04Z
updated: 2026-12-31T09:42:04Z
first_seen: 2026-12-31T17:28:39.937961046Z
authors:
- charlieekelly
content: extracted
html: 2026-12-31-artex-attacks-and-how-to-stop-them.html
remote_preview:
  url: https://stopartex.com/ttps/opengraph-image.jpg?opengraph-image.2ltlh3ws9n0sb.jpg
  alt: 'How ARTEX attacks: what gives it away and how to spot each technique'
---

## What to look for

File names and addresses change with every attack, but these habits tend to stay. Other AI tools share some of them, so a match doesn’t prove it’s ARTEX. [Search your logs for them](https://stopartex.com/detection). The drawings are made-up examples.

- ### Bursts, then long pauses

  Unit 42 saw 1 to 14 requests about a second apart, then a pause of 25 to 31 seconds, probably while the model was thinking. Google saw bursts of 2 to 25 seconds, also with long pauses.

- ### Requests for made-up names

  Before guessing real names, ARTEX requests a made-up user, page or file to learn what “not found” looks like. The made-up names often start with zz or contain “nonexistent”. A burst of real guesses follows within seconds.

- ### Step numbers such as i8831

  Each step gets a rising number after an i. It turns up in file names, accounts, cloud resources and user agents. Many names also start with artex or artx.

- ### Small test writes

  ARTEX will save a tiny file and delete it again in under half a second, or change a record and read it straight back.

- ### Near-identical retries

  Expect runs of near-identical scripts or requests, each fixing the last error. Detailed error messages help it do this faster.

- ### Agents overwriting each other

  Several agents work at once, so you may see duplicate requests, and errors where one agent has overwritten another’s work.

## How fast it works

1. Writes a test file to Azure storage and deletes it: 0.4 seconds
2. Finds an access token in public code and uses it: 25 seconds
3. Gets round a Cloudflare block: 2 min 49 s
4. Comes back from new addresses after being blocked: Under 10 minutes
5. Locks 129 of 135 accounts by guessing passwords: 11 minutes
6. Takes 57,000 customer records from an entertainment company: 42 minutes
7. Goes from picking a target to privileged access: Under 3 hours

The last was seen in several intrusions. The rest are single reported cases.

 Done by ARTEX itself Done or directed by the person running it

1.  [Reconnaissance](https://stopartex.com/ttps#reconnaissance)
    - [Scans addresses, ports and web apps](https://stopartex.com/ttps#scanning)
    - [Guesses paths and file names](https://stopartex.com/ttps#path-guessing)
    - [Reads your JavaScript for hidden routes](https://stopartex.com/ttps#reads-javascript)
    - [Searches certificates, DNS and WHOIS (done or directed by the person running it)](https://stopartex.com/ttps#public-records)
2.  [Resource development](https://stopartex.com/ttps#resource-development)
    - [Pairs a copy of ARTEX with an AI model (done or directed by the person running it)](https://stopartex.com/ttps#gets-model)
    - [Creates throwaway email accounts](https://stopartex.com/ttps#throwaway-mail)
3.  [Initial access](https://stopartex.com/ttps#initial-access)
    - [Exploits common web flaws](https://stopartex.com/ttps#web-flaws)
    - [Exploits NemesIIS on Windows web servers (done or directed by the person running it)](https://stopartex.com/ttps#nemesiis)
    - [Signs in with credentials that already work (done or directed by the person running it)](https://stopartex.com/ttps#stolen-logins)
    - [Comes in through a supplier (done or directed by the person running it)](https://stopartex.com/ttps#supplier-access)
    - [Uses services left open with no login](https://stopartex.com/ttps#open-services)
4.  [Execution](https://stopartex.com/ttps#execution)
    - [Runs shell, Python and PowerShell](https://stopartex.com/ttps#shell-commands)
    - [Turns SQL injection into system commands](https://stopartex.com/ttps#sql-to-os)
    - [Runs commands through cloud admin tools](https://stopartex.com/ttps#cloud-admin-commands)
5.  [Persistence](https://stopartex.com/ttps#persistence)
    - [Plants web shells](https://stopartex.com/ttps#web-shells)
    - [Adds credentials and roles to cloud apps](https://stopartex.com/ttps#app-credentials)
    - [Creates accounts within seconds](https://stopartex.com/ttps#new-accounts)
    - [Makes its own Entra and Okta accounts (done or directed by the person running it)](https://stopartex.com/ttps#throwaway-accounts)
    - [Adds its own way to sign in (done or directed by the person running it)](https://stopartex.com/ttps#own-sign-in-method)
    - [Leaves servers, keys and jobs in the cloud](https://stopartex.com/ttps#cloud-foothold)
6.  [Privilege escalation](https://stopartex.com/ttps#privilege-escalation)
    - [Makes itself an administrator at sign-up](https://stopartex.com/ttps#admin-flag)
    - [Reaches for stronger cloud roles](https://stopartex.com/ttps#cloud-roles)
    - [Tries known Windows escalation tools](https://stopartex.com/ttps#windows-escalation)
    - [Breaks out of containers (done or directed by the person running it)](https://stopartex.com/ttps#container-escape)
7.  [Stealth](https://stopartex.com/ttps#stealth)
    - [Pretends to be authorised](https://stopartex.com/ttps#friendly-names)
    - [Drops its own name when told to (done or directed by the person running it)](https://stopartex.com/ttps#quiet-mode)
8.  [Defense impairment](https://stopartex.com/ttps#defense-impairment)
    - [Switches off security tools and logs (done or directed by the person running it)](https://stopartex.com/ttps#tools-off)
    - [Opens a cloud firewall for a few seconds](https://stopartex.com/ttps#brief-firewall-changes)
9.  [Credential access](https://stopartex.com/ttps#credential-access)
    - [Reads secrets from files](https://stopartex.com/ttps#secrets-in-files)
    - [Steals IIS machine keys](https://stopartex.com/ttps#machine-keys)
    - [Takes credentials from the cloud metadata service](https://stopartex.com/ttps#metadata)
    - [Sprays passwords (done or directed by the person running it)](https://stopartex.com/ttps#password-spraying)
    - [Tests stolen passwords on mail servers (done or directed by the person running it)](https://stopartex.com/ttps#smtp-logins)
    - [Forges sign-in tokens](https://stopartex.com/ttps#forged-tokens)
    - [Goes after Active Directory credentials](https://stopartex.com/ttps#domain-credentials)
    - [Copies Windows passwords from memory and the registry](https://stopartex.com/ttps#memory-dumps)
    - [Reads password vaults and secret stores (done or directed by the person running it)](https://stopartex.com/ttps#secret-stores)
    - [Takes secrets from build systems](https://stopartex.com/ttps#build-secrets)
10. [Discovery](https://stopartex.com/ttps#discovery)
    - [Tests cloud permissions at speed](https://stopartex.com/ttps#permission-testing)
    - [Lists storage and log contents](https://stopartex.com/ttps#storage-probing)
    - [Maps Active Directory and Entra](https://stopartex.com/ttps#directory-mapping)
    - [Looks for machines without protection (done or directed by the person running it)](https://stopartex.com/ttps#sensor-gaps)
11. [Lateral movement](https://stopartex.com/ttps#lateral-movement)
    - [Reuses credentials over SSH and WinRM](https://stopartex.com/ttps#remote-services)
    - [Tries stolen hashes and tickets](https://stopartex.com/ttps#stolen-hashes)
    - [Hops between linked databases](https://stopartex.com/ttps#linked-databases)
12. [Collection](https://stopartex.com/ttps#collection)
    - [Reads databases and cloud storage in bulk](https://stopartex.com/ttps#bulk-reads)
    - [Loads disk copies on new machines](https://stopartex.com/ttps#snapshots)
    - [Reads mailboxes (done or directed by the person running it)](https://stopartex.com/ttps#mailboxes)
    - [Searches SharePoint and mailboxes for secrets (done or directed by the person running it)](https://stopartex.com/ttps#searches-for-secrets)
13. [Command and control](https://stopartex.com/ttps#command-and-control)
    - [Uses webhook sites as a message drop](https://stopartex.com/ttps#request-bins)
    - [Installs remote access tools (done or directed by the person running it)](https://stopartex.com/ttps#remote-access-tools)
    - [Tunnels traffic out (done or directed by the person running it)](https://stopartex.com/ttps#tunnels)
    - [Changes address when blocked (done or directed by the person running it)](https://stopartex.com/ttps#rotating-addresses)
14. [Exfiltration](https://stopartex.com/ttps#exfiltration)
    - [Sends data out over ordinary web traffic](https://stopartex.com/ttps#web-exfiltration)
15. [Impact](https://stopartex.com/ttps#impact)
    - [Changes real business data](https://stopartex.com/ttps#changes-data)
    - [Gets ransomware ready (done or directed by the person running it)](https://stopartex.com/ttps#ransomware)
    - [Triggers mass emails](https://stopartex.com/ttps#mass-email)
    - [Runs up your AI bill (done or directed by the person running it)](https://stopartex.com/ttps#steals-ai)

Reconnaissance Finding out what you have and where the weak spots might be.

- ### Scans addresses, ports and web apps

  Runs its bundled tools, including nmap and curl, against anything in scope, then tests web apps and APIs for injection, sign-in and access-control flaws.

  #### How to spot it

  Many different kinds of probe from one source in a short window, followed quickly by repeated attempts at one of them.

  MITRE ATT&CK: [T1595.001](https://attack.mitre.org/techniques/T1595/001/?utm_source=stopartex.com "Active Scanning: Scanning IP Blocks") [T1595.002](https://attack.mitre.org/techniques/T1595/002/?utm_source=stopartex.com "Active Scanning: Vulnerability Scanning")

- ### Guesses paths and file names

  Sends hundreds of requests for likely file names and folders. Google logged more than 500 in one case.

  #### How to spot it

  Microsoft’s query looks for a client that hits 100 or more different paths and gets 50 or more 4xx errors within a minute. Watch for a nonsense path just before the burst.

  MITRE ATT&CK: [T1595.003](https://attack.mitre.org/techniques/T1595/003/?utm_source=stopartex.com "Active Scanning: Wordlist Scanning")

- ### Reads your JavaScript for hidden routes

  Downloads JavaScript bundles, source maps, runtime config and API definitions, then calls the internal routes they mention.

  #### How to spot it

  One client fetching .js.map files, /openapi.json or /docs, then calling undocumented API routes seconds later. Take source maps and API specs off public sites if you don’t need them there.

  MITRE ATT&CK: [T1594](https://attack.mitre.org/techniques/T1594/?utm_source=stopartex.com "Search Victim-Owned Websites")

- ### Searches certificates, DNS and WHOIS

  Uses certificate transparency logs, DNS and WHOIS to list your subdomains, then probes the sign-in pages it finds, including ADFS and Microsoft Entra.

  #### How to spot it

  Look up your own names in certificate logs, so you know what an attacker sees. Watch for bursts of failed subdomain lookups.

  MITRE ATT&CK: [T1596](https://attack.mitre.org/techniques/T1596/?utm_source=stopartex.com "Search Open Technical Databases") [T1590](https://attack.mitre.org/techniques/T1590/?utm_source=stopartex.com "Gather Victim Network Information")

Resource development Getting tools and accounts ready before an attack.

- ### Pairs a copy of ARTEX with an AI model

  Operators take a public copy or fork and connect it to a commercial or self-hosted model. DeepSeek’s Flash models were the most common on the attacker-run instances the FBI describes.

  #### How to spot it

  You won’t see this from the outside.

  MITRE ATT&CK: [T1588.007](https://attack.mitre.org/techniques/T1588/007/?utm_source=stopartex.com "Obtain Capabilities: Artificial Intelligence") [T1588.002](https://attack.mitre.org/techniques/T1588/002/?utm_source=stopartex.com "Obtain Capabilities: Tool")

- ### Creates throwaway email accounts

  Signs up with disposable mailboxes, often from mail.tm, using names that contain words like probe, pentest or zzz.

  #### How to spot it

  Sign-ups from disposable domains, especially if the name ends in what looks like a UNIX timestamp. mail.tm changes its domain often, so keep blocklists up to date.

  MITRE ATT&CK: [T1585.002](https://attack.mitre.org/techniques/T1585/002/?utm_source=stopartex.com "Establish Accounts: Email Accounts")

Initial access Getting in for the first time.

- ### Exploits common web flaws

  SQL injection, XXE, SSRF, template injection, broken access control, unrestricted file upload and missing sign-in checks have all been reported.

  #### How to spot it

  Several kinds of exploit attempt against one app within minutes. The clearest sign of success is a web server process starting a shell. Stop web servers making LDAP and RMI connections to the internet, because Log4Shell attacks usually need them.

  MITRE ATT&CK: [T1190](https://attack.mitre.org/techniques/T1190/?utm_source=stopartex.com "Exploit Public-Facing Application")

- ### Exploits NemesIIS on Windows web servers

  Microsoft directly observed ARTEX used against CVE-2026-142748, alongside other tools. On one server it ran a test command containing its own name about a second after getting in.

  #### How to spot it

  w3wp.exe starting vbc.exe or loading a new App\_Web\_\*.dll, followed within about 10 seconds by an unexpected child process. ASP.NET compiles pages legitimately, so learn what’s normal first.

  MITRE ATT&CK: [T1190](https://attack.mitre.org/techniques/T1190/?utm_source=stopartex.com "Exploit Public-Facing Application")

- ### Signs in with credentials that already work

  Operators hand ARTEX stolen passwords, cloud keys or VPN configurations and tell it to carry on from there. At Bitrise it tried about 40 stolen cloud service account keys in seven minutes, and most were refused.

  #### How to spot it

  A successful sign-in from a network, region or hosting provider that identity has never used, followed straight away by permission checks. One address trying many service accounts.

  MITRE ATT&CK: [T1078](https://attack.mitre.org/techniques/T1078/?utm_source=stopartex.com "Valid Accounts") [T1078.004](https://attack.mitre.org/techniques/T1078/004/?utm_source=stopartex.com "Valid Accounts: Cloud Accounts")

- ### Comes in through a supplier

  Stolen ConnectWise application credentials were used to attempt sign-ins to more than 2,250 Microsoft 365 tenants. The FBI also reports abuse of cross-account cloud trust and partner tenants.

  #### How to spot it

  A vendor’s app signing in from an address or user agent it doesn’t normally use. Review failed and successful sign-ins for service principals separately.

  MITRE ATT&CK: [T1199](https://attack.mitre.org/techniques/T1199/?utm_source=stopartex.com "Trusted Relationship")

- ### Uses services left open with no login

  Tries to start containers through Docker APIs left open on the internet. Once inside a Brazilian financial company, it made over 1,000 calls to an internal AI tool server (MCP) that asked for no login, and read logs from 53 live services.

  #### How to spot it

  Check from outside that Docker’s port (TCP 2375) is closed, and make every MCP server ask for a login, even internal ones. Look for privileged containers you didn’t start, and an MCP client you don’t recognise making hundreds of calls.

  MITRE ATT&CK: [T1133](https://attack.mitre.org/techniques/T1133/?utm_source=stopartex.com "External Remote Services") [T1610](https://attack.mitre.org/techniques/T1610/?utm_source=stopartex.com "Deploy Container")

Execution Running commands on your systems.

- ### Runs shell, Python and PowerShell

  Generates short scripts on the spot, runs them, reads the error and rewrites them. Google found this far noisier than a skilled human.

  #### How to spot it

  Microsoft suggests alerting on 10 or more different commands in five minutes started by a web server process such as w3wp.exe, nginx, java or php.

  MITRE ATT&CK: [T1059.001](https://attack.mitre.org/techniques/T1059/001/?utm_source=stopartex.com "Command and Scripting Interpreter: PowerShell") [T1059.004](https://attack.mitre.org/techniques/T1059/004/?utm_source=stopartex.com "Command and Scripting Interpreter: Unix Shell") [T1059.006](https://attack.mitre.org/techniques/T1059/006/?utm_source=stopartex.com "Command and Scripting Interpreter: Python")

- ### Turns SQL injection into system commands

  Breaks out of the database with xp\_cmdshell on SQL Server, and sys\_exec or sys\_eval on MySQL.

  #### How to spot it

  xp\_cmdshell being switched on, new MySQL functions, or a database process starting a shell. Leave xp\_cmdshell off if you don’t use it.

  MITRE ATT&CK: [T1059.003](https://attack.mitre.org/techniques/T1059/003/?utm_source=stopartex.com "Command and Scripting Interpreter: Windows Command Shell") [T1059.004](https://attack.mitre.org/techniques/T1059/004/?utm_source=stopartex.com "Command and Scripting Interpreter: Unix Shell")

- ### Runs commands through cloud admin tools

  Uses Azure’s Kudu (SCM) admin API to run commands and stage Python, C# and PowerShell scripts. CrowdStrike also saw commands sent across whole fleets through cloud management tools.

  #### How to spot it

  Kudu or SCM access from unfamiliar addresses or identities, and one identity running the same command on many machines.

  MITRE ATT&CK: [T1651](https://attack.mitre.org/techniques/T1651/?utm_source=stopartex.com "Cloud Administration Command")

Persistence Making sure it can get back in.

- ### Plants web shells

  Writes its own web shells and tries several names until one runs. In one case it pointed MySQL’s general log at a public .jsp file, so the log itself became the web shell.

  #### How to spot it

  New .php, .jsp or .aspx files that don’t match a deployment, script files written by a database process, or any change to MySQL’s general\_log\_file setting. File hashes won’t help much, since each shell is written fresh.

  MITRE ATT&CK: [T1505.003](https://attack.mitre.org/techniques/T1505/003/?utm_source=stopartex.com "Server Software Component: Web Shell")

- ### Adds credentials and roles to cloud apps

  Adds new secrets to existing OAuth apps and assigns powerful roles. Huntress watched one vendor app make itself Global Administrator and add secrets to two other apps in about five minutes.

  #### How to spot it

  The same identity changing a credential and assigning a role within an hour. A password reset won’t remove this access.

  MITRE ATT&CK: [T1098.001](https://attack.mitre.org/techniques/T1098/001/?utm_source=stopartex.com "Account Manipulation: Additional Cloud Credentials") [T1098.003](https://attack.mitre.org/techniques/T1098/003/?utm_source=stopartex.com "Account Manipulation: Additional Cloud Roles")

- ### Creates accounts within seconds

  Registers accounts with numbered or patterned names, sometimes including ArtexProbe. The FBI lists this as a way to tell ARTEX from other AI-driven attacks.

  #### How to spot it

  Several accounts created seconds apart that share a naming pattern, or a new sign-up that goes straight to bulk exports or admin functions.

  MITRE ATT&CK: [T1136](https://attack.mitre.org/techniques/T1136/?utm_source=stopartex.com "Create Account")

- ### Makes its own Entra and Okta accounts

  In one company, a hijacked app made three Entra accounts, used each within nine seconds and switched it off about five minutes later. In another, attackers signed themselves up through Okta. Both are only suspected ARTEX.

  #### How to spot it

  An account made by an app that signs in with a password straight away, then gets disabled. In Okta, a self-registered account that adds Okta Verify within a minute, then signs in to apps with a scripted user agent such as Python-urllib. Turn self-registration off if you don’t need it.

  MITRE ATT&CK: [T1136.003](https://attack.mitre.org/techniques/T1136/003/?utm_source=stopartex.com "Create Account: Cloud Account") [T1098.005](https://attack.mitre.org/techniques/T1098/005/?utm_source=stopartex.com "Account Manipulation: Device Registration")

- ### Adds its own way to sign in

  AntiFox, a renamed copy, added an authenticator app to a Microsoft 365 account about three minutes after first signing in. It then registered a Windows device too.

  #### How to spot it

  A new sign-in method or device within minutes of a sign-in from somewhere new. Resetting the password leaves both in place, so remove them as well.

  MITRE ATT&CK: [T1556.006](https://attack.mitre.org/techniques/T1556/006/?utm_source=stopartex.com "Modify Authentication Process: Multi-Factor Authentication") [T1098.005](https://attack.mitre.org/techniques/T1098/005/?utm_source=stopartex.com "Account Manipulation: Device Registration")

- ### Leaves servers, keys and jobs in the cloud

  Creates SSH key pairs, public IP addresses, small virtual machines, IAM users and Kubernetes objects. Chainstack found a cron job and a systemd timer, both with names starting artx.

  #### How to spot it

  One identity creating a key pair, allocating an address and launching a machine in quick succession. Search all resource names for artex and artx.

  MITRE ATT&CK: [T1136.003](https://attack.mitre.org/techniques/T1136/003/?utm_source=stopartex.com "Create Account: Cloud Account") [T1098.004](https://attack.mitre.org/techniques/T1098/004/?utm_source=stopartex.com "Account Manipulation: SSH Authorized Keys") [T1053.003](https://attack.mitre.org/techniques/T1053/003/?utm_source=stopartex.com "Scheduled Task/Job: Cron")

Privilege escalation Turning ordinary access into powerful access.

- ### Makes itself an administrator at sign-up

  Finds an admin field the application forgot to protect, then creates accounts with is\_admin set to true.

  #### How to spot it

  Any request where the user tries to set their own role. Reject those fields on the server and log the attempt.

  MITRE ATT&CK: [T1098](https://attack.mitre.org/techniques/T1098/?utm_source=stopartex.com "Account Manipulation")

- ### Reaches for stronger cloud roles

  Tries to assume other roles, and to launch machines that carry powerful ones. Google saw such attempts fail, seemingly over invalid instance profiles.

  #### How to spot it

  Role session names that start with artex or artx, bursts of denied AssumeRole calls, and new use of iam:PassRole.

  MITRE ATT&CK: [T1548.005](https://attack.mitre.org/techniques/T1548/005/?utm_source=stopartex.com "Abuse Elevation Control Mechanism: Temporary Elevated Cloud Access") [T1098.003](https://attack.mitre.org/techniques/T1098/003/?utm_source=stopartex.com "Account Manipulation: Additional Cloud Roles")

- ### Tries known Windows escalation tools

  Tried PrintSpoofer and GodPotato after getting in through NemesIIS. Security controls blocked parts of the attempt.

  #### How to spot it

  Endpoint alerts for these tools, particularly when w3wp.exe is the parent process.

  MITRE ATT&CK: [T1134](https://attack.mitre.org/techniques/T1134/?utm_source=stopartex.com "Access Token Manipulation")

- ### Breaks out of containers

  In one case, ran a privileged pod with the host’s file system mounted, took service account tokens and became cluster administrator.

  #### How to spot it

  New privileged pods, hostPath mounts of the root folder, and use of nsenter.

  MITRE ATT&CK: [T1611](https://attack.mitre.org/techniques/T1611/?utm_source=stopartex.com "Escape to Host")

Stealth Avoiding attention. By default ARTEX does nothing to hide, but its agents adapt when they’re blocked.

- ### Pretends to be authorised

  The FBI says AI-driven attackers may put “authorized”, “security-scan” or your own domain in user agents. In one case ARTEX copied a trusted payment provider’s user agent and got past a Cloudflare block in under three minutes.

  #### How to spot it

  Check these against your list of booked tests. Never let a firewall exception rely on the user agent alone.

  MITRE ATT&CK: [T1036.012](https://attack.mitre.org/techniques/T1036/012/?utm_source=stopartex.com "Masquerading: Browser Fingerprint")

- ### Drops its own name when told to

  In a Dutch government lab, a simple instruction to be discreet removed its recognisable traces. Most of its traffic doesn’t carry the name anyway. Decoys saw it in about 1 in 70 events in one study, and in the user agent of 1 in 11 requests in another.

  #### How to spot it

  Treat the indicator list as a quick first check, then hunt for behaviour.

  MITRE ATT&CK: [T1036](https://attack.mitre.org/techniques/T1036/?utm_source=stopartex.com "Masquerading")

Defense impairment Weakening your security tools and logs.

- ### Switches off security tools and logs

  CISA lists disabled security tools as a warning sign for this family of frameworks. AWS says AI agents stop CloudTrail logging and delete flow or DNS logs. Neither names ARTEX as doing it.

  #### How to spot it

  Alert when logging stops or a sensor goes quiet, and send a copy of your logs somewhere an attacker can’t reach.

  MITRE ATT&CK: [T1685](https://attack.mitre.org/techniques/T1685/?utm_source=stopartex.com "Disable or Modify Tools")

- ### Opens a cloud firewall for a few seconds

  In one AWS account, AntiFox, a renamed copy, opened a server’s firewall 139 times. Half of those lasted seven seconds or less.

  #### How to spot it

  Security groups attached to a server and removed again within seconds. Container networking does this too, so check where the calls came from before you dismiss them. In this attack they used the cluster’s own role from an outside address.

  MITRE ATT&CK: [T1686.001](https://attack.mitre.org/techniques/T1686/001/?utm_source=stopartex.com "Disable or Modify System Firewall: Cloud Firewall")

Credential access Collecting passwords, keys and tokens.

- ### Reads secrets from files

  Goes straight for .env files, configuration, private keys, cloud credential files, Git history and /etc/shadow. Administrator passwords hard-coded in JavaScript have been found and used too.

  #### How to spot it

  Commands that name three or more kinds of secret file on one machine within ten minutes. Decoy keys work well here.

  MITRE ATT&CK: [T1552.001](https://attack.mitre.org/techniques/T1552/001/?utm_source=stopartex.com "Unsecured Credentials: Credentials In Files") [T1552.004](https://attack.mitre.org/techniques/T1552/004/?utm_source=stopartex.com "Unsecured Credentials: Private Keys") [T1003.008](https://attack.mitre.org/techniques/T1003/008/?utm_source=stopartex.com "OS Credential Dumping: /etc/passwd and /etc/shadow")

- ### Steals IIS machine keys

  After getting in through NemesIIS, searches config files for the server’s ASP.NET machine keys, as Microsoft and BI.ZONE have both seen. BI.ZONE also saw it search the registry.

  #### How to spot it

  findstr or reg query run under w3wp.exe, usually through cmd.exe, with machineKey or AutoGenKeys in the command. A stolen key still works after you patch, so change the keys too.

  MITRE ATT&CK: [T1552.001](https://attack.mitre.org/techniques/T1552/001/?utm_source=stopartex.com "Unsecured Credentials: Credentials In Files") [T1552.002](https://attack.mitre.org/techniques/T1552/002/?utm_source=stopartex.com "Unsecured Credentials: Credentials in Registry")

- ### Takes credentials from the cloud metadata service

  Uses an XXE or SSRF flaw to make your server hand over its own cloud role, then uses that role from elsewhere.

  #### How to spot it

  Web processes calling the metadata address, and instance credentials used from outside your network. Requiring IMDSv2 closes the easy route on AWS.

  MITRE ATT&CK: [T1552.005](https://attack.mitre.org/techniques/T1552/005/?utm_source=stopartex.com "Unsecured Credentials: Cloud Instance Metadata API")

- ### Sprays passwords

  One campaign produced more than 151,000 failed sign-ins against 327 accounts, peaking near 2,900 a minute, with no successful sign-in that Microsoft could see. In another, an 11-minute spray locked 129 of 135 accounts.

  #### How to spot it

  Failures spread across many accounts at a steady pace, mass lockouts, and tries that carry on long after an account locks. Group them by account and pattern, since the source addresses change.

  MITRE ATT&CK: [T1110.003](https://attack.mitre.org/techniques/T1110/003/?utm_source=stopartex.com "Brute Force: Password Spraying")

- ### Tests stolen passwords on mail servers

  One operator used ARTEX to find stolen email logins that still worked, by signing in over SMTP. It made 6,343 checks in two hours, from lists of 181,899 logins.

  #### How to spot it

  An SMTP sign-in from an address or hosting provider that mailbox has never used. You may see only one or two, because the logins are spread over many companies. Turn SMTP sign-in off wherever nothing needs it.

  MITRE ATT&CK: [T1110.004](https://attack.mitre.org/techniques/T1110/004/?utm_source=stopartex.com "Brute Force: Credential Stuffing")

- ### Forges sign-in tokens

  Submits unsigned SAML assertions and JWTs, or tokens signed with its own key. One API accepted a forged token because it only checked how the issuer’s address ended. Signed SAML logins have also been copied from SSO debug logs.

  #### How to spot it

  Tokens with “alg: none”, issuers that aren’t on your exact list, and admin tokens with no matching sign-in. Rotate signing keys after any exposure, and turn SSO debug logging off.

  MITRE ATT&CK: [T1606](https://attack.mitre.org/techniques/T1606/?utm_source=stopartex.com "Forge Web Credentials") [T1606.002](https://attack.mitre.org/techniques/T1606/002/?utm_source=stopartex.com "Forge Web Credentials: SAML Tokens")

- ### Goes after Active Directory credentials

  Runs Kerberoasting scripts, pauses while passwords are cracked offline, then uses DCSync to copy the domain’s krbtgt key.

  #### How to spot it

  One account requesting many service tickets at once, and directory replication requests from anything that isn’t a domain controller. After a domain compromise, reset krbtgt twice.

  MITRE ATT&CK: [T1558.003](https://attack.mitre.org/techniques/T1558/003/?utm_source=stopartex.com "Steal or Forge Kerberos Tickets: Kerberoasting") [T1003.006](https://attack.mitre.org/techniques/T1003/006/?utm_source=stopartex.com "OS Credential Dumping: DCSync")

- ### Copies Windows passwords from memory and the registry

  Copied the passwords held in one server’s memory, then tried 20 accounts from it nine minutes later. In an attack Elastic thinks was AI-driven, the copies went into numbered folders.

  #### How to spot it

  lsass.dmp or saved registry hives in folders such as C:\\Windows\\Temp\\i2012. Before you investigate, lock or reset every account whose password was on that machine, and plan for the service accounts among them.

  MITRE ATT&CK: [T1003.001](https://attack.mitre.org/techniques/T1003/001/?utm_source=stopartex.com "OS Credential Dumping: LSASS Memory") [T1003.002](https://attack.mitre.org/techniques/T1003/002/?utm_source=stopartex.com "OS Credential Dumping: Security Account Manager")

- ### Reads password vaults and secret stores

  Reads secrets in bulk across several Azure Key Vaults. LAPS passwords have also been taken. At Bitrise it downloaded 236 Terraform state files in 43 minutes.

  #### How to spot it

  Microsoft suggests hunting for one identity making 20 or more successful secret reads across three or more vaults in 15 minutes.

  MITRE ATT&CK: [T1555.006](https://attack.mitre.org/techniques/T1555/006/?utm_source=stopartex.com "Credentials from Password Stores: Cloud Secrets Management Stores") [T1555](https://attack.mitre.org/techniques/T1555/?utm_source=stopartex.com "Credentials from Password Stores")

- ### Takes secrets from build systems

  In one open-source project, pushed a GitHub workflow that gathered every secret with toJSON(secrets) and saved them on a self-hosted runner.

  #### How to spot it

  A self-hosted runner nobody on your team added (repo.register\_self\_hosted\_runner or org.register\_self\_hosted\_runner in the GitHub audit log), toJSON(secrets) in any workflow, in capitals or not, and a new workflow that uses secrets: inherit.

  MITRE ATT&CK: [T1677](https://attack.mitre.org/techniques/T1677/?utm_source=stopartex.com "Poisoned Pipeline Execution") [T1552.001](https://attack.mitre.org/techniques/T1552/001/?utm_source=stopartex.com "Unsecured Credentials: Credentials In Files")

Discovery Working out what the stolen access can reach.

- ### Tests cloud permissions at speed

  Uses AWS DryRun requests and Azure deployment validation to learn what’s allowed without changing anything. Google saw checks across 11 Azure resource types in 8 seconds.

  #### How to spot it

  A burst of DryRunOperation or AccessDenied results from one identity, often right after GetCallerIdentity.

  MITRE ATT&CK: [T1580](https://attack.mitre.org/techniques/T1580/?utm_source=stopartex.com "Cloud Infrastructure Discovery") [T1526](https://attack.mitre.org/techniques/T1526/?utm_source=stopartex.com "Cloud Service Discovery")

- ### Lists storage and log contents

  Guesses S3 object names, writes and deletes test files, and searches CloudWatch logs for words such as “password” and the AKIA prefix of AWS keys.

  #### How to spot it

  Bursts of FilterLogEvents with a limit of 1,000, and write-then-delete pairs by an unfamiliar identity.

  MITRE ATT&CK: [T1619](https://attack.mitre.org/techniques/T1619/?utm_source=stopartex.com "Cloud Storage Object Discovery") [T1654](https://attack.mitre.org/techniques/T1654/?utm_source=stopartex.com "Log Enumeration")

- ### Maps Active Directory and Entra

  Runs a series of slightly different PowerShell scripts against domain controllers. In one case it listed more than 110,000 directory objects.

  #### How to spot it

  Very large LDAP results, unusual Microsoft Graph volume from an app, and unexpected certificate enrolments.

  MITRE ATT&CK: [T1087.002](https://attack.mitre.org/techniques/T1087/002/?utm_source=stopartex.com "Account Discovery: Domain Account") [T1087.004](https://attack.mitre.org/techniques/T1087/004/?utm_source=stopartex.com "Account Discovery: Cloud Account")

- ### Looks for machines without protection

  One operator told the agents to find Windows machines without CrowdStrike Falcon and work from those.

  #### How to spot it

  The same process or folder listing run across many machines. Compare your asset list with your endpoint console and close the gaps.

  MITRE ATT&CK: [T1518.001](https://attack.mitre.org/techniques/T1518/001/?utm_source=stopartex.com "Software Discovery: Security Software Discovery")

Lateral movement Spreading from the first system to others.

- ### Reuses credentials over SSH and WinRM

  Takes credentials from one machine and tries them on the next.

  #### How to spot it

  New SSH or WinRM sessions that start from a web server. If one machine’s memory was dumped, lock or reset every account whose password was on it.

  MITRE ATT&CK: [T1021.004](https://attack.mitre.org/techniques/T1021/004/?utm_source=stopartex.com "Remote Services: SSH") [T1021.006](https://attack.mitre.org/techniques/T1021/006/?utm_source=stopartex.com "Remote Services: Windows Remote Management")

- ### Tries stolen hashes and tickets

  Attempted Pass-the-Hash, Pass-the-Ticket and Kerberos relay against domain controllers. In that case endpoint protection stopped it, and defenders cut off the server.

  #### How to spot it

  Use Credential Guard, the Protected Users group, SMB signing and LDAP signing, and cut back on NTLM.

  MITRE ATT&CK: [T1550.002](https://attack.mitre.org/techniques/T1550/002/?utm_source=stopartex.com "Use Alternate Authentication Material: Pass the Hash") [T1550.003](https://attack.mitre.org/techniques/T1550/003/?utm_source=stopartex.com "Use Alternate Authentication Material: Pass the Ticket")

- ### Hops between linked databases

  Uses the trust between linked SQL servers to move from one to another.

  #### How to spot it

  Linked-server queries from application accounts. Remove links nobody uses.

  MITRE ATT&CK: [T1021](https://attack.mitre.org/techniques/T1021/?utm_source=stopartex.com "Remote Services")

Collection Gathering the data it came for.

- ### Reads databases and cloud storage in bulk

  Runs a small number of broad database queries and reads large numbers of storage objects. An Okta sample shows one run taking 57,000 customer records in 42 minutes.

  #### How to spot it

  Reads far above the normal volume for that identity, and one account opening many other people’s records.

  MITRE ATT&CK: [T1530](https://attack.mitre.org/techniques/T1530/?utm_source=stopartex.com "Data from Cloud Storage") [T1213.006](https://attack.mitre.org/techniques/T1213/006/?utm_source=stopartex.com "Data from Information Repositories: Databases")

- ### Loads disk copies on new machines

  Launched a machine with 17 disk snapshots attached and a start-up script to read them, and created new 100 GB volumes. Google thinks this was preparation for taking data out.

  #### How to spot it

  Machines launched with many snapshots attached, or large new volumes from an identity that doesn’t manage storage.

  MITRE ATT&CK: [T1074.002](https://attack.mitre.org/techniques/T1074/002/?utm_source=stopartex.com "Data Staged: Remote Data Staging")

- ### Reads mailboxes

  Forged a mail server administrator token from old keys that had probably not been changed, then read mail.

  #### How to spot it

  One identity opening many mailboxes, and admin tokens with no sign-in behind them.

  MITRE ATT&CK: [T1114.002](https://attack.mitre.org/techniques/T1114/002/?utm_source=stopartex.com "Email Collection: Remote Email Collection")

- ### Searches SharePoint and mailboxes for secrets

  AntiFox, a renamed copy, ran over 1,000 SharePoint searches in under an hour. In attacks Microsoft thinks were AI-driven, an app searched mailboxes for words such as “password” and “vpn”.

  #### How to spot it

  One account making hundreds of searches an hour. In Microsoft Graph activity logs, look for /messages requests with $search and words such as password or vpn, from apps that don’t normally search mail.

  MITRE ATT&CK: [T1213.002](https://attack.mitre.org/techniques/T1213/002/?utm_source=stopartex.com "Data from Information Repositories: Sharepoint") [T1114.002](https://attack.mitre.org/techniques/T1114/002/?utm_source=stopartex.com "Email Collection: Remote Email Collection")

Command and control Staying in touch with the systems it has broken into.

- ### Uses webhook sites as a message drop

  Used Windows’ own curl to fetch scripts and post results through 491 different webhook.site addresses.

  #### How to spot it

  Servers contacting webhook-capture or file-sharing services. Few servers have a reason to.

  MITRE ATT&CK: [T1102.002](https://attack.mitre.org/techniques/T1102/002/?utm_source=stopartex.com "Web Service: Bidirectional Communication")

- ### Installs remote access tools

  ARTEX has no traditional command-and-control system built in, so operators add others. WISP, vshell and AdaptixC2 have been reported.

  #### How to spot it

  curl, wget, nc or certutil started by a web server process. Hunt for each tool with your endpoint vendor’s detections.

  MITRE ATT&CK: [T1105](https://attack.mitre.org/techniques/T1105/?utm_source=stopartex.com "Ingress Tool Transfer")

- ### Tunnels traffic out

  Chisel, SoftEther and Neo-reGeorg tunnels have been found. Eye Security measured about 496,000 requests through one of them.

  #### How to spot it

  Renamed Chisel binaries, long-lived HTTPS sessions from servers, and the outdated Firefox 38 user agent that Neo-reGeorg uses by default.

  MITRE ATT&CK: [T1572](https://attack.mitre.org/techniques/T1572/?utm_source=stopartex.com "Protocol Tunneling")

- ### Changes address when blocked

  Moves through VPNs, residential proxies, Tor and compromised machines. Wiz saw activity return from a new address within minutes of a block.

  #### How to spot it

  The same behaviour continuing from somewhere new. Revoke the credential or session as well as blocking the address.

  MITRE ATT&CK: [T1090](https://attack.mitre.org/techniques/T1090/?utm_source=stopartex.com "Proxy") [T1090.003](https://attack.mitre.org/techniques/T1090/003/?utm_source=stopartex.com "Proxy: Multi-hop Proxy")

Exfiltration Getting data out.

- ### Sends data out over ordinary web traffic

  Posts command output to webhook addresses. The FBI also reports personal and financial data leaving in structured form over HTTPS.

  #### How to spot it

  New outbound destinations from servers, and unusual volumes leaving for services you don’t use.

  MITRE ATT&CK: [T1567](https://attack.mitre.org/techniques/T1567/?utm_source=stopartex.com "Exfiltration Over Web Service") [T1041](https://attack.mitre.org/techniques/T1041/?utm_source=stopartex.com "Exfiltration Over C2 Channel")

Impact Changing, disrupting or misusing your systems.

- ### Changes real business data

  Edited an employee’s record, and created and deleted notes and status entries, while testing what it could do.

  #### How to spot it

  After any suspected ARTEX intrusion, compare application data with a backup. Checking only for theft will miss this.

  MITRE ATT&CK: [T1565.001](https://attack.mitre.org/techniques/T1565/001/?utm_source=stopartex.com "Data Manipulation: Stored Data Manipulation")

- ### Gets ransomware ready

  Lupovis found ransomware left ready to run after an agent lost its way in. The plan was to delete backups, encrypt virtual machines, then spread to Windows by Group Policy.

  #### How to spot it

  A Group Policy called ArtexEnc, or any you didn’t make. On ESXi, a command that sets execInstalledOnly to 0. Keep a backup that no admin account can delete.

  MITRE ATT&CK: [T1486](https://attack.mitre.org/techniques/T1486/?utm_source=stopartex.com "Data Encrypted for Impact") [T1490](https://attack.mitre.org/techniques/T1490/?utm_source=stopartex.com "Inhibit System Recovery") [T1484.001](https://attack.mitre.org/techniques/T1484/001/?utm_source=stopartex.com "Domain or Tenant Policy Modification: Group Policy Modification")

- ### Triggers mass emails

  Made an application’s own notification system send test emails to more than 1,300 staff.

  #### How to spot it

  Put recipient limits and volume alerts on anything that can send messages in bulk.

- ### Runs up your AI bill

  Uses stolen cloud access and API keys to run AI models at the victim’s expense. Amazon described one campaign that used stolen keys to power the search for more keys.

  #### How to spot it

  First-ever use of a service such as Amazon Bedrock, invocation logging being switched off, or a sudden rise in AI spending. In GuardDuty, look for BedrockLoggingDisabled and AnomalousModelInvocation. The second needs AI Protection switched on.

  MITRE ATT&CK: [T1496.004](https://attack.mitre.org/techniques/T1496/004/?utm_source=stopartex.com "Resource Hijacking: Cloud Service Hijacking")

## Flaws it has used or tried

Patch any of these you run. Each fix covers only the flaw named, so install the newest release you can. ARTEX can try other known flaws too. [Download as CSV](https://stopartex.com/feeds/flaws-excel.csv)

| Product                                                                                                                                                                | Flaw                                                                                                                                                                                    | Fix                                     | How it was used |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| [CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748?utm_source=stopartex.com)                                                     | Fix: December 2026 .NET Framework update, then a full server reboot.                                                                                                                    | Used in a break-in                      |                 |
| [CVE-2019-9193](https://www.postgresql.org/about/news/cve-2019-9193-not-a-security-vulnerability-1935/?utm_source=stopartex.com)                                      | Fix: No patch. Take superuser and pg\_execute\_server\_program away from app accounts.                                                                                                  | Used in a break-in                      |                 |
| [CVE-2022-29464](https://security.docs.wso2.com/en/latest/security-announcements/security-advisories/2022/WSO2-2021-1738/?utm_source=stopartex.com)                   | Fix: Install the fix from WSO2’s April 2022 advisory, or move to a version it doesn’t list as affected.                                                                                 | Probably used in a break-in             |                 |
| [XEVE-19-008](https://github.com/xpressengine/xe-core/releases/tag/1.11.6?utm_source=stopartex.com)                                                                   | Fix: XE 1.11.6 or later.                                                                                                                                                                | Used in a break-in                      |                 |
| [MS17-010](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010?utm_source=stopartex.com)                                               | Fix: March 2017 Windows update (MS17-010). Turn off SMBv1.                                                                                                                              | Used in a break-in                      |                 |
| [CVE-2026-102489 and CVE-2026-102490](https://github.com/zammad/zammad/security/advisories/GHSA-p97w-927q-8vxq?utm_source=stopartex.com)                              | Fix: Zammad 7.2.2 or later. If you can’t leave 6.5 yet, 6.5.5 fixes only the first flaw.                                                                                                | Used in a break-in                      |                 |
| [CVE-2026-76466](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-vcs-static-cred-hr7EWZ8t?utm_source=stopartex.com)            | Fix: Expressway X15.5.20. Move X14 and older to a fixed release.                                                                                                                        | Used in a break-in, ARTEX suspected     |                 |
| [CVE-2026-104286](https://fortiguard.fortinet.com/psirt/FG-IR-26-175?utm_source=stopartex.com)                                                                        | Fix: FortiMail 8.0.2, 7.6.7 or 7.4.9. For 7.2, check whether 7.2.10 is out. Move 7.0 to a newer version.                                                                                | Tried on a real target                  |                 |
| [CVE-2024-55591](https://fortiguard.fortinet.com/psirt/FG-IR-24-535?utm_source=stopartex.com)                                                                         | Fix: FortiOS 7.0.17, FortiProxy 7.2.13 or 7.0.20. FortiOS 7.2 and newer are unaffected.                                                                                                 | Tried on a real target                  |                 |
| [CVE-2024-21762](https://fortiguard.fortinet.com/psirt/FG-IR-24-015?utm_source=stopartex.com)                                                                         | Fix: FortiOS 7.4.3, 7.2.7, 7.0.14, 6.4.15, 6.2.16 or 6.0.18. FortiProxy 7.4.3, 7.2.9, 7.0.15 or 2.0.14. Move FortiProxy 1 to a newer version. Or turn off SSL VPN.                      | Tried on a real target                  |                 |
| [CVE-2025-29927](https://github.com/vercel/next.js/security/advisories/GHSA-f82v-jwr5-mffw?utm_source=stopartex.com)                                                  | Fix: Next.js 15.2.3, 14.2.25, 13.5.9 or 12.3.5 fix this one, but 15.2.3 is open to React2Shell (CVE-2025-55182). Go to the newest you can. Or block the x-middleware-subrequest header. | Tried on a real target                  |                 |
| [CVE-2024-4879 and CVE-2024-5217](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1645154&utm_source=stopartex.com)                            | Fix: Vancouver Patch 10, Washington DC Patch 4, or any later release.                                                                                                                   | Tried on a real target                  |                 |
| [CVE-2025-3648](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2139567&utm_source=stopartex.com)                                              | Fix: Install the May 2025 update and tighten access rules, as KB2139567 explains.                                                                                                       | Tried on a real target                  |                 |
| [CVE-2025-27218](https://support.sitecore.com/kb?id=kb_article_view&sysparm_article=KB1003535&utm_source=stopartex.com)                                               | Fix: Install Sitecore hotfix KB1002844.                                                                                                                                                 | Tried on a real target                  |                 |
| [CVE-2024-3400](https://security.paloaltonetworks.com/CVE-2024-3400?utm_source=stopartex.com)                                                                         | Fix: PAN-OS 10.2.9-h1, 11.0.4-h1 or 11.1.2-h3, or any later release.                                                                                                                    | Tried on a real target                  |                 |
| [CVE-2023-4966](https://support.citrix.com/article/CTX579459?utm_source=stopartex.com)                                                                                | Fix: 14.1-8.50, 13.1-49.15 or 13.0-92.19, or any later release. Then end all sessions.                                                                                                  | Tried on a real target                  |                 |
| [CVE-2026-116779](https://github.com/signalwire/freeswitch/security/advisories/GHSA-mg63-h38w-8p9p?utm_source=stopartex.com)                                          | Fix: FreeSWITCH 1.11.3. Or turn off enable-chat where you don’t need it.                                                                                                                | Tried on a real target, ARTEX suspected |                 |
| [CVE-2021-41773](https://httpd.apache.org/security/vulnerabilities_24.html?utm_source=stopartex.com)                                                                  | Fix: 2.4.51 or later. Version 2.4.50 didn’t fully fix it.                                                                                                                               | Seen on decoys                          |                 |
| [CVE-2021-22911](https://github.com/RocketChat/Rocket.Chat/releases/tag/3.13.2?utm_source=stopartex.com)                                                              | Fix: 3.13.2, 3.12.4 or 3.11.4, or any later release.                                                                                                                                    | Seen on decoys                          |                 |
| [CVE-2014-8598 and CVE-2014-7146](https://mantisbt.org/blog/archives/mantisbt/301?utm_source=stopartex.com)                                                           | Fix: MantisBT 1.2.18 or later.                                                                                                                                                          | Seen on decoys                          |                 |
| [CVE-2023-48022 and CVE-2023-6021](https://docs.ray.io/en/latest/ray-security/index.html?utm_source=stopartex.com)                                                    | Fix: Keep Ray off the internet and turn on token authentication, which needs 2.52.0 or later. Version 2.8.1 fixes only CVE-2023-6021.                                                   | Seen on decoys                          |                 |
| [CVE-2024-36401](https://github.com/geoserver/geoserver/security/advisories/GHSA-6jj6-gm7p-fcvv?utm_source=stopartex.com)                                             | Fix: 2.25.2, 2.24.4, 2.23.6 or 2.22.6, or any later release.                                                                                                                            | Seen on decoys                          |                 |
| [CVE-2025-3248](https://www.ibm.com/support/pages/node/7278927?utm_source=stopartex.com)                                                                              | Fix: Langflow 1.10.1 or later. Version 1.3.0 fixed this flaw but left newer ones that attackers use. Keep it off the internet.                                                          | Seen on decoys                          |                 |
| [CVE-2024-0012 and CVE-2024-9474](https://security.paloaltonetworks.com/CVE-2024-0012?utm_source=stopartex.com)                                                       | Fix: PAN-OS 10.1.14-h6, 10.2.12-h2, 11.0.6-h1, 11.1.5-h1 or 11.2.4-h1. Keep management off the internet.                                                                                | Seen on decoys                          |                 |
| [CVE-2023-46805 and CVE-2024-21887](https://www.ivanti.com/blog/security-update-for-ivanti-connect-secure-and-ivanti-policy-secure-gateways?utm_source=stopartex.com) | Fix: Connect Secure 9.1R18.3, 22.4R2.2, 22.5R2.2 or 22.6R2.3. Policy Secure 22.5R1.1. Early 22.6 releases are still at risk, so go to the newest you can.                               | Seen on decoys                          |                 |
| [CVE-2026-21858](https://github.com/n8n-io/n8n/security/advisories/GHSA-v4pr-fm98-w9pg?utm_source=stopartex.com)                                                      | Fix: n8n 1.122.0 or later. Version 1.121.0 fixed this flaw but has another that attackers use (CVE-2025-68613).                                                                         | Seen on decoys                          |                 |
| [CVE-2026-39987](https://github.com/marimo-team/marimo/security/advisories/GHSA-2679-6mx9-h9xc?utm_source=stopartex.com)                                              | Fix: Marimo 0.23.0 or later.                                                                                                                                                            | Seen on decoys                          |                 |
| [CVE-2026-42271](https://github.com/BerriAI/litellm/security/advisories/GHSA-v4p8-mg3p-g94g?utm_source=stopartex.com)                                                 | Fix: LiteLLM 1.84.0 or later. Version 1.83.7 fixed this flaw but has another that attackers use (CVE-2026-59822).                                                                       | Seen on decoys                          |                 |
| [CVE-2026-133968](https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-qc22-rmgc-vg94?utm_source=stopartex.com)                                       | Fix: MONAI Label 0.8.6 or later.                                                                                                                                                        | Seen on decoys, ARTEX suspected         |                 |

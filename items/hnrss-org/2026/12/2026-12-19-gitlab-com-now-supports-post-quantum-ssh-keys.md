---
title: Gitlab.com now supports post-quantum SSH keys
link: https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/
source: hnrss-org
published: 2026-12-19T03:32:27Z
updated: 2026-12-19T03:32:27Z
first_seen: 2026-12-19T14:33:10.559674040Z
authors:
- kuahyeow
labels:
- features
- product
content: extracted
html: 2026-12-19-gitlab-com-now-supports-post-quantum-ssh-keys.html
remote_preview:
  url: https://res.cloudinary.com/about-gitlab-com/image/upload/v1797628723/n3zdgzfbw4lxqskgkewj.png
---

GitLab.com now supports post-quantum SSH keys. With OpenSSH 10.6 or later, every part of the SSH connection you use to push and pull code can now resist attacks from future quantum computers. This article explains what changed, why it matters, and how to add a new key in about five minutes.

## Why post-quantum SSH matters

Most SSH keys today use RSA, ECDSA, or Ed25519. Their security rests on math problems that a large enough quantum computer could solve. Such a computer doesn't exist yet, but security agencies are telling organizations to plan for one now. In December 2026, the U.S. National Security Agency told organizations to list where they use SSH and [move off these older algorithms](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/).

SSH keys matter here because your public key is public. Anyone can download the public SSH keys of a GitLab user from `https://gitlab.com/<username>.keys`. With a quantum computer, an attacker could use a classical public key to work out the private key, and then push code as you. A post-quantum key removes that risk.

An SSH connection has three parts that use public-key cryptography. With OpenSSH 10.6 or later, all three can now be post-quantum on GitLab.com:

| Part         | What it protects                                                                         | Post-quantum algorithm  |
| ------------ | ---------------------------------------------------------------------------------------- | ----------------------- |
| Key exchange | Keeps your session private, even from someone who records it today and decrypts it later | `mlkem768x25519-sha256` |
| Host key     | Proves you are talking to GitLab.com                                                     | `ssh-mldsa44-ed25519`   |
| Your SSH key | Proves to GitLab.com that you are you                                                    | `ssh-mldsa44-ed25519`   |

Each algorithm is a hybrid. It pairs a new post-quantum algorithm, ML-KEM or ML-DSA, with a classical one. An attacker has to break both, so you stay protected even if a flaw turns up in the newer algorithm.

Your key exchange is probably post-quantum already. OpenSSH 10.0 and later pick `mlkem768x25519-sha256` by default, and GitLab.com supports it. The host key and your own key need a few steps, shown below.

[GitLab 19.7](https://docs.gitlab.com/releases/19/gitlab-19-7-released/#post-quantum-ssh-keys) added `ssh-mldsa44-ed25519` keys for all tiers, on GitLab.com, GitLab Self-Managed, and GitLab Dedicated. You can use them to:

- Push and pull over SSH.
- [Sign commits](https://docs.gitlab.com/user/project/repository/signed_commits/ssh/).
- Act as [SSH certificate authority keys for groups](https://docs.gitlab.com/user/group/ssh_certificates/) on GitLab.com Premium and Ultimate.

Here are the steps to follow.

**1\. Check your OpenSSH version**

You need OpenSSH 10.6 or later:

```unset
      ssh -V

    
```

**On macOS**, the built-in OpenSSH is too old. Version 10.5 makes keys in an older, experimental format that starts with `ssh-mldsa44-ed25519@openssh.com`, and GitLab rejects those keys. Install a newer OpenSSH with [Homebrew](https://brew.sh) and put it first in your `PATH`:

```unset
      brew install openssh
echo 'export PATH="$(brew --prefix openssh)/bin:$PATH"' >> ~/.zshrc
exec zsh
ssh -V

    
```

This changes `ssh` in your terminal only. Apps that call `/usr/bin/ssh` directly still use the built-in version.

**On Linux**, some current distribution releases don't ship OpenSSH 10.6 yet. Check `ssh -V`, and if it shows an older version, use a newer package from your distribution.

**2\. Generate a post-quantum key**

```unset
      ssh-keygen -t mldsa44-ed25519 -C "your_email@example.com"

    
```

Press **Enter** to accept the default file, `~/.ssh/id_mldsa44_ed25519`, and set a passphrase when asked. The public key is about 1,800 characters long, much longer than an Ed25519 key. That's normal.

**3\. Add the key to GitLab**

1. Copy the public key:

```unset
      pbcopy < ~/.ssh/id_mldsa44_ed25519.pub

    
```

On Linux, open the file and copy its contents.

2. On GitLab.com, in the upper-right corner, select your avatar.
3. Select **Edit profile**.
4. In the left sidebar, select **SSH Keys**.
5. Select **Add new key**, paste the key, and select **Add key**.

Keep your existing key until you've finished testing.

**4\. Trust the GitLab.com post-quantum host key**

Your `known_hosts` file probably holds an older GitLab.com host key. Add the new one so SSH can verify it. First, fetch the key and check its fingerprint:

```unset
      ssh-keyscan -t ssh-mldsa44-ed25519 gitlab.com | ssh-keygen -lf -

    
```

The output must show this fingerprint:

```unset
      
512 SHA256:GPQejtZppT30ZIAkUg/zDhPJ8CDF7Zrn7bBE0EJO+co gitlab.com (MLDSA44-ED25519)

    
```

It must also match the fingerprint in the [GitLab.com documentation](https://docs.gitlab.com/user/gitlab_com/#ssh-host-keys-fingerprints). If it matches, add the key to `known_hosts`:

```unset
      ssh-keyscan -t ssh-mldsa44-ed25519 gitlab.com >> ~/.ssh/known_hosts

    
```

You can also copy the full `known_hosts` line from the [documentation](https://docs.gitlab.com/user/gitlab_com/#ssh-known_hosts-entries).

**5\. Tell SSH to prefer post-quantum algorithms**

By default, OpenSSH still picks a classical host key and your existing key. Add this to the top of `~/.ssh/config`:

```unset
      Host gitlab.com  
  IdentityFile ~/.ssh/id_mldsa44_ed25519  
  HostKeyAlgorithms ^ssh-mldsa44-ed25519  
  KexAlgorithms ^mlkem768x25519-sha256

    
```

The `^` puts each algorithm at the front of the list and keeps the others as fallbacks. SSH uses the first value it finds for each setting, so put this block above any `Host *` block.

**6\. Confirm the connection is post-quantum**

```unset
      ssh -v -T git@gitlab.com 2>&1 | grep -E 'kex: algorithm|host key algorithm|Offering|Welcome'

    
```

You should see the post-quantum algorithm for all three parts:

```unset
      debug1: kex: algorithm: mlkem768x25519-sha256  
debug1: kex: host key algorithm: ssh-mldsa44-ed25519  
debug1: Offering public key: /Users/you/.ssh/id_mldsa44_ed25519 MLDSA44-ED25519
SHA256:... 
Welcome to GitLab, @you!

    
```

That's it. Your Git traffic to GitLab.com is now protected from a future quantum computer, from end to end.

## For GitLab Self-Managed and GitLab Dedicated

GitLab 19.7 accepts `ssh-mldsa44-ed25519` user keys by default. Administrators can allow or forbid the key type in the [SSH key restriction settings](https://docs.gitlab.com/security/ssh_keys_restrictions/). The SSH server must also support the key type. That means `gitlab-sshd` from GitLab 19.7 or later, or OpenSSH 10.6 or later on the server. The key type is not available in FIPS mode. For details, see [supported SSH key types](https://docs.gitlab.com/user/ssh/#supported-ssh-key-types).

> **Get started**
>
> Generate a post-quantum key and [add it to your GitLab.com account](https://gitlab.com/-/user_settings/ssh_keys) today. To learn more, read [Use SSH keys to communicate with GitLab](https://docs.gitlab.com/user/ssh/).

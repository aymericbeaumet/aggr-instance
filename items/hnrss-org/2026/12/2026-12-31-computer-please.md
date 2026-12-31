---
title: Computer, Please
link: https://computerplease.dev/
source: hnrss-org
published: 2026-12-31T01:19:32Z
updated: 2026-12-31T01:19:32Z
first_seen: 2026-12-31T09:15:03.140523758Z
authors:
- handfuloflight
content: extracted
html: 2026-12-31-computer-please.html
remote_preview:
  url: https://computerplease.dev/site/machine-a.png
  alt: Beige pixel-art PC with a green CRT, keyboard, and a brass key in the case. The key tag reads id_ed25519.
---

A small Linux computer.\
It opens with your SSH key.

`ssh ssh.computerplease.dev`

That’s the whole signup. Any username works. Port 22.

No key? Run `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""` first.

Machine preview ![Beige pixel-art PC with a green CRT, keyboard, and a brass key in the case. The key tag reads id_ed25519.](https://computerplease.dev/site/machine-a.png)

 Disk A notes.txt

## How it works.

1. `SSH :22`
2. Spectrum
3. Worker `connect()`
4. Durable Object \[unkernel + kwemu\]
5. SQLite

### Your key is the key.

The Worker verifies your SSH key. Its fingerprint picks your private machine. Come back with the same key and your files are still there. A different key gets a separate disk. Share the private key and you share the machine.

### Inside the box.

[unkernel](https://github.com/pithings/unkernel) runs Linux compiled to WebAssembly in a [Cloudflare Durable Object](https://developers.cloudflare.com/durable-objects/). `kwemu` emulates aarch64. You get Alpine, Bash, and outbound internet. SQLite keeps the disk.

### Ask the computer.

A coding agent runs on [Workers AI](https://developers.cloudflare.com/workers-ai/) in the same Durable Object, outside the VM. In the guest it’s just a command. It runs Bash and edits files as you, in your directory.

```
agent "create hello.sh that prints the date and run it"
agent -c "now make it print UTC"
```

No API key. The model and its credentials never enter the VM. 30 prompts an hour, 150 a day per machine.

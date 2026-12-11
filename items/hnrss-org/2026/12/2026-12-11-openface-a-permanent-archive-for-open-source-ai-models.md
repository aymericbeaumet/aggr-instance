---
title: OpenFace – A permanent archive for open-source AI models
link: https://openface.co/
source: hnrss-org
published: 2026-12-11T08:57:01Z
updated: 2026-12-11T08:57:01Z
first_seen: 2026-12-11T17:58:19.438938184Z
authors:
- RachelF
content: extracted
html: 2026-12-11-openface-a-permanent-archive-for-open-source-ai-models.html
remote_preview:
  url: https://openface.co/og-card.png?v=3
  alt: OpenFace — The permanent archive for open-source AI. Open models and datasets archived across BitTorrent v2 swarms, direct HTTP WebSeeds, and drop-in HF_ENDPOINT mirrors.
---

Open models and datasets via BitTorrent v2, HTTP WebSeeds, and drop-in `HF_ENDPOINT` mirrors.

MIT-licensed, non-commercial, zero central storage — anyone can mirror it.

`docker run -d --name openface-seeder --restart unless-stopped -v openface-data:/data -p 6881:6881/tcp -p 6881:6881/udp -e STORAGE_BUDGET=250GB ghcr.io/openface-ai/openface-seeder:latest`

Verified Archives

**—** Real .torrent & SHA-256

Catalog

**—** Loading...

Live Seeders

**—** Loading swarm...

Tier-0 Indexed **—**

/

Loading OpenFace Catalog...

## Swarm Health & Volunteer Seeding

Volunteer nodes replicate the most endangered archives automatically within each operator's disk cap.

### Storage Pledge Planner

Choose how much spare disk to dedicate. Your node seeds verified archives immediately and grows up to your cap as new Tier-0 releases finish indexing.

Custom Budget Region

Calculating models matching your budget...

Auto-Healing Docker Seeder

Prefer automated setup?

#### Priority Catalog Slice for Your Pledge

0 GB / 500 GB

### Why Downloads Stay Fast

BitTorrent v2 + HTTP WebSeeds + Piece Alignment

Day-1 Speed **HTTP WebSeeds** Direct HTTP fallback keeps downloads at full link speed even with zero P2P peers.

Multi-Source Swarming **Scales with Demand** Popular releases fan out across peers instead of bottlenecking one origin server.

Per-File Alignment **Selective Pulls** BEP-52 piece alignment lets clients fetch a single config or shard without unrelated files.

Integrity **SHA-256 Merkle Trees** Every 16 KiB block is verified against pinned commits and Ed25519 witness signatures.

## Archive Any Hugging Face Repository

Submit a public model or dataset URL. Witness workers stream-hash files in RAM (zero disk storage), verify upstream SHA-256s, sign with Ed25519, and publish the canonical `.torrent`.

### Submit Repository

#### Run a Zero-Disk Witness Worker

Donate bandwidth without storing weights — hashes files in RAM and signs manifests with Ed25519.

Start Witness Worker

```
openface keygen --out witness.key
openface worker --api https://openface.co --sign-key witness.key --witness-id my-node
```

### Live Archival Queue

Claimed atomically via `POST /api/v1/archive/jobs/claim`

0 jobs

Queue is clear. Submit any public Hugging Face repo on the left to enqueue it.

## Run an OpenFace Node

OpenFace hosts zero model binaries centrally. Seed spare disk, share your existing HF cache, or run an independent mirror.

### Auto-Healing Seeder (1 Command)

Adopts the most endangered Tier-0 archives up to your `STORAGE_BUDGET` cap and seeds over BitTorrent v2 + DHT.

Auto-Healing Docker Seeder (Multi-Arch amd64/arm64)

### Automated AI Agent Setup

Using Hermes, Antigravity, Cursor, or Codex? Copy this prompt to read `/agent-setup.txt` and configure the right node for your disk and HF cache.

Universal Prompt for Any AI Agent

```
Read https://openface.co/agent-setup.txt and set up an OpenFace contributor node on this machine. First inspect my OS, free disk space, Docker availability, and ~/.cache/huggingface/hub, recommend the best path and a safe STORAGE_BUDGET, confirm with me once, then install and verify it is actively seeding.
```

01

### Seed Your Existing HF Cache

Seed existing Hugging Face weights via zero-copy symlinks using **zero extra disk** — matches both full and partial `from_pretrained()` caches.

Zero-Copy Live HF Cache Seeder

```
openface seed-hf-cache --seed
```

02

### Launch an Independent Mirror

Mirror the entire JSONL catalog and verified `.torrent` files on any domain, university host, or Tor `.onion`.

Auto-Syncing Docker Mirror

```
docker run -d --name openface-mirror --restart unless-stopped \
  --security-opt no-new-privileges:true \
  -p 8080:8080 -v openface-mirror:/data \
  -e OPENFACE_UPSTREAM_MIRROR=https://openface.co \
  ghcr.io/openface-ai/openface-api:latest
```

Mirrors: [US](https://us.mirror.openface.co) · [NL](https://nl.mirror.openface.co) · [SE](https://se.mirror.openface.co) · [Tor .onion](http://khhesi4kbuidv7rxsrvxhzfltwpfycnfhqu6ss2tlml347o7xlu5krid.onion "Zero-DNS EU Tor v3 Hidden Service") · Tracker: `udp://tracker.openface.co:6969/announce`

03

### Install the OpenFace CLI

Static binaries for macOS, Linux, and Windows: verified pulls, native BitTorrent + WebSeeds, `--seed` background daemon, and drop-in `HF_ENDPOINT` proxy.

SHA-256 Verified Install Script

```
curl -fsSL https://openface.co/install.sh | sh
```

### Self-Hosting Footprint

Because `openface.co` stores only manifests and `.torrent` metadata, anyone can mirror the entire hub on a single modest VPS.

|                                               |                          |
| --------------------------------------------- | ------------------------ |
| Catalog API + Web Gateway (single 4 vCPU VPS) | \~$25–$35 / mo           |
| Optional Public BEP-15 UDP Tracker            | \~$15 / mo               |
| Petabyte Model Weight Storage & Egress        | $0 / mo (P2P + WebSeeds) |
| **Core Gateway Baseline**                     | **\~$40–$50 / mo**       |

### Contribute Infrastructure or Funding

No paywalls and no tokens. Help by seeding storage, mirroring on university networks, or funding core bandwidth.

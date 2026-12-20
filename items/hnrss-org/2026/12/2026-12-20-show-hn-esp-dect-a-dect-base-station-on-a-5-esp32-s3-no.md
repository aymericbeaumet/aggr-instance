---
title: 'Show HN: ESP-DECT, a DECT base station on a $5 ESP32-S3, no DECT chip'
link: https://github.com/gianklug/esp-dect
source: hnrss-org
published: 2026-12-20T02:43:03Z
updated: 2026-12-20T02:43:03Z
first_seen: 2026-12-20T12:00:15.535336348Z
authors:
- coderion
content: extracted
html: 2026-12-20-show-hn-esp-dect-a-dect-base-station-on-a-5-esp32-s3-no.html
remote_preview:
  url: https://opengraph.githubassets.com/89d82d46d4d732113e2a97132650257e05145574cca99d672b9ee38e646b0365/ESP-DECT/esp-dect
  alt: Contribute to ESP-DECT/esp-dect development by creating an account on GitHub.
---

[![A cordless phone whose screen reads ESP-DECT](https://github.com/ESP-DECT/esp-dect/raw/main/docs/logo.svg)](https://github.com/ESP-DECT/esp-dect/blob/main/docs/logo.svg)

**No DECT chip. No extra radio. A real cordless phone, real calls.**

The ESP32-S3's Wi-Fi radio is driven as a software defined radio and retuned to the DECT band. An ordinary GAP handset (a cordless phone) registers to it and makes calls, and a bridge on a PC routes those calls to an echo test, internet radio, Home Assistant Assist or a SIP account.

Note

**Built with LLMs.** Most of the code and documentation here was written by LLM coding agents (Claude Code and OpenAI Codex) under human direction, and then tested on the hardware listed below. Expect rough edges, and read the code before you rely on it, especially before you transmit.

Warning

**This radio is not type-approved for DECT.** It is an experiment, and it transmits in a licensed band. See the [regulatory note](https://github.com/gianklug/esp-dect#regulatory-note) before you run it.

## Status

✅ confirmed on the tested hardware · 🧪 implemented, partly tested or untested · ❌ not yet

| Feature                                                                                                                                            | Status              |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| Registration: PIN (default `0000`), DSAA key allocation and authentication, location registration                                                  | ✅                   |
| Calls from the handset, release from either side                                                                                                   | ✅                   |
| Two-way audio: G.726 32 kbit/s                                                                                                                     | ✅                   |
| Keypad digits during a call (dialling, DTMF to services)                                                                                           | ✅                   |
| Calls to the handset: paging, ringing, caller number on the screen                                                                                 | ✅                   |
| Caller *name*: the A415 ignores the name field, so the bridge puts the name in the number field                                                    | ✅ (workaround)      |
| Text on the handset's display during a call                                                                                                        | ✅                   |
| The handset's "base station" menu opening a menu on its screen                                                                                     | ✅                   |
| Services: echo, test tone, internet radio streams                                                                                                  | ✅                   |
| Home Assistant Assist (speech to text, agent, text to speech), entity menus, service calls                                                         | ✅ optional          |
| Spoken menus (IVR)                                                                                                                                 | 🧪                   |
| HTTP API: ring the handset (e.g. as a doorbell), play, say, display                                                                                | ✅                   |
| SIP: registration, outgoing calls from the handset with audio both ways                                                                            | ✅                   |
| SIP: incoming calls ring and connect, but audio doesn't work yet with every caller                                                                 | 🧪                   |
| Gigaset extensions: standby text, clock, vendor display (see [`docs/gigaset.md`](https://github.com/ESP-DECT/esp-dect/blob/main/docs/gigaset.md)) | 🧪 A415 only         |
| More than one handset at a time                                                                                                                    | ❌                   |
| Call list, phonebook transfer to the handset                                                                                                       | ❌                   |
| US DECT 6.0 band (`band us`)                                                                                                                       | 🧪 never transmitted |

Home Assistant and SIP are optional. Without them, calls without digits go to the echo test.

## Tested hardware

So far it has only been tested with one setup:

- **ESP32-S3:** an M5Stamp S3, with its PCB antenna, on the native USB port.
- **Handset:** a Gigaset A415 (GAP), EU band.
- **PC:** Linux, ESP-IDF v6.1-dev.
- **For debugging:** a HackRF One, receive only.

At the lowest TX gain, the range was 5 to 10 m, depending on walls and other obstacles.

Other ESP32-S3 boards should work, as long as their native USB port (USB-Serial-JTAG) is wired to a connector. Range and crystal accuracy will differ: Wi-Fi antennas are tuned for 2.4 GHz, not 1.9 GHz, and every crystal has its own offset (see [step 2](https://github.com/gianklug/esp-dect#2-set-the-clock-offset)). Other GAP handsets should work for calls; the display features are partly Gigaset-specific. Reports from other boards and handsets are welcome, working or not.

The original ESP32 and the ESP32-C series have different radios and are not supported.

## What you need

- An ESP32-S3 board with native USB and at least 4 MB of flash.
- A GAP (or CAT-iq) DECT handset that you can register to a new base. Most DECT cordless phones are GAP.
- A Linux PC with Python 3, `numpy`, `pyserial`, `make`, a C compiler, and `ffmpeg` (for radio streams and speech).
- [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/) 6.1 or newer.
- Optional: an SDR that receives 1.88 to 1.90 GHz (a HackRF, for example), to see what the base sends. RTL-SDR sticks usually don't reach that high.
- Optional: Home Assistant with Assist, and a SIP account.

## Quick start

### 1\. Build and flash

```shell
git clone https://github.com/gianklug/esp-dect && cd esp-dect
pip install numpy pyserial
make -C host test                          # the stack and bridge tests, on the PC

source $IDF_PATH/export.sh                 # ESP-IDF 6.1+
cd firmware/dect_scan
idf.py set-target esp32s3
idf.py build flash                         # over the S3's native USB; add -p /dev/ttyACM0 if it isn't found
cd ../..
```

Use a new shell (without ESP-IDF's environment) for the bridge: ESP-IDF's Python usually lacks `numpy`.

### 2\. Set the clock offset

A DECT handset only locks to a base whose clock is within a few ppm. The ESP32-S3's crystal is often further off than that, so the firmware corrects it in software, in ppb (parts per billion). The tested board needed `+13000`; yours will be different. There are three ways to find the value:

- **From a DECT base nearby** (best, and receive only): `python3 tools/esp_cmd.py -t60 scan xtal` measures the offset against that base and prints the value (`xtal: 0 -> N ppb`).
- **With an SDR:** run `tools/beacon_watch.sh 30` and read the `cfo` column of the ESP's own beacon packets. At 1.9 GHz, 1 kHz is about 530 ppb. This is only as accurate as the SDR's own clock.
- **By trying:** if the handset never sees the base, try `--ppb` in steps of about 5000, both positive and negative, from -30000 to 30000.

Save the value in `state/bridge.env`, so the bridge always uses it:

```shell
mkdir -p state && echo "DECT_PPB=13000" >> state/bridge.env
```

### 3\. Register the handset

Run the base station with registration open:

```shell
python3 host/dect_bridge.py --open --minutes 10
```

Then register from the handset's menu (on Gigasets: *Register handset*, under the registration settings), with PIN `0000`. Both sides keep the registration (the ESP stores the key in its flash), so later runs don't need `--open`:

```shell
python3 host/dect_bridge.py --minutes 30
```

### 4\. Make a call

Press call and dial `1` (echo: you hear yourself) or `2` (a test tone). The ESP only transmits while the bridge runs, and stops 10 s after the bridge goes away.

## Test setup notes

- **Start with low power and a short range.** The default TX gain (`--gain 8`) is the lowest step. Keep the handset within a few metres at first.
- **A registration that hangs** ("Registering" on the handset, then a fallback), or a handset that never shows the base, usually means a clock or range problem: check [the clock offset](https://github.com/gianklug/esp-dect#2-set-the-clock-offset) and move closer.
- **See what goes out.** With a HackRF, `tools/beacon_watch.sh 60` runs the beacon and decodes what's on air, including the handset's replies. `host/dect_file` (`make -C host dect_file`) decodes any `hackrf_transfer` capture.
- **Logs.** The bridge prints the important events and writes everything, including the SIP messages, to `state/bridge.log`. `-v` also prints every ESP log line.
- **One program on the serial port.** Stop the bridge before you use `tools/esp_cmd.py` or flash.
- **USB.** Resetting the ESP re-enumerates its USB device. If a USB hub or controller misbehaves when that happens, plug the board into a port of its own.

## Configuration

Everything local lives in `state/`, which is not in git: handset keys, settings, your dial plan, the log.

### Dial plan

`host/dialplan.json` holds the defaults; your own numbers go in `state/dialplan.json`, in the same format, on top. The plan is re-read on every call. [`host/dialplan.example.json`](https://github.com/ESP-DECT/esp-dect/blob/main/host/dialplan.example.json) shows the other entry types.

| Dial                            | Default                                                  |
| ------------------------------- | -------------------------------------------------------- |
| nothing, or `0`                 | Home Assistant Assist if configured, else echo           |
| `1`                             | echo                                                     |
| `2`                             | test tone                                                |
| the handset's base station menu | a menu on the screen (`#` next, a digit picks, `*` back) |
| anything else                   | the SIP account if configured, else a busy tone          |

Entry types: `assist`, `echo`, `tone`, `stream` (URL, `.m3u` or `.pls`), `say`, `menu` (spoken), `entities` (a Home Assistant domain as a menu), `service` (a Home Assistant service call), `screen` (a menu on the display) and `sip`. The full list is in [`host/dectbridge/dialplan.py`](https://github.com/ESP-DECT/esp-dect/blob/main/host/dectbridge/dialplan.py).

### Home Assistant (optional)

Put these in `state/hass.env`, or in the environment:

```
HASS_URL=http://homeassistant.local:8123
HASS_TOKEN=<long-lived access token>
HASS_STT=stt.faster_whisper
HASS_TTS=tts.piper
HASS_AGENTS=conversation.home_assistant      # comma list: the next agent is tried when no intent matches
HASS_LANG=en
```

In an Assist call, `#` sends the request at once and `*` skips the answer.

### SIP (optional)

Important

Two-way SIP isn't finished. Outgoing calls work. Incoming calls ring and connect, but audio doesn't flow with every caller yet.

One account, in `state/sip.env`:

```
SIP_SERVER=sip.example.org
SIP_USER=1001
SIP_PASSWORD=...
# optional: SIP_AUTH_USER, SIP_DOMAIN, SIP_PORT, SIP_FAMILY=4|6, SIP_IDLE_NAME, SIP_EXPIRES
```

Calls to the account ring the handset, with the caller's name or number. Numbers that aren't in the dial plan go out through the account:

- If you dial before pressing call, the number goes out at once.
- If you type it during the call, it goes out 3 s after the last key, or at once with `#`.

The user agent is the bridge's own (no SIP library): UDP with digest authentication, and G.711 A-law or mu-law audio. Keys go out as RFC 4733 DTMF. It uses IPv6 when there is a route, else IPv4 behind NAT. On Gigaset handsets, the account's user name (or `SIP_IDLE_NAME`) becomes the standby text.

### HTTP API

`--http 8765` starts it. It listens on 127.0.0.1 unless you pass `--http-bind 0.0.0.0`. If you open it to the network, set `BRIDGE_TOKEN` in `state/bridge.env`; every request then needs `Authorization: Bearer <token>`.

| Request                                    | Does                                                                                                                   |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| `GET /status`                              | state (`idle`, `paging`, `ringing`, `call`), number, service, call time, SIP registration                              |
| `GET /events?since=ID`                     | what happened since event ID: keys, calls, messages from the handset                                                   |
| `POST /ring {"number", "name", "service"}` | ring the handset; `service` (a dial plan number or entry) runs when answered                                           |
| `POST /hangup`                             | end the call                                                                                                           |
| `POST /play {"number"}` or `{"entry"}`     | run a dial plan entry in the current call                                                                              |
| `POST /say {"text"}`                       | speak in the current call (needs Home Assistant's TTS)                                                                 |
| `POST /display {"text"}`                   | text on the handset's screen in the current call (`\f` clears)                                                         |
| `POST /standby {"text"}`                   | the handset's standby text (Gigaset)                                                                                   |
| `POST /info {"hex"}`, `POST /nwk {"hex"}`  | raw IEs or NWK messages to the handset, for experiments                                                                |
| `POST /gigaset/...`                        | Gigaset proprietary commands, see [`docs/gigaset.md`](https://github.com/ESP-DECT/esp-dect/blob/main/docs/gigaset.md) |

A doorbell in Home Assistant, for example:

```yaml
rest_command:
  dect_ring:
    url: http://<pc>:8765/ring
    method: post
    content_type: application/json
    payload: '{"name": "{{ name }}", "service": {"type": "say", "text": "{{ text }}"}}'
```

## How it works

| DECT needs                                      | The ESP32-S3 radio                                                                                                               |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 1880-1900 MHz (EU), 1920-1930 MHz (US DECT 6.0) | tunes 100-6000 MHz in software; below 2210 MHz the PLL runs at 6/5 f behind a 5/6 divider, so DECT puts the VCO at 2256-2316 MHz |
| GFSK, 1.152 Mbit/s, about 1.2 MHz wide          | RX 16 MS/s raw I/Q in 2.88 ms gapless spans; TX from a 40 MS/s DAC                                                               |
| TDD: 10 ms frames, 24 slots of 417 µs           | half-duplex, TX started at an exact CPU cycle; a full slot packet (365 µs) fits one TX buffer                                    |
| base clock within a few ppm                     | crystal correction in ppb                                                                                                        |

The ESP runs the time-critical parts: the MAC (beacon, bearers, scrambling, CRCs), the DLC (LAPC) and the NWK layer (mobility and call control, DSAA). Audio stays G.726 on the radio. Over USB, the ESP streams one audio frame per DECT frame to the PC and gets one back. The PC handles everything else.

The ESP's Wi-Fi radio is busy being the DECT radio, so all network traffic (Home Assistant, SIP, streams) goes through the PC.

```
components/dect_phy   the DECT stack in plain C, testable on the PC: GFSK, sync, A/B-field, CRCs, scrambling
                      (dect_mac, dect_rx, dect_gfsk), LAPC (dect_dlc), MM/CC (dect_nwk), DSAA (dect_auth)
components/esp_sdr    the radio driver (from NoModem, GPL-3.0)
components/sdr_os     OS glue and USB console (from NoModem, AGPL-3.0)
third_party/esp-sdr   upstream esp-sdr headers
firmware/dect_scan    the firmware: console commands, beacon, the base station (fp_mac.c), the host link (hlink.c)
host/                 PC side: stack tests (make test), capture decoder (dect_file), G.726 codec
host/dectbridge/      the bridge: link (host link), ies, bridge (calls), services (audio), screen (display menus),
                      dialplan, hass, sip, gigaset, http_api, cli; tests in host/test_bridge.py
tools/                flash.sh, esp_cmd.py (console commands), esp_dump.py, beacon_watch.sh
state/                local, not in git
```

### Console

`tools/esp_cmd.py` runs commands on the ESP's console (with `-t` seconds to keep reading):

```shell
python3 tools/esp_cmd.py -t100 "ppb 0" "fp 0 90 8 open"    # base station alone for 90 s, test tone on calls
```

Commands: `fp <carrier> <seconds> [txgain] [open] [nokey] [pin=NNNN] [audio=N] [host] [test|testrev]`, `keys`, `beacon`, `scan [n]`, `listen <carrier> [n]`, `raw <carrier>`, `dump`, `xtal`, `band eu|us`, `gain <n|-1>`, `ppb <n>`, `iq auto|normal|swapped`, `rxbench`, `rxbench32`, `authtest`, `reset`.

The host link ([`firmware/dect_scan/main/hlink.h`](https://github.com/ESP-DECT/esp-dect/blob/main/firmware/dect_scan/main/hlink.h)) uses binary frames `A5 5A type len payload`, mixed into the console text: audio, call events and commands.

## Regulatory note

DECT bands are licence-exempt only for type-approved DECT equipment. This board is not type-approved, and a Wi-Fi radio retuned to 1.9 GHz is not characterised for spurious emissions there. Running it may not be legal where you are, and you are responsible for that.

- Keep transmit experiments at the lowest power step, at short range and for short sessions.
- Stay away from other people's DECT phones, hearing aids and medical equipment.

The firmware transmits only while `fp` or `beacon` runs.

## Licence and credits

AGPL-3.0-or-later as a whole. Per part:

- `sdr_os` is AGPL-3.0, from [NoModem](https://github.com/jonathanmuller/NoModem) (`LICENSE.NoModem-AGPL`).
- `esp_sdr` and `third_party/esp-sdr` are GPL-3.0, from NoModem and [ESPARGOS esp-sdr](https://github.com/ESPARGOS/esp-sdr).
- The DECT stack, firmware and host code are GPL-3.0-or-later or AGPL-3.0-or-later, as each file header says.

The DECT stack, DSAA and G.726 are written from the ETSI and ITU specifications. libdect served as a reference for behaviour only, and no code was copied from it.

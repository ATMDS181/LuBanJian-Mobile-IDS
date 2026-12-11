# LuBanJian — Mobile Threat Flow Monitor

![logo](docs/images/logo.png)

**v1.1.0** · See it first, then judge.

The first mobile-side IDS that turns an ordinary Windows laptop into a traffic observation post. Connect a phone to its hotspot and within thirty seconds you see every domain each device touches — and which malware family it ran into.

No app on the phone. No root, no jailbreak, no configuration profile.

![platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D4)
![rules](https://img.shields.io/badge/rules-24%2C308-blue)
![families](https://img.shields.io/badge/families-3%2C800%2B-8b5cf6)
![version](https://img.shields.io/badge/version-4.1.0-2dd4bf)

### [⬇ Download LuBanJian-4.1.0.exe (50 MB, portable)](https://github.com/ATMDS181/LuBanJian-Mobile-IDS/releases/latest)

Promo article: [WeChat article v4.1.0 (HTML)](articles/公众号文章-v4.1.0.html) &nbsp;·&nbsp; Manual: [docs/使用手册.md](docs/使用手册.md)

![Dashboard](docs/images/dashboard.png)

---

## Why "the first"

Mobile security products either run on the phone (root, jailbreak, certificates) or belong to enterprise MDM (deployment, licensing, per-seat cost).

LuBanJian takes a third path: **touch neither the phone nor the network gear — just use a laptop.** The laptop hosts a hotspot, the phone joins it, and every packet is inspected before it is forwarded. Each device keeps its own IP, so anomalous egress is attributable at a glance.

## Rule set

| Metric | Count |
|---|---|
| Signature rules | **24,308** |
| Mobile-specific rules | **1,146** |
| Malware families / threat groups | **3,800+** |
| Threat categories | **16** |
| Top 49 active mobile families (sampled) | **42 covered (86%)** |

## Families covered (excerpt)

**Android banking trojans** — Anubis, ERMAC, SOVA, SharkBot, Cerberus, Octo/ExobotCompact, FluBot, Joker, Harly, Vultur, GoldDigger

**State-grade spyware** — Pegasus (NSO), Predator, Hermit, Bahamut, APT-C-23, Arid Viper

**Infostealers** — Lumma Stealer, RedLine, Vidar, Agent Tesla, Formbook, DeerStealer, RisePro

**RATs & offensive frameworks** — Cobalt Strike, Metasploit, Sliver, Mythic, Havoc, AsyncRAT, Quasar, NanoCore, Remcos, Medusa

**Loaders & droppers** — Gholoader, Agent.BKY, Emotet, QakBot, IcedID, Dridex, Bazar

**Botnets & ransomware** — Mirai, LockBit, BlackCat

**APT groups** — Lazarus, Kimsuky, OceanLotus, Gamaredon, NOBELIUM, TA445, TA569

## Coverage

C2 and beaconing (9,182) · credential and data theft (5,991) · phishing (3,004) · remote access (1,878) · loaders and droppers (1,692) · malicious user-agents (655) · spyware and stalkerware (537) · ransomware (415) · banking overlays (366) · botnets (299) · proxies and tunnels (287) · exploits (250) · JA3 fingerprints (102) · cryptominers (98) · DGA and DNS tunnels (81) · ad fraud (64)

## Quick start

Windows 10 / 11 x64, administrator rights, ~100 MB disk. No internet needed, no Python needed.

1. Download [`LuBanJian-4.1.0.exe`](https://github.com/ATMDS181/LuBanJian-Mobile-IDS/releases/latest) (50 MB, single file) and run it
2. Click **Install environment** — Npcap and Suricata are bundled, fully automatic, 2–4 minutes
3. Turn on **Mobile hotspot** in Windows settings
4. Join the hotspot from the phone
5. Click **Start monitoring** — the dashboard opens in your browser

See [docs/使用手册.md](docs/使用手册.md) for the full manual (Chinese).

## What you get

Per-device traffic and alert distribution · domain and SNI rankings · automatic family attribution · three-level severity (high / medium / low) · full Chinese rendering of English signatures.

## Limits

Visible: DNS queries, TLS SNI / certificates / JA3, plaintext HTTP, IPs and ports, flow volume and timing.

Not visible: HTTPS payloads, DoH/DoT queries, QUIC payloads, anything behind a phone-side VPN, purely local behaviour.

A signature IDS is not an antivirus. A hit means a known indicator appeared in the traffic — not that the device is infected, and a miss is not a clean bill of health.

## License

Code: MIT. Rule set: copyright of the respective upstream data providers; see [NOTICE](NOTICE).

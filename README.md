<div align="center">

<picture><source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg"><img src="assets/hero-dark.svg" width="100%" alt="pratik (p34t1k): security researcher doing red-team tooling and building Linux tools"></picture>

<a href="https://github.com/p34t1k/Mcenter"><picture><source media="(prefers-color-scheme: light)" srcset="assets/mcenter-light.svg"><img src="assets/mcenter-dark.svg" width="100%" alt="Mcenter: Control centre for MSI laptops: fans, power modes, battery, lighting"></picture></a>
<a href="https://github.com/p34t1k/castdeck"><picture><source media="(prefers-color-scheme: light)" srcset="assets/castdeck-light.svg"><img src="assets/castdeck-dark.svg" width="100%" alt="castdeck: Cast a Linux screen with audio to Google Cast TVs and panels"></picture></a>
<a href="https://github.com/p34t1k/vm-host-modules"><picture><source media="(prefers-color-scheme: light)" srcset="assets/vm-host-modules-light.svg"><img src="assets/vm-host-modules-dark.svg" width="100%" alt="vm-host-modules: VMware host modules for Linux 7.x, rebuilt automatically via DKMS"></picture></a>
<a href="https://github.com/p34t1k/ultron"><picture><source media="(prefers-color-scheme: light)" srcset="assets/ultron-light.svg"><img src="assets/ultron-dark.svg" width="100%" alt="ultron: Local-first voice assistant and KDE theme with safety gates"></picture></a>

</div>

<sub>Mcenter began as a fork of <a href="https://github.com/MControlSuite/MControlCenter">MControlCenter</a> by Dmitry Serov and contributors; unofficial, not affiliated with MSI. vm-host-modules builds on <a href="https://github.com/bytium/vm-host-modules">bytium</a> and <a href="https://github.com/mkubecek/vmware-host-modules">mkubecek</a>.</sub>

<details>
<summary><b>🧰 Smaller scripts and reference collections</b></summary>
<br>

Public, written by me, each does one small job:

- [Default_Camera_Changer.sh](https://github.com/p34t1k/Default_Camera_Changer.sh) — swaps the default camera to USB so I don't have to do it manually before every call
- [hid-toolkit](https://github.com/p34t1k/hid-toolkit) — ATtiny85 + Pico HID payloads: dropper, Wi-Fi stealer, keylogger, SAM dump, UAC bypass + original DuckyScript engine (CTF/lab)
- [hid-flasher](https://github.com/p34t1k/hid-flasher) — PyQt6 GUI flash tool for ATtiny85 and Pico; syncs payloads from hid-toolkit, compiles via arduino-cli, auto-detects Pico mounts
- [php-reverse-shell](https://github.com/p34t1k/php-reverse-shell) — PHP reverse shell via fsockopen + exec loop with built-in cd (CTF/lab use)

Reference collections I maintain:

- [Web-Pentesting-Books](https://github.com/p34t1k/Web-Pentesting-Books) — a collection of web pentesting books
- [learn-aws](https://github.com/p34t1k/learn-aws) — AWS concepts with worked examples

<sub>A few other personal repos — `job-search`, `KDE-Connect-Custom-Setup` — are private; not listed here since there's nothing public to see.</sub>

</details>

<details>
<summary><b>📚 How the other 140+ repos are organized</b></summary>
<br>

The rest of this account is years of accumulated security-research material — red-team tooling, CTF/cert prep, reference clones. Most forks contain zero original edits and are kept purely as searchable reference, not active projects. Archiving them progressively — `gh repo archive <repo>` / `gh repo unarchive <repo>` to reverse.

Everything is tagged with GitHub topics on two independent axes, classified from actual repo content rather than just names:

**Nature** — what kind of thing it is:

| Tag | Meaning | Count |
|---|---|---|
| [`personal`](https://github.com/p34t1k?tab=repositories&topic=personal) | Something I actually wrote myself (not a fork) | 11 |
| [`tool`](https://github.com/p34t1k?tab=repositories&topic=tool) | Runnable software — forked or written, does a task | 85 |
| [`reference`](https://github.com/p34t1k?tab=repositories&topic=reference) | Non-executable knowledge: guides, cheatsheets, mindmaps, writeups, exam prep | 53 |
| [`payload`](https://github.com/p34t1k?tab=repositories&topic=payload) | Raw exploit code / shellcode / malware samples / ransomware PoCs — handle with care | 7 |

<details>
<summary><b>Domain breakdown</b> — what it's about, zero or more per repo (click to expand)</summary>
<br>

| Tag | Count | Tag | Count |
|---|---|---|---|
| [`red-team`](https://github.com/p34t1k?tab=repositories&topic=red-team) | 44 | [`web-security`](https://github.com/p34t1k?tab=repositories&topic=web-security) | 25 |
| [`windows`](https://github.com/p34t1k?tab=repositories&topic=windows) | 13 | [`osint`](https://github.com/p34t1k?tab=repositories&topic=osint) | 12 |
| [`cert-prep`](https://github.com/p34t1k?tab=repositories&topic=cert-prep) | 10 | [`hid-hacking`](https://github.com/p34t1k?tab=repositories&topic=hid-hacking) | 9 |
| [`evasion`](https://github.com/p34t1k?tab=repositories&topic=evasion) | 9 | [`mobile-security`](https://github.com/p34t1k?tab=repositories&topic=mobile-security) | 9 |
| [`malware-analysis`](https://github.com/p34t1k?tab=repositories&topic=malware-analysis) | 8 | [`social-engineering`](https://github.com/p34t1k?tab=repositories&topic=social-engineering) | 7 |
| [`wifi-hacking`](https://github.com/p34t1k?tab=repositories&topic=wifi-hacking) | 7 | [`bug-bounty`](https://github.com/p34t1k?tab=repositories&topic=bug-bounty) | 7 |
| [`cloud-security`](https://github.com/p34t1k?tab=repositories&topic=cloud-security) | 7 | [`active-directory`](https://github.com/p34t1k?tab=repositories&topic=active-directory) | 6 |
| [`ctf`](https://github.com/p34t1k?tab=repositories&topic=ctf) | 4 | [`hardware-iot`](https://github.com/p34t1k?tab=repositories&topic=hardware-iot) | 4 |
| [`forensics`](https://github.com/p34t1k?tab=repositories&topic=forensics) | 2 | [`honeypot`](https://github.com/p34t1k?tab=repositories&topic=honeypot) | 2 |

</details>

**Going forward**: every new repo (created or forked) gets tagged with one nature + relevant domain topic(s) at creation time — `gh repo edit <repo> --add-topic <tag>`. Keeps this list from rotting back into chaos.

</details>

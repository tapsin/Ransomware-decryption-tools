# Ransomware Decryption Tools

A curated index of free, legitimate ransomware decryption tools, built for security analysts, IR responders, and helpdesk teams who need to point a victim at the right tool fast. It covers ~180 ransomware families across the major AV/EDR vendors and law-enforcement releases, plus the "living" aggregator sites you should always check for anything not listed here (new decryptors ship every month).

## 📋 Table of Contents

- [⚡ Identification Tools](#identification-tools)
- [.Primary Aggregators](#primary-aggregators)
- [🚔 Notable Law Enforcement Releases](#notable-law-enforcement--universal-key-releases)
- [📋 Full Decryptor Index (A–Z)](./DECRYPTORS.md)
- [🗄️ Legacy / Historical](#legacy--historical)
- [⚠️ Safety Notes](#safety-notes)

## ⚡ Identification Tools

Before searching for a decryptor, confirm exactly what you're dealing with — many families share extensions or ransom-note text, and running the wrong tool wastes time or can make things worse.

| Tool | Purpose | Link |
|------|---------|------|
| **Crypto Sheriff (No More Ransom)** | Upload 2 encrypted files + the ransom note to identify the family and check for a known decryptor | [nomoreransom.org](https://www.nomoreransom.org/crypto-sheriff.php) |
| **ID Ransomware (MalwareHunterTeam)** | Same purpose, huge signature database (1,000+ families), also flags known-decryptable strains | [id-ransomware.malwarehunterteam.com](https://id-ransomware.malwarehunterteam.com/) |

## 🌐 Primary Aggregators

Check these first. These vendor pages are updated continuously and will always be more current than any static list. If a family isn't in the table below, or the tool has been superseded, start here.

| Source | What it Covers | Link |
|--------|----------------|------|
| **No More Ransom** (Europol / NHTCU / McAfee project) | The master index — 190+ families, all vendors, all languages | [nomoreransom.org/en/decryption-tools.html](https://www.nomoreransom.org/en/decryption-tools.html) |
| **Avast / AVG Decryption Tools** | ~30 direct-download tools, actively maintained | [avast.com/ransomware-decryption-tools](https://www.avast.com/ransomware-decryption-tools) |
| **Emsisoft Ransomware Decryption Tools** | ~100 direct-download tools, the largest single-vendor set | [emsisoft.com/en/ransomware-decryption](https://www.emsisoft.com/en/ransomware-decryption/) |
| **Kaspersky "No Ransom"** | Rakhni/Rannoh/Shade/Xorist/Coinvault/Wildfire/Rector universal decryptors | [noransom.kaspersky.com](https://noransom.kaspersky.com/) |
| **Bitdefender Labs — Free Tools** | GandCrab, REvil, DarkSide, MegaCortex, LockerGoga, Avaddon, and more | [bitdefender.com/en-us/blog/labs/tag/free-tools](https://www.bitdefender.com/en-us/blog/labs/tag/free-tools) |
| **Trend Micro Ransomware File Decryptor** | One tool covering ~25 legacy families (TeslaCrypt, CryptXXX, Crysis, Chimera, etc.) | [success.trendmicro.com](https://success.trendmicro.com/en-US/solution/KA-0007561) |
| **Trellix (McAfee) Free Tools** | Ransomware Recover (Mr2) and other enterprise recovery utilities | [trellix.com/en-us/downloads/free-tools.html](https://www.trellix.com/en-us/downloads/free-tools.html) |

## 🚔 Notable Law Enforcement & Universal Key Releases

High-value entries analysts should know about — these came from takedowns, leaks, or flawed-crypto research rather than routine vendor releases.

| Ransomware | What Happened | Link |
|------------|---------------|------|
| **LockBit 3.0 ("Black")** | Feb 2024 — Operation Cronos (NCA/FBI/Europol/Japanese Police) seized LockBit infrastructure and 1,000+ decryption keys | [nomoreransom.org/en/decryption-tools.html#Lockbit30](https://www.nomoreransom.org/en/decryption-tools.html#Lockbit30) |
| **REvil / Sodinokibi** | Universal decryptor built from a leaked master key after the Kaseya incident | [nomoreransom.org/en/decryption-tools.html#REvilSodinokibi](https://www.nomoreransom.org/en/decryption-tools.html#REvilSodinokibi) |
| **Avaddon** | Gang self-released ~3,000 keys when shutting down (2021); Bitdefender built a decryptor | [nomoreransom.org/en/decryption-tools.html#Avaddon](https://www.nomoreransom.org/en/decryption-tools.html#Avaddon) |
| **Babuk** | Builder + source leaked 2021; Avast released a decryptor | [files.avast.com/files/decryptor/avast_decryptor_babuk.exe](https://files.avast.com/files/decryptor/avast_decryptor_babuk.exe) |
| **Hive** | FBI covertly obtained keys before the Jan 2023 takedown | [nomoreransom.org/en/decryption-tools.html#Hive](https://www.nomoreransom.org/en/decryption-tools.html#Hive) |
| **MegaCortex** | Bitdefender released a decryptor in Jan 2023 | [bitdefender.com/en-us/blog/labs](https://www.bitdefender.com/en-us/blog/labs) |
| **DoNex** | Computest Security found a crypto flaw, disclosed responsibly, tool published mid-2024 | [nomoreransom.org/en/decryption-tools.html#DoNex](https://www.nomoreransom.org/en/decryption-tools.html#DoNex) |
| **Black Basta** | Decryptor derived from a 2024 internal chat-log leak | [nomoreransom.org/en/decryption-tools.html#BlackBasta](https://www.nomoreransom.org/en/decryption-tools.html#BlackBasta) |

---

## ⚠️ Safety Notes

- Only download from the vendor domains listed above (or from No More Ransom's own links). Threat actors have spoofed "decryptor" sites and fake tools before — **never trust a decryptor linked from a forum post, Telegram channel, or unsolicited email.**
- Scan every downloaded tool and check its hash against the vendor's published value where available before running it in a production environment.
- Work on copies of encrypted files, **never the originals** — some decryptors are picky about partial/corrupted files and a bad run can make data unrecoverable.
- Take a disk image / backup before attempting decryption, especially on servers.
- If no decryptor exists, do not pay the ransom on the strength of this list — report to your national CERT/law enforcement (Europol, FBI IC3, national CSIRT) and preserve samples/ransom notes in case a key is released later.

---

## 🗄️ Legacy / Historical

These entries were in earlier versions of this list but are now superseded or the original hosts are dead.

| Ransomware Name | Status | Notes |
|-----------------|--------|-------|
| **CryptoLocker** | Defunct | Original gang's keys were distributed via decryptcryptolocker.com (now offline) |
| **Locker** | Removed | Original entry pointed to a personal Google Drive file — untrustworthy long-term host |
| **Operation Global III** | No known decryptor | Original entry was a discussion forum thread, not a tool |
| **CryptoTorLocker2015** | No known public tool | Check No More Ransom / ID Ransomware for current status |

---

[![Star This Repo](https://img.shields.io/badge/Star-This-Repo-blue?style=for-the-badge)](https://github.com/tapsin/Ransomware-decryption-tools/stargazers)
[![Tweet](https://img.shields.io/badge/Tweet-Thank%20You-1DA1F2?style=for-the-badge)](https://twitter.com/intent/tweet?text=I%20just%20used%20a%20great%20security%20resource)
[![Donate](https://img.shields.io/badge/Donate-OpenBot-yellow?style=for-the-badge)](https://opencode.chat)
---

## 💝 Destekle / Support

Eğer bu proje sana yararlı olduysa, lütfen destekle:

- **Bağış**: [nowpayments.io/donation/tapsin](https://nowpayments.io/donation/tapsin)
- **GitHub Sponsor**: [Sponsor olmak için tıkla](https://github.com/sponsors/tapsin)
- **Ko-fi**: [Ko-fi.com/tapsin](https://ko-fi.com/tapsin)
- ⭐ **GitHub'da yıldız ver** — Gratis ve yardımcı!

---

## 🙏 Teşekkürler

Tüm açık kaynaklı kütüphanelere ve topluluğa teşekkürler.

---

## 👨‍💻 Yazar

**Sercan Tapşin** ([@tapsin](https://github.com/tapsin))

---

## 📝 License

MIT License — [LICENSE](LICENSE) dosyasını oku

---

Made with ❤️ by Sercan Tapşin

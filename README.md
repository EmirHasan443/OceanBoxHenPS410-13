![OceanBox Hen Logo](logo_raw.png)

# 🌊 OceanBox Hen — PS4 WebKit Exploit Host

**Customized & Maintained by Amir Hasan (@amirhasan443) | OceanBox Repack**

A lightweight, offline-capable static WebKit & Kernel exploit portal for PlayStation 4 (Firmware 10.01 – 13.00).

- **Live Host Address:** `https://emirhasan443.github.io/OceanBoxHenPS410-13/`

---

## 📌 Overview

**OceanBox Hen** delivers a streamlined, zero-dependency browser host designed to run directly from the PlayStation 4 web browser. Built upon the SLOPKIT WebKit foundation and utilizing the `lapse` and `poops` kernel exploit chains, this host automatically detects your console's firmware version and caches all required files for reliable offline execution.

> **Note on Firmware 10.01:** The 10.01 offset block was generated offline from decrypted system modules and has not yet undergone live hardware testing. Every offset is strictly byte-verified in memory before arming any patch to ensure safe execution.

---

## 🎮 Supported Firmwares

The host automatically identifies your PS4 firmware via the browser's `User-Agent` and selects the appropriate exploit chain:

| Firmware Version | Kernel Chain | Hardware Status |
| :--- | :---: | :---: |
| **10.01** | `lapse` | Untested (Byte-checked) |
| **11.00** | `lapse` | ✅ Verified |
| **11.50** | `lapse` | ✅ Verified |
| **12.00** | `lapse` | ✅ Verified |
| **12.02** | `lapse` | ✅ Verified |
| **12.50** | `poops` | ✅ Verified |
| **12.52** | `poops` | ✅ Verified |
| **13.00** | `poops` | ✅ Verified |

---

## 🚀 Quick Start Guide

1. **Clear Browser Data:** On your PS4, open the Internet Browser, press **OPTIONS > Settings**, and clear both **Cookies** and **Website Data** to prevent cache conflicts.
2. **Navigate to the Host:** Enter `https://emirhasan443.github.io/OceanBoxHenPS410-13/` into the PS4 browser's address bar.
3. **Offline Caching:** Wait until the progress reaches `100%` and displays `CACHED (first run) -- press X or tap to run`.
4. **Launch Exploit:** Press **X** (or tap the screen) to initiate the chain and load **GoldHEN**.
5. **Go Offline:** Once cached, bookmark the page and disconnect your PS4 from the internet for faster, offline launches.

*(Tip: WebKit exploits are probabilistic by nature. If an attempt fails or triggers a memory error, simply reload the page or restart the browser).*

---

## ⚙️ Advanced URL Parameters

You can customize execution behavior by appending query parameters to the host URL:

| Query Parameter | Description |
| :--- | :--- |
| `?bug=lapse` / `?bug=poops` | Manually override automatic firmware detection and force a specific chain. |
| `?verbose=1` | Display detailed step-by-step execution logs instead of compact status messages. |
| `?slots=N` | Adjust the carrier array allocation size (`N`). |
| `?payload=1` | Execute `payload.bin` even if kernel patching steps were bypassed. |

---

## 🧠 Technical Architecture

- **Userland Primitive (`core.js`, `mem.js`, `int64.js`):** Establishes `addrof` and `fakeobj` primitives within JavaScriptCore to achieve arbitrary 64-bit read/write access inside the WebProcess.
- **Kernel Exploitation (`chain_lapse.js`, `chain_poops.js`):** Leverages async I/O system calls (`aio_submit_cmd`, `aio_multi_delete`, `aio_multi_poll`) to trigger a Use-After-Free (UAF), reclaiming memory via IPv6 socket options (`IPV6_RTHDR`, `IPV6_2292PKTOPTIONS`) for full kernel R/W.
- **Post-Exploitation Pipeline:** Sequentially escalates privileges to `root`, escapes the sandbox (`fd_rdir`/`fd_jdir`), validates and applies firmware-specific kernel patches from `patches/`, and maps `payload.bin` (GoldHEN) into memory.

---

## 🛠️ Self-Hosting & Cache Management

If you fork or modify this repository for your own deployment:
- **MIME Type:** Ensure `cache.appcache` is served with the `text/cache-manifest` MIME type (handled automatically by GitHub Pages, or via `.htaccess` on Apache servers).
- **Updating Cache:** Whenever you edit HTML, JS, or image assets, update the `# build` identifier (and file SHA-256 hashes) inside `cache.appcache` so the PS4 browser detects the update and refreshes its offline storage.

---

## 🤝 Credits & Acknowledgments

- **OceanBox UI & Customization:** Amir Hasan (`@amirhasan443` / OceanBox Repack)
- **SLOPKIT WebKit Base:** Jordy (original PS5 WebKit implementation)
- **GoldHEN Payload:** SiSTRo & the GoldHEN Team (bundled unmodified as `payload.bin`)
- **PS4 Port & Kernel Chains:** `rawgame4` team & public PS4/PS5 security researchers behind the `aio` UAF and IPv6 `pktopts` techniques.

---

## 📄 License & Disclaimer

- **License:** Custom UI and port modifications are distributed under the [MIT License](LICENSE). Third-party binaries (`payload.bin`), kernel patch blobs, and underlying primitives retain their respective original licenses.
- **Disclaimer:** Provided strictly for educational research and running legitimate homebrew on hardware you personally own. Kernel-level exploits carry an inherent risk of system crashes or data loss; use at your own discretion. No copyrighted game content or piracy tools are hosted here.

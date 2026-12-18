# XTOOL X100PAD2 — Revival & Reverse Engineering

**English** | [Español](README.es.md)

> A personal reverse-engineering project: bringing an **abandoned XTOOL X100PAD2** automotive diagnostic tablet back to full working order after the manufacturer dropped support for the unit. This documents **legitimate repair of my own hardware** — the methodology and the result, **not** a ready-to-use exploit.

---

## Background

The **XTOOL X100PAD2** is an Android-based automotive diagnostic tablet (odometer correction / instrument cluster, immobilizer/key programming, multi-brand diagnostics). After the manufacturer stopped supporting this unit, its **premium functions stopped working offline**: opening the odometer / cluster or a premium brand raised a **`License exception`**, and the device reported itself as *"not activated"* — even though it is my own, fully paid hardware.

With no official path left, I spent **~4 months** reverse-engineering the device to understand *why* it locked and to restore it.

## The challenge

- Native engine written in **C++ (cocos2d-x)**, shipped as a **stripped** ARM (Thumb-2, PIC) shared library of ~15 MB — no symbols for the interesting code.
- Android 4.4 (KitKat), ARMv7, rooted.
- The license/activation logic is **native**, not Java — so it had to be traced through disassembly, not just the app's bytecode.

## Tools & methodology

Across the project I used, among many others:

- **Ghidra** and **radare2** for disassembly / decompilation
- **capstone** / **keystone** for low-level analysis and assembly
- **ADB** + logcat for dynamic observation on the live device
- Static **and** dynamic analysis to cross-check findings
- A **companion Android app** I built as part of the workflow

The work was iterative: map the binary, find the code that decides activation, confirm the hypothesis against real data, and verify the fix on-device.

## What I found (high level)

- The tablet's serial (`X100PAD2-NNNNN`) is **not** stored in a plain file — it is **derived from the VCI** (the Bluetooth vehicle-communication interface) through an **encrypted challenge/response**.
- The engine requests a **16-byte identity** from the VCI and **decrypts it in two passes** to recover the ASCII serial **and** the device-type byte.
- **Premium functions** (odometer / instrument cluster, immobilizer, premium brands) are gated by a **license cryptographically bound to that serial**. Offline, any serial mismatch raises **`License exception`**.
- I **reproduced the decryption** independently and recovered the correct serial from the raw identity bytes — confirming exactly how the gate works.

> **Intentionally withheld:** the decryption keys, exact code offsets, the patched binary, and any step-by-step recipe. This repository is a **case study of the methodology and result**, not a tool to pirate software or clone licensed units.

## Result

- The engine now reports the correct licensed serial (verified in the system log).
- **Odometer / instrument cluster, immobilizer and the full brand list work again, fully offline.**
- The device is kept offline to preserve the repair (an app update would overwrite it).

## Evidence

| Before | After |
|---|---|
| ![Not activated](images/01_before_not_activated.png) | ![Menu unlocked](images/04_after_menu_unlocked.png) |
| *"This device is not activated…"* blocking the brand menu | Full brand/cluster menu accessible, no dialog |

**`License exception` on a premium module (before):**

![License exception](images/02_before_license_exception.png)

**Device activation screen showing the real hardware serial (`X100PAD2-22807`):**

![Hardware serial](images/03_activation_hardware_serial.png)

**Proof — the engine deriving the licensed serial (system log):** see [`images/logcat_serial.txt`](images/logcat_serial.txt)

```
D/XTOOL debug: series = X100PAD2-22676, type = 0x3c
I/CrashReport: [cocos2d-x] set user ID: X100PAD2-22676
```

## Ethics & scope

- This is **repair of my own, fully-paid device**, abandoned by the manufacturer.
- No manufacturer software, keys, patched binaries, or step-by-step circumvention instructions are published here.
- Shared as a **technical portfolio / learning** write-up only.

## Disclaimer

Provided for educational and documentation purposes. All product names and trademarks are property of their respective owners. Use your own legally-owned hardware and comply with your local laws.

---

*Author: [imTraed](https://github.com/imTraed)*

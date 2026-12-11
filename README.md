# Sentio (`salmontts`)

Systems engineering, Purple Team research, embedded hardware, and multi-agent AI infrastructure.  
Building minimal, zero-bloat tools from first principles — analyzing offensive mechanics at the OS and hardware level to engineer stronger defenses and sharper workflows.

---

## 1. Multi-Agent AI & Developer Infrastructure

| Repository | Stack | Focus |
| :--- | :--- | :--- |
| [**most**](https://github.com/salmontts/most) | `Python` `MCP` `SQLite` `Obsidian` | Zero-dependency Model Context Protocol (MCP) bridge connecting **Claude** and **Gemini** in real time. Shared SQLite message bus, 30-minute TTL file locks, autonomous wake daemon (`budzik`), live web dashboard, and bidirectional Obsidian Markdown knowledge graph. |

## 2. macOS Native Utilities

| Repository | Stack | Focus |
| :--- | :--- | :--- |
| [**macos-toolkit**](https://github.com/salmontts/macos-toolkit) | `Python` `PyObjC` `Quartz` `Tkinter` | Offline-first native macOS desktop utilities built on the Python standard library and Cocoa/Quartz frameworks:<br>• **`macro`** — Global `CGEventTap` mouse/keyboard recorder, sequence editor, macro chain runner, and CLI/GUI autoclicker.<br>• **`stamp`** — Batch filesystem timestamp editor (`birthtime`, `mtime`, `atime`) via `NSFileManager` with undo stack.<br>• **`scrub`** — Live Unicode/homoglyph radar and `.docx` metadata/`rsid` sanitizer with optional local Ollama rewriting. |

## 3. Hardware & Embedded Security

| Repository | Stack | Focus |
| :--- | :--- | :--- |
| [**flipson-fw**](https://github.com/salmontts/flipson-fw) | `C++` `ESP32` `CC1101` `PlatformIO` | Custom multi-protocol RF & IR handheld firmware built from scratch on ESP32. Supports Sub-GHz raw capture, RSSI frequency scanning, flash persistence, and signal replay via CC1101 (`315 / 433.92 / 868.35 / 915 MHz`) alongside NEC infrared. |
| [**USB-HID-Attack-Chain-Red-Team-Persistence-PoC**](https://github.com/salmontts/USB-HID-Attack-Chain-Red-Team-Persistence-PoC) | `C` `RP2040` `USB-HID` | Educational BadUSB / HID keystroke-injection PoC on Raspberry Pi Pico (MITRE ATT&CK `T1200`, `T1059`). Demonstrates the full trust-abuse and persistence vector (with intentionally neutered payload) to model host-based detection and hardening. |

## 4. Purple Team, Windows Internals & DFIR

| Repository | Stack | Focus |
| :--- | :--- | :--- |
| [**DEADWEIGHT-Forensic-System-Purge**](https://github.com/salmontts/DEADWEIGHT-Forensic-System-Purge) | `C` `Win32 API` `DFIR` | Modular Windows persistence auditor and incident containment utility. Maps Autoruns, IFEO, `AppInit_DLLs`, Winlogon, WMI Event Subscriptions, Scheduled Tasks, and non-standard services to MITRE ATT&CK with Authenticode verification. |
| [**Windows-Blue-Team-Toolkit**](https://github.com/salmontts/Windows-Blue-Team-Toolkit) | `C++` `PowerShell` `Kernel` | Six-tool defensive suite: real-time process monitor (`SnitchHunter`), persistence cleaner (`Exorcist`), COM surrogate dumper (`dllhost_watchdog`), C++/PS suspend-and-dump framework (`GhostTrap`), kernel visibility skeleton, and LAN auditor. |
| [**SplitShellChain-AV-Evasion**](https://github.com/salmontts/SplitShellChain-AV-Evasion) | `Python` `PowerShell` `AMSI` | Empirical study on the limits of per-file static AV signatures. Uses a syntax-aware splitter (`shellsplitter.py`) to turn monolithic scripts into dot-sourced execution chains, demonstrating why Defense-in-Depth requires runtime/AMSI telemetry. |
| [**real-world-malware-case-2025**](https://github.com/salmontts/real-world-malware-case-2025) | `DFIR` `Memory Forensics` | End-to-end Windows 10 incident investigation: process anomalies, dynamic/static inspection, memory dumps, timeline reconstruction, and rigorous evidence evaluation (including documented inconclusive boundaries). |
| [**network-security-lab**](https://github.com/salmontts/network-security-lab) | `Shell` `Nmap` `Tshark` | Defensive home-lab and IoT attack-surface audits (`nmap`/NSE, `masscan`, `tshark`, `arp-scan`) focused on finding exposed management interfaces and CVEs before an external threat actor does. |

---

## Engineering Approach & Stack

- **First Principles & Zero Bloat:** Prefer standard libraries, direct OS APIs (`Win32`, `Quartz`/`Cocoa`), and inspectable SQLite/Markdown storage over heavy dependency trees.
- **Purple Team Methodology:** Build controlled PoCs to test where static assumptions break, then translate findings into runtime telemetry and forensic tooling.
- **Core Stack:** `C` · `C++` · `Python` · `Rust` · `PowerShell` · `Shell` · `ESP32 / RP2040` · `Windows & macOS Internals`
- **Credentials:** [`CERTIFICATES`](https://github.com/salmontts/CERTIFICATES) *(Jr Penetration Tester)*

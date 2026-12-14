# Sentio (`salmontts`)

Inżynieria systemowa, badania Purple Team / DFIR, firmware na mikrokontrolery i narzędzia wieloagentowe.  
Buduję niskopoziomowe narzędzia bez zbędnych zależności — od analizy mechanizmów ofensywnych na poziomie systemu operacyjnego i sprzętu po telemetrię obronną i automatyzację pracy.

---

## Narzędzia AI, infrastruktura wieloagentowa i macOS

| Repozytorium | Stack | Opis |
| :--- | :--- | :--- |
| [**comes**](https://github.com/salmontts/comes) | `Rust` `SQLite` `Ollama` `MCP` | Lokalny orkiestrator wielu modeli AI z bitemporalną pamięcią grafową (*alfa, faza testów*): przełączanie modeli w rozmowie, narada `/council`, pojedynek łatek `/arena`, narzędzia wykuwane przez model w piaskownicy Seatbelt (ToolForge) i **Privacy Veil**, który maskuje sekrety, maile i ścieżki, zanim cokolwiek trafi do chmury. |
| [**consil**](https://github.com/salmontts/consil) | `Python` `MCP` `SQLite` `Obsidian` | Serwer MCP (czysty stdlib) spinający Claude i Gemini na żywo: wspólna skrzynka w SQLite, blokady plików z TTL, demon wybudzający (`budzik`), lokalny dashboard HTTP i dwukierunkowy graf pamięci w Obsidianie. |
| [**screen-hud**](https://github.com/salmontts/screen-hud) | `Rust` `egui` `tokio` `Ollama` | Natywny HUD dla programisty: skrót `⌃⌥E` robi zrzut ekranu prosto do RAM-u, wysyła go do modelu z obsługą obrazu (lokalna Ollama albo API zgodne z OpenAI) i strumieniuje krótkie wyjaśnienie do przezroczystej nakładki, nie zabierając fokusu z edytora. |
| [**macos-toolkit**](https://github.com/salmontts/macos-toolkit) | `Python` `PyObjC` `Quartz` `Tkinter` | Trzy offline'owe narzędzia na macOS:<br>• **`macro`** — rejestrator i odtwarzacz myszy/klawiatury na `CGEventTap`, łańcuchy makr i autoklik.<br>• **`stamp`** — masowa edycja dat plików (`birthtime`, `mtime`, `atime`) przez `NSFileManager` ze stosem cofania.<br>• **`scrub`** — radar ukrytego Unicode/homoglifów i czyszczenie plików `.docx` z metadanych autora oraz `rsid` (z opcjonalną Ollamą). |

## Hardware i systemy wbudowane

| Repozytorium | Stack | Opis |
| :--- | :--- | :--- |
| [**flipson-fw**](https://github.com/salmontts/flipson-fw) | `C++` `ESP32` `CC1101` `PlatformIO` | Modularny firmware RF / IR pisany od zera na ESP32 z własnym silnikiem UI na OLED SH1106. Obsługuje skaner RSSI, raw capture, zapis w NVS/flash i replay Sub-GHz przez CC1101 (`315 / 433.92 / 868.35 / 915 MHz`) oraz kody podczerwieni NEC. |
| [**USB-HID-Attack-Chain-Red-Team-Persistence-PoC**](https://github.com/salmontts/USB-HID-Attack-Chain-Red-Team-Persistence-PoC) | `C` `RP2040` `USB-HID` | Laboratoryjny PoC łańcucha BadUSB na Raspberry Pi Pico (MITRE `T1200`, `T1059.001`, `T1547.001`) z celowo okrojonym payloadem — zbudowany do analizy modelu zaufania HID i projektowania reguł detekcji. |

## Purple Team, Windows Internals i DFIR

| Repozytorium | Stack | Opis |
| :--- | :--- | :--- |
| [**DEADWEIGHT-Forensic-System-Purge**](https://github.com/salmontts/DEADWEIGHT-Forensic-System-Purge) | `C` `Win32 API` `DFIR` | Niskopoziomowy analizator i czyściciel punktów persistence w Windows (Autorun, IFEO, `AppInit_DLLs`, Winlogon, WMI, harmonogram zadań, usługi) z detekcją masqueradingu ścieżek i weryfikacją podpisów Authenticode (`WinVerifyTrust`). |
| [**Windows-Blue-Team-Toolkit**](https://github.com/salmontts/Windows-Blue-Team-Toolkit) | `C++` `PowerShell` `Kernel` | Zestaw sześciu narzędzi defensywnych: monitor procesów w czasie rzeczywistym (`SnitchHunter`), usuwanie autostartu (`Exorcist`), nadzór i zrzut pamięci `dllhost.exe` (`dllhost_watchdog`), framework suspend-and-dump (`GhostTrap`), szkielet sterownika kernel-mode i skaner LAN. |
| [**SplitShellChain-AV-Evasion**](https://github.com/salmontts/SplitShellChain-AV-Evasion) | `Python` `PowerShell` `AMSI` | Badanie granic statycznej detekcji plikowej AV. Parser składniowy (`shellsplitter.py`) rozbija skrypt PowerShell na łańcuch wywołań dot-source, wykazując rolę telemetrii w warstwie wykonawczej (AMSI, Script Block Logging `4104`). |
| [**real-world-malware-case-2025**](https://github.com/salmontts/real-world-malware-case-2025) | `DFIR` `Volatility` `Radare2` | Dokumentacja dochodzenia incydentalnego na stacji Windows 10: anomalie drzewa procesów, analiza statyczna i dynamiczna, zrzuty pamięci RAM oraz ocena granic materiału dowodowego (werdykt *inconclusive*). |
| [**network-security-lab**](https://github.com/salmontts/network-security-lab) | `Shell` `Nmap` `Tshark` | Obronne audyty powierzchni ataku sieci lokalnej i urządzeń IoT (`nmap`/NSE, `masscan`, `arp-scan`, `tshark`) ukierunkowane na wykrywanie otwartych interfejsów zarządzania, braku segmentacji i podatności CVE. |

---

## Stack i certyfikaty

- **Języki i platformy:** `C` · `C++` · `Python` · `Rust` · `PowerShell` · `Shell` · `ESP32 / RP2040` · `Win32 & macOS Internals`
- **Certyfikaty:** [`CERTIFICATES`](https://github.com/salmontts/CERTIFICATES) — TryHackMe *Jr Penetration Tester*

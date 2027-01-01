# Awesome Embedded Security with stars

[![Validate Markdown](https://github.com/hexsecs/awesome-embedded-security/workflows/Validate%20Markdown/badge.svg)](https://github.com/hexsecs/awesome-embedded-security/actions/workflows/markdown-lint.yml)

A curated list of embedded security tools, resources, and training for firmware analysis, reverse engineering, hardware hacking, and IoT security.

Topics covered include firmware extraction and fuzzing, secure boot and root of trust, side-channel analysis, fault injection, JTAG/SWD debugging, RTOS and TEE security, Bluetooth/BLE, Zigbee, and other wireless protocol security, and software-defined radio (SDR).

Validated in CI (markdown lint, awesome-lint, duplicate and ordering checks). A browsable knowledge base grown from this list lives at [hexsecs.github.io/awesome-kb](https://hexsecs.github.io/awesome-kb/embedded-security/).

**Legend:** 💰 commercial or closed-source · 🗄️ archived by its maintainers

## Contents

* [Software Tools](#software-tools)
  * [Binary Parsing and Analysis Tools](#binary-parsing-and-analysis-tools)
  * [Disassemblers/Decompilers](#disassemblersdecompilers)
  * [Debugging Tools](#debugging-tools)
  * [USB Emulation and Fuzzing](#usb-emulation-and-fuzzing)
  * [Secure Boot and Firmware Trust](#secure-boot-and-firmware-trust)
  * [Firmware Supply Chain and SBOM](#firmware-supply-chain-and-sbom)
  * [Fuzzing Tools](#fuzzing-tools)
  * [Language Specific Decompilers](#language-specific-decompilers)
  * [Security Auditing Frameworks](#security-auditing-frameworks)
  * [Firmware Taint Analysis](#firmware-taint-analysis)
  * [RTOS Security](#rtos-security)
  * [TEE/Trusted Execution Environments](#teetrusted-execution-environments)
  * [Root of Trust and TPM](#root-of-trust-and-tpm)
  * [OTA Update Security](#ota-update-security)
  * [IoT Protocol Security](#iot-protocol-security)
  * [Bluetooth and BLE Security](#bluetooth-and-ble-security)
  * [Zigbee / Z-Wave Security](#zigbee--z-wave-security)
  * [Baseband Security](#baseband-security)
  * [Firmware Malware Analysis](#firmware-malware-analysis)
  * [Emulation Tools](#emulation-tools)
  * [MCU Firmware Fuzzing](#mcu-firmware-fuzzing)
* [Hardware Tools](#hardware-tools)
  * [Hardware Reverse Engineering Multitools](#hardware-reverse-engineering-multitools)
  * [Hardware Debug Interfaces](#hardware-debug-interfaces)
  * [USB Protocol Analysis](#usb-protocol-analysis)
  * [Chip-Off and Memory Forensics](#chip-off-and-memory-forensics)
  * [Side-Channel Analysis](#side-channel-analysis)
  * [Fault Injection](#fault-injection)
  * [Logic Analyzers](#logic-analyzers)
  * [NFC and RFID](#nfc-and-rfid)
  * [RF Tools (Non-SDR)](#rf-tools-non-sdr)
  * [Software Defined Radios](#software-defined-radios)
  * [Software Defined Radio Software](#software-defined-radio-software)
  * [Wi-Fi Tools](#wi-fi-tools)
* [Further Learning and Training](#further-learning-and-training)
  * [Conference Talks](#conference-talks)
  * [Security Assessment and Design Guidance](#security-assessment-and-design-guidance)
  * [Standards and Regulation](#standards-and-regulation)
* [Other Awesome Lists](#other-awesome-lists)
* [Contribute](#contribute)

## Software Tools

### Binary Parsing and Analysis Tools

* [Binwalk](https://github.com/ReFirmLabs/binwalk) ⭐ 14,861 | 🐛 113 | 🌐 Rust | 📅 2026-08-11 - Fast, easy to use tool for analyzing, reverse engineering, and extracting firmware images.
* [UEFITool](https://github.com/LongSoft/UEFITool) ⭐ 5,902 | 🐛 1 | 🌐 C++ | 📅 2026-12-31 - Viewer and editor for UEFI firmware images, able to parse the volume structure and extract or replace individual modules.
* [LIEF](https://github.com/lief-project/LIEF) ⭐ 5,724 | 🐛 19 | 🌐 C++ | 📅 2026-12-29 - Library to Instrument Executable Formats: parse, modify, and abstract ELF, PE, Mach-O, DEX, and OAT binaries found in firmware images.
* [FLARE-FLOSS](https://github.com/mandiant/flare-floss) ⭐ 4,287 | 🐛 141 | 🌐 Python | 📅 2027-01-01 - FLARE Obfuscated String Solver that automatically extracts obfuscated, encoded, and stack strings from binaries for rapid firmware triage.
* [unblob](https://github.com/onekey-sec/unblob) ⭐ 2,687 | 🐛 50 | 🌐 Python | 📅 2027-01-01 - Fast, accurate firmware extraction engine from ONEKEY supporting 100+ archive, compression, and filesystem formats with fewer false positives than Binwalk. Presented at DEF CON 30.
* [checksec](https://github.com/slimm609/checksec) ⭐ 2,421 | 🐛 6 | 🌐 Go | 📅 2026-12-30 - Go tool reporting binary hardening flags (NX, PIE, RELRO, stack canary, FORTIFY\_SOURCE) on ELF executables extracted from firmware, with JSON and XML output and kernel config auditing; rewritten from the original shell script.
* [OFRAK](https://github.com/redballoonsecurity/ofrak) ⭐ 2,091 | 🐛 165 | 🌐 Python | 📅 2026-12-18 - Binary analysis and modification platform that combines the ability to unpack, analyze, modify, and repack binaries.
* [vmlinux-to-elf](https://github.com/marin-m/vmlinux-to-elf) ⭐ 1,876 | 🐛 15 | 🌐 Python | 📅 2026-12-14 - Recovers a fully analyzable ELF from a raw kernel image by extracting the kernel symbol table (kallsyms).
* [cwe\_checker](https://github.com/fkie-cad/cwe_checker) ⭐ 1,368 | 🐛 33 | 🌐 Rust | 📅 2026-09-28 - Binary analysis tool that checks ELF binaries for violations of Common Weakness Enumerations (CWEs) using abstract interpretation, with cross-architecture support.
* [VulHunt](https://github.com/vulhunt-re/vulhunt) ⭐ 900 | 🐛 2 | 🌐 C++ | 📅 2026-11-09 - Lua-rule-based vulnerability detection framework from Binarly's research team that operates across disassembly, IR, and decompiled code simultaneously, with dedicated UEFI module scanning support.
* [ubi\_reader](https://github.com/onekey-sec/ubi_reader) ⭐ 650 | 🐛 11 | 🌐 Python | 📅 2026-09-13 - Extracts UBI and UBIFS images, the raw-NAND filesystem format that generic carvers handle poorly.
* [sasquatch](https://github.com/devttys0/sasquatch) ⭐ 567 | 🐛 37 | 🌐 Shell | 📅 2023-05-23 - Patched unsquashfs that handles the vendor-modified SquashFS variants common in consumer router firmware; used internally by Binwalk and unblob.
* [moria](https://github.com/nmatt0/moria) ⭐ 508 | 🐛 10 | 🌐 C++ | 📅 2026-12-23 - Identifies files and structures embedded in firmware and IoT images, including filesystems, kernels, bootloaders, archives, and keys, and unpacks most of what it finds, reporting each finding with a byte offset and confidence score.
* [epk2extract](https://github.com/openlgtv/epk2extract) ⭐ 471 | 🐛 22 | 🌐 C | 📅 2026-12-17 - Firmware extraction tool for LG, Hisense, Sharp, Philips/TPV, Thomson, and similar smart TVs and embedded devices.
* [rbasefind](https://github.com/sgayou/rbasefind) ⭐ 377 | 🐛 1 | 🌐 Rust | 📅 2020-09-27 - Brute-force scanner that recovers the load base address of a flat 32-bit firmware image by intersecting string offsets with pointer-like words; a frozen but still-standard first step before disassembling raw dumps.
* [Patcherex2](https://github.com/purseclab/Patcherex2) ⭐ 60 | 🐛 1 | 🌐 Python | 📅 2026-08-25 - Static binary patching framework for x86, ARM, MIPS, and PowerPC, supporting instruction insertion and function replacement in extracted firmware.
* [CERT UEFI Parser](https://github.com/cmu-sei/cert-uefi-parser) ⭐ 45 | 🐛 5 | 🌐 Python | 📅 2026-08-27 - Python tool for inspecting UEFI firmware ROM images and installers, recovering module, phase, protocol, and dependency structure for vulnerability research.
* [FirmwareDroid](https://github.com/FirmwareDroid/FirmwareDroid) ⭐ 41 | 🐛 20 | 🌐 Python | 📅 2026-12-15 - Research framework automating extraction and security scanning of pre-installed apps from Android firmware images, with a Docker backend, API and database for large-scale studies.
* [argXtract](https://github.com/projectbtle/argXtract) ⚠️ Archived 🗄️ - Statically extracts arguments to SVC calls and HAL functions from stripped ARM Cortex-M BLE firmware without symbol tables, enabling security audits of Nordic and similar binaries. ACSAC 2021.
* [SCOUT](https://github.com/R00T-Kim/SCOUT) ⭐ 16 | 🐛 1 | 🌐 Python | 📅 2026-06-08 - Deterministic firmware analysis pipeline emitting SARIF 2.1, CycloneDX 1.6 + VEX SBOM, and hash-anchored evidence chains; auto-detects Ghidra and runs P-code SSA dataflow taint with 4-tier confidence caps. Pure stdlib (no pip dependencies).
* [Behemoth](https://github.com/TheMalwareGuardian/Behemoth) ⭐ 4 | 🐛 0 | 🌐 Java | 📅 2026-12-05 - Ghidra-based UEFI vulnerability research framework that generates EDK2 type archives from source, reconstructs stripped DXE driver semantics, and hunts dangerous patterns across the boot chain; the tool behind the Hardwear.io Netherlands 2026 talk listed below.
* [Rollover](https://github.com/jainprateek0603/Rollover) ⭐ 3 | 🐛 1 | 🌐 Rust | 📅 2026-12-20 - Static scanner that finds 2036/2038 32-bit time rollover failures in firmware images, root filesystems, and ELF binaries without source code.
* [Firmware Archaeology Toolset](https://github.com/NozomiNetworks/firmware-archaeology-toolset) ⭐ 0 | 🐛 2 | 🌐 Python | 📅 2026-12-21 - Stateful CLI for finding, retrieving, and analyzing firmware artifacts across vendor sites, web archives, code forges, and registries; presented at DEF CON 2026 IoT Village.
* [Kaitai Struct](https://kaitai.io/) - Declarative language used to describe various binary data structures, laid out in files or in memory: i.e. binary file formats, network stream packet formats, etc.
* [The BEACON Project](https://finitestate.io/beacon) 💰 - Finite State initiative (Binary Exposure Analysis & Coordinated Outreach Network) that downloads publicly released firmware, matches components to known vulnerabilities, uses AI agents to confirm reachable flaws, and privately reports validated findings with remediation guidance to manufacturers; first aggregate research report planned for Q1 2027.

### Disassemblers/Decompilers

* [REA](https://github.com/morluto/rea) ⭐ 519,211 | 🐛 1,122 | 🌐 TypeScript | 📅 2026-12-30 - Local CLI and MCP frontend for agent-assisted native executable analysis through separately installed Ghidra, Hopper, or IDA, with evidence provenance and explicit limitations.
* [Angr](https://github.com/angr/angr) ⭐ 9,583 | 🐛 880 | 🌐 Python | 📅 2027-01-01 - Platform-agnostic binary analysis framework. Brought to you by the Computer Security Lab at UC Santa Barbara, SEFCOM at Arizona State University, their associated CTF team, Shellphish, the open source community, and @rhelmot.
* [Capstone](https://github.com/capstone-engine/capstone) ⭐ 9,317 | 🐛 379 | 🌐 C | 📅 2026-12-29 - Lightweight multi-platform, multi-architecture disassembly framework. Their target is to make Capstone the ultimate disassembly engine for binary analysis and reversing in the security community.
* [RetDec](https://github.com/avast/retdec) ⭐ 8,693 | 🐛 460 | 🌐 C++ | 📅 2026-05-26 - Retargetable machine-code decompiler from Avast supporting ARM, MIPS, x86, and other architectures common in embedded firmware.
* [Triton](https://github.com/JonathanSalwan/Triton) ⭐ 4,419 | 🐛 51 | 🌐 C++ | 📅 2026-12-29 - Dynamic binary analysis library providing symbolic execution, taint tracking, and an SMT solver interface for x86, ARM, AArch64, and RISC-V.
* [Miasm](https://github.com/cea-sec/miasm) ⭐ 4,043 | 🐛 189 | 🌐 Python | 📅 2026-11-03 - Reverse engineering framework with its own intermediate language, a JIT emulator, and symbolic execution, covering MSP430 and MIPS alongside the usual architectures.
* [BinDiff](https://github.com/google/bindiff) ⭐ 3,280 | 🐛 56 | 🌐 Java | 📅 2026-12-16 - Google's binary diffing engine for comparing two versions of a binary, matching functions across them to locate patched vulnerabilities and port symbols.
* [Keystone](https://github.com/keystone-engine/keystone) ⭐ 2,681 | 🐛 246 | 🌐 C++ | 📅 2026-11-08 - A lightweight multi-architecture assembler framework that complements Capstone.
* [Reko](https://github.com/uxmal/reko) ⭐ 2,649 | 🐛 164 | 🌐 C# | 📅 2026-12-19 - Open-source decompiler with unusually broad architecture coverage, useful for embedded cores that mainstream tools support poorly.
* [BARF](https://github.com/programa-stic/barf-project) ⭐ 1,453 | 🐛 17 | 🌐 Python | 📅 2019-11-24 - A binary analysis and reverse engineering framework with support for ROP gadget search and CFG recovery.
* [Angr Management](https://github.com/angr/angr-management) ⭐ 1,220 | 🐛 244 | 🌐 Python | 📅 2027-01-01 - Multi-architecture binary analysis toolkit, with the capability to perform dynamic symbolic execution (like Mayhem, KLEE, etc.) and various static analyses on binaries. If you'd like to learn how to use it, you're in the right place!
* [Vivisect](https://github.com/vivisect/vivisect) ⭐ 1,007 | 🐛 132 | 🌐 Python | 📅 2026-12-17 - A combined disassembler/static analysis/symbolic execution/debugger framework.
* [HAL](https://github.com/emsec/hal) ⭐ 858 | 🐛 23 | 🌐 C++ | 📅 2026-12-23 - Netlist reverse engineering and manipulation framework that parses FPGA and ASIC netlists into a graph representation for traversal and analysis, with a C++ core and Python bindings.
* [Ghidriff](https://github.com/clearbluejar/ghidriff) ⭐ 838 | 🐛 43 | 🌐 Python | 📅 2026-12-29 - Headless Ghidra patch diffing that runs from the command line and emits Markdown or JSON, making binary diffs practical to automate in CI.
* [dewolf](https://github.com/fkie-cad/dewolf) ⭐ 241 | 🐛 60 | 🌐 Python | 📅 2027-01-01 - Decompiler from Fraunhofer FKIE focused on readable output, built as a Binary Ninja plugin over its medium-level IL.
* [hereticus](https://github.com/wc0x2b/hereticus) ⭐ 18 | 🐛 3 | 🌐 Rust | 📅 2027-01-01 - Binary and firmware diffing toolkit in Rust that finds the functions changed between two builds without IDA or Ghidra, with assembly, IL and high-IL diff views and an optional Ghidra extension.
* [Binary Ninja](https://binary.ninja/) 💰 - Interactive disassembler, decompiler, and binary analysis platform for reverse engineers, malware analysts, vulnerability researchers, and software developers that runs on Windows, macOS, and Linux.
* [Cutter](https://cutter.re/) - Free and Open Source RE Platform powered by Rizini.
* [Ghidra](https://ghidra-sre.org/) - A software reverse engineering (SRE) suite of tools developed by NSA's Research Directorate in support of the Cybersecurity mission.
* [IDA Pro](https://hex-rays.com/ida-pro/) 💰 - Disassembler capable of creating maps of their execution to show the binary instructions that are actually executed by the processor in a symbolic representation (assembly language). Advanced techniques have been implemented into IDA Pro so that it can generate assembly language source code from machine-executable code and make this complex code more human-readable.
* [radare2](https://www.radare.org/n/) - A free/libre toolchain for easing several low level tasks like forensics, software reverse engineering, exploiting, debugging. It is composed by a bunch of libraries (which are extended with plugins) and programs that can be automated with almost any programming language.
* [Rizin](https://rizin.re/) - A free and open-source Reverse Engineering framework, providing a complete binary analysis experience with features like Disassembler, Hexadecimal editor, Emulation, Binary inspection, Debugger, and more.

### Debugging Tools

* [Open OCD](https://github.com/openocd-org/openocd/) ⭐ 2,432 | 🐛 3 | 🌐 C | 📅 2026-12-31 - Provides on-chip programming and debugging support with a layered architecture of JTAG interface and TAP support.
* [Akheron Proxy](https://github.com/rapid7/akheron-proxy) ⭐ 24 | 🐛 0 | 🌐 Python | 📅 2026-07-14 - Python tool that proxies UART traffic between chips on a board, capturing and replaying inter-chip communications with checksum recalculation.
* [assembly-repl](https://github.com/pirate/assembly-repl) ⭐ 7 | 🐛 0 | 🌐 C | 📅 2026-05-13 - Native assembly, LLVM IR, C, C++, and Objective-C REPLs for macOS and Linux.
* [Black Magic Probe](https://codeberg.org/blackmagic-debug/blackmagic) - An open-source JTAG/SWD debugger with embedded GDB server and automatic target detection.
* [Frida](https://frida.re/) - Dynamic instrumentation toolkit for injecting JavaScript or native code into running processes on embedded Linux, Android, iOS, and bare-metal targets.
* [GDB](https://www.sourceware.org/gdb/) - The GNU Project debugger, allows you to see what is going on \`inside' another program while it executes -- or what another program was doing at the moment it crashed.
* [GEF](https://hugsy.github.io/gef/) - Kick-ass set of commands for X86, ARM, MIPS, PowerPC and SPARC to make GDB cool again for exploit dev. It is aimed to be used mostly by exploit developers and reverse-engineers, to provide additional features to GDB using the Python API to assist during the process of dynamic analysis and exploit development.
* [probe-rs](https://probe.rs/) - Modern Rust-based embedded debug toolkit supporting SWD/JTAG with built-in flashing, RTT logging, and GDB server for ARM and RISC-V targets.
* [pyOCD](https://pyocd.io) - An open-source Python library for programming and debugging Arm Cortex-M microcontrollers with cross-platform debug probe support.

### USB Emulation and Fuzzing

* [Facedancer](https://github.com/greatscottgadgets/facedancer) ⭐ 1,051 | 🐛 23 | 🌐 Python | 📅 2026-11-05 - Python framework for emulating, creating, and tampering with USB devices using compatible hardware such as Cynthion or GreatFET.
* [Raw Gadget](https://github.com/xairy/raw-gadget) ⭐ 539 | 🐛 26 | 🌐 C | 📅 2026-01-26 - Linux kernel module exposing a low-level interface to the USB Gadget subsystem for emulating arbitrary USB devices in software; it is what syzkaller uses to fuzz the kernel's USB host stack.
* [umap2](https://github.com/nccgroup/umap2) ⭐ 283 | 🐛 14 | 🌐 Python | 📅 2021-09-30 - Host-side USB security assessment tool from NCC Group that emulates devices to enumerate which classes a host supports, then fuzzes the matching drivers with the Kitty engine.
* [Hydradancer](https://github.com/HydraDancer/hydradancer_fw) ⭐ 24 | 🐛 2 | 🌐 C | 📅 2025-12-10 - Facedancer backend firmware from Quarkslab for the HydraUSB3 board, reaching USB 2.0 High-Speed emulation rates well above the original Facedancer hardware.

### Secure Boot and Firmware Trust

* [MCUboot](https://github.com/mcu-tools/mcuboot) ⭐ 2,254 | 🐛 124 | 🌐 C | 📅 2026-12-23 - Secure bootloader for 32-bit microcontrollers supporting signed images, rollback protection, and measured boot flows.
* [Auditor](https://github.com/GrapheneOS/Auditor) ⭐ 752 | 🐛 46 | 🌐 Java | 📅 2026-12-31 - Hardware-based attestation app for Android that verifies a device's verified boot state and OS integrity from a second device.
* [wolfBoot](https://github.com/wolfSSL/wolfBoot) ⭐ 556 | 🐛 4 | 🌐 C | 📅 2026-12-31 - Portable secure bootloader for 32-bit MCUs using wolfCrypt for image signature verification (Ed25519, ECC, RSA, post-quantum LMS/XMSS), with delta updates, encrypted images, and explicit voltage-glitch countermeasures.
* [rpi-sb-provisioner](https://github.com/raspberrypi/rpi-sb-provisioner) ⭐ 218 | 🐛 50 | 🌐 C++ | 📅 2026-12-11 - Automated provisioning station that programs secure boot and storage encryption on Raspberry Pi devices over USB.
* [Wasefire](https://github.com/google/wasefire) ⭐ 199 | 🐛 58 | 🌐 Rust | 📅 2027-01-01 - Google's secure firmware framework for microcontrollers, running sandboxed WebAssembly applets over a Rust platform layer; the base under OpenSK. Experimental research project.
* [Punchboot](https://github.com/jonasblixt/punchboot) ⭐ 96 | 🐛 1 | 🌐 C | 📅 2026-12-09 - Secure bootloader for NXP i.MX systems that verifies signed images in the boot chain, with A/B updates and automatic rollback.
* [meta-raspberrypi-secure](https://github.com/embetrix/meta-raspberrypi-secure) ⭐ 76 | 🐛 0 | 🌐 BitBake | 📅 2026-12-17 - Yocto layer providing a security-hardened baseline for Raspberry Pi images, with a signed boot chain, verified and encrypted storage, runtime integrity checks, and A/B updates.
* [meta-imx-secure](https://github.com/embetrix/meta-imx-secure) ⭐ 59 | 🐛 2 | 🌐 BitBake | 📅 2027-01-01 - Yocto layer providing a security-hardened baseline for NXP i.MX images, with a signed boot chain, verified and encrypted storage, runtime integrity checks, and OTA updates.
* [AVB (Android Verified Boot)](https://android.googlesource.com/platform/external/avb/+/master/README.md) - Reference implementation and design guidance for chained trust and verified partitions in embedded Android systems.
* [Trusted Firmware-A](https://trustedfirmware-a.readthedocs.io/en/latest/) - Reference secure-world firmware for Arm A-profile processors, providing the EL3 secure monitor and a Trusted Board Boot chain of trust following Arm's TBBR-CLIENT specification.
* [U-Boot Verified Boot](https://docs.u-boot.org/en/latest/usage/fit/verified-boot.html) - FIT-signature based verified boot support for embedded Linux boot chains.

### Firmware Supply Chain and SBOM

* [Grype](https://github.com/anchore/grype) ⭐ 13,575 | 🐛 555 | 🌐 Go | 📅 2027-01-01 - Vulnerability scanner that consumes SBOMs to identify known CVEs in firmware dependencies.
* [Syft](https://github.com/anchore/syft) ⭐ 10,162 | 🐛 887 | 🌐 Go | 📅 2027-01-01 - SBOM generator for filesystems and artifacts, useful for firmware package/component inventories.
* [Sigstore Cosign](https://github.com/sigstore/cosign) ⭐ 6,587 | 🐛 173 | 🌐 Go | 📅 2026-12-29 - Tooling for keyless signing and verification of firmware/container artifacts in CI/CD pipelines.
* [CVE Binary Tool](https://github.com/ossf/cve-bin-tool) ⭐ 1,851 | 🐛 234 | 🌐 Python | 📅 2027-01-01 - OpenSSF tool that scans binaries directly for 350+ known-vulnerable open source components (OpenSSL, libpng, BusyBox, and more), without requiring a pre-built SBOM; can also generate one from the scan.
* [mithril](https://github.com/nmatt0/mithril) ⭐ 432 | 🐛 4 | 🌐 C++ | 📅 2026-11-12 - Offline static scanner for firmware contents that recovers embedded secrets, SBOMs, CVEs, licenses, and weak or leaked keys from single files or unpacked root filesystems.
* [pqscan](https://github.com/opsilux/pqscan) ⭐ 14 | 🐛 0 | 🌐 Python | 📅 2026-12-24 - Scans compiled firmware and binaries for cryptographic algorithms without source code, reading machine code across MIPS, ARM, AArch64, PowerPC, and RISC-V to catch constants that byte searches miss; flags quantum-vulnerable algorithms and emits a CycloneDX CBOM. Pure Python with no dependencies, runs offline.
* [in-toto](https://in-toto.io/) - Framework for supply chain integrity that records signed provenance steps and enforces layout verification.

### Fuzzing Tools

* [AFL++](https://github.com/AFLplusplus/AFLplusplus) ⭐ 6,988 | 🐛 30 | 🌐 C | 📅 2026-12-30 - A coverage-guided fuzzer with enhanced mutations, QEMU and Unicorn emulation modes, and custom power schedules.
* [honggfuzz](https://github.com/google/honggfuzz) ⭐ 3,424 | 🐛 33 | 🌐 C | 📅 2026-09-25 - A feedback-driven evolutionary fuzzer supporting hardware-based coverage (Intel BTS/PT) and persistent mode for extreme speed.
* [boofuzz](https://github.com/jtpereyda/boofuzz) ⭐ 2,386 | 🐛 103 | 🌐 Python | 📅 2026-12-28 - Actively maintained network protocol fuzzer and the spiritual successor to Sulley, with session management, target monitoring, and protocol graph support.
* [kAFL](https://github.com/IntelLabs/kAFL) ⭐ 828 | 🐛 52 | 🌐 Makefile | 📅 2026-12-15 - Hardware-assisted feedback fuzzer from Intel Labs for x86 firmware, kernels, and drivers running as QEMU/KVM guests, using Intel Processor Trace coverage and Nyx snapshotting.
* [Fuzzowski](https://github.com/nccgroup/fuzzowski) ⭐ 795 | 🐛 13 | 🌐 Python | 📅 2024-01-29 - A network protocol fuzzer based on the Sulley/BooFuzz framework with support for TCP/UDP/SSL protocols.
* [TSFFS](https://github.com/intel/tsffs) ⭐ 338 | 🐛 85 | 🌐 Rust | 📅 2026-12-29 - Snapshotting, coverage-guided fuzzer from Intel built on the SIMICS full-system simulator, targeting UEFI, BIOS, bootloaders, kernel modules, and device firmware with deterministic replay and crash triage.
* [Revizor](https://github.com/microsoft/side-channel-fuzzer) ⭐ 200 | 🐛 7 | 🌐 Python | 📅 2026-12-23 - Model-based relational fuzzer from Microsoft that runs random programs on real x86 CPUs and checks hardware execution traces against speculation contracts to surface Spectre-class side-channel leaks.
* [GDBFuzz](https://github.com/boschresearch/gdbfuzz) ⚠️ Archived 🗄️ - Uses GDB hardware breakpoints as a coverage source for uninstrumented embedded targets — works on any GDB-debuggable MCU with no firmware modification required. Bosch Research / ISSTA 2023.
* [libFuzzer](https://llvm.org/docs/LibFuzzer.html) - In-process, coverage-guided, evolutionary fuzzing engine integrated with LLVM.
* [Peach](https://gitlab.com/peachtech/peach-fuzzer-community) 💰 - A smart fuzzer supporting both generation-based and mutation-based fuzzing via Peach Pit definitions. Community edition is source-available; full product is commercial.

### Language Specific Decompilers

* Java
  * [JADX](https://github.com/skylot/jadx) ⭐ 52,568 | 🐛 598 | 🌐 Java | 📅 2027-01-01 - Dex to Java decompiler.
  * [JD-GUI](https://github.com/java-decompiler/jd-gui) ⭐ 15,242 | 🐛 249 | 🌐 Java | 📅 2024-07-08 - Java decompiler.
* .NET
  * [ILSpy](https://github.com/icsharpcode/ILSpy) ⭐ 27,456 | 🐛 218 | 🌐 C# | 📅 2026-12-31 - .NET Decompiler with support for PDB generation, ReadyToRun, Metadata (\&more) - cross-platform!
  * [dnSpy](https://github.com/dnSpyEx/dnSpy) ⭐ 11,755 | 🐛 142 | 🌐 C# | 📅 2027-01-01 - .NET debugger and assembly editor.
  * [de4dot](https://github.com/de4dot/de4dot) ⚠️ Archived 🗄️ - Deobfuscator and unpacker for .NET binaries. Archived in 2020; the widely referenced de4dot-cex fork is archived as well.

### Security Auditing Frameworks

* [Metasploit](https://github.com/rapid7/metasploit-framework) ⭐ 39,962 | 🐛 738 | 🌐 Ruby | 📅 2026-12-30 - Open source penetration testing framework (BSD licensed) maintained by Rapid7, with modules for exploiting vulnerabilities, scanning, and post-exploitation across embedded Linux and IoT targets.
* [Bjorn](https://github.com/infinition/Bjorn) ⭐ 6,441 | 🐛 65 | 🌐 Python | 📅 2026-07-20 - Network scanning and offensive security tool for the Raspberry Pi with a 2.13-inch e-Paper HAT that discovers hosts, open ports, and exposed services, then runs brute-force and custom attack scripts against them.
* [kernel-hardening-checker](https://github.com/a13xp0p0v/kernel-hardening-checker) ⭐ 2,171 | 🐛 19 | 🌐 Python | 📅 2026-09-19 - Audits Linux kernel Kconfig options and boot parameters against KSPP, CLIP OS, and STIG hardening recommendations; supports ARM, ARM64, x86, and RISC-V. Works in Yocto/OpenEmbedded pipelines.
* [Darkmoon](https://github.com/ASCIT31/Dark-Moon) ⭐ 1,671 | 🐛 12 | 🌐 Python | 📅 2026-12-29 - Open source (GPL-3.0) autonomous AI penetration testing platform covering web, API, Active Directory and Kubernetes surfaces; an LLM orchestrates specialist agents and offensive tools over MCP and proves each finding with a real exploit.
* [Pulsar](https://github.com/exein-io/pulsar) ⭐ 1,073 | 🐛 58 | 🌐 Rust | 📅 2026-12-17 - Runtime security monitoring for Linux IoT and edge devices using eBPF probes and a modular rules engine to flag suspicious process, file, and network activity.
* [IoTGoat](https://github.com/OWASP/IoTGoat) ⭐ 986 | 🐛 1 | 🌐 C | 📅 2026-12-13 - OWASP intentionally insecure firmware for Raspberry Pi and x86 platforms, providing hands-on practice for the OWASP IoT Top 10 vulnerabilities.
* [FwAnalyzer (Firmware Analyzer)](https://github.com/cruise-automation/fwanalyzer) ⭐ 518 | 🐛 3 | 🌐 Go | 📅 2023-10-08 - Tool to analyze (ext2/3/4), FAT/VFat, SquashFS, UBIFS filesystem images, cpio archives, and directory content using a set of configurable rules.
* [Treasure Map](https://github.com/JoeyZzZzZz/treasure-map) ⭐ 114 | 🐛 0 | 🌐 Python | 📅 2026-12-29 - Static analysis that maps dangerous call sites across an unpacked firmware image and serves the findings over MCP for AI agents, with function-level patch diffing between versions.
* [IFDA](https://github.com/cn0xroot/IFDA) ⭐ 98 | 🐛 0 | 🌐 HTML | 📅 2026-12-24 - Deep analysis platform for IoT firmware with automated reverse engineering and vulnerability discovery, a web UI, and firmware version compare/diffing.
* [OOBscan](https://github.com/runZeroInc/oobscan) ⭐ 94 | 🐛 0 | 🌐 Go | 📅 2026-12-06 - Scanner for out-of-band management devices (BMCs, IP-KVMs, PDUs) that audits IPMI exposure and reproduces the findings of the Black Hat USA 2026 "Lights Out" BMC research.
* [onepct](https://github.com/evanslify/onepct) ⭐ 23 | 🐛 0 | 🌐 Python | 📅 2026-08-06 - Tooling for LLM-assisted vulnerability discovery in IoT and embedded firmware, open-sourced from a Black Hat USA talk: capability graphs that synthesize findings into attack chains, reseeding of findings across context compactions, and schema-validated subagent contracts.
* [IoTPwnBench](https://github.com/Mobile-IoT-Security-Lab/IoTPwnBench) ⭐ 16 | 🐛 0 | 🌐 BitBake | 📅 2026-11-16 - Reproducible benchmark of deliberately vulnerable Yocto firmware images spanning 11 IoT device profiles and 28 CWE classes, each paired with a fixed twin for evaluating security tooling.
* [FirmLens](https://github.com/Srikanth-Rudrarapu/firm-lens) ⭐ 11 | 🐛 0 | 🌐 Python | 📅 2026-10-02 - Research-grade analysis framework for bare-metal ESP32 firmware combining static inspection of partition tables and bootloader metadata with hardware-in-the-loop testing.
* [hwntools](https://github.com/reflex-hs/hwntools) ⭐ 5 | 🐛 36 | 🌐 Rust | 📅 2026-12-26 - Python library in the style of pwntools for scripting UART consoles, U-Boot interruption, SPI flash dumps, JTAG and firmware triage, with a built-in simulator for trying it without hardware.
* [EXPLIoT](https://pypi.org/project/expliot/) - Framework for security testing and exploiting IoT products and IoT infrastructure. It provides a set of plugins (test cases) which are used to perform the assessment and can be extended easily with new ones.
* [Firmware Analysis and Comparison Tool (FACT)](https://fkie-cad.github.io/FACT_core/) - Automated Firmware Security analysis (Router, IoT, UEFI, Webcams, Drones, …). It is easy to use (web UI), extend (plug-in system) and integrate (REST API).

### Firmware Taint Analysis

* [KARONTE](https://github.com/ucsb-seclab/karonte) ⭐ 433 | 🐛 14 | 🌐 Python | 📅 2021-09-18 - Static analysis tool that tracks untrusted input flows across binary boundaries (shared files, sockets, env vars) in embedded Linux firmware using angr-based inter-binary taint propagation. IEEE S\&P 2020.
* [SaTC](https://github.com/NSSL-SJTU/SaTC) ⭐ 353 | 🐛 27 | 🌐 Python | 📅 2024-12-12 - Anchors taint analysis to string literals shared between web front-end and back-end binaries to pinpoint user-controlled input entry points; found 33 unknown bugs in commercial firmware. USENIX Security 2021.
* [Operation Mango](https://github.com/sefcom/operation-mango-public) ⭐ 108 | 🐛 8 | 🌐 Python | 📅 2026-09-02 - Taint-style static analysis that finds vulnerabilities in binary firmware services by reasoning backward from dangerous sinks, using a technique it calls assumed execution. USENIX Security 2024.
* [EmTaint](https://github.com/kuc001/EmTaint) ⭐ 47 | 🐛 3 | 🌐 Python | 📅 2026-10-27 - Structured symbolic expression-based taint analysis with on-demand alias resolution for embedded Linux firmware; found 151 0-day vulnerabilities across 35 real-world images. ISSTA 2023.

### RTOS Security

* [RT-Thread Security](https://github.com/RT-Thread/rt-thread/security) ⭐ 12,426 | 🐛 507 | 🌐 C | 📅 2026-12-31 - Security resources and vulnerability reporting for RT-Thread IoT OS.
* [wolfSentry](https://github.com/wolfSSL/wolfsentry) ⭐ 64 | 🐛 5 | 🌐 C | 📅 2026-11-06 - Embedded firewall and intrusion detection and prevention engine for RTOS and bare-metal targets, integrating with lwIP and configurable via JSON policies.
* [FreeRTOS Security](https://www.freertos.org/Security/01-Security-overview) - Security features and documentation for FreeRTOS including MQTT over TLS, PKCS#11, and PSA Certified implementation.
* [seL4](https://sel4.systems/) - Formally verified microkernel with machine-checked proofs of functional correctness, integrity, and confidentiality, providing the strongest security guarantees of any production OS kernel.
* [Tock OS](https://www.tockos.org/) - Rust-based embedded OS for microcontrollers designed for security through hardware-enforced memory isolation and a capability-based driver model, targeting Cortex-M and RISC-V platforms.
* [Zephyr Project Security](https://docs.zephyrproject.org/latest/security/index.html) - Security documentation for the Zephyr RTOS including TF-M integration, verified boot, and security testing.

### TEE/Trusted Execution Environments

* [Intel SGX SDK](https://github.com/intel/confidential-computing.sgx) ⭐ 1,462 | 🐛 129 | 🌐 C++ | 📅 2026-12-15 - Open-source Linux SDK and Platform Software for Intel Software Guard Extensions, providing the build/install toolchain for developing and deploying hardware-based memory enclave applications.
* [Bao](https://github.com/bao-project/bao-hypervisor) ⭐ 620 | 🐛 62 | 🌐 C | 📅 2026-12-30 - Lightweight static partitioning hypervisor for mixed-criticality embedded systems, statically assigning memory, I/O, and CPUs to guests for strong isolation with a minimal trusted computing base; supports Arm, RISC-V, RH850, and TriCore.
* [sgx-step](https://github.com/jovanbulck/sgx-step) ⭐ 480 | 🐛 26 | 🌐 C | 📅 2026-12-28 - Framework for precise single-stepping of SGX enclaves to enable controlled-channel and side-channel attacks.
* [Teaclave TrustZone SDK](https://github.com/apache/teaclave-trustzone-sdk) ⭐ 287 | 🐛 8 | 🌐 Rust | 📅 2026-12-29 - Rust SDK for developing ARM TrustZone trustlets on OP-TEE, with memory-safe APIs for secure-world services.
* [ACE-RISCV](https://github.com/IBM/ACE-RISCV) ⭐ 228 | 🐛 14 | 🌐 Rust | 📅 2027-01-01 - VM-based trusted execution environment for embedded RISC-V systems with a formally verified security monitor.
* [Samsung TrustZone Research Toolkit](https://github.com/quarkslab/samsung-trustzone-research) ⭐ 164 | 🐛 0 | 🌐 Python | 📅 2019-12-16 - Quarkslab's RE toolkit for Samsung Kinibi TrustZone: Ghidra loader for MCLF trustlet binaries, Unicorn-based trustlet emulator for exploit development, and Python bindings for communicating with Trusted Applications.
* [GoTEE](https://github.com/usbarmory/GoTEE) ⭐ 162 | 🐛 0 | 🌐 Go | 📅 2026-12-20 - TamaGo-based trusted execution environment from the USB armory team running Go, Rust, and C trusted applets in ARM TrustZone Secure World or RISC-V SEE while supervising a Normal World Linux kernel.
* [mTower](https://github.com/Samsung/mTower) ⭐ 79 | 🐛 13 | 🌐 C | 📅 2026-12-14 - Trusted execution environment for Cortex-M and RISC-V microcontrollers with GlobalPlatform APIs, designed for size-constrained IoT devices.
* [optee-pqc](https://github.com/embetrix/optee-pqc) ⭐ 62 | 🐛 0 | 🌐 C | 📅 2026-12-17 - Post-quantum cryptography in an OP-TEE Trusted Application using leancrypto, exposing ML-KEM (512/768/1024) and ML-DSA (44/65/87) key generation, encapsulation, signing, and verification with private keys kept in the secure world, plus a Linux client and C API.
* [Vyond](https://github.com/Samsung/Vyond) ⭐ 14 | 🐛 0 | 🌐 C | 📅 2026-11-30 - Samsung secure OS for RISC-V with a Rust security monitor providing enclave isolation, plus a WorldGuard physical-memory isolation implementation on the Chipyard SoC generator.
* [AMD SEV](https://developer.amd.com/sev/) - Secure Encrypted Virtualization for encrypting VM memory with AMD-V hardware assistance.
* [OP-TEE](https://optee.readthedocs.io/) - Open Source Trusted Execution Environment providing isolation for secure world execution on ARM TrustZone processors.
* [Trusted Firmware-M](https://trustedfirmware-m.readthedocs.io/en/latest/) - Open-source secure firmware for Arm Cortex-M TrustZone systems, providing isolation, secure services, and PSA security APIs.
* [Trusty TEE](https://source.android.com/docs/security/features/trusty) - Trusted Execution Environment used in Android for secure services and keystore.

### Root of Trust and TPM

* [OpenSK](https://github.com/google/OpenSK) ⭐ 3,522 | 🐛 19 | 🌐 Rust | 📅 2026-12-27 - Open-source FIDO2 security key firmware in Rust for embedded targets, implementing the U2F and FIDO2 authenticator standards.
* [tpm2-tss](https://github.com/tpm2-software/tpm2-tss) ⭐ 930 | 🐛 177 | 🌐 C | 📅 2026-12-19 - Reference implementation of the TCG TPM2 Software Stack (TSS2), providing the APIs for key management and attestation.
* [tpm2-tools](https://github.com/tpm2-software/tpm2-tools) ⭐ 892 | 🐛 360 | 🌐 C | 📅 2026-12-01 - Command-line tools for TPM 2.0 devices built on the tpm2-tss stack, covering provisioning, key management, PCR quoting, and attestation workflows.
* [swtpm](https://github.com/stefanberger/swtpm) ⭐ 857 | 🐛 23 | 🌐 C | 📅 2026-12-22 - Libtpms-based software TPM emulator giving each QEMU/libvirt guest its own virtual TPM (1.2 or 2.0), with socket, character device, and CUSE front-ends plus EK and platform certificate tooling.
* [Pico HSM](https://github.com/polhenarejos/pico-hsm) ⭐ 615 | 🐛 15 | 🌐 C | 📅 2026-11-25 - Open-source firmware turning a Raspberry Pi Pico or ESP32-S3 into a PKCS#11 hardware security module with on-device key generation, encrypted key storage, and PIN authorization.
* [Trussed](https://github.com/trussed-dev/trussed) ⭐ 526 | 🐛 21 | 🌐 Rust | 📅 2026-12-17 - Rust framework for building modern cryptographic firmware, an initiative of SoloKeys in collaboration with Nitrokey; actively developed, with APIs still unstable.
* [Caliptra](https://github.com/chipsalliance/Caliptra) ⭐ 516 | 🐛 186 | 📅 2026-12-18 - Apache-2.0 silicon root of trust block for datacenter CPUs, GPUs, and DPUs providing DICE identity, measured boot, and attestation; maintained under CHIPS Alliance, with ML-DSA post-quantum signing added in 2.x.
* [Tillitis TKey](https://github.com/tillitis/tillitis-key1) ⭐ 455 | 🐛 33 | 🌐 C | 📅 2026-12-22 - Open-source, open-hardware FPGA USB security token whose DICE-like measured boot binds cryptographic assets to the exact application loaded, letting it serve as a general-purpose root of trust.
* [tpm2-pkcs11](https://github.com/tpm2-software/tpm2-pkcs11) ⭐ 374 | 🐛 124 | 🌐 C | 📅 2026-12-27 - PKCS#11 interface that exposes a TPM 2.0 device as a cryptographic token, usable by SSH, EAP-TLS, and other PKCS#11 consumers.
* [wolfTPM](https://github.com/wolfSSL/wolfTPM) ⭐ 362 | 🐛 7 | 🌐 C | 📅 2026-12-31 - Portable TPM 2.0 library designed for embedded use, supporting SPI and I2C TPMs plus a firmware TPM option.
* [TPMGenie](https://github.com/nccgroup/TPMGenie) ⭐ 230 | 🐛 4 | 🌐 C++ | 📅 2021-01-04 - I2C bus interposer for discrete TPMs that intercepts and modifies TPM traffic for vulnerability research.
* [TROPIC01](https://github.com/tropicsquare/tropic01) ⭐ 122 | 🐛 2 | 📅 2026-11-26 - Auditable secure element from Tropic Square built on a RISC-V core and SPECT cryptographic coprocessor, with hardware RTL, application firmware, and security architecture open for review.
* [tpm2-algtest](https://github.com/crocs-muni/tpm2-algtest) ⭐ 8 | 🐛 2 | 🌐 C | 📅 2024-12-19 - Tests real TPM 2.0 chips for RNG output quality, key generation timing, algorithm support, and implementation fingerprints across 80+ firmware revisions from 6 vendors. From CRoCS (discoverers of ROCA). CHES 2024.
* [AMD fTPM Security Guidance](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-4011.html) - AMD guidance and security bulletin coverage related to firmware TPM behavior on supported platforms.
* [IBM Software TPM](https://sourceforge.net/projects/ibmswtpm2/) - Software TPM 2.0 emulator for testing and development.
* [Keylime](https://keylime.dev/) - Open source TPM-based remote attestation for cloud and edge.
* [OpenTitan](https://opentitan.org/) - Open-source silicon root of trust project with security-certified hardware designs and commercial-grade IP blocks.
* [TPM 2.0 Reference Implementation](https://trustedcomputinggroup.org/resource-library/) - TPM 2.0 specification and reference software from the TCG.

### OTA Update Security

* [fwupd](https://github.com/fwupd/fwupd) ⭐ 4,281 | 🐛 146 | 🌐 C | 📅 2027-01-01 - System daemon that applies signed firmware updates to peripherals and embedded Linux devices, pulling vendor metadata and payloads from the LVFS and staging updates that must run at boot.
* [Mender](https://mender.io/) - Over-the-air software updater for Linux IoT devices with atomic updates and rollback.
* [RAUC](https://rauc.io/) - Safe and secure firmware update framework for embedded Linux with bundle signing and A/B partitioning.
* [SUIT](https://datatracker.ietf.org/wg/suit/about/) - Software Update for the Internet of Things (SUIT) working group developing manifest-based firmware update architecture.
* [SWUpdate](https://sbabic.github.io/swupdate/) - Linux firmware update agent with image verification and incremental updates.
* [The Update Framework (TUF)](https://theupdateframework.io/) - Framework and specification for securing software-update systems against repository and signing-key compromise.
* [Uptane](https://uptane.org/) - Secure software-update framework and standard for automotive systems, designed to resist compromised infrastructure and vehicle-network attacks.

### IoT Protocol Security

* [wolfSSL](https://github.com/wolfSSL/wolfssl) ⭐ 3,040 | 🐛 306 | 🌐 C | 📅 2027-01-01 - Small, fast, portable TLS implementation for embedded and RTOS targets, with support for TLS 1.3 and DTLS 1.3.
* [KillerBee](https://github.com/riverloopsec/killerbee) ⭐ 851 | 🐛 34 | 🌐 C | 📅 2023-09-12 - IEEE 802.15.4/ZigBee security research framework for capturing, injecting, and analyzing ZigBee network traffic using compatible radio hardware.
* [wolfSSH](https://github.com/wolfSSL/wolfssh) ⭐ 521 | 🐛 5 | 🌐 C | 📅 2026-12-31 - Small, fast, portable SSH library with SCP and SFTP support, built for embedded and RTOS targets.
* [Cotopaxi](https://github.com/Samsung/cotopaxi) ⭐ 364 | 🐛 1 | 🌐 Python | 📅 2024-05-31 - Multi-protocol IoT security testing toolkit from Samsung R\&D covering MQTT, CoAP, AMQP, DTLS, KNX, QUIC, RTSP, SSDP, HTTP/2, gRPC, and more; supports fingerprinting, fuzzing, and known-vulnerability identification across 14 protocols.
* [TinyPKI](https://github.com/kakahuote1/TinyPKI) ⭐ 240 | 🐛 0 | 🌐 Makefile | 📅 2026-11-23 - Lightweight C11 PKI core for constrained IoT and edge networks, with ECQV implicit certificates, sparse Merkle revocation proofs, and Merkle Mountain Range issuance transparency.
* [U-Fuzz](https://github.com/asset-group/U-Fuzz) ⭐ 109 | 🐛 0 | 🌐 C | 📅 2025-07-04 - Universal stateful fuzzer that infers a protocol's state machine from a handful of benign packet captures, then generates crashing test cases; demonstrated against CoAP, Zigbee, and 5G NR.
* [iotaudit](https://github.com/emirmrkaljevic/iotaudit) ⭐ 20 | 🐛 0 | 🌐 Python | 📅 2027-01-01 - Audits smart-home devices on a local network, grading plaintext traffic, open ports, and outbound connections in an HTML report.
* [PQMesh](https://github.com/nazeeh111/PQMesh) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-18 - Experimental mutually authenticated post-quantum DTLS 1.3 endpoints and reproducible sleepy-link experiments for Thread, in JavaScript and Python.
* [wolfFDO](https://github.com/wolfSSL/wolfFDO) ⭐ 0 | 🐛 0 | 🌐 C | 📅 2026-12-29 - Device-side FIDO Device Onboard (FDO) 2.0 and 1.1 agent in C for microcontrollers, with no dynamic allocation, software or TPM 2.0 key backends, and firmware download into a wolfBoot update partition.
* [CoAP Security](https://datatracker.ietf.org/doc/html/rfc7252) - Constrained Application Protocol (CoAP) security with DTLS.
* [libcoap](https://libcoap.net/) - C implementation of CoAP with DTLS support for secure IoT communication.
* [TLS for MQTT](https://mqtt.org/faq/) - Overview of TLS implementation for MQTT brokers and clients.
* [Wireshark MQTT](https://www.wireshark.org/docs/dfref/m/mqtt.html) - Protocol analyzer support for MQTT traffic inspection and security analysis.
* [wolfMQTT](https://www.wolfssl.com/products/wolfmqtt/) - MQTT client library with TLS support optimized for embedded systems.

### Bluetooth and BLE Security

* [GATTacker](https://github.com/securing/gattacker) ⭐ 859 | 🐛 18 | 🌐 JavaScript | 📅 2022-01-31 - BLE MITM tool for intercepting and relaying GATT profiles to test BLE device authentication and data integrity.
* [BtleJuice](https://github.com/DigitalSecurity/btlejuice) ⚠️ Archived 🗄️ - Bluetooth Low Energy MITM proxy framework for real-time interception and manipulation of BLE communications. Archived since 2018; see BtleJack or the WHAD Framework for maintained alternatives.
* [InternalBlue](https://github.com/seemoo-lab/internalblue) ⭐ 797 | 🐛 21 | 🌐 Python | 📅 2024-08-21 - Bluetooth experimentation framework enabling binary patching, LMP injection, and live monitoring of Broadcom/Cypress firmware on commodity devices (iPhone, Samsung Galaxy, Raspberry Pi) without custom hardware.
* [BlueToolkit](https://github.com/sgxgsx/BlueToolkit) ⭐ 770 | 🐛 5 | 🌐 Jupyter Notebook | 📅 2026-08-23 - Modular black-box vulnerability testing framework for Bluetooth Classic and BLE with Recon/Exploit/Report modules covering 40+ public exploits (MITM, RCE, DoS); used to uncover 128 vulnerabilities across 22 vehicles from major automakers. USENIX WOOT 2025.
* [BrakTooth](https://github.com/Matheus-Garbelini/braktooth_esp32_bluetooth_classic_attacks) ⭐ 602 | 🐛 32 | 📅 2024-08-31 - Directed exploit suite for Bluetooth Classic LMP layer vulnerabilities, targeting protocol layers inaccessible from standard host stacks; affected 1,400+ products from Intel, Qualcomm, and Broadcom. USENIX Security 2022.
* [BLEeding](https://github.com/sammwyy/BLEeding) ⭐ 469 | 🐛 4 | 🌐 Python | 📅 2025-10-16 - Bluetooth/BLE jamming, signal inhibition, DoS and DeAuth attack.
* [ICE9 Bluetooth Sniffer](https://github.com/mikeryan/ice9-bluetooth-sniffer) ⭐ 456 | 🐛 32 | 🌐 C | 📅 2026-07-29 - Wireshark-compatible all-channel BLE sniffer for bladeRF, with wideband Bluetooth sniffing for HackRF and USRP.
* [BLE-Security-Attack-Defence](https://github.com/Charmve/BLE-Security-Attack-Defence) ⭐ 358 | 🐛 2 | 🌐 Python | 📅 2024-05-27 - Curated collection of Bluetooth Low Energy attack and defence research, covering tools, papers, and documented vulnerabilities in BLE stacks.
* [WHAD Framework](https://github.com/whad-team/whad-client) ⭐ 355 | 🐛 75 | 🌐 Python | 📅 2026-12-25 - Hardware-agnostic multi-protocol wireless security framework (BLE, Zigbee, Enhanced ShockBurst, ANT) using a cheap nRF52840 dongle as a universal attack radio; foundation for Quarkslab's BLE GATT fuzzer. DEF CON 32 (2024).
* [SweynTooth](https://github.com/Matheus-Garbelini/sweyntooth_bluetooth_low_energy_attacks) ⭐ 345 | 🐛 15 | 🌐 Python | 📅 2021-11-23 - Runnable PoC exploits for 18 BLE link-layer and L2CAP vulnerabilities across TI, NXP, Cypress, Dialog, Microchip, and STMicro SDKs, including full pairing bypass and link-layer overflows. USENIX ATC 2020.
* [WhisperPair](https://github.com/KULeuven-COSIC/WhisperPair) ⭐ 130 | 🐛 3 | 🌐 TypeScript | 📅 2026-12-29 - Official reference implementation and vulnerability verification for the WhisperPair attack (CVE-2025-36911) against Google Fast Pair.
* [FirmXRay](https://github.com/OSUSecLab/FirmXRay) ⭐ 77 | 🐛 0 | 🌐 Java | 📅 2024-10-25 - Ghidra-based static analysis that finds Bluetooth link-layer vulnerabilities in bare-metal Cortex-M firmware built on Nordic and TI BLE SDKs. CCS 2020.
* [Bettercap BLE](https://www.bettercap.org/modules/ble/) - BLE scanning, enumeration, and characteristic read/write module integrated into the bettercap Swiss-army knife framework.
* [nRF Sniffer for Bluetooth LE](https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE) 💰 - Nordic Semiconductor's BLE packet sniffer for capturing and analyzing Bluetooth Low Energy traffic with Wireshark integration. Wireshark plugin is open source; dongle firmware is a closed binary requiring Nordic hardware.

### Zigbee / Z-Wave Security

* [Zigator](https://github.com/akestoridis/zigator) ⭐ 34 | 🐛 4 | 🌐 Python | 📅 2023-07-06 - Security analysis tool for Zigbee and Thread networks, supporting packet capture, selective jamming, and injection.
* [VFuzz](https://github.com/CNK2100/VFuzz-public) ⭐ 15 | 🐛 0 | 🌐 Python | 📅 2025-04-13 - The only dedicated open-source Z-Wave security fuzzer; uses a Field Prioritization Algorithm to mutate protocol-valid frames and assess target encryption capabilities. IEEE Access 2022.
* [Z-Fuzzer](https://github.com/zigbeeprotocol/Z-Fuzzer) ⭐ 9 | 🐛 1 | 🌐 Python | 📅 2023-10-16 - Coverage-guided Zigbee protocol fuzzer using a software simulator with pre-defined peripheral and interrupt configurations; found 6 CVEs in TI Z-Stack. ACM Digital Threats 2022.

### Baseband Security

* [Rayhunter](https://github.com/EFForg/rayhunter) ⭐ 6,194 | 🐛 107 | 🌐 Rust | 📅 2026-12-30 - EFF's open source Rust tool that runs on a cheap mobile hotspot to detect cell-site simulators (IMSI catchers/Stingrays) by monitoring signaling traffic for suspicious behavior like forced 2G downgrades.
* [Open5GS](https://github.com/open5gs/open5gs) ⭐ 2,865 | 🐛 414 | 🌐 C | 📅 2027-01-01 - Open-source 5G core and 4G EPC, used to stand up a controlled network for baseband and cellular protocol testing.
* [QCSuper](https://github.com/P1sec/QCSuper) ⭐ 1,710 | 🐛 120 | 🌐 Python | 📅 2026-12-21 - Captures raw 2G to 5G radio frames from Qualcomm basebands over the Diag protocol, producing PCAPs for analysis in Wireshark.
* [FirmWire](https://github.com/FirmWire/FirmWire) ⭐ 900 | 🐛 20 | 🌐 Python | 📅 2026-08-20 - Full-system emulation platform for Samsung (Shannon) and MediaTek cellular baseband firmware with AFL++ fuzzing integration, a task-injection ModKit, and dynamic debugging support. Found 7 pre-authentication memory corruptions. NDSS 2022.
* [CellGuard](https://github.com/seemoo-lab/CellGuard) ⭐ 453 | 🐛 4 | 🌐 Swift | 📅 2026-10-25 - iOS app that observes baseband packets and flags behaviour suggesting a rogue base station.
* [OsmocomBB](https://github.com/osmocom/osmocom-bb) ⭐ 337 | 🐛 1 | 🌐 C | 📅 2026-12-22 - Free Software GSM baseband (Layer 1-3) implementation for TI Calypso-based phones, replacing proprietary baseband firmware entirely and enabling open research into the GSM air interface.
* [BaseTrace](https://github.com/seemoo-lab/BaseTrace) ⭐ 95 | 🐛 0 | 🌐 Python | 📅 2026-05-19 - Framework of Wireshark dissectors, a QMI packet injector, and a Binary Ninja loader for researching the interface between an iPhone's application processor and its Qualcomm, Intel, or Apple baseband.
* [DiagNG](https://github.com/P1sec/DiagNG) ⭐ 36 | 🐛 27 | 🌐 Python | 📅 2026-12-23 - Successor to QCSuper: captures raw 2G to 5G radio frames from Qualcomm basebands over the Diag protocol, with a GUI and CLI producing PCAPs for analysis in Wireshark.

### Firmware Malware Analysis

* [emba](https://github.com/e-m-b-a/emba) ⭐ 3,828 | 🐛 53 | 🌐 Shell | 📅 2026-12-28 - Efficient malware analysis framework for embedded firmware with scanning and reporting.
* [Firmware Analysis Toolkit](https://github.com/attify/firmware-analysis-toolkit) ⭐ 1,651 | 🐛 24 | 🌐 Rust | 📅 2026-12-21 - Automated tool for firmware emulation and vulnerability discovery.
* [Firmware Security Testing](https://github.com/scriptingxss/owasp-fstm) ⭐ 522 | 🐛 6 | 📅 2026-06-08 - OWASP firmware security testing methodology and practical guidance for assessing embedded devices.
* [EMBArk](https://github.com/e-m-b-a/embark) ⭐ 400 | 🐛 13 | 🌐 Python | 📅 2026-11-16 - Enterprise web interface for EMBA providing multi-user scan management, aggregated vulnerability dashboards, and CI/CD integration for continuous firmware security monitoring.
* [FwHunt](https://github.com/binarly-io/fwhunt-scan) ⭐ 252 | 🐛 0 | 🌐 Python | 📅 2025-05-02 - Scanner from Binarly that checks UEFI modules and whole firmware images against YAML rules describing known-vulnerable and backdoored components, built on Rizin and usable as a library.

### Emulation Tools

* [Unicorn Engine](https://github.com/unicorn-engine/unicorn) ⭐ 9,730 | 🐛 318 | 🌐 C | 📅 2026-11-10 - A lightweight multi-architecture CPU emulator framework providing pure CPU emulation for ARM, MIPS, x86, RISC-V, and more.
* [Qiling](https://github.com/qilingframework/qiling) ⭐ 6,232 | 🐛 152 | 🌐 Python | 📅 2026-10-23 - An advanced binary emulation framework supporting cross-platform OS-level emulation for Windows, Linux, Android, BSD, UEFI, and multiple architectures.
* [PANDA](https://github.com/panda-re/panda) ⭐ 2,807 | 🐛 97 | 🌐 C | 📅 2026-11-11 - Platform for Architecture-Neutral Dynamic Analysis with record/replay functionality and LLVM IR translation for whole-system analysis.
* [Firmadyne](https://github.com/firmadyne/firmadyne) ⭐ 2,140 | 🐛 107 | 🌐 Shell | 📅 2024-07-21 - Automated system for emulating and analyzing Linux-based embedded firmware; extracts and boots firmware images in QEMU to enable dynamic vulnerability discovery.
* [FirmAE](https://github.com/pr0v3rbs/FirmAE) ⭐ 992 | 🐛 48 | 🌐 Python | 📅 2026-06-24 - An automated framework for emulation and vulnerability analysis of IoT firmware with an 79% success rate using arbitration techniques.
* [Avatar2](https://github.com/avatartwo/avatar2) ⭐ 588 | 🐛 27 | 🌐 Python | 📅 2025-03-31 - Dynamic analysis orchestration framework for binary firmware that coordinates execution across emulators (QEMU, Unicorn) and real hardware targets.
* [Styx Emulator](https://github.com/styx-emulator/styx-emulator) ⭐ 308 | 🐛 85 | 🌐 Rust | 📅 2026-12-10 - Composable Rust emulation framework for building custom emulators for non-standard targets such as DSPs, coprocessors, and unusual SoCs, with LibAFL bug-finding plugins, a GDB server, and instrumentation for security research.
* [HALucinator](https://github.com/embedded-sec/halucinator) ⭐ 168 | 🐛 3 | 🌐 Python | 📅 2021-10-06 - MCU firmware emulation framework that replaces Hardware Abstraction Layer (HAL) functions with high-level models, enabling full firmware execution without physical hardware.
* [Greenhouse](https://github.com/sefcom/greenhouse) ⭐ 82 | 🐛 8 | 🌐 Python | 📅 2023-11-01 - User-space rehosting of single network services from Linux-based firmware, using a patched QEMU and AFL++ for fuzzing; rehosted 2,841 of 7,140 images from nine vendors. USENIX Security 2023.
* [FirmSolo](https://github.com/BUseclab/FirmSolo) ⭐ 23 | 🐛 2 | 🌐 Python | 📅 2024-07-16 - Reverse-engineers vendor Linux kernel module version magic to load proprietary `.ko` drivers into a compatible kernel for dynamic analysis and fuzzing, unlocking code previously inaccessible to emulators. USENIX Security 2023.
* [Firmenstein](https://github.com/Firmenstein/Firmenstein) ⭐ 6 | 🐛 0 | 🌐 Python | 📅 2026-10-19 - Agent-driven rehosting of Linux firmware services for dynamic analysis, synthesizing API-level interventions to resolve environment dependencies. USENIX Security 2026.
* [Khost](https://github.com/seclab-fudan/Khost) ⭐ 5 | 🐛 1 | 🌐 Rust | 📅 2026-06-05 - KVM-based rehosting that runs MCU firmware near-natively on Arm hardware, with AFL++ and LibAFL fuzzing backends. USENIX Security 2026.
* [BoardRunner](https://github.com/boardrunner2049/BoardRunner) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-11-04 - Compositional MCU firmware rehosting framework pairing reusable Virtual I/O peripheral models, adapted via hardware-in-the-loop observation and automaton learning, with the FastDyn JIT execution engine; 12.74x average speedup over HALucinator across five boards and 70 SDK workloads. ACM CCS 2026.
* [Renode](https://renode.io/) - Open-source hardware simulation framework from Antmicro for functional testing and security analysis of embedded firmware without physical hardware.

### MCU Firmware Fuzzing

* [Fuzzware](https://github.com/fuzzware-fuzzer/fuzzware) ⭐ 395 | 🐛 15 | 🌐 Python | 📅 2026-06-27 - Automatically models MMIO peripheral inputs via symbolic execution to enable coverage-guided fuzzing of ARM Cortex-M firmware with no hardware required. Achieves up to 3.25× coverage over prior approaches. USENIX Security 2022.
* [Icicle](https://github.com/icicle-emu/icicle-emu) ⭐ 326 | 🐛 18 | 🌐 Rust | 📅 2026-12-15 - Rust-based grey-box fuzzer with architecture-agnostic coverage instrumentation, notable for supporting **MSP430 and RISC-V** where AFL++ QEMU mode has no coverage. ISSTA 2023.
* [μEmu](https://github.com/MCUSec/uEmu) ⭐ 156 | 🐛 1 | 🌐 Python | 📅 2023-11-20 - Infers peripheral behavior from invalid-access patterns under symbolic execution, then drives AFL-based fuzzing of bare-metal MCU firmware without physical hardware. USENIX Security 2021.
* [SAFIREFUZZ](https://github.com/pr0me/SAFIREFUZZ) ⭐ 130 | 🐛 1 | 🌐 Rust | 📅 2024-12-19 - Rewrites ARM Cortex-M firmware via dynamic binary rewriting to run as a Linux userspace process on ARM servers, achieving \~600× the fuzzing throughput of HALucinator. USENIX Security 2023.
* [DICE](https://github.com/RiS3-Lab/DICE-DMA-Emulation) ⭐ 67 | 🐛 4 | 🌐 C | 📅 2023-10-14 - Automatically identifies and emulates DMA input channels in MCU firmware, enabling fuzzers to exercise DMA-driven code paths that were previously opaque. IEEE S\&P 2021.
* [μAFL](https://github.com/MCUSec/microAFL) ⭐ 50 | 🐛 0 | 🌐 C | 📅 2022-07-15 - Hardware-in-the-loop fuzzer using ARM ETM trace hardware to collect coverage from a real MCU without any firmware instrumentation. Found 8 CVEs in STM32/NXP SDKs. ICSE 2022.
* [MultiFuzz](https://github.com/MultiFuzz/MultiFuzz) ⭐ 43 | 🐛 0 | 🌐 Rust | 📅 2026-11-24 - Multi-stream fuzzer for monolithic MCU firmware that fuzzes each input stream (MMIO, DMA, interrupts) with its own queue and coverage feedback, built on a Ghidra-based emulator. USENIX Security 2024.
* [SteamFuzz](https://dl.acm.org/doi/10.1145/3830454.3846527) - Infers message boundaries in MCU firmware fuzzing from how interrupt timing affects execution traces, shrinking corpora up to 14x and finding more bugs sooner across 40 firmware images. ACM CCS 2026. Paper only; no public artifact.

## Hardware Tools

### Hardware Reverse Engineering Multitools

* [ESP32 Bit Pirate](https://github.com/geo-tp/ESP32-Bit-Pirate) ⭐ 6,692 | 🐛 31 | 🌐 C++ | 📅 2026-12-28 - Open-source ESP32 firmware inspired by the Bus Pirate that sniffs and drives I2C, SPI, UART, 1-Wire, JTAG, CAN, and USB from a serial or web-based CLI, with Bluetooth, Wi-Fi, Sub-GHz, and RFID modes alongside.
* [CAN\_Commander](https://github.com/MatthewKuKanich/CAN_Commander) ⭐ 1,114 | 🐛 13 | 🌐 C | 📅 2026-11-15 💰 - Vehicle CAN bus reverse engineering toolkit pairing an ESP32 board with a Flipper Zero app for frame monitoring, DBC decoding, injection, and replay.
* [Tigard](https://github.com/tigard-tools/tigard) ⭐ 931 | 🐛 2 | 📅 2026-10-08 - An FTDI FT2232H-based multi-protocol tool for hardware hacking.
* [Bus Pirate](https://buspirate.com/) - Open source hacker multi-tool that talks to electronic stuff. It's got a bunch of features an intrepid hacker might need to prototype their next project.
* [Glasgow Interface Explorer](https://glasgow-embedded.org/) - Versatile open-source FPGA-based hardware debugging and reverse engineering tool supporting SPI, I2C, UART, JTAG, and custom protocols with a high-level Python API.
* [GreatFET](https://greatscottgadgets.com/greatfet/) - Open-source USB host-side hardware security research platform from Great Scott Gadgets with an expandable neighbor board ecosystem for interfacing with embedded targets.
* [Hydrabus](https://hydrabus.com/) - Open-source multi-protocol hardware hacking tool with support for SPI, I2C, UART, CAN, 1-Wire, and JTAG interfaces, purpose-built for embedded device analysis.

### Hardware Debug Interfaces

* [JTAGulator](https://github.com/grandideastudio/jtagulator) ⭐ 832 | 🐛 4 | 🌐 Propeller Spin | 📅 2026-09-02 - Automates discovery of JTAG, SWD, and UART debug interfaces on unknown PCBs by brute-forcing pin combinations, with sigrok-compatible logic analyzer mode and direct OpenOCD integration for post-discovery exploitation.
* [JTAGenum](https://github.com/cyphunk/JTAGenum) ⭐ 807 | 🐛 14 | 🌐 C++ | 📅 2023-10-30 - Enumerates JTAG pinouts on unknown boards by brute-force testing candidate pin mappings.
* [DirtyJTAG](https://github.com/dirtyjtag/DirtyJTAG) ⭐ 653 | 🐛 10 | 🌐 C | 📅 2026-10-10 - JTAG probe firmware for cheap STM32 boards and ST-Link clones, compatible with UrJTAG, OpenOCD and flashrom.
* [blueTag](https://github.com/Aodrulez/blueTag) ⭐ 500 | 🐛 7 | 🌐 C | 📅 2026-12-31 - JTAGulator alternative for RP2040 boards such as the Raspberry Pi Pico that detects JTAG and SWD pinouts on unknown targets, and doubles as a CMSIS-DAP adapter, flashrom SPI programmer and USB-to-serial bridge.
* [Apollo](https://github.com/greatscottgadgets/apollo) ⭐ 91 | 🐛 10 | 🌐 C | 📅 2026-11-05 - Microcontroller-based FPGA and JTAG programmer from Great Scott Gadgets for programming and debugging FPGA targets.
* [UrJTAG](https://urjtag.sourceforge.io/) - Open-source JTAG toolkit for boundary scan, flash programming, and low-level target interaction.

### USB Protocol Analysis

* [usb-rea](https://github.com/emirmrkaljevic/usb-rea) ⭐ 1,776 | 🐛 1 | 🌐 Python | 📅 2027-01-01 - Infers a device's vendor USB protocol from labelled usbmon or USBPcap captures (commands, value encodings, checksums, handshakes, image streams), linking each finding to the packets behind it, and generates a Python driver and Wireshark dissector.
* [LUNA](https://github.com/greatscottgadgets/luna) ⭐ 1,152 | 🐛 31 | 🌐 Python | 📅 2026-12-02 - FPGA-based USB analysis and development platform from Great Scott Gadgets, enabling USB sniffing, protocol fuzzing, and custom USB peripheral development via Amaranth HDL.
* [OpenVizsla](https://github.com/openvizsla/ov_ftdi) ⭐ 373 | 🐛 19 | 🌐 HTML | 📅 2023-01-09 - Open hardware USB protocol tracer with an FPGA capture path and host software for sniffing full and high-speed traffic; boards are sold by sysmocom and 3mdeb.
* [Packetry](https://github.com/greatscottgadgets/packetry) ⭐ 304 | 🐛 19 | 🌐 Rust | 📅 2026-11-19 - Great Scott Gadgets' USB 2.0 protocol analysis application, decoding traffic captured live by Cynthion or loaded from pcap files.
* [Cynthion](https://greatscottgadgets.com/cynthion/) - FPGA-based USB research tool and high-speed USB 2.0 protocol analyzer for capturing traffic and experimenting with USB devices.

### Chip-Off and Memory Forensics

* [CHIPSEC](https://github.com/chipsec/chipsec) ⭐ 3,354 | 🐛 51 | 🌐 Python | 📅 2026-12-31 - Platform security assessment framework with firmware and chipset checks relevant to offline dump triage.
* [SNANDer](https://github.com/McMCCRU/SNANDer) ⭐ 403 | 🐛 20 | 🌐 C | 📅 2026-05-20 - CLI programmer for SPI NOR/NAND flash and I2C EEPROMs using the ubiquitous $3 CH341A USB chip, extending it with NAND support beyond what proprietary software provides — the go-to for quick firmware dumps from IoT hardware.
* [NANDO](https://github.com/bbogush/nand_programmer) ⭐ 396 | 🐛 29 | 🌐 C | 📅 2025-04-13 - Open hardware STM32-based parallel NAND flash programmer with chip autodetection, bad block handling, and an extensible chip database; targets the parallel NAND found in older routers, set-top boxes, and automotive ECUs.
* [Flashrom](https://flashrom.org/) - Utility for identifying, reading, writing, and verifying SPI flash chips common in embedded boards.
* [The Sleuth Kit](https://www.sleuthkit.org/sleuthkit/) - File system forensic toolkit for carving and examining recovered NAND/eMMC/UFS image dumps.

### Side-Channel Analysis

* [ChipWhisperer](https://github.com/newaetech/chipwhisperer) ⭐ 1,659 | 🐛 34 | 🌐 C | 📅 2026-12-16 - An open-source toolchain for side-channel power analysis and fault injection attacks with complete hardware and software stack.
* [lascar](https://github.com/Ledger-Donjon/lascar) ⭐ 416 | 🐛 0 | 🌐 Python | 📅 2026-12-22 - Fast Python SCA library from Ledger's hardware wallet security team supporting CPA, DPA, MIA, template attacks, and ML-based attacks with lazy loading for large trace datasets.
* [SCAAML](https://github.com/google/scaaml) ⭐ 209 | 🐛 50 | 🌐 Python | 📅 2026-12-23 - Deep-learning side-channel framework from Google built on TensorFlow, shipping the GPAM attack models and the AES and ECC trace datasets behind its published key-recovery results.
* [rainbow](https://github.com/Ledger-Donjon/rainbow) ⭐ 205 | 🐛 11 | 🌐 Python | 📅 2026-04-02 - Unicorn-based simulator from Ledger's Donjon team for tracing embedded binaries to evaluate side-channel leakage and fault injection resistance without physical hardware; pairs with lascar for the analysis step.
* [Jlsca](https://github.com/Keysight/Jlsca) ⭐ 173 | 🐛 6 | 🌐 Julia | 📅 2022-01-14 - Side-channel analysis toolkit in Julia, geared toward correlation and linear regression attacks over large trace sets.
* [Daredevil](https://github.com/SideChannelMarvels/Daredevil) ⭐ 171 | 🐛 10 | 🌐 C++ | 📅 2022-01-27 - Multi-core correlation power analysis tool supporting higher-order attacks, part of the SideChannelMarvels toolset.
* [screaming\_channels](https://github.com/eurecom-s3/screaming_channels) ⭐ 158 | 🐛 0 | 🌐 C | 📅 2025-06-25 - Attack toolkit and research artifacts for radio side-channels in mixed-signal chips, where leakage from the CPU core is unintentionally mixed onto the device's own radio transmissions and recovered at a distance.
* [SCALib](https://github.com/simple-crypto/SCALib) ⭐ 124 | 🐛 17 | 🌐 C++ | 📅 2026-11-29 - Python library for side-channel security evaluation with state-of-the-art leakage assessment and key-recovery algorithms, built for performance on large trace sets.
* [scared](https://github.com/eshard/scared) ⭐ 117 | 🐛 1 | 🌐 Python | 📅 2026-10-26 - Industrial-grade side-channel analysis framework from eShard with best-in-class trace processing performance; supports CPA, DPA, TVLA/NICV leakage assessment, and very large trace datasets.
* [pyecsca](https://github.com/J08nY/pyecsca) ⭐ 65 | 🐛 21 | 🌐 Python | 📅 2026-12-22 - Side-channel analysis and reverse engineering toolkit aimed specifically at elliptic curve implementations, where the other tools here are oriented toward AES.
* [PROLEAD](https://github.com/ChairImpSec/PROLEAD) ⭐ 50 | 🐛 4 | 🌐 C++ | 📅 2026-12-14 - Probing-based leakage detection for hardware and software implementations, evaluating side-channel resistance in the probing model; includes FIESTA for statistical fault-injection evaluation. TCHES 2022/2023.
* [SCALE](https://github.com/danpage/scale) ⭐ 49 | 🐛 0 | 📅 2023-09-20 - Side-Channel Attack Lab Exercises providing educational material for learning power analysis attacks with low-cost hardware.
* [M-Step](https://github.com/M-Step-Framework/m-step) ⭐ 26 | 🐛 0 | 🌐 C | 📅 2026-12-29 - Software-based single-stepping framework enabling instruction-level side-channel analysis of Secure world code on Arm TrustZone-M microcontrollers from the Non-Secure world. USENIX Security 2026 artifact.
* [rfsnitch](https://github.com/therealdreg/rfsnitch) ⭐ 21 | 🐛 0 | 🌐 Python | 📅 2026-12-27 - Hands-on side-channel course teaching SPA and CPA power analysis from scratch using RF transformers as the pickup, recovering a password and an AES key from a microcontroller with no electronics background assumed.
* [esp32-s3-hdmi-tempest](https://github.com/casaroli/esp32-s3-hdmi-tempest) ⭐ 8 | 🐛 0 | 🌐 Python | 📅 2026-12-22 - Reconstructs an HDMI monitor's picture from its cable's radio leakage using only an ESP32-S3 dev board, putting the Wi-Fi radio into an undocumented raw I/Q capture mode near 1.9-2.7 GHz and folding samples on-chip; a TEMPEST/Van Eck side channel on commodity hardware.
* [Chipwhisperer-Enhanced-Plugins](https://github.com/hal-lab-u-tokyo/chipwhisperer-enhanced-plugins) ⭐ 5 | 🐛 1 | 🌐 Python | 📅 2026-12-12 - University of Tokyo plugin set extending ChipWhisperer with SAKURA-X, ESP32 and CW305/CW310 targets, VISA and PicoScope capture devices, and many-core/GPU-accelerated correlation power analysis. IEEE TCAD 2026.

### Fault Injection

* [PicoEMP](https://github.com/newaetech/chipshouter-picoemp) ⭐ 799 | 🐛 23 | 🌐 C | 📅 2024-08-28 - NewAE's open hardware EMFI tool built on a Raspberry Pi Pico and photographic-flash transformer circuit; the community standard entry-level electromagnetic fault injection platform.
* [ga100vfi](https://github.com/kate-land/ga100vfi) ⭐ 359 | 🐛 1 | 📅 2026-11-20 - Voltage-glitch resources for NVIDIA's GA100 GPU: PWMVID control-board hardware, STM32 firmware, register capture and analysis code, and an experiment loop.
* [PicoGlitcher](https://github.com/MKesenheimer/fault-injection-library) ⭐ 232 | 🐛 8 | 🌐 Python | 📅 2026-12-29 - RP2040/RP2350-based voltage glitching platform with 66A crowbar, sub-10ns pulse resolution via PIO sampling, and a high-level Python (`findus`) API for scripting attack campaigns. Validated by SySS Research.
* [Faulty Cat](https://github.com/ElectronicCats/faultycat) ⭐ 213 | 🐛 0 | 📅 2026-11-30 - Low-cost open hardware EMFI tool from Electronic Cats built on an RP2040, offering both electromagnetic and crowbar voltage-glitching fault injection with single-shot and parameter-sweep campaign modes.
* [ChipSHOUTER](https://github.com/newaetech/ChipSHOUTER) ⭐ 199 | 🐛 12 | 📅 2025-10-29 💰 - Benchtop electromagnetic fault injection platform from NewAE with a documented Python API and published schematic; the hardware itself is not open, unlike the PicoEMP derived from it.
* [EM-Fault-It-Yourself](https://github.com/fgsect/EM-Fault-It-Yourself) ⭐ 15 | 🐛 0 | 🌐 C | 📅 2022-12-13 - Motorized XYZ-stage EMFI platform targeting desktop and server SoCs (successfully attacked the AMD Secure Processor), with 2.5µm accuracy, 100mm travel, and a web UI for automated scanning campaigns. IEEE HOST 2022.

### Logic Analyzers

* [LogicAnalyzer](https://github.com/gusmanb/logicanalyzer) ⭐ 5,145 | 🐛 57 | 🌐 Python | 📅 2026-08-23 - Open hardware and software logic analyzer for the RP2040 and RP2350, capturing up to 24 channels at 100 Msps from a Raspberry Pi Pico and daisy-chaining up to five boards.
* [DSView](https://github.com/DreamSourceLab/DSView) ⭐ 1,471 | 🐛 482 | 🌐 Python | 📅 2024-11-05 - GUI for DreamSourceLab's logic analyzers and oscilloscopes, built on the sigrok project.
* [OpenWave](https://github.com/buenoshun/OpenWave) ⭐ 8 | 🐛 0 | 🌐 PowerShell | 📅 2026-12-23 - Windows GUI over UrJTAG that displays live boundary-scan pin states from JTAG-connected chips as a logic-analyzer timing diagram, aimed at motherboard power/reset sequencing at roughly 20 Hz rather than bus decoding.
* [Saleae](https://www.saleae.com/) 💰 - Commercial logic analyzer hardware ($149–$499+) with proprietary software; widely used for decoding SPI, I2C, UART, and other embedded protocols.
* [Sigrok](https://sigrok.org/) - Portable, cross-platform, Free/Libre/Open-Source signal analysis software suite that supports various device types (e.g. logic analyzers, oscilloscopes, and many more).

### NFC and RFID

* [MifareClassicTool](https://github.com/ikarus23/MifareClassicTool) ⭐ 6,701 | 🐛 34 | 🌐 Java | 📅 2026-12-29 - Android app for reading, writing, and analysing MIFARE Classic RFID tags.
* [OpenSC](https://github.com/OpenSC/OpenSC) ⭐ 3,157 | 🐛 119 | 🌐 C | 📅 2027-01-01 - Open-source smart card tools and PKCS#11 middleware for using cryptographic tokens and secure elements from host applications.
* [libnfc](https://github.com/nfc-tools/libnfc) ⭐ 2,013 | 🐛 124 | 🌐 C | 📅 2025-03-05 - Platform-independent NFC library covering ISO14443-A/B, FeliCa, and MIFARE, and the foundation most other NFC tooling builds on.
* [MFOC](https://github.com/nfc-tools/mfoc) ⭐ 1,443 | 🐛 49 | 🌐 C | 📅 2024-07-17 - Nested attack that recovers the remaining MIFARE Classic sector keys once one key is known; pairs with MFCUK.
* [MFCUK](https://github.com/nfc-tools/mfcuk) ⭐ 1,140 | 🐛 40 | 🌐 C | 📅 2024-07-10 - Implementation of the Dark Side attack, recovering a first MIFARE Classic key when none is known.
* [Virtual Smart Card Architecture](https://github.com/frankmorgner/vsmartcard) ⭐ 901 | 🐛 2 | 🌐 C | 📅 2026-12-01 - Umbrella project for emulating smart cards and readers, including a PC/SC relay, USB CCID emulator, remote reader, and Android smart-card emulator for APDU-level research.
* [liblogicalaccess](https://github.com/liblogicalaccess/liblogicalaccess) ⭐ 282 | 🐛 6 | 🌐 C++ | 📅 2026-12-26 - C++ library for RFID and NFC readers across PC/SC, ISO-compliant, and proprietary hardware on Windows, Linux, macOS, and Android.
* [mfoc-hardnested](https://github.com/nfc-tools/mfoc-hardnested) ⭐ 261 | 🐛 18 | 🌐 C | 📅 2024-06-10 - Fork of MFOC adding the hardnested attack, which recovers MIFARE Classic keys from cards with hardened PRNGs that the offline nested attack alone cannot break; works with libnfc-supported readers.
* [BomberCat](https://github.com/ElectronicCats/BomberCat) ⭐ 188 | 🐛 0 | 🌐 HTML | 📅 2026-10-12 - Open-hardware RP2040 board with an NXP PN7150 NFC controller and an ESP32 co-processor that reads, emulates, and relays NFC cards (including NFCGate relays over Wi-Fi) and replays magnetic-stripe tracks, for authorized audits of contactless readers and payment terminals.
* [JCAlgTest](https://github.com/crocs-muni/JCAlgTest) ⭐ 149 | 🐛 59 | 🌐 Java | 📅 2026-12-01 - Automated testing of Java Card API algorithm support and performance on real smart cards from CRoCS, with published results for more than 100 cards.
* [NFC\_Apdu\_Spy](https://github.com/Menrix/NFC_Apdu_Spy) ⭐ 15 | 🐛 0 | 🌐 C | 📅 2026-11-21 - Flipper Zero app that emulates an ISO14443-4A tag and logs the APDUs exchanged with a reader, for reverse-engineering NFC device conversations.

### RF Tools (Non-SDR)

* [rtl\_433](https://github.com/merbanan/rtl_433) ⭐ 8,067 | 🐛 46 | 🌐 C | 📅 2026-12-31 - Decoder for over 250 ISM-band device protocols covering sensors, utility meters, TPMS, and remotes, built on cheap RTL-SDR hardware.
* [Proxmark3](https://github.com/RfidResearchGroup/proxmark3) ⭐ 6,384 | 🐛 23 | 🌐 C | 📅 2027-01-01 - Open-source RFID research platform for low-level interaction, analysis, and testing across a wide range of LF and HF tags and systems.
* [ESP32-DIV](https://github.com/cifertech/ESP32-DIV) ⭐ 4,685 | 🐛 165 | 🌐 C++ | 📅 2026-11-30 - Open-source ESP32-S3 handheld wireless toolkit covering Wi-Fi, BLE, 2.4 GHz, Sub-GHz, IR, and RFID/NFC analysis and testing from a touchscreen UI.
* [ChameleonUltra](https://github.com/RfidResearchGroup/ChameleonUltra) ⭐ 3,372 | 🐛 140 | 🌐 C | 📅 2026-12-29 - Pocket friendly powerful LF and HF emulation & manipulation tool which is based on the open-source project ChameleonMini.
* [Evil-M5Project](https://github.com/7h30th3r0n3/Evil-M5Project) ⭐ 3,180 | 🐛 8 | 🌐 C++ | 📅 2027-01-01 - Offensive and defensive security firmware for M5Stack and ESP32 boards (Cardputer, Core2/S3, Tab5, StickC, CYD, T-Deck) covering Wi-Fi, BLE, NFC/RFID, Sub-GHz, and network attacks in one modular toolkit.
* [Awesome Flipper Zero](https://github.com/RogueMaster/awesome-flipperzero-withModules) ⭐ 2,090 | 🐛 1 | 🌐 C | 📅 2026-12-15 - A collection of Awesome resources for the Flipper Zero device.
* [CatSniffer](https://github.com/ElectronicCats/CatSniffer) ⭐ 981 | 🐛 3 | 🌐 Python | 📅 2026-12-23 - Open-hardware USB stick pairing a TI CC1352P7 and a Semtech SX1262 behind an RP2040 for sniffing, communicating with, and attacking Zigbee, Thread, BLE, LoRa, and Sub-1 GHz IoT devices, with Wireshark extcap integration and official support in NCC Group's Sniffle.
* [rfcat](https://github.com/atlas0fd00m/rfcat) ⭐ 637 | 🐛 38 | 🌐 Python | 📅 2026-11-21 - Firmware and Python framework for CC1111-based sub-GHz radio dongles, including the Yard Stick One listed below.
* [PIrateRF](https://github.com/psyb0t/piraterf) ⭐ 297 | 🐛 0 | 🌐 Go | 📅 2026-11-12 - Raspberry Pi Zero W RF signal generator with 12 transmission modes and raw IQ sample replay, controlled from a browser and built on rpitx.
* [PromptZero](https://github.com/xunholy/promptzero) ⭐ 279 | 🐛 0 | 🌐 Go | 📅 2026-12-19 - Natural-language operator for Flipper Zero and ESP32 Marauder that builds, deploys, and runs Sub-GHz, NFC, RFID, IR, BadUSB, and Wi-Fi payloads.
* [Minino](https://github.com/ElectronicCats/Minino) ⭐ 187 | 🐛 0 | 🌐 C++ | 📅 2026-12-10 - Open-hardware ESP32-C6 board for sniffing, communicating with, and attacking BLE, Zigbee, Thread, and Wi-Fi IoT devices.
* [cyber-controller](https://github.com/LxveAce/cyber-controller) ⭐ 117 | 🐛 0 | 🌐 Python | 📅 2026-12-31 - Dashboard for flashing, controlling, and coordinating ESP32 security firmware (Marauder, Bruce, GhostESP), Flipper Zero, and Raspberry Pi hardware from one place.
* [Bruce](https://bruce.computer/) - Powerful open-source ESP32 firmware designed for offensive security and Red Team operations.
* [Flipper Zero](https://docs.flipper.net/) - Portable multi-tool for pentesters and geeks in a toy-like body. It loves hacking digital stuff, such as radio protocols, access control systems, hardware and more.
* [Yard Stick One](https://greatscottgadgets.com/yardstickone/) - Transmit or receive digital wireless signals at frequencies below 1 GHz. It uses the same radio circuit as the popular IM-Me.

### Software Defined Radios

* [ADALM-PLUTO (PlutoSDR)](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/adalm-pluto.html) - Active learning module (PlutoSDR) used to explore software-defined radio, RF experimentation, and wireless communications.
* [Airspy](https://airspy.com/) - Receive-only SDRs with high dynamic range and front-end filtering, covering HF through 1.8 GHz depending on model.
* [bladeRF](https://www.nuand.com/bladerf-2-0-micro/) - Full-duplex 2x2 MIMO SDR tuning 47 MHz to 6 GHz, with an on-board FPGA for signal processing at the edge.
* [HackRF One](https://greatscottgadgets.com/hackrf/) - Software Defined Radio peripheral capable of transmission or reception of radio signals from 1 MHz to 6 GHz.
* [LimeSDR](https://limemicro.com/sdr/) - Open-hardware full-duplex MIMO SDR with open drivers (LimeSuite, SoapySDR), widely used for LTE and 5G experimentation.
* [RTL-SDR](https://www.rtl-sdr.com/) - Very cheap \~$30 USB dongle that can be used as a computer based radio scanner for receiving live radio signals in your area (no internet required).
* [SDRplay RSP](https://www.sdrplay.com/) - Wideband 14-bit receivers covering 1 kHz to 2 GHz with tunable preselection filters to reject out-of-band interference.
* [USRP](https://www.ettus.com/) - Ettus Research SDR family and the UHD driver stack; the platform most published cellular and wireless security research is built on.

### Software Defined Radio Software

* [PortaPack Mayhem](https://github.com/portapack-mayhem/mayhem-firmware) ⭐ 5,649 | 🐛 139 | 🌐 C | 📅 2027-01-01 - Community firmware for the HackRF PortaPack that turns the radio into a standalone handheld tool with apps for signal analysis, replay, and protocol decoding.
* [SigDigger](https://github.com/BatchDrake/SigDigger) ⭐ 2,978 | 🐛 75 | 🌐 C++ | 📅 2026-02-11 - Real-time signal analyser with FSK, PSK, and ASK demodulation and no GNU Radio dependency, aimed at characterising unknown transmissions.
* [inspectrum](https://github.com/miek/inspectrum) ⭐ 2,576 | 🐛 62 | 🌐 C++ | 📅 2025-12-06 - Offline analyser for captured IQ recordings, with cursors for measuring symbol rates and extracting bits from an unknown modulation.
* [KAT](https://github.com/KaraZajac/KAT) ⭐ 153 | 🐛 0 | 🌐 Rust | 📅 2027-01-01 - Terminal keyfob analysis toolkit in Rust that captures, decodes, and retransmits car key fob, garage, and gate remote signals across 170 protocols via HackRF, RTL-SDR, Flipper Zero, or SoapySDR radios, with KeeLoq, PSA, and HiTag2 key recovery.
* [Future SDR](https://www.futuresdr.org/) - Supports Blocks with synchronous or asynchronous implementations for stream-based or message-based data processing.
* [GNU Radio](https://www.gnuradio.org/) - Signal processing framework providing the DSP blocks, scheduler, and flowgraph tooling that most open-source RF analysis and attack tools are built on.
* [Gqrx](https://www.gqrx.dk/) - General-purpose SDR receiver built on GNU Radio and Qt, with a waterfall display and AM/FM/SSB demodulation for surveying unknown spectrum.
* [Maia SDR](https://maia-sdr.org/) - Open-source FPGA-based SDR project focusing on the ADALM Pluto.
* [RF Swift](https://rfswift.io/) - Cross-platform RF security lab bundling 200+ radio and hardware tools as containers or native Nix environments, with a desktop workbench and a remote-agent mode.
* [SDR++](https://www.sdrpp.org/) - Cross-platform SDR receiver with a modular plugin architecture.
* [SDRangel](https://www.sdrangel.org/) - Multi-mode SDR frontend with transmit support and decoders for ADS-B, AIS, DMR, POCSAG, and other protocols encountered in embedded and IoT radio work.

### Wi-Fi Tools

* [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder) ⭐ 13,667 | 🐛 201 | 🌐 C++ | 📅 2026-12-31 - A suite of WiFi/Bluetooth offensive and defensive tools for the ESP32.
* [openwifi](https://github.com/open-sdr/openwifi) ⭐ 4,965 | 🐛 99 | 🌐 C | 📅 2026-11-16 - Open-source IEEE 802.11 Wi-Fi baseband implementation for FPGA and SDR platforms, enabling low-level wireless research and custom access-point builds.
* [GhostESP](https://github.com/GhostESP-Revival/GhostESP) ⭐ 1,349 | 🐛 100 | 🌐 C | 📅 2026-12-23 - ESP-IDF-native Wi-Fi and BLE assessment firmware for ESP32 boards, with live capture streaming to Wireshark, on-device PCAP handling, and wardriving support across a wide range of board targets.
* [ESP32WifiPhisher](https://github.com/Alexxdal/ESP32WifiPhisher) ⭐ 403 | 🐛 7 | 🌐 C | 📅 2026-12-31 - Headless WiFi, BLE and network pentest suite for ESP32 with a browser-flashable web UI — recon, Evil Twin/Karma, full deauth arsenal, handshake/PMKID capture, BLE spam, host discovery and port scanning.
* [mezz](https://github.com/ABGEO/mezz) ⭐ 84 | 🐛 0 | 🌐 Shell | 📅 2026-05-10 - Self-contained Wi-Fi sandbox that turns a Linux host into an isolated access point with DNS logging for inspecting your own IoT devices' traffic.
* [wifisting](https://github.com/yslxotwod/wifisting) ⭐ 38 | 🐛 0 | 🌐 C | 📅 2026-10-14 - GTK4 wireless security toolkit for Linux bundling 58 modules across Wi-Fi, Bluetooth, RF, and router/network MITM workflows in one interface.
* [Pwnagotchi](https://pwnagotchi.ai/) - A2C-based “AI” powered by bettercap and running on a Raspberry Pi Zero W that learns from its surrounding WiFi environment in order to maximize the crackable WPA key material it captures.

## Further Learning and Training

* [HardwareAllTheThings](https://github.com/swisskyrepo/HardwareAllTheThings) ⭐ 1,047 | 🐛 1 | 🌐 HTML | 📅 2026-08-09 - Actively maintained hardware and IoT pentesting wiki by swisskyrepo covering fault injection, JTAG/SWD/UART exploitation, firmware dumping, side-channel attacks, and RF attacks with practical tooling references.
* [DVRF](https://github.com/praetorian-inc/DVRF) ⚠️ Archived 🗄️ - Damn Vulnerable Router Firmware: modified Linksys firmware containing intentional MIPS/ARM binary exploitation challenges (buffer overflows, format strings, heap bugs) runnable under QEMU without physical hardware.
* [Embedded-Hacking](https://github.com/mytechnotalent/Embedded-Hacking) ⭐ 238 | 🐛 0 | 🌐 C | 📅 2026-12-31 - Free step-by-step course and PDF book building from bare-metal C on the Raspberry Pi Pico 2 through to reverse engineering the resulting firmware, published lesson by lesson.
* [DVID](https://github.com/Vulcainreo/DVID) ⭐ 229 | 🐛 3 | 🌐 C | 📅 2024-02-12 - Damn Vulnerable IoT Device: open hardware ATmega328p board (Gerbers published) purpose-built for practicing UART extraction, firmware dumping, and Bluetooth sniffing attacks on physical hardware.
* [Hardware Hacking Starter Pack](https://github.com/seedon198/Hardware-Hacking-Starter-Pack) ⭐ 76 | 🐛 1 | 🌐 JavaScript | 📅 2026-12-20 - Structured curriculum for learning hardware security from foundations through communication protocols, firmware, attack vectors and reverse engineering, with a live site and beginner-to-advanced learning paths.
* [0xFFFFE](https://github.com/david-cermak/0xFFFFE) ⭐ 6 | 🐛 0 | 🌐 Python | 📅 2026-12-21 - Practical guide and starter toolkit on fuzzing fundamentals for firmware engineers, covering bare-metal, FreeRTOS/Zephyr and embedded Linux code.
* [root-node](https://github.com/LukedeMunk/root-node) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2026-10-31 - Intentionally vulnerable ESP8266-based IoT training device for learning embedded security hands-on: web exploitation, serial attacks, insecure storage, and firmware analysis.
* [Embeddedsecurity.io](https://embeddedsecurity.io/) - Beginners resource on embedded systems security.
* Fault Injection and Side Channel Attacks
  * [raelize.com - Blog](https://raelize.com/blog) - Great insight into hardware hacking such as fault injection and side-channel attacks.
  * [synacktiv - Blog](https://www.synacktiv.com/en/publications/how-to-voltage-fault-injection) - A how-to on voltage fault injection.
* [GrandIdeaStudio.com](https://grandideastudio.com/training/) 💰 - Paid hardware hacking training with Joe Grand (aka Kingpin).
* [Microcorruption](https://microcorruption.com/) - Browser-based embedded security CTF presenting a series of challenges on a fictional MSP430-based lock system, covering stack overflows through advanced memory corruption exploitation.
* [MITRE eCTF](https://ectf.mitre.org/) - Annual collegiate "build-then-break" competition where teams harden and then attack each other's firmware on real ARM Cortex-M microcontrollers; open source tooling and insecure reference designs published each year.
* [SecuringHardware.com](https://learn.securinghardware.com/) 💰 - Paid hardware security training courses by Joe Fitz [@securelyfitz](https://x.com/securelyfitz).

### Conference Talks

* [A SpaceX Odyssey: Hacking the Starlink User Terminal](https://www.tuwien.at/en/all-news/news/starlink-gehackt-studierende-der-tu-wien-uebernehmen-die-volle-kontrolle-ueber-die-satellitenantenne) - Chaos Communication Congress (40C3) talk by Georg Felber and Johannes Berndorfer of TU Wien: first remote full-chain exploit against the Starlink user terminal from its local network, chaining eMMC firmware extraction and emulation, a remote code execution flaw, new musl mallocng heap techniques, and a kernel sandbox escape to root; disclosed to SpaceX and fixed before the talk.
* [Behemoth: Hunting UEFI Firmware Vulnerabilities Fast](https://hardwear.io/talks/behemoth-hunting-uefi-firmware-vulnerabilities-across-the-boot-chain/) - Hardwear.io Netherlands 2026 talk by Alejandro Vázquez Vázquez: a Ghidra-based framework that applies EDK2 type information to stripped UEFI binaries and hunts dangerous patterns across DXE drivers, demonstrated against commercial firmware.
* [Bond: Constraint-Directed Fuzzing for Automated Validation of Taint Analysis Results in Linux-based IoT Firmware](https://www.usenix.org/conference/usenixsecurity26/presentation/peng-jiaqian) - USENIX Security 2026 paper by Jiaqian Peng et al.: constraint-directed fuzzing that validates static taint-analysis reports on real IoT devices, confirming 1,349 of 2,776 reports as real vulnerabilities, including 155 previously unknown. Paper only; no public artifact.
* [Breaking HDCP 2.x -- Part 1: Keys in the Firmware](https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html) - Binary Ninja research post by Xusheng Li: an AI-assisted sweep of 814 public monitor firmware images recovered 12 HDCP 2.x receiver identities and private keys spanning 303 models, plus the shared LC128 constant, verified against retail monitors and an FPGA receiver that decrypted protected HDMI video.
* [Breaking Secure USB Thumb Drives with Side-Channel Attacks](https://hardwear.io/talks/breaking-secure-usb-thumb-drives-with-side-channel-attacks/) - Hardwear.io Netherlands 2026 talk: voltage glitching during bootloader execution and against flash-erase suppression, plus cold-boot stepping with an external debugger, extracts the full firmware of an STM32L051-based secure USB drive despite readout protection.
* [Breaking the Root of Trust: Practical Side-Channel Key Extraction from a TPM](https://youtu.be/hk-Yyuh4cM8) - Hardwear.io USA 2026 talk by Roman Korkikian: power side-channel extraction of ECDH private keys from a commercial TPM using a roughly $2,000 measurement setup, plus SPI bus sniffing of vault keys and PCR values.
* [BREAKMEIFYOUCAN!: Exploiting Keyspace Reduction and Relay Attacks in 3DES and AES-Protected NFC Technologies](https://youtu.be/KtDusaUZw5o) - Hardwear.io USA 2026 talk by Nathan Nye and Philippe Teuwen: relay attacks, partial key overwrites, and EEPROM tearing cut the 3DES keyspace of MIFARE Ultralight C tags from 2^112 to 2^28, with similar weaknesses in Ultralight AES and NTAG DNA tags.
* [Bring Your Own Root Of Trust](https://youtu.be/CCvtrR-xPbk) - DEF CON 34 talk by Mickey Shkatov and Jesse Michael: building a roughly $45 FPGA-based SPI TPM that Windows 11 accepts as a platform trust anchor, with code, gateware, and prompts released.
* [Bypassing PQC Signature Verification with Fault Injection](https://hardwear.io/talks/bypassing-pqc-signature-verification-with-fault-injection-dilithium-xmss-sphincs/) - Hardwear.io talk presenting practical voltage fault injection against Dilithium, XMSS, and SPHINCS+ signature verification on bare-metal microcontrollers, forging valid signatures by faulting challenge generation, bit shifts, and checksum validation in open-source PQC libraries.
* [Confusing CNNs on NPUs with LLMs using FI; or, How Much AI Can We Fit?](https://youtu.be/AHzcj1Zbsjo) - Hardwear.io USA 2026 talk by Jasper van Woudenberg and Rajesh Velegalati: fault injection against neural processing units running convolutional neural networks, plus LLM agents that automate and optimize fault-injection campaigns.
* [FATCAT: Fault Injection Attacks Targeting Chip-level Alignment](https://arxiv.org/abs/2611.31129) - arXiv preprint by Peter Horvath et al.: non-invasive electromagnetic fault injection synchronized by an RF side-channel trigger corrupts LPDDR5 memory transactions on NVIDIA Jetson Orin Nano and AGX Thor, removing LLM/VLM refusal behaviour and driving hazardous motion in a robot-arm policy. Paper only; no public artifact.
* [FirmCred: Detecting Authentication Bypass Vulnerabilities in Firmware from Credential Initialization Perspective](https://doi.org/10.1145/3830454.3832575) - ACM CCS 2026 paper by Ziqi Wei et al.: static analysis tracing credential initialization finds weak-credential authentication bypasses, with 92 previously unknown vulnerabilities across 377 firmware images and 25 vulnerability IDs assigned. Paper only; no public artifact.
* [Glucose in the Air: Breaking CGMs Over Bluetooth](https://blog.doyensec.com/2026/12/14/breaking-cgms-over-bluetooth.html) - Doyensec research following a Black Hat Europe 2026 talk: four continuous glucose monitors compared, with two using BLE Just Works pairing and hardcoded global keys enabling unauthenticated pairing, live-reading theft, calibration tampering and SWD firmware extraction.
* [Hacking 5G: From Radio Security to the APIs](https://youtu.be/OXwfEFma7Zw) - Hardwear.io USA 2026 talk by Sébastien Dudek: real-world 5G security assessments from radio encryption failures and null cipher abuse to 5G core API exploitation and CAMARA endpoint vulnerabilities.
* [Hacking Hearts by Reverse Engineering Pacemaker Firmware](https://media.defcon.org/DEF%20CON%2034/DEF%20CON%2034%20villages%20and%20creators/DEF%20CON%2034%20-%20Biohacking%20Village%20-%20Hacking%20Hearts%20by%20Reverse%20Engineering%20Pacemaker%20Firmware%20-%20Panel.mp4) - DEF CON 34 Biohacking Village talk by Marie Moe, Shayan Alinejad, and Kristian Karlsen: reverse engineering the Biotronik pacemaker ecosystem (implant, home monitoring unit, and external programmer), covering firmware extraction from life-critical hardware and the vulnerabilities found.
* [Hardware in the loop: Reverse engineering a VR headset link](https://youtu.be/O41eGitRlek) - Ekoparty 2026 talk by Matias Sebastian Soler: reversing a proprietary 2.4 GHz TDMA protocol with ECDH pairing between a VR headset and its controller, using six nRF52 boards, firmware extraction via glitching, and LLM-assisted analysis validated against real hardware.
* [Hello Again: Exploiting Replay Protected Monotonic Counters to Brute-Force Windows Hello PINs](https://arxiv.org/abs/2611.18126) - ACM CCS 2026 Distinguished Paper: voltage glitching a Winbond SPI flash leaks its RPMC HMAC key while AMD's NV controller skips counter-increment verification, rolling back fTPM lockout state to brute-force a 4-digit Windows Hello PIN in about 40 hours (CVE-2026-43613).
* [Laser Fault Injection on the TROPIC01 Open-Source Secure Element](https://hardwear.io/talks/laser-fault-injection-on-the-tropic01-open-source-secure-element/) - Hardwear.io Netherlands 2026 talk by Charles Christen of Ledger Donjon: precision laser fault injection against Tropic Square's open-source TROPIC01 secure element, loading and running arbitrary firmware even in its fully hardened configuration.
* [Make it Blink: Over-the-Air Exploitation of the Philips Hue Bridge](https://hardwear.io/talks/make-it-blink-over-the-air-exploitation-of-the-philips-hue-bridge/) - Hardwear.io Netherlands 2026 talk presenting Pwn2Own Cork 2025 research: full compromise of the Hue Bridge entirely over the air via a Zigbee heap overflow, exploiting the device's custom memory allocator and weaponized with a ZBOSS stack on an nRF52840 dongle emulating a rogue Zigbee node, with no network access required.
* [Mobilized Immobilizer – Bypassing Motorcycle Security](https://youtu.be/5AIbVJ2FdVI) - Hardwear.io USA 2026 talk by Scott Sheahan: reverse engineering a 2025 Indian Scout Bobber's electronic security architecture and bypassing its immobilizer to start the bike without a key, via CAN bus analysis and protocol exploitation.
* [PANGOLIN: Fuzzing Multilingual IoT Firmware with LLM-Driven Code Analysis](https://www.usenix.org/conference/usenixsecurity26/presentation/jia-zhipeng) - USENIX Security 2026 paper by Zhipeng Jia et al.: LLM-driven analysis of API dispatching and cross-language parameter specs for semantics-aware fuzzing of multilingual IoT firmware, finding 68 previously unknown vulnerabilities, 45 in hidden interfaces. Paper only; no public artifact.
* [Pedal to the Bare Metal: Rehosting and Fuzzing the Tesla Wall Connector to Start a Worm](https://i.blackhat.com/BH-USA-26/Presentations/US-26-Scharnowski-Pedal_to_the_Bare_Metal.pdf) - Black Hat USA 2026 talk by Tobias Scharnowski and Kristian Covic: rehosting and fuzzing the bare-metal FreeRTOS firmware of the Tesla Universal Wall Connector, finding a signature-verification integer bug that enables a wormable exploit chain across EV chargers.
* [Pwning Electric Motorcycles](https://youtu.be/-bNgspi0jgI) - BSides Seattle 2026 talk by Persephone Karnstein and Mitchell Marasch: extracting hardcoded firmware-signing salts and app credentials to flash malicious firmware over Bluetooth and CAN, taking full control of an electric motorcycle's main bike board.
* [Reverse Engineering a Ledger Nano X Hardware Implant](https://youtu.be/WNpW52x-EWY) - Hardwear.io USA 2026 talk by Joe Grand: reverse engineering a real hardware implant found inside a secondhand Ledger Nano X, covering decapsulation, firmware extraction, and RF analysis of a supply-chain attack on a cryptocurrency wallet.
* [ROM Dump Using RE Only: Fully Analytical Method FAME](https://hardwear.io/talks/rom-dump-using-re-only-the-fully-analytical-method-fame-no-fib-no-guesses/) - Hardwear.io Netherlands 2026 talk: optical ROM extraction without FIB or microprobing by imaging every memory layer including decoders and converting the result to simulatable HDL, defeating array scrambling and modelling decryption circuitry.
* [Security Analysis of Bluetooth Channel Sounding: Protocol and Implementations](https://youtu.be/0Qjo3jxokd4) - Hardwear.io USA 2026 talk by Sultan Qasim Khan: security analysis of Bluetooth 6.0 Channel Sounding, covering distance manipulation attacks, Early-Detect Late-Commit and multipath exploits, and vendor implementation resilience.
* [Semantics Over Syntax: Uncovering Pre-Authentication 5G Baseband Vulnerabilities](https://www.usenix.org/conference/usenixsecurity26/presentation/huang-qiqing) - USENIX Security 2026 paper by Qiqing Huang et al.: CONSET extracts specification-level RRC constraints and generates syntactically valid but semantically inconsistent messages, finding 7 previously unknown pre-authentication 5G baseband vulnerabilities (3 high-severity CVEs) across 64 chipset models, with a reproduced public artifact.
* [Supercharging the PicoEMP with Surplus High-Voltage Supplies](https://youtu.be/HpLNbTx07ZM) - Hardwear.io USA 2026 talk by Hash Salehi: boosting the open-source PicoEMP electromagnetic fault injection tool with surplus high-voltage supplies for stronger EMFI pulses.
* [The Flash Chip Doesn't Lie: Firmware Supply-Chain Attacks and a CTF You Can Take Home](https://youtu.be/NTzKB5Gvrh0) - Ekoparty 2026 talk by Daniel Schwendner: how a signed firmware pipeline can ship a backdoored package with every software signal green, with a take-home CTF and the bench-side flash-dump answer.
* [The tooth fairy: Dissecting Qualcomm’s Bluetooth controller](https://hardwear.io/talks/the-tooth-fairy-dissecting-qualcomms-bluetooth-controller/) - Hardwear.io Netherlands 2026 talk reverse-engineering the WCN3990 “Cherokee” and WCN7880 “Brahma” Bluetooth controller firmware, handling proprietary ISA extensions and turning crash-dump and undocumented memory-access mechanisms into firmware-extraction tools.
* [There's A Bug in My Boot! Finding Vulnerabilities in U-Boot](https://youtu.be/GpXBOLCPT9g) - DEF CON 34 Packet Hacking Village talk by Jared Stroud: hardware-in-the-loop, emulation, and native fuzzing approaches for the U-Boot bootloader, including LLM-assisted malformed filesystem generation.
* [Trust Nothing: RTOS Security without Run-Time Software TCB](https://www.usenix.org/conference/usenixsecurity26/presentation/ackermann) - USENIX Security 2026 paper by Eric Ackermann and Sven Bugiel: a token-capability architecture (the Bredi FPGA SoC) plus Skadi, a Zephyr-based RTOS disaggregated into mutually isolated subsystems, leaving no run-time software TCB and treating scheduler, drivers, and peripherals as untrusted.
* [Two NICs, Zero Trust: Pulling Apart a PAC](https://youtu.be/A-V8jzZEZ_8) - DEF CON 34 ICS Village talk by Adam Bromiley and Sam Thorn: firmware analysis and protocol dissection of a programmable automation controller sitting between critical OT trust zones, ending in full compromise at the firmware and application layers.
* [Vulnerabilities That Get Under Your Skin – Targeting Connected Medical Infusion Pumps](https://hardwear.io/talks/vulnerabilities-that-get-under-your-skin-targeting-connected-medical-infusion-pumps/) - Hardwear.io Netherlands 2026 talk on compromising core components of a top-selling connected infusion pump system through previously unknown vulnerabilities, combining firmware reverse engineering, protocol analysis, and extensive emulation of unavailable components, validated in a controlled clinical environment; the manufacturer is anonymized.
* ['We just went with what seemed the best supported': Lessons on Cryptographic Practices in Securing Microcontrollers from Embedded CTFs](https://doi.org/10.1145/3830454.3832681) - ACM CCS 2026 paper by Ma et al.: mixed-methods study of 47 MITRE eCTF firmware submissions and 22 interviews on how practitioners actually select and deploy lightweight cryptography on microcontrollers, with advice for vendors and educators.
* [When Flash Reveals Its Secrets: Advanced Glitching Leveraging Hidden CPU–eMMC Behavior](https://www.youtube.com/watch?v=VBF5ID-3Ve4) - Black Hat Asia 2026 talk by Jie Fu and Shaohua Zhang: correlating CPU electromagnetic leakage with eMMC bus timing localizes the secure-boot signature check on serial-free SoCs, compressing the fault-injection window from seconds to milliseconds for a repeatable bypass.
* [Your Mediatek WiFi Chip's Secrets: Bypassing Firmware Encryption](https://youtu.be/qPOyRYvFbeE) - Hardwear.io USA 2026 talk by Edoardo Mantovani and Daniel Wegemer: defeating MediaTek Wi-Fi firmware encryption across Wi-Fi 6, 6E and 7, from driver analysis and ROM dumping to breaking XOR and AES protections and reversing the CRC32 integrity check.

### Security Assessment and Design Guidance

* [Anti-Crime Ecosystem Research](https://github.com/GainSec/anti-crime-ecosystem-research) ⭐ 255 | 🐛 2 | 📅 2026-09-17 - Independent white paper documenting 51 security findings, 22 with assigned CVEs, across gunshot detection systems, license plate readers, and compute modules.
* [OWASP IoT Security Verification Standard](https://github.com/OWASP/IoT-Security-Verification-Standard-ISVS) ⭐ 165 | 🐛 19 | 🌐 TeX | 📅 2026-08-02 - Open standard of security requirements for IoT ecosystems, spanning hardware platforms, software platforms, communications and user-space applications, for use across design, development and testing.
* [OWASP IoT Security Testing Guide](https://github.com/OWASP/owasp-istg) ⭐ 154 | 🐛 23 | 🌐 Python | 📅 2026-08-02 - Methodology and test catalog for repeatable IoT penetration testing and security assessments.
* [RFSAM](https://github.com/ElectronicCats/RFSAM) ⭐ 8 | 🐛 0 | 🌐 HTML | 📅 2026-12-30 - Radio Frequency Security Assessment Methodology from Electronic Cats and PWNLabs: an open field guide that walks RF assessments from spectrum through signal, link, crypto, attack, and application layers per protocol, with cited verification procedures and worked examples.
* [ENISA Secure by Design and Default Playbook](https://www.enisa.europa.eu/publications/enisa-secure-by-design-and-default-playbook) - Practical guide (v1.0, July 2026) with 22 secure-by-design and secure-by-default playbooks for SME manufacturers of products with digital elements, each with a checklist, minimum evidence and release gate; also published as Markdown under CC BY 4.0.
* [OTA Firmware Updates for Embedded Devices](https://indeema.com/blog/ota-firmware-updates) - Practical design guide to OTA updates on constrained devices: update delivery, secure boot and signature checks, and rollback testing.
* [PSA Certified](https://www.psacertified.org/) - IoT security framework, certification scheme, and developer resources for device, silicon, software, and root-of-trust security.

### Standards and Regulation

* [Hardware Compliance Handbook](https://github.com/Platanor/hardware-compliance-handbook) ⭐ 36 | 🐛 0 | 📅 2026-12-28 - Fact-checked guides to the EU regulations governing hardware and IoT cybersecurity — the Cyber Resilience Act, Radio Equipment Directive, NIS2, and Cybersecurity Act — alongside the full primary texts.
* [Common Criteria](https://www.commoncriteriaportal.org/) - ISO/IEC 15408 security evaluation framework, with the public database of certified products and the protection profiles they were evaluated against.
* [EN 40000-1-1 and EN 40000-1-2](https://www.cencenelec.eu/news-events/news/2026/en-in-the-spotlight/2026-11-19-cra-standards-en-40000-1-1-and-en-40000-1-2) - First European standards supporting the Cyber Resilience Act under standardisation request M/606: Part 1-1 is the EN 40000 vocabulary and Part 1-2 covers cybersecurity principles, product risk management, and lifecycle activities. Obtained through national standards catalogues; neither is yet cited in the Official Journal, so neither gives presumption of conformity.
* [ENISA Technical Advisory for Software Bill of Materials](https://www.enisa.europa.eu/publications/enisa-technical-advisory-for-software-bill-of-materials) - Practical SBOM adoption guidance (October 2026) for SMEs and open-source stewards, covering implementation architecture and data flows, an indicative SBOM threat model, and ecosystem security measures.
* [ETSI EN 303 645](https://www.etsi.org/deliver/etsi_en/303600_303699/303645/02.01.01_60/) - Consumer IoT security baseline of 33 provisions, used as the basis for national schemes in the UK, Singapore, Finland, and Australia.
* [EU Cyber Resilience Act](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act) - Regulation 2024/2847, setting security requirements and vulnerability reporting obligations for products with digital elements sold in the EU.
* [EU Cyber Resilience Act Guidance](https://eur-lex.europa.eu/eli/C/2026/6013/oj/eng) - European Commission guidance C/2026/6013 on applying Regulation (EU) 2024/2847, with 67 worked examples covering scope, free and open-source software, substantial modification, support periods, and Article 14 vulnerability reporting.
* [FIDO Device Onboard (FDO)](https://fidoalliance.org/specs/FDO/FIDO-Device-Onboard-PS-v2.0-20260402/FIDO-Device-Onboard-PS-v2.0-20260402.html) - FIDO Alliance Proposed Standard 2.0 (April 2026) for automatic IoT device onboarding with late binding of device credentials through ownership vouchers and rendezvous servers.
* [FIPS 140-3](https://csrc.nist.gov/pubs/fips/140-3/final) - US federal requirements for cryptographic modules across four security levels, including the embedded single-chip and multi-chip categories.
* [GSMA IoT Security Guidelines](https://www.gsma.com/solutions-and-impact/technologies/internet-of-things/iot-security/iot-security-guidelines/) - Industry guidance covering endpoint, network, and service security across the IoT device lifecycle, endorsed by major mobile operators.
* [ISA/IEC 62443](https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards) - Industrial automation and control systems security series; part 4-2 defines the component-level requirements that apply to embedded devices.
* [Matter](https://csa-iot.org/all-solutions/matter/) - Smart home connectivity standard whose specification mandates device attestation, secure boot, and signed over-the-air updates.
* [NIST IR 8259 Rev. 1](https://csrc.nist.gov/pubs/ir/8259/r1/final) - Foundational Cybersecurity Activities for IoT Product Manufacturers (April 2026): recommended pre- and post-market activities spanning the full IoT product scope, including maintenance, support, and end-of-life considerations; supersedes the 2020 original.
* [NIST IR 8259A](https://csrc.nist.gov/pubs/ir/8259/a/final) - Baseline technical capabilities expected of IoT devices, referenced by US federal procurement under the IoT Cybersecurity Improvement Act.
* [NIST SP 800-193](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-193.pdf) - Platform Firmware Resiliency Guidelines covering firmware protection, corruption detection, and recovery to a known good state.
* [UNECE R155](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A42021X0387) - UN vehicle regulation requiring a certified cybersecurity management system for type approval, mandatory for new EU vehicle types since July 2022.
* [UNECE R156](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A42021X0388) - Companion regulation to R155, requiring a software update management system covering over-the-air updates for the life of the vehicle.

## Other Awesome Lists

List of security lists.

* Domain Specific
  * Automotive
    * [CANbus](https://github.com/iDoka/awesome-canbus) ⭐ 3,655 | 🐛 25 | 📅 2026-11-16 - CAN bus tooling, adapters, protocol documentation, and reverse engineering resources.
    * [CAN IDs](https://github.com/iDoka/awesome-automotive-can-id) ⭐ 1,063 | 🐛 3 | 📅 2026-12-07 - Catalogue of decoded CAN bus identifiers and message formats across vehicle makes and models.
    * [Awesome Automotive Security](https://github.com/hexsecs/awesome-automotive-security) ⭐ 38 | 🐛 6 | 🌐 Python | 📅 2027-01-01 - Vehicle security research covering CAN, ECUs, telematics, and automotive standards.
  * Industrial Control Systems
    * [Awesome ICS/SCADA Writeups](https://github.com/neutrinoguy/awesome-ics-writeups) ⭐ 216 | 🐛 1 | 📅 2025-10-19 - Collection of ICS/SCADA security writeups: exploitation research, vendor blogs, talks, and CTF write-ups covering OT and IIoT.
* Embedded
  * [General Embedded](https://github.com/nhivp/Awesome-Embedded) ⭐ 9,485 | 🐛 78 | 📅 2026-12-19 - Embedded development resources: RTOSes, toolchains, libraries, and hardware platforms.
  * [Connected Things](https://github.com/V33RU/awesome-connected-things-sec) ⭐ 3,605 | 🐛 16 | 📅 2026-12-24 - Security resources for connected devices spanning IoT, automotive, medical, and SCADA, covering hardware, firmware, and radio tooling alongside research write-ups.
  * [Embedded and IoT Security](https://github.com/fkie-cad/awesome-embedded-and-iot-security) ⭐ 2,575 | 🐛 7 | 📅 2023-10-17 - Firmware analysis, emulation, and IoT security research, maintained by Fraunhofer FKIE.
  * [TEE-reversing](https://github.com/enovella/TEE-reversing) ⭐ 1,063 | 🐛 0 | 📅 2026-01-07 - Curated list of public resources for learning to reverse-engineer TEEs and achieve trusted code execution on ARM devices.
  * [Awesome Bluetooth Security](https://github.com/engn33r/awesome-bluetooth-security) ⭐ 626 | 🐛 2 | 📅 2025-10-03 - Bluetooth BR/EDR, LE, and Mesh security resources, including a vulnerability table, conference talks, and tools.
  * [Awesome Hardware Hacking and IoT Security](https://github.com/JoasASantos/Awesome-Hardware-and-IoT-Hacking) ⭐ 434 | 🐛 3 | 📅 2026-12-25 - Curated hardware hacking and IoT security study path covering techniques, tools, firmware analysis, wireless and protocol research, books, papers, and trainings.
  * [Awesome UEFI Security](https://github.com/river-li/awesome-uefi-security) ⭐ 243 | 🐛 1 | 📅 2025-09-04 - Curated collection of UEFI security papers, tools, exploits, talks, and CTF challenges.
  * [Awesome Side-Channel Attacks](https://github.com/phonchi/awesome-side-channel-attack) ⭐ 124 | 🐛 2 | 📅 2025-11-23 - Curated collection of side-channel attack resources spanning tutorials, leakage-assessment papers and datasets, conferences, and analysis tooling.
* General Security
  * [OSINT](https://github.com/jivoi/awesome-osint) ⭐ 32,274 | 🐛 21 | 📅 2026-12-31 - Open source intelligence tooling for reconnaissance across people, infrastructure, and internet-exposed devices.
  * [Hacking](https://github.com/carpedm20/awesome-hacking) ⭐ 17,777 | 🐛 76 | 📅 2024-06-02 - Broad collection of offensive security tools, courses, and reference material.
  * [Security](https://github.com/sbilly/awesome-security) ⭐ 15,302 | 🐛 526 | 📅 2026-01-11 - General-purpose security resources spanning network, host, web, and cryptography.
  * [Malware Analysis](https://github.com/rshipp/awesome-malware-analysis) ⭐ 14,567 | 🐛 26 | 📅 2024-06-07 - Static and dynamic malware analysis tools, sandboxes, and sample sources.
  * [Capture the Flag](https://github.com/apsdehal/awesome-ctf) ⭐ 12,096 | 🐛 77 | 🌐 JavaScript | 📅 2024-07-22 - CTF frameworks, practice platforms, wargames, and write-up archives.
  * [Honeypots](https://github.com/paralax/awesome-honeypots) ⭐ 10,789 | 🐛 26 | 🌐 Python | 📅 2026-12-22 - Deception tooling and honeynets spanning network, application, and industrial protocols.
  * [Android Security](https://github.com/ashishb/android-security-awesome) ⭐ 9,951 | 🐛 15 | 🌐 Makefile | 📅 2026-12-28 - Android reverse engineering, exploitation, and mobile application security tooling.
  * [Incident Response](https://github.com/meirwah/awesome-incident-response) ⭐ 9,726 | 🐛 176 | 📅 2026-11-26 - Digital forensics and incident response tooling, playbooks, and training material.
  * [Application Security](https://github.com/paragonie/awesome-appsec) ⚠️ Archived 🗄️ - Secure development practices, code analysis, and application security testing.
  * [Fuzzing](https://github.com/cpuu/awesome-fuzzing) ⭐ 1,035 | 🐛 2 | 🌐 Python | 📅 2026-12-10 - Fuzzers, harnesses, corpora, and research on automated test generation.
* Meta
  * [awesome](https://github.com/sindresorhus/awesome) ⭐ 562,448 | 🐛 101 | 📅 2026-09-02 - The root Awesome list, indexing curated lists across every topic.
  * [lists](https://github.com/jnv/lists) ⭐ 11,753 | 🐛 39 | 📅 2026-11-05 - Index of curated lists of lists, broader in scope than Awesome itself.

## Contribute

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-01._

# Awesome Embedded Security with stars

[![Validate Markdown](https://github.com/hexsecs/awesome-embedded-security/workflows/Validate%20Markdown/badge.svg)](https://github.com/hexsecs/awesome-embedded-security/actions/workflows/markdown-lint.yml)

A curated list of embedded security tools, resources, and training for firmware analysis, reverse engineering, hardware hacking, and IoT security.

Topics covered include firmware extraction and fuzzing, secure boot and root of trust, side-channel analysis, fault injection, JTAG/SWD debugging, RTOS and TEE security, Bluetooth/BLE, Zigbee, and other wireless protocol security, and software-defined radio (SDR).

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

* [Binwalk](https://github.com/ReFirmLabs/binwalk) ⭐ 14,760 | 🐛 103 | 🌐 Rust | 📅 2026-08-11 - Fast, easy to use tool for analyzing, reverse engineering, and extracting firmware images.
* [UEFITool](https://github.com/LongSoft/UEFITool) ⭐ 5,822 | 🐛 21 | 🌐 C | 📅 2026-12-01 - Viewer and editor for UEFI firmware images, able to parse the volume structure and extract or replace individual modules.
* [LIEF](https://github.com/lief-project/LIEF) ⭐ 5,686 | 🐛 34 | 🌐 C++ | 📅 2026-12-01 - Library to Instrument Executable Formats: parse, modify, and abstract ELF, PE, Mach-O, DEX, and OAT binaries found in firmware images.
* [FLARE-FLOSS](https://github.com/mandiant/flare-floss) ⭐ 4,250 | 🐛 124 | 🌐 Python | 📅 2026-12-01 - FLARE Obfuscated String Solver that automatically extracts obfuscated, encoded, and stack strings from binaries for rapid firmware triage.
* [unblob](https://github.com/onekey-sec/unblob) ⭐ 2,673 | 🐛 49 | 🌐 Python | 📅 2026-12-01 - Fast, accurate firmware extraction engine from ONEKEY supporting 100+ archive, compression, and filesystem formats with fewer false positives than Binwalk. Presented at DEF CON 30.
* [checksec](https://github.com/slimm609/checksec) ⭐ 2,416 | 🐛 5 | 🌐 Go | 📅 2026-10-28 - Go tool reporting binary hardening flags (NX, PIE, RELRO, stack canary, FORTIFY\_SOURCE) on ELF executables extracted from firmware, with JSON and XML output and kernel config auditing; rewritten from the original shell script.
* [OFRAK](https://github.com/redballoonsecurity/ofrak) ⭐ 2,088 | 🐛 162 | 🌐 Python | 📅 2026-11-04 - Binary analysis and modification platform that combines the ability to unpack, analyze, modify, and repack binaries.
* [vmlinux-to-elf](https://github.com/marin-m/vmlinux-to-elf) ⭐ 1,857 | 🐛 14 | 🌐 Python | 📅 2026-11-11 - Recovers a fully analyzable ELF from a raw kernel image by extracting the kernel symbol table (kallsyms).
* [cwe\_checker](https://github.com/fkie-cad/cwe_checker) ⭐ 1,367 | 🐛 33 | 🌐 Rust | 📅 2026-09-28 - Binary analysis tool that checks ELF binaries for violations of Common Weakness Enumerations (CWEs) using abstract interpretation, with cross-architecture support.
* [VulHunt](https://github.com/vulhunt-re/vulhunt) ⭐ 899 | 🐛 2 | 🌐 C++ | 📅 2026-11-09 - Lua-rule-based vulnerability detection framework from Binarly's research team that operates across disassembly, IR, and decompiled code simultaneously, with dedicated UEFI module scanning support.
* [ubi\_reader](https://github.com/onekey-sec/ubi_reader) ⭐ 649 | 🐛 10 | 🌐 Python | 📅 2026-09-13 - Extracts UBI and UBIFS images, the raw-NAND filesystem format that generic carvers handle poorly.
* [sasquatch](https://github.com/devttys0/sasquatch) ⭐ 569 | 🐛 37 | 🌐 Shell | 📅 2023-05-23 - Patched unsquashfs that handles the vendor-modified SquashFS variants common in consumer router firmware; used internally by Binwalk and unblob.
* [moria](https://github.com/nmatt0/moria) ⭐ 482 | 🐛 10 | 🌐 C++ | 📅 2026-12-02 - Identifies files and structures embedded in firmware and IoT images, including filesystems, kernels, bootloaders, archives, and keys, and unpacks most of what it finds, reporting each finding with a byte offset and confidence score.
* [Patcherex2](https://github.com/purseclab/Patcherex2) ⭐ 60 | 🐛 1 | 🌐 Python | 📅 2026-08-25 - Static binary patching framework for x86, ARM, MIPS, and PowerPC, supporting instruction insertion and function replacement in extracted firmware.
* [CERT UEFI Parser](https://github.com/cmu-sei/cert-uefi-parser) ⭐ 40 | 🐛 5 | 🌐 Python | 📅 2026-08-27 - Python tool for inspecting UEFI firmware ROM images and installers, recovering module, phase, protocol, and dependency structure for vulnerability research.
* [argXtract](https://github.com/projectbtle/argXtract) ⚠️ Archived 🗄️ - Statically extracts arguments to SVC calls and HAL functions from stripped ARM Cortex-M BLE firmware without symbol tables, enabling security audits of Nordic and similar binaries. ACSAC 2021.
* [SCOUT](https://github.com/R00T-Kim/SCOUT) ⭐ 14 | 🐛 1 | 🌐 Python | 📅 2026-06-08 - Deterministic firmware analysis pipeline emitting SARIF 2.1, CycloneDX 1.6 + VEX SBOM, and hash-anchored evidence chains; auto-detects Ghidra and runs P-code SSA dataflow taint with 4-tier confidence caps. Pure stdlib (no pip dependencies).
* [Firmware Archaeology Toolset](https://github.com/NozomiNetworks/firmware-archaeology-toolset) ⭐ 0 | 🐛 2 | 🌐 Python | 📅 2026-11-30 - Stateful CLI for finding, retrieving, and analyzing firmware artifacts across vendor sites, web archives, code forges, and registries; presented at DEF CON 2026 IoT Village.
* [Kaitai Struct](https://kaitai.io/) - Declarative language used to describe various binary data structures, laid out in files or in memory: i.e. binary file formats, network stream packet formats, etc.

### Disassemblers/Decompilers

* [REA](https://github.com/morluto/rea) ⭐ 486,519 | 🐛 1,146 | 🌐 TypeScript | 📅 2026-12-02 - Local CLI and MCP frontend for agent-assisted native executable analysis through separately installed Ghidra, Hopper, or IDA, with evidence provenance and explicit limitations.
* [Angr](https://github.com/angr/angr) ⭐ 9,449 | 🐛 813 | 🌐 Python | 📅 2026-12-01 - Platform-agnostic binary analysis framework. Brought to you by the Computer Security Lab at UC Santa Barbara, SEFCOM at Arizona State University, their associated CTF team, Shellphish, the open source community, and @rhelmot.
* [Capstone](https://github.com/capstone-engine/capstone) ⭐ 9,233 | 🐛 355 | 🌐 C | 📅 2026-12-01 - Lightweight multi-platform, multi-architecture disassembly framework. Their target is to make Capstone the ultimate disassembly engine for binary analysis and reversing in the security community.
* [RetDec](https://github.com/avast/retdec) ⭐ 8,676 | 🐛 459 | 🌐 C++ | 📅 2026-05-26 - Retargetable machine-code decompiler from Avast supporting ARM, MIPS, x86, and other architectures common in embedded firmware.
* [Triton](https://github.com/JonathanSalwan/Triton) ⭐ 4,387 | 🐛 48 | 🌐 C++ | 📅 2026-11-11 - Dynamic binary analysis library providing symbolic execution, taint tracking, and an SMT solver interface for x86, ARM, AArch64, and RISC-V.
* [Miasm](https://github.com/cea-sec/miasm) ⭐ 4,031 | 🐛 187 | 🌐 Python | 📅 2026-11-03 - Reverse engineering framework with its own intermediate language, a JIT emulator, and symbolic execution, covering MSP430 and MIPS alongside the usual architectures.
* [BinDiff](https://github.com/google/bindiff) ⭐ 3,258 | 🐛 55 | 🌐 Java | 📅 2026-11-26 - Google's binary diffing engine for comparing two versions of a binary, matching functions across them to locate patched vulnerabilities and port symbols.
* [Keystone](https://github.com/keystone-engine/keystone) ⭐ 2,669 | 🐛 243 | 🌐 C++ | 📅 2026-11-08 - A lightweight multi-architecture assembler framework that complements Capstone.
* [Reko](https://github.com/uxmal/reko) ⭐ 2,645 | 🐛 166 | 🌐 C# | 📅 2026-11-23 - Open-source decompiler with unusually broad architecture coverage, useful for embedded cores that mainstream tools support poorly.
* [BARF](https://github.com/programa-stic/barf-project) ⭐ 1,455 | 🐛 17 | 🌐 Python | 📅 2019-11-24 - A binary analysis and reverse engineering framework with support for ROP gadget search and CFG recovery.
* [Angr Management](https://github.com/angr/angr-management) ⭐ 1,212 | 🐛 246 | 🌐 Python | 📅 2026-12-02 - Multi-architecture binary analysis toolkit, with the capability to perform dynamic symbolic execution (like Mayhem, KLEE, etc.) and various static analyses on binaries. If you'd like to learn how to use it, you're in the right place!
* [Vivisect](https://github.com/vivisect/vivisect) ⭐ 1,004 | 🐛 125 | 🌐 Python | 📅 2026-11-16 - A combined disassembler/static analysis/symbolic execution/debugger framework.
* [HAL](https://github.com/emsec/hal) ⭐ 854 | 🐛 25 | 🌐 C++ | 📅 2026-11-30 - Netlist reverse engineering and manipulation framework that parses FPGA and ASIC netlists into a graph representation for traversal and analysis, with a C++ core and Python bindings.
* [Ghidriff](https://github.com/clearbluejar/ghidriff) ⭐ 829 | 🐛 40 | 🌐 Python | 📅 2026-11-29 - Headless Ghidra patch diffing that runs from the command line and emits Markdown or JSON, making binary diffs practical to automate in CI.
* [dewolf](https://github.com/fkie-cad/dewolf) ⭐ 238 | 🐛 60 | 🌐 Python | 📅 2026-12-02 - Decompiler from Fraunhofer FKIE focused on readable output, built as a Binary Ninja plugin over its medium-level IL.
* [Binary Ninja](https://binary.ninja/) 💰 - Interactive disassembler, decompiler, and binary analysis platform for reverse engineers, malware analysts, vulnerability researchers, and software developers that runs on Windows, macOS, and Linux.
* [Cutter](https://cutter.re/) - Free and Open Source RE Platform powered by Rizini.
* [Ghidra](https://ghidra-sre.org/) - A software reverse engineering (SRE) suite of tools developed by NSA's Research Directorate in support of the Cybersecurity mission.
* [IDA Pro](https://hex-rays.com/ida-pro/) 💰 - Disassembler capable of creating maps of their execution to show the binary instructions that are actually executed by the processor in a symbolic representation (assembly language). Advanced techniques have been implemented into IDA Pro so that it can generate assembly language source code from machine-executable code and make this complex code more human-readable.
* [radare2](https://www.radare.org/n/) - A free/libre toolchain for easing several low level tasks like forensics, software reverse engineering, exploiting, debugging. It is composed by a bunch of libraries (which are extended with plugins) and programs that can be automated with almost any programming language.
* [Rizin](https://rizin.re/) - A free and open-source Reverse Engineering framework, providing a complete binary analysis experience with features like Disassembler, Hexadecimal editor, Emulation, Binary inspection, Debugger, and more.

### Debugging Tools

* [Open OCD](https://github.com/openocd-org/openocd/) ⭐ 2,401 | 🐛 3 | 🌐 C | 📅 2026-12-01 - Provides on-chip programming and debugging support with a layered architecture of JTAG interface and TAP support.
* [Akheron Proxy](https://github.com/rapid7/akheron-proxy) ⭐ 24 | 🐛 0 | 🌐 Python | 📅 2026-07-14 - Python tool that proxies UART traffic between chips on a board, capturing and replaying inter-chip communications with checksum recalculation.
* [assembly-repl](https://github.com/pirate/assembly-repl) ⭐ 7 | 🐛 0 | 🌐 C | 📅 2026-05-13 - Native assembly, LLVM IR, C, C++, and Objective-C REPLs for macOS and Linux.
* [Black Magic Probe](https://codeberg.org/blackmagic-debug/blackmagic) - An open-source JTAG/SWD debugger with embedded GDB server and automatic target detection.
* [Frida](https://frida.re/) - Dynamic instrumentation toolkit for injecting JavaScript or native code into running processes on embedded Linux, Android, iOS, and bare-metal targets.
* [GDB](https://www.sourceware.org/gdb/) - The GNU Project debugger, allows you to see what is going on \`inside' another program while it executes -- or what another program was doing at the moment it crashed.
* [GEF](https://hugsy.github.io/gef/) - Kick-ass set of commands for X86, ARM, MIPS, PowerPC and SPARC to make GDB cool again for exploit dev. It is aimed to be used mostly by exploit developers and reverse-engineers, to provide additional features to GDB using the Python API to assist during the process of dynamic analysis and exploit development.
* [probe-rs](https://probe.rs/) - Modern Rust-based embedded debug toolkit supporting SWD/JTAG with built-in flashing, RTT logging, and GDB server for ARM and RISC-V targets.
* [pyOCD](https://pyocd.io) - An open-source Python library for programming and debugging Arm Cortex-M microcontrollers with cross-platform debug probe support.

### USB Emulation and Fuzzing

* [Facedancer](https://github.com/greatscottgadgets/facedancer) ⭐ 1,044 | 🐛 24 | 🌐 Python | 📅 2026-11-05 - Python framework for emulating, creating, and tampering with USB devices using compatible hardware such as Cynthion or GreatFET.
* [Raw Gadget](https://github.com/xairy/raw-gadget) ⭐ 534 | 🐛 26 | 🌐 C | 📅 2026-01-26 - Linux kernel module exposing a low-level interface to the USB Gadget subsystem for emulating arbitrary USB devices in software; it is what syzkaller uses to fuzz the kernel's USB host stack.
* [umap2](https://github.com/nccgroup/umap2) ⭐ 285 | 🐛 14 | 🌐 Python | 📅 2021-09-30 - Host-side USB security assessment tool from NCC Group that emulates devices to enumerate which classes a host supports, then fuzzes the matching drivers with the Kitty engine.
* [Hydradancer](https://github.com/HydraDancer/hydradancer_fw) ⭐ 25 | 🐛 2 | 🌐 C | 📅 2025-12-10 - Facedancer backend firmware from Quarkslab for the HydraUSB3 board, reaching USB 2.0 High-Speed emulation rates well above the original Facedancer hardware.

### Secure Boot and Firmware Trust

* [MCUboot](https://github.com/mcu-tools/mcuboot) ⭐ 2,221 | 🐛 104 | 🌐 C | 📅 2026-12-02 - Secure bootloader for 32-bit microcontrollers supporting signed images, rollback protection, and measured boot flows.
* [Auditor](https://github.com/GrapheneOS/Auditor) ⭐ 736 | 🐛 53 | 🌐 Java | 📅 2026-11-30 - Hardware-based attestation app for Android that verifies a device's verified boot state and OS integrity from a second device.
* [wolfBoot](https://github.com/wolfSSL/wolfBoot) ⭐ 542 | 🐛 24 | 🌐 C | 📅 2026-12-01 - Portable secure bootloader for 32-bit MCUs using wolfCrypt for image signature verification (Ed25519, ECC, RSA, post-quantum LMS/XMSS), with delta updates, encrypted images, and explicit voltage-glitch countermeasures.
* [rpi-sb-provisioner](https://github.com/raspberrypi/rpi-sb-provisioner) ⭐ 212 | 🐛 45 | 🌐 C++ | 📅 2026-11-30 - Automated provisioning station that programs secure boot and storage encryption on Raspberry Pi devices over USB.
* [Punchboot](https://github.com/jonasblixt/punchboot) ⭐ 96 | 🐛 1 | 🌐 C | 📅 2026-11-29 - Secure bootloader for NXP i.MX systems that verifies signed images in the boot chain, with A/B updates and automatic rollback.
* [meta-raspberrypi-secure](https://github.com/embetrix/meta-raspberrypi-secure) ⭐ 74 | 🐛 0 | 🌐 BitBake | 📅 2026-11-14 - Yocto layer providing a security-hardened baseline for Raspberry Pi images, with a signed boot chain, verified and encrypted storage, runtime integrity checks, and A/B updates.
* [AVB (Android Verified Boot)](https://android.googlesource.com/platform/external/avb/+/master/README.md) - Reference implementation and design guidance for chained trust and verified partitions in embedded Android systems.
* [Trusted Firmware-A](https://trustedfirmware-a.readthedocs.io/en/latest/) - Reference secure-world firmware for Arm A-profile processors, providing the EL3 secure monitor and a Trusted Board Boot chain of trust following Arm's TBBR-CLIENT specification.
* [U-Boot Verified Boot](https://docs.u-boot.org/en/latest/usage/fit/verified-boot.html) - FIT-signature based verified boot support for embedded Linux boot chains.

### Firmware Supply Chain and SBOM

* [Grype](https://github.com/anchore/grype) ⭐ 13,389 | 🐛 492 | 🌐 Go | 📅 2026-12-01 - Vulnerability scanner that consumes SBOMs to identify known CVEs in firmware dependencies.
* [Syft](https://github.com/anchore/syft) ⭐ 10,010 | 🐛 778 | 🌐 Go | 📅 2026-11-27 - SBOM generator for filesystems and artifacts, useful for firmware package/component inventories.
* [Sigstore Cosign](https://github.com/sigstore/cosign) ⭐ 6,496 | 🐛 159 | 🌐 Go | 📅 2026-12-01 - Tooling for keyless signing and verification of firmware/container artifacts in CI/CD pipelines.
* [CVE Binary Tool](https://github.com/ossf/cve-bin-tool) ⭐ 1,818 | 🐛 220 | 🌐 Python | 📅 2026-12-02 - OpenSSF tool that scans binaries directly for 350+ known-vulnerable open source components (OpenSSL, libpng, BusyBox, and more), without requiring a pre-built SBOM; can also generate one from the scan.
* [mithril](https://github.com/nmatt0/mithril) ⭐ 415 | 🐛 4 | 🌐 C++ | 📅 2026-11-12 - Offline static scanner for firmware contents that recovers embedded secrets, SBOMs, CVEs, licenses, and weak or leaked keys from single files or unpacked root filesystems.
* [in-toto](https://in-toto.io/) - Framework for supply chain integrity that records signed provenance steps and enforces layout verification.

### Fuzzing Tools

* [AFL++](https://github.com/AFLplusplus/AFLplusplus) ⭐ 6,921 | 🐛 24 | 🌐 C | 📅 2026-11-27 - A coverage-guided fuzzer with enhanced mutations, QEMU and Unicorn emulation modes, and custom power schedules.
* [honggfuzz](https://github.com/google/honggfuzz) ⭐ 3,417 | 🐛 32 | 🌐 C | 📅 2026-09-25 - A feedback-driven evolutionary fuzzer supporting hardware-based coverage (Intel BTS/PT) and persistent mode for extreme speed.
* [boofuzz](https://github.com/jtpereyda/boofuzz) ⭐ 2,377 | 🐛 101 | 🌐 Python | 📅 2026-09-21 - Actively maintained network protocol fuzzer and the spiritual successor to Sulley, with session management, target monitoring, and protocol graph support.
* [Fuzzowski](https://github.com/nccgroup/fuzzowski) ⭐ 793 | 🐛 13 | 🌐 Python | 📅 2024-01-29 - A network protocol fuzzer based on the Sulley/BooFuzz framework with support for TCP/UDP/SSL protocols.
* [Revizor](https://github.com/microsoft/side-channel-fuzzer) ⭐ 200 | 🐛 2 | 🌐 Python | 📅 2026-11-30 - Model-based relational fuzzer from Microsoft that runs random programs on real x86 CPUs and checks hardware execution traces against speculation contracts to surface Spectre-class side-channel leaks.
* [GDBFuzz](https://github.com/boschresearch/gdbfuzz) ⚠️ Archived 🗄️ - Uses GDB hardware breakpoints as a coverage source for uninstrumented embedded targets — works on any GDB-debuggable MCU with no firmware modification required. Bosch Research / ISSTA 2023.
* [libFuzzer](https://llvm.org/docs/LibFuzzer.html) - In-process, coverage-guided, evolutionary fuzzing engine integrated with LLVM.
* [Peach](https://gitlab.com/peachtech/peach-fuzzer-community) 💰 - A smart fuzzer supporting both generation-based and mutation-based fuzzing via Peach Pit definitions. Community edition is source-available; full product is commercial.

### Language Specific Decompilers

* Java
  * [JADX](https://github.com/skylot/jadx) ⭐ 52,143 | 🐛 478 | 🌐 Java | 📅 2026-11-25 - Dex to Java decompiler.
  * [JD-GUI](https://github.com/java-decompiler/jd-gui) ⭐ 15,238 | 🐛 248 | 🌐 Java | 📅 2024-07-08 - Java decompiler.
* .NET
  * [ILSpy](https://github.com/icsharpcode/ILSpy) ⭐ 27,238 | 🐛 211 | 🌐 C# | 📅 2026-11-30 - .NET Decompiler with support for PDB generation, ReadyToRun, Metadata (\&more) - cross-platform!
  * [dnSpy](https://github.com/dnSpyEx/dnSpy) ⭐ 11,589 | 🐛 149 | 🌐 C# | 📅 2026-11-21 - .NET debugger and assembly editor.
  * [de4dot](https://github.com/de4dot/de4dot) ⚠️ Archived 🗄️ - Deobfuscator and unpacker for .NET binaries. Archived in 2020; the widely referenced de4dot-cex fork is archived as well.

### Security Auditing Frameworks

* [Metasploit](https://github.com/rapid7/metasploit-framework) ⭐ 39,729 | 🐛 590 | 🌐 Ruby | 📅 2026-12-02 - Open source penetration testing framework (BSD licensed) maintained by Rapid7, with modules for exploiting vulnerabilities, scanning, and post-exploitation across embedded Linux and IoT targets.
* [Bjorn](https://github.com/infinition/Bjorn) ⭐ 6,409 | 🐛 65 | 🌐 Python | 📅 2026-07-20 - Network scanning and offensive security tool for the Raspberry Pi with a 2.13-inch e-Paper HAT that discovers hosts, open ports, and exposed services, then runs brute-force and custom attack scripts against them.
* [kernel-hardening-checker](https://github.com/a13xp0p0v/kernel-hardening-checker) ⭐ 2,158 | 🐛 15 | 🌐 Python | 📅 2026-09-19 - Audits Linux kernel Kconfig options and boot parameters against KSPP, CLIP OS, and STIG hardening recommendations; supports ARM, ARM64, x86, and RISC-V. Works in Yocto/OpenEmbedded pipelines.
* [Darkmoon](https://github.com/ASCIT31/Dark-Moon) ⭐ 1,336 | 🐛 6 | 🌐 Python | 📅 2026-11-22 - Open source (GPL-3.0) autonomous AI penetration testing platform covering web, API, Active Directory and Kubernetes surfaces; an LLM orchestrates specialist agents and offensive tools over MCP and proves each finding with a real exploit.
* [IoTGoat](https://github.com/OWASP/IoTGoat) ⭐ 973 | 🐛 3 | 🌐 C | 📅 2025-10-05 - OWASP intentionally insecure firmware for Raspberry Pi and x86 platforms, providing hands-on practice for the OWASP IoT Top 10 vulnerabilities.
* [FwAnalyzer (Firmware Analyzer)](https://github.com/cruise-automation/fwanalyzer) ⭐ 517 | 🐛 3 | 🌐 Go | 📅 2023-10-08 - Tool to analyze (ext2/3/4), FAT/VFat, SquashFS, UBIFS filesystem images, cpio archives, and directory content using a set of configurable rules.
* [OOBscan](https://github.com/runZeroInc/oobscan) ⭐ 93 | 🐛 0 | 🌐 Go | 📅 2026-11-04 - Scanner for out-of-band management devices (BMCs, IP-KVMs, PDUs) that audits IPMI exposure and reproduces the findings of the Black Hat USA 2026 "Lights Out" BMC research.
* [onepct](https://github.com/evanslify/onepct) ⭐ 23 | 🐛 0 | 🌐 Python | 📅 2026-08-06 - Tooling for LLM-assisted vulnerability discovery in IoT and embedded firmware, open-sourced from a Black Hat USA talk: capability graphs that synthesize findings into attack chains, reseeding of findings across context compactions, and schema-validated subagent contracts.
* [IoTPwnBench](https://github.com/Mobile-IoT-Security-Lab/IoTPwnBench) ⭐ 16 | 🐛 0 | 🌐 BitBake | 📅 2026-11-16 - Reproducible benchmark of deliberately vulnerable Yocto firmware images spanning 11 IoT device profiles and 28 CWE classes, each paired with a fixed twin for evaluating security tooling.
* [FirmLens](https://github.com/Srikanth-Rudrarapu/firm-lens) ⭐ 11 | 🐛 0 | 🌐 Python | 📅 2026-10-02 - Research-grade analysis framework for bare-metal ESP32 firmware combining static inspection of partition tables and bootloader metadata with hardware-in-the-loop testing.
* [EXPLIoT](https://pypi.org/project/expliot/) - Framework for security testing and exploiting IoT products and IoT infrastructure. It provides a set of plugins (test cases) which are used to perform the assessment and can be extended easily with new ones.
* [Firmware Analysis and Comparison Tool (FACT)](https://fkie-cad.github.io/FACT_core/) - Automated Firmware Security analysis (Router, IoT, UEFI, Webcams, Drones, …). It is easy to use (web UI), extend (plug-in system) and integrate (REST API).

### Firmware Taint Analysis

* [KARONTE](https://github.com/ucsb-seclab/karonte) ⭐ 434 | 🐛 14 | 🌐 Python | 📅 2021-09-18 - Static analysis tool that tracks untrusted input flows across binary boundaries (shared files, sockets, env vars) in embedded Linux firmware using angr-based inter-binary taint propagation. IEEE S\&P 2020.
* [SaTC](https://github.com/NSSL-SJTU/SaTC) ⭐ 353 | 🐛 27 | 🌐 Python | 📅 2024-12-12 - Anchors taint analysis to string literals shared between web front-end and back-end binaries to pinpoint user-controlled input entry points; found 33 unknown bugs in commercial firmware. USENIX Security 2021.
* [Operation Mango](https://github.com/sefcom/operation-mango-public) ⭐ 105 | 🐛 8 | 🌐 Python | 📅 2026-09-02 - Taint-style static analysis that finds vulnerabilities in binary firmware services by reasoning backward from dangerous sinks, using a technique it calls assumed execution. USENIX Security 2024.
* [EmTaint](https://github.com/kuc001/EmTaint) ⭐ 48 | 🐛 3 | 🌐 Python | 📅 2026-10-27 - Structured symbolic expression-based taint analysis with on-demand alias resolution for embedded Linux firmware; found 151 0-day vulnerabilities across 35 real-world images. ISSTA 2023.

### RTOS Security

* [RT-Thread Security](https://github.com/RT-Thread/rt-thread/security) ⭐ 12,382 | 🐛 467 | 🌐 C | 📅 2026-12-01 - Security resources and vulnerability reporting for RT-Thread IoT OS.
* [wolfSentry](https://github.com/wolfSSL/wolfsentry) ⭐ 63 | 🐛 5 | 🌐 C | 📅 2026-11-06 - Embedded firewall and intrusion detection and prevention engine for RTOS and bare-metal targets, integrating with lwIP and configurable via JSON policies.
* [FreeRTOS Security](https://www.freertos.org/Security/01-Security-overview) - Security features and documentation for FreeRTOS including MQTT over TLS, PKCS#11, and PSA Certified implementation.
* [seL4](https://sel4.systems/) - Formally verified microkernel with machine-checked proofs of functional correctness, integrity, and confidentiality, providing the strongest security guarantees of any production OS kernel.
* [Tock OS](https://www.tockos.org/) - Rust-based embedded OS for microcontrollers designed for security through hardware-enforced memory isolation and a capability-based driver model, targeting Cortex-M and RISC-V platforms.
* [Zephyr Project Security](https://docs.zephyrproject.org/latest/security/index.html) - Security documentation for the Zephyr RTOS including TF-M integration, verified boot, and security testing.

### TEE/Trusted Execution Environments

* [Intel SGX SDK](https://github.com/intel/confidential-computing.sgx) ⭐ 1,463 | 🐛 130 | 🌐 C++ | 📅 2026-08-13 - Open-source Linux SDK and Platform Software for Intel Software Guard Extensions, providing the build/install toolchain for developing and deploying hardware-based memory enclave applications.
* [sgx-step](https://github.com/jovanbulck/sgx-step) ⭐ 482 | 🐛 26 | 🌐 C | 📅 2026-11-10 - Framework for precise single-stepping of SGX enclaves to enable controlled-channel and side-channel attacks.
* [Teaclave TrustZone SDK](https://github.com/apache/teaclave-trustzone-sdk) ⭐ 287 | 🐛 8 | 🌐 Rust | 📅 2026-11-30 - Rust SDK for developing ARM TrustZone trustlets on OP-TEE, with memory-safe APIs for secure-world services.
* [ACE-RISCV](https://github.com/IBM/ACE-RISCV) ⭐ 224 | 🐛 12 | 🌐 Rust | 📅 2026-12-02 - VM-based trusted execution environment for embedded RISC-V systems with a formally verified security monitor.
* [Samsung TrustZone Research Toolkit](https://github.com/quarkslab/samsung-trustzone-research) ⭐ 164 | 🐛 0 | 🌐 Python | 📅 2019-12-16 - Quarkslab's RE toolkit for Samsung Kinibi TrustZone: Ghidra loader for MCLF trustlet binaries, Unicorn-based trustlet emulator for exploit development, and Python bindings for communicating with Trusted Applications.
* [mTower](https://github.com/Samsung/mTower) ⭐ 79 | 🐛 22 | 🌐 C | 📅 2026-12-01 - Trusted execution environment for Cortex-M and RISC-V microcontrollers with GlobalPlatform APIs, designed for size-constrained IoT devices.
* [AMD SEV](https://developer.amd.com/sev/) - Secure Encrypted Virtualization for encrypting VM memory with AMD-V hardware assistance.
* [OP-TEE](https://optee.readthedocs.io/) - Open Source Trusted Execution Environment providing isolation for secure world execution on ARM TrustZone processors.
* [Trusted Firmware-M](https://trustedfirmware-m.readthedocs.io/en/latest/) - Open-source secure firmware for Arm Cortex-M TrustZone systems, providing isolation, secure services, and PSA security APIs.
* [Trusty TEE](https://source.android.com/docs/security/features/trusty) - Trusted Execution Environment used in Android for secure services and keystore.

### Root of Trust and TPM

* [OpenSK](https://github.com/google/OpenSK) ⭐ 3,496 | 🐛 16 | 🌐 Rust | 📅 2026-11-27 - Open-source FIDO2 security key firmware in Rust for embedded targets, implementing the U2F and FIDO2 authenticator standards.
* [tpm2-tss](https://github.com/tpm2-software/tpm2-tss) ⭐ 920 | 🐛 162 | 🌐 C | 📅 2026-11-27 - Reference implementation of the TCG TPM2 Software Stack (TSS2), providing the APIs for key management and attestation.
* [swtpm](https://github.com/stefanberger/swtpm) ⭐ 844 | 🐛 20 | 🌐 C | 📅 2026-12-01 - Libtpms-based software TPM emulator giving each QEMU/libvirt guest its own virtual TPM (1.2 or 2.0), with socket, character device, and CUSE front-ends plus EK and platform certificate tooling.
* [Caliptra](https://github.com/chipsalliance/Caliptra) ⭐ 499 | 🐛 167 | 📅 2026-11-30 - Apache-2.0 silicon root of trust block for datacenter CPUs, GPUs, and DPUs providing DICE identity, measured boot, and attestation; maintained under CHIPS Alliance, with ML-DSA post-quantum signing added in 2.x.
* [wolfTPM](https://github.com/wolfSSL/wolfTPM) ⭐ 351 | 🐛 1 | 🌐 C | 📅 2026-12-01 - Portable TPM 2.0 library designed for embedded use, supporting SPI and I2C TPMs plus a firmware TPM option.
* [TPMGenie](https://github.com/nccgroup/TPMGenie) ⭐ 230 | 🐛 4 | 🌐 C++ | 📅 2021-01-04 - I2C bus interposer for discrete TPMs that intercepts and modifies TPM traffic for vulnerability research.
* [tpm2-algtest](https://github.com/crocs-muni/tpm2-algtest) ⭐ 7 | 🐛 2 | 🌐 C | 📅 2024-12-19 - Tests real TPM 2.0 chips for RNG output quality, key generation timing, algorithm support, and implementation fingerprints across 80+ firmware revisions from 6 vendors. From CRoCS (discoverers of ROCA). CHES 2024.
* [AMD fTPM Security Guidance](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-4011.html) - AMD guidance and security bulletin coverage related to firmware TPM behavior on supported platforms.
* [IBM Software TPM](https://sourceforge.net/projects/ibmswtpm2/) - Software TPM 2.0 emulator for testing and development.
* [Keylime](https://keylime.dev/) - Open source TPM-based remote attestation for cloud and edge.
* [OpenTitan](https://opentitan.org/) - Open-source silicon root of trust project with security-certified hardware designs and commercial-grade IP blocks.
* [TPM 2.0 Reference Implementation](https://trustedcomputinggroup.org/resource-library/) - TPM 2.0 specification and reference software from the TCG.

### OTA Update Security

* [fwupd](https://github.com/fwupd/fwupd) ⭐ 4,249 | 🐛 135 | 🌐 C | 📅 2026-12-02 - System daemon that applies signed firmware updates to peripherals and embedded Linux devices, pulling vendor metadata and payloads from the LVFS and staging updates that must run at boot.
* [Mender](https://mender.io/) - Over-the-air software updater for Linux IoT devices with atomic updates and rollback.
* [RAUC](https://rauc.io/) - Safe and secure firmware update framework for embedded Linux with bundle signing and A/B partitioning.
* [SUIT](https://datatracker.ietf.org/wg/suit/about/) - Software Update for the Internet of Things (SUIT) working group developing manifest-based firmware update architecture.
* [SWUpdate](https://sbabic.github.io/swupdate/) - Linux firmware update agent with image verification and incremental updates.
* [The Update Framework (TUF)](https://theupdateframework.io/) - Framework and specification for securing software-update systems against repository and signing-key compromise.
* [Uptane](https://uptane.org/) - Secure software-update framework and standard for automotive systems, designed to resist compromised infrastructure and vehicle-network attacks.

### IoT Protocol Security

* [wolfSSL](https://github.com/wolfSSL/wolfssl) ⭐ 3,002 | 🐛 205 | 🌐 C | 📅 2026-12-02 - Small, fast, portable TLS implementation for embedded and RTOS targets, with support for TLS 1.3 and DTLS 1.3.
* [KillerBee](https://github.com/riverloopsec/killerbee) ⭐ 853 | 🐛 34 | 🌐 C | 📅 2023-09-12 - IEEE 802.15.4/ZigBee security research framework for capturing, injecting, and analyzing ZigBee network traffic using compatible radio hardware.
* [wolfSSH](https://github.com/wolfSSL/wolfssh) ⭐ 511 | 🐛 9 | 🌐 C | 📅 2026-12-01 - Small, fast, portable SSH library with SCP and SFTP support, built for embedded and RTOS targets.
* [Cotopaxi](https://github.com/Samsung/cotopaxi) ⭐ 364 | 🐛 1 | 🌐 Python | 📅 2024-05-31 - Multi-protocol IoT security testing toolkit from Samsung R\&D covering MQTT, CoAP, AMQP, DTLS, KNX, QUIC, RTSP, SSDP, HTTP/2, gRPC, and more; supports fingerprinting, fuzzing, and known-vulnerability identification across 14 protocols.
* [U-Fuzz](https://github.com/asset-group/U-Fuzz) ⭐ 109 | 🐛 0 | 🌐 C | 📅 2025-07-04 - Universal stateful fuzzer that infers a protocol's state machine from a handful of benign packet captures, then generates crashing test cases; demonstrated against CoAP, Zigbee, and 5G NR.
* [iotaudit](https://github.com/emirmrkaljevic/iotaudit) ⭐ 15 | 🐛 0 | 🌐 Python | 📅 2026-12-02 - Audits smart-home devices on a local network, grading plaintext traffic, open ports, and outbound connections in an HTML report.
* [CoAP Security](https://datatracker.ietf.org/doc/html/rfc7252) - Constrained Application Protocol (CoAP) security with DTLS.
* [libcoap](https://libcoap.net/) - C implementation of CoAP with DTLS support for secure IoT communication.
* [TLS for MQTT](https://mqtt.org/faq/) - Overview of TLS implementation for MQTT brokers and clients.
* [Wireshark MQTT](https://www.wireshark.org/docs/dfref/m/mqtt.html) - Protocol analyzer support for MQTT traffic inspection and security analysis.
* [wolfMQTT](https://www.wolfssl.com/products/wolfmqtt/) - MQTT client library with TLS support optimized for embedded systems.

### Bluetooth and BLE Security

* [GATTacker](https://github.com/securing/gattacker) ⭐ 857 | 🐛 18 | 🌐 JavaScript | 📅 2022-01-31 - BLE MITM tool for intercepting and relaying GATT profiles to test BLE device authentication and data integrity.
* [BtleJuice](https://github.com/DigitalSecurity/btlejuice) ⚠️ Archived 🗄️ - Bluetooth Low Energy MITM proxy framework for real-time interception and manipulation of BLE communications. Archived since 2018; see BtleJack or the WHAD Framework for maintained alternatives.
* [InternalBlue](https://github.com/seemoo-lab/internalblue) ⭐ 795 | 🐛 21 | 🌐 Python | 📅 2024-08-21 - Bluetooth experimentation framework enabling binary patching, LMP injection, and live monitoring of Broadcom/Cypress firmware on commodity devices (iPhone, Samsung Galaxy, Raspberry Pi) without custom hardware.
* [BlueToolkit](https://github.com/sgxgsx/BlueToolkit) ⭐ 753 | 🐛 3 | 🌐 Jupyter Notebook | 📅 2026-08-23 - Modular black-box vulnerability testing framework for Bluetooth Classic and BLE with Recon/Exploit/Report modules covering 40+ public exploits (MITM, RCE, DoS); used to uncover 128 vulnerabilities across 22 vehicles from major automakers. USENIX WOOT 2025.
* [BrakTooth](https://github.com/Matheus-Garbelini/braktooth_esp32_bluetooth_classic_attacks) ⭐ 598 | 🐛 32 | 📅 2024-08-31 - Directed exploit suite for Bluetooth Classic LMP layer vulnerabilities, targeting protocol layers inaccessible from standard host stacks; affected 1,400+ products from Intel, Qualcomm, and Broadcom. USENIX Security 2022.
* [ICE9 Bluetooth Sniffer](https://github.com/mikeryan/ice9-bluetooth-sniffer) ⭐ 455 | 🐛 32 | 🌐 C | 📅 2026-07-29 - Wireshark-compatible all-channel BLE sniffer for bladeRF, with wideband Bluetooth sniffing for HackRF and USRP.
* [BLEeding](https://github.com/sammwyy/BLEeding) ⭐ 452 | 🐛 4 | 🌐 Python | 📅 2025-10-16 - Bluetooth/BLE jamming, signal inhibition, DoS and DeAuth attack.
* [BLE-Security-Attack-Defence](https://github.com/Charmve/BLE-Security-Attack-Defence) ⭐ 360 | 🐛 2 | 🌐 Python | 📅 2024-05-27 - Curated collection of Bluetooth Low Energy attack and defence research, covering tools, papers, and documented vulnerabilities in BLE stacks.
* [WHAD Framework](https://github.com/whad-team/whad-client) ⭐ 354 | 🐛 75 | 🌐 Python | 📅 2026-11-23 - Hardware-agnostic multi-protocol wireless security framework (BLE, Zigbee, Enhanced ShockBurst, ANT) using a cheap nRF52840 dongle as a universal attack radio; foundation for Quarkslab's BLE GATT fuzzer. DEF CON 32 (2024).
* [SweynTooth](https://github.com/Matheus-Garbelini/sweyntooth_bluetooth_low_energy_attacks) ⭐ 345 | 🐛 15 | 🌐 Python | 📅 2021-11-23 - Runnable PoC exploits for 18 BLE link-layer and L2CAP vulnerabilities across TI, NXP, Cypress, Dialog, Microchip, and STMicro SDKs, including full pairing bypass and link-layer overflows. USENIX ATC 2020.
* [WhisperPair](https://github.com/KULeuven-COSIC/WhisperPair) ⭐ 122 | 🐛 3 | 🌐 TypeScript | 📅 2026-09-21 - Official reference implementation and vulnerability verification for the WhisperPair attack (CVE-2025-36911) against Google Fast Pair.
* [FirmXRay](https://github.com/OSUSecLab/FirmXRay) ⭐ 78 | 🐛 0 | 🌐 Java | 📅 2024-10-25 - Ghidra-based static analysis that finds Bluetooth link-layer vulnerabilities in bare-metal Cortex-M firmware built on Nordic and TI BLE SDKs. CCS 2020.
* [Bettercap BLE](https://www.bettercap.org/modules/ble/) - BLE scanning, enumeration, and characteristic read/write module integrated into the bettercap Swiss-army knife framework.
* [nRF Sniffer for Bluetooth LE](https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE) 💰 - Nordic Semiconductor's BLE packet sniffer for capturing and analyzing Bluetooth Low Energy traffic with Wireshark integration. Wireshark plugin is open source; dongle firmware is a closed binary requiring Nordic hardware.

### Zigbee / Z-Wave Security

* [Zigator](https://github.com/akestoridis/zigator) ⭐ 35 | 🐛 4 | 🌐 Python | 📅 2023-07-06 - Security analysis tool for Zigbee and Thread networks, supporting packet capture, selective jamming, and injection.
* [VFuzz](https://github.com/CNK2100/VFuzz-public) ⭐ 15 | 🐛 0 | 🌐 Python | 📅 2025-04-13 - The only dedicated open-source Z-Wave security fuzzer; uses a Field Prioritization Algorithm to mutate protocol-valid frames and assess target encryption capabilities. IEEE Access 2022.
* [Z-Fuzzer](https://github.com/zigbeeprotocol/Z-Fuzzer) ⭐ 10 | 🐛 1 | 🌐 Python | 📅 2023-10-16 - Coverage-guided Zigbee protocol fuzzer using a software simulator with pre-defined peripheral and interrupt configurations; found 6 CVEs in TI Z-Stack. ACM Digital Threats 2022.

### Baseband Security

* [Rayhunter](https://github.com/EFForg/rayhunter) ⭐ 6,102 | 🐛 106 | 🌐 Rust | 📅 2026-12-01 - EFF's open source Rust tool that runs on a cheap mobile hotspot to detect cell-site simulators (IMSI catchers/Stingrays) by monitoring signaling traffic for suspicious behavior like forced 2G downgrades.
* [Open5GS](https://github.com/open5gs/open5gs) ⭐ 2,828 | 🐛 395 | 🌐 C | 📅 2026-12-02 - Open-source 5G core and 4G EPC, used to stand up a controlled network for baseband and cellular protocol testing.
* [QCSuper](https://github.com/P1sec/QCSuper) ⭐ 1,686 | 🐛 120 | 🌐 Python | 📅 2026-10-20 - Captures raw 2G to 5G radio frames from Qualcomm basebands over the Diag protocol, producing PCAPs for analysis in Wireshark.
* [FirmWire](https://github.com/FirmWire/FirmWire) ⭐ 898 | 🐛 20 | 🌐 Python | 📅 2026-08-20 - Full-system emulation platform for Samsung (Shannon) and MediaTek cellular baseband firmware with AFL++ fuzzing integration, a task-injection ModKit, and dynamic debugging support. Found 7 pre-authentication memory corruptions. NDSS 2022.
* [CellGuard](https://github.com/seemoo-lab/CellGuard) ⭐ 447 | 🐛 2 | 🌐 Swift | 📅 2026-10-25 - iOS app that observes baseband packets and flags behaviour suggesting a rogue base station.
* [OsmocomBB](https://github.com/osmocom/osmocom-bb) ⭐ 333 | 🐛 1 | 🌐 C | 📅 2026-10-19 - Free Software GSM baseband (Layer 1-3) implementation for TI Calypso-based phones, replacing proprietary baseband firmware entirely and enabling open research into the GSM air interface.
* [DiagNG](https://github.com/P1sec/DiagNG) ⭐ 30 | 🐛 27 | 🌐 Python | 📅 2026-12-01 - Successor to QCSuper: captures raw 2G to 5G radio frames from Qualcomm basebands over the Diag protocol, with a GUI and CLI producing PCAPs for analysis in Wireshark.

### Firmware Malware Analysis

* [emba](https://github.com/e-m-b-a/emba) ⭐ 3,792 | 🐛 16 | 🌐 Shell | 📅 2026-12-01 - Efficient malware analysis framework for embedded firmware with scanning and reporting.
* [Firmware Analysis Toolkit](https://github.com/attify/firmware-analysis-toolkit) ⭐ 1,642 | 🐛 26 | 🌐 Rust | 📅 2026-12-02 - Automated tool for firmware emulation and vulnerability discovery.
* [Firmware Security Testing](https://github.com/scriptingxss/owasp-fstm) ⭐ 515 | 🐛 6 | 📅 2026-06-08 - OWASP firmware security testing methodology and practical guidance for assessing embedded devices.
* [EMBArk](https://github.com/e-m-b-a/embark) ⭐ 399 | 🐛 13 | 🌐 Python | 📅 2026-11-16 - Enterprise web interface for EMBA providing multi-user scan management, aggregated vulnerability dashboards, and CI/CD integration for continuous firmware security monitoring.
* [FwHunt](https://github.com/binarly-io/fwhunt-scan) ⭐ 250 | 🐛 0 | 🌐 Python | 📅 2025-05-02 - Scanner from Binarly that checks UEFI modules and whole firmware images against YAML rules describing known-vulnerable and backdoored components, built on Rizin and usable as a library.

### Emulation Tools

* [Unicorn Engine](https://github.com/unicorn-engine/unicorn) ⭐ 9,631 | 🐛 284 | 🌐 C | 📅 2026-11-10 - A lightweight multi-architecture CPU emulator framework providing pure CPU emulation for ARM, MIPS, x86, RISC-V, and more.
* [Qiling](https://github.com/qilingframework/qiling) ⭐ 6,206 | 🐛 146 | 🌐 Python | 📅 2026-10-23 - An advanced binary emulation framework supporting cross-platform OS-level emulation for Windows, Linux, Android, BSD, UEFI, and multiple architectures.
* [PANDA](https://github.com/panda-re/panda) ⭐ 2,802 | 🐛 97 | 🌐 C | 📅 2026-11-11 - Platform for Architecture-Neutral Dynamic Analysis with record/replay functionality and LLVM IR translation for whole-system analysis.
* [Firmadyne](https://github.com/firmadyne/firmadyne) ⭐ 2,131 | 🐛 107 | 🌐 Shell | 📅 2024-07-21 - Automated system for emulating and analyzing Linux-based embedded firmware; extracts and boots firmware images in QEMU to enable dynamic vulnerability discovery.
* [FirmAE](https://github.com/pr0v3rbs/FirmAE) ⭐ 978 | 🐛 48 | 🌐 Python | 📅 2026-06-24 - An automated framework for emulation and vulnerability analysis of IoT firmware with an 79% success rate using arbitration techniques.
* [Avatar2](https://github.com/avatartwo/avatar2) ⭐ 586 | 🐛 27 | 🌐 Python | 📅 2025-03-31 - Dynamic analysis orchestration framework for binary firmware that coordinates execution across emulators (QEMU, Unicorn) and real hardware targets.
* [HALucinator](https://github.com/embedded-sec/halucinator) ⭐ 167 | 🐛 3 | 🌐 Python | 📅 2021-10-06 - MCU firmware emulation framework that replaces Hardware Abstraction Layer (HAL) functions with high-level models, enabling full firmware execution without physical hardware.
* [Greenhouse](https://github.com/sefcom/greenhouse) ⭐ 82 | 🐛 8 | 🌐 Python | 📅 2023-11-01 - User-space rehosting of single network services from Linux-based firmware, using a patched QEMU and AFL++ for fuzzing; rehosted 2,841 of 7,140 images from nine vendors. USENIX Security 2023.
* [FirmSolo](https://github.com/BUseclab/FirmSolo) ⭐ 22 | 🐛 2 | 🌐 Python | 📅 2024-07-16 - Reverse-engineers vendor Linux kernel module version magic to load proprietary `.ko` drivers into a compatible kernel for dynamic analysis and fuzzing, unlocking code previously inaccessible to emulators. USENIX Security 2023.
* [Firmenstein](https://github.com/Firmenstein/Firmenstein) ⭐ 6 | 🐛 0 | 🌐 Python | 📅 2026-10-19 - Agent-driven rehosting of Linux firmware services for dynamic analysis, synthesizing API-level interventions to resolve environment dependencies. USENIX Security 2026.
* [Renode](https://renode.io/) - Open-source hardware simulation framework from Antmicro for functional testing and security analysis of embedded firmware without physical hardware.

### MCU Firmware Fuzzing

* [Fuzzware](https://github.com/fuzzware-fuzzer/fuzzware) ⭐ 395 | 🐛 15 | 🌐 Python | 📅 2026-06-27 - Automatically models MMIO peripheral inputs via symbolic execution to enable coverage-guided fuzzing of ARM Cortex-M firmware with no hardware required. Achieves up to 3.25× coverage over prior approaches. USENIX Security 2022.
* [Icicle](https://github.com/icicle-emu/icicle-emu) ⭐ 319 | 🐛 16 | 🌐 Rust | 📅 2026-12-01 - Rust-based grey-box fuzzer with architecture-agnostic coverage instrumentation, notable for supporting **MSP430 and RISC-V** where AFL++ QEMU mode has no coverage. ISSTA 2023.
* [μEmu](https://github.com/MCUSec/uEmu) ⭐ 156 | 🐛 1 | 🌐 Python | 📅 2023-11-20 - Infers peripheral behavior from invalid-access patterns under symbolic execution, then drives AFL-based fuzzing of bare-metal MCU firmware without physical hardware. USENIX Security 2021.
* [SAFIREFUZZ](https://github.com/pr0me/SAFIREFUZZ) ⭐ 130 | 🐛 1 | 🌐 Rust | 📅 2024-12-19 - Rewrites ARM Cortex-M firmware via dynamic binary rewriting to run as a Linux userspace process on ARM servers, achieving \~600× the fuzzing throughput of HALucinator. USENIX Security 2023.
* [DICE](https://github.com/RiS3-Lab/DICE-DMA-Emulation) ⭐ 67 | 🐛 4 | 🌐 C | 📅 2023-10-14 - Automatically identifies and emulates DMA input channels in MCU firmware, enabling fuzzers to exercise DMA-driven code paths that were previously opaque. IEEE S\&P 2021.
* [μAFL](https://github.com/MCUSec/microAFL) ⭐ 50 | 🐛 0 | 🌐 C | 📅 2022-07-15 - Hardware-in-the-loop fuzzer using ARM ETM trace hardware to collect coverage from a real MCU without any firmware instrumentation. Found 8 CVEs in STM32/NXP SDKs. ICSE 2022.

## Hardware Tools

### Hardware Reverse Engineering Multitools

* [ESP32 Bit Pirate](https://github.com/geo-tp/ESP32-Bit-Pirate) ⭐ 6,466 | 🐛 31 | 🌐 C++ | 📅 2026-12-01 - Open-source ESP32 firmware inspired by the Bus Pirate that sniffs and drives I2C, SPI, UART, 1-Wire, JTAG, CAN, and USB from a serial or web-based CLI, with Bluetooth, Wi-Fi, Sub-GHz, and RFID modes alongside.
* [CAN\_Commander](https://github.com/MatthewKuKanich/CAN_Commander) ⭐ 1,098 | 🐛 13 | 🌐 C | 📅 2026-11-15 💰 - Vehicle CAN bus reverse engineering toolkit pairing an ESP32 board with a Flipper Zero app for frame monitoring, DBC decoding, injection, and replay.
* [Tigard](https://github.com/tigard-tools/tigard) ⭐ 912 | 🐛 2 | 📅 2026-10-08 - An FTDI FT2232H-based multi-protocol tool for hardware hacking.
* [Bus Pirate](https://buspirate.com/) - Open source hacker multi-tool that talks to electronic stuff. It's got a bunch of features an intrepid hacker might need to prototype their next project.
* [Glasgow Interface Explorer](https://glasgow-embedded.org/) - Versatile open-source FPGA-based hardware debugging and reverse engineering tool supporting SPI, I2C, UART, JTAG, and custom protocols with a high-level Python API.
* [GreatFET](https://greatscottgadgets.com/greatfet/) - Open-source USB host-side hardware security research platform from Great Scott Gadgets with an expandable neighbor board ecosystem for interfacing with embedded targets.
* [Hydrabus](https://hydrabus.com/) - Open-source multi-protocol hardware hacking tool with support for SPI, I2C, UART, CAN, 1-Wire, and JTAG interfaces, purpose-built for embedded device analysis.

### Hardware Debug Interfaces

* [JTAGulator](https://github.com/grandideastudio/jtagulator) ⭐ 827 | 🐛 4 | 🌐 Propeller Spin | 📅 2026-09-02 - Automates discovery of JTAG, SWD, and UART debug interfaces on unknown PCBs by brute-forcing pin combinations, with sigrok-compatible logic analyzer mode and direct OpenOCD integration for post-discovery exploitation.
* [JTAGenum](https://github.com/cyphunk/JTAGenum) ⭐ 805 | 🐛 14 | 🌐 C++ | 📅 2023-10-30 - Enumerates JTAG pinouts on unknown boards by brute-force testing candidate pin mappings.
* [DirtyJTAG](https://github.com/dirtyjtag/DirtyJTAG) ⭐ 650 | 🐛 10 | 🌐 C | 📅 2026-10-10 - JTAG probe firmware for cheap STM32 boards and ST-Link clones, compatible with UrJTAG, OpenOCD and flashrom.
* [blueTag](https://github.com/Aodrulez/blueTag) ⭐ 493 | 🐛 6 | 🌐 C | 📅 2025-07-12 - JTAGulator alternative for RP2040 boards such as the Raspberry Pi Pico that detects JTAG and SWD pinouts on unknown targets, and doubles as a CMSIS-DAP adapter, flashrom SPI programmer and USB-to-serial bridge.
* [Apollo](https://github.com/greatscottgadgets/apollo) ⭐ 91 | 🐛 10 | 🌐 C | 📅 2026-11-05 - Microcontroller-based FPGA and JTAG programmer from Great Scott Gadgets for programming and debugging FPGA targets.
* [UrJTAG](https://urjtag.sourceforge.io/) - Open-source JTAG toolkit for boundary scan, flash programming, and low-level target interaction.

### USB Protocol Analysis

* [LUNA](https://github.com/greatscottgadgets/luna) ⭐ 1,150 | 🐛 33 | 🌐 Python | 📅 2026-11-17 - FPGA-based USB analysis and development platform from Great Scott Gadgets, enabling USB sniffing, protocol fuzzing, and custom USB peripheral development via Amaranth HDL.
* [usb-rea](https://github.com/emirmrkaljevic/usb-rea) ⭐ 517 | 🐛 0 | 🌐 Python | 📅 2026-12-01 - Infers a device's vendor USB protocol from labelled usbmon or USBPcap captures (commands, value encodings, checksums, handshakes, image streams), linking each finding to the packets behind it, and generates a Python driver and Wireshark dissector.
* [OpenVizsla](https://github.com/openvizsla/ov_ftdi) ⭐ 374 | 🐛 19 | 🌐 HTML | 📅 2023-01-09 - Open hardware USB protocol tracer with an FPGA capture path and host software for sniffing full and high-speed traffic; boards are sold by sysmocom and 3mdeb.
* [Packetry](https://github.com/greatscottgadgets/packetry) ⭐ 301 | 🐛 19 | 🌐 Rust | 📅 2026-11-19 - Great Scott Gadgets' USB 2.0 protocol analysis application, decoding traffic captured live by Cynthion or loaded from pcap files.
* [Cynthion](https://greatscottgadgets.com/cynthion/) - FPGA-based USB research tool and high-speed USB 2.0 protocol analyzer for capturing traffic and experimenting with USB devices.

### Chip-Off and Memory Forensics

* [CHIPSEC](https://github.com/chipsec/chipsec) ⭐ 3,335 | 🐛 41 | 🌐 Python | 📅 2026-12-02 - Platform security assessment framework with firmware and chipset checks relevant to offline dump triage.
* [SNANDer](https://github.com/McMCCRU/SNANDer) ⭐ 401 | 🐛 19 | 🌐 C | 📅 2026-05-20 - CLI programmer for SPI NOR/NAND flash and I2C EEPROMs using the ubiquitous $3 CH341A USB chip, extending it with NAND support beyond what proprietary software provides — the go-to for quick firmware dumps from IoT hardware.
* [NANDO](https://github.com/bbogush/nand_programmer) ⭐ 392 | 🐛 29 | 🌐 C | 📅 2025-04-13 - Open hardware STM32-based parallel NAND flash programmer with chip autodetection, bad block handling, and an extensible chip database; targets the parallel NAND found in older routers, set-top boxes, and automotive ECUs.
* [Flashrom](https://flashrom.org/) - Utility for identifying, reading, writing, and verifying SPI flash chips common in embedded boards.
* [The Sleuth Kit](https://www.sleuthkit.org/sleuthkit/) - File system forensic toolkit for carving and examining recovered NAND/eMMC/UFS image dumps.

### Side-Channel Analysis

* [ChipWhisperer](https://github.com/newaetech/chipwhisperer) ⭐ 1,638 | 🐛 35 | 🌐 C | 📅 2026-12-01 - An open-source toolchain for side-channel power analysis and fault injection attacks with complete hardware and software stack.
* [lascar](https://github.com/Ledger-Donjon/lascar) ⭐ 416 | 🐛 0 | 🌐 Python | 📅 2026-11-27 - Fast Python SCA library from Ledger's hardware wallet security team supporting CPA, DPA, MIA, template attacks, and ML-based attacks with lazy loading for large trace datasets.
* [SCAAML](https://github.com/google/scaaml) ⭐ 210 | 🐛 50 | 🌐 Python | 📅 2026-12-01 - Deep-learning side-channel framework from Google built on TensorFlow, shipping the GPAM attack models and the AES and ECC trace datasets behind its published key-recovery results.
* [rainbow](https://github.com/Ledger-Donjon/rainbow) ⭐ 205 | 🐛 11 | 🌐 Python | 📅 2026-04-02 - Unicorn-based simulator from Ledger's Donjon team for tracing embedded binaries to evaluate side-channel leakage and fault injection resistance without physical hardware; pairs with lascar for the analysis step.
* [Jlsca](https://github.com/Keysight/Jlsca) ⭐ 173 | 🐛 6 | 🌐 Julia | 📅 2022-01-14 - Side-channel analysis toolkit in Julia, geared toward correlation and linear regression attacks over large trace sets.
* [Daredevil](https://github.com/SideChannelMarvels/Daredevil) ⭐ 170 | 🐛 10 | 🌐 C++ | 📅 2022-01-27 - Multi-core correlation power analysis tool supporting higher-order attacks, part of the SideChannelMarvels toolset.
* [screaming\_channels](https://github.com/eurecom-s3/screaming_channels) ⭐ 158 | 🐛 0 | 🌐 C | 📅 2025-06-25 - Attack toolkit and research artifacts for radio side-channels in mixed-signal chips, where leakage from the CPU core is unintentionally mixed onto the device's own radio transmissions and recovered at a distance.
* [scared](https://github.com/eshard/scared) ⭐ 117 | 🐛 1 | 🌐 Python | 📅 2026-10-26 - Industrial-grade side-channel analysis framework from eShard with best-in-class trace processing performance; supports CPA, DPA, TVLA/NICV leakage assessment, and very large trace datasets.
* [pyecsca](https://github.com/J08nY/pyecsca) ⭐ 65 | 🐛 16 | 🌐 Python | 📅 2026-11-09 - Side-channel analysis and reverse engineering toolkit aimed specifically at elliptic curve implementations, where the other tools here are oriented toward AES.
* [SCALE](https://github.com/danpage/scale) ⭐ 49 | 🐛 0 | 📅 2023-09-20 - Side-Channel Attack Lab Exercises providing educational material for learning power analysis attacks with low-cost hardware.

### Fault Injection

* [PicoEMP](https://github.com/newaetech/chipshouter-picoemp) ⭐ 786 | 🐛 23 | 🌐 C | 📅 2024-08-28 - NewAE's open hardware EMFI tool built on a Raspberry Pi Pico and photographic-flash transformer circuit; the community standard entry-level electromagnetic fault injection platform.
* [ga100vfi](https://github.com/kate-land/ga100vfi) ⭐ 340 | 🐛 1 | 📅 2026-11-20 - Voltage-glitch resources for NVIDIA's GA100 GPU: PWMVID control-board hardware, STM32 firmware, register capture and analysis code, and an experiment loop.
* [PicoGlitcher](https://github.com/MKesenheimer/fault-injection-library) ⭐ 225 | 🐛 8 | 🌐 Python | 📅 2026-11-12 - RP2040/RP2350-based voltage glitching platform with 66A crowbar, sub-10ns pulse resolution via PIO sampling, and a high-level Python (`findus`) API for scripting attack campaigns. Validated by SySS Research.
* [Faulty Cat](https://github.com/ElectronicCats/faultycat) ⭐ 203 | 🐛 0 | 📅 2026-11-30 - Low-cost open hardware EMFI tool from Electronic Cats built on an RP2040, offering both electromagnetic and crowbar voltage-glitching fault injection with single-shot and parameter-sweep campaign modes.
* [ChipSHOUTER](https://github.com/newaetech/ChipSHOUTER) ⭐ 199 | 🐛 12 | 📅 2025-10-29 💰 - Benchtop electromagnetic fault injection platform from NewAE with a documented Python API and published schematic; the hardware itself is not open, unlike the PicoEMP derived from it.
* [EM-Fault-It-Yourself](https://github.com/fgsect/EM-Fault-It-Yourself) ⭐ 15 | 🐛 0 | 🌐 C | 📅 2022-12-13 - Motorized XYZ-stage EMFI platform targeting desktop and server SoCs (successfully attacked the AMD Secure Processor), with 2.5µm accuracy, 100mm travel, and a web UI for automated scanning campaigns. IEEE HOST 2022.

### Logic Analyzers

* [LogicAnalyzer](https://github.com/gusmanb/logicanalyzer) ⭐ 5,100 | 🐛 57 | 🌐 Python | 📅 2026-08-23 - Open hardware and software logic analyzer for the RP2040 and RP2350, capturing up to 24 channels at 100 Msps from a Raspberry Pi Pico and daisy-chaining up to five boards.
* [DSView](https://github.com/DreamSourceLab/DSView) ⭐ 1,457 | 🐛 479 | 🌐 Python | 📅 2024-11-05 - GUI for DreamSourceLab's logic analyzers and oscilloscopes, built on the sigrok project.
* [Saleae](https://www.saleae.com/) 💰 - Commercial logic analyzer hardware ($149–$499+) with proprietary software; widely used for decoding SPI, I2C, UART, and other embedded protocols.
* [Sigrok](https://sigrok.org/) - Portable, cross-platform, Free/Libre/Open-Source signal analysis software suite that supports various device types (e.g. logic analyzers, oscilloscopes, and many more).

### NFC and RFID

* [MifareClassicTool](https://github.com/ikarus23/MifareClassicTool) ⭐ 6,586 | 🐛 37 | 🌐 Java | 📅 2026-10-11 - Android app for reading, writing, and analysing MIFARE Classic RFID tags.
* [libnfc](https://github.com/nfc-tools/libnfc) ⭐ 2,007 | 🐛 123 | 🌐 C | 📅 2025-03-05 - Platform-independent NFC library covering ISO14443-A/B, FeliCa, and MIFARE, and the foundation most other NFC tooling builds on.
* [MFOC](https://github.com/nfc-tools/mfoc) ⭐ 1,436 | 🐛 49 | 🌐 C | 📅 2024-07-17 - Nested attack that recovers the remaining MIFARE Classic sector keys once one key is known; pairs with MFCUK.
* [MFCUK](https://github.com/nfc-tools/mfcuk) ⭐ 1,132 | 🐛 40 | 🌐 C | 📅 2024-07-10 - Implementation of the Dark Side attack, recovering a first MIFARE Classic key when none is known.
* [mfoc-hardnested](https://github.com/nfc-tools/mfoc-hardnested) ⭐ 259 | 🐛 18 | 🌐 C | 📅 2024-06-10 - Fork of MFOC adding the hardnested attack, which recovers MIFARE Classic keys from cards with hardened PRNGs that the offline nested attack alone cannot break; works with libnfc-supported readers.
* [NFC\_Apdu\_Spy](https://github.com/Menrix/NFC_Apdu_Spy) ⭐ 12 | 🐛 0 | 🌐 C | 📅 2026-11-21 - Flipper Zero app that emulates an ISO14443-4A tag and logs the APDUs exchanged with a reader, for reverse-engineering NFC device conversations.

### RF Tools (Non-SDR)

* [rtl\_433](https://github.com/merbanan/rtl_433) ⭐ 7,994 | 🐛 117 | 🌐 C | 📅 2026-11-30 - Decoder for over 250 ISM-band device protocols covering sensors, utility meters, TPMS, and remotes, built on cheap RTL-SDR hardware.
* [Proxmark3](https://github.com/RfidResearchGroup/proxmark3) ⭐ 6,293 | 🐛 44 | 🌐 C | 📅 2026-12-02 - Open-source RFID research platform for low-level interaction, analysis, and testing across a wide range of LF and HF tags and systems.
* [ChameleonUltra](https://github.com/RfidResearchGroup/ChameleonUltra) ⭐ 3,299 | 🐛 168 | 🌐 C | 📅 2026-11-11 - Pocket friendly powerful LF and HF emulation & manipulation tool which is based on the open-source project ChameleonMini.
* [Awesome Flipper Zero](https://github.com/RogueMaster/awesome-flipperzero-withModules) ⭐ 2,064 | 🐛 2 | 🌐 C | 📅 2026-11-28 - A collection of Awesome resources for the Flipper Zero device.
* [rfcat](https://github.com/atlas0fd00m/rfcat) ⭐ 635 | 🐛 39 | 🌐 Python | 📅 2026-11-21 - Firmware and Python framework for CC1111-based sub-GHz radio dongles, including the Yard Stick One listed below.
* [PIrateRF](https://github.com/psyb0t/piraterf) ⭐ 293 | 🐛 0 | 🌐 Go | 📅 2026-11-12 - Raspberry Pi Zero W RF signal generator with 12 transmission modes and raw IQ sample replay, controlled from a browser and built on rpitx.
* [PromptZero](https://github.com/xunholy/promptzero) ⭐ 268 | 🐛 0 | 🌐 Go | 📅 2026-11-04 - Natural-language operator for Flipper Zero and ESP32 Marauder that builds, deploys, and runs Sub-GHz, NFC, RFID, IR, BadUSB, and Wi-Fi payloads.
* [Minino](https://github.com/ElectronicCats/Minino) ⭐ 186 | 🐛 2 | 🌐 C++ | 📅 2026-11-30 - Open-hardware ESP32-C6 board for sniffing, communicating with, and attacking BLE, Zigbee, Thread, and Wi-Fi IoT devices.
* [cyber-controller](https://github.com/LxveAce/cyber-controller) ⭐ 105 | 🐛 0 | 🌐 Python | 📅 2026-11-08 - Dashboard for flashing, controlling, and coordinating ESP32 security firmware (Marauder, Bruce, GhostESP), Flipper Zero, and Raspberry Pi hardware from one place.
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

* [PortaPack Mayhem](https://github.com/portapack-mayhem/mayhem-firmware) ⭐ 5,570 | 🐛 157 | 🌐 C | 📅 2026-12-02 - Community firmware for the HackRF PortaPack that turns the radio into a standalone handheld tool with apps for signal analysis, replay, and protocol decoding.
* [SigDigger](https://github.com/BatchDrake/SigDigger) ⭐ 2,955 | 🐛 75 | 🌐 C++ | 📅 2026-02-11 - Real-time signal analyser with FSK, PSK, and ASK demodulation and no GNU Radio dependency, aimed at characterising unknown transmissions.
* [inspectrum](https://github.com/miek/inspectrum) ⭐ 2,554 | 🐛 61 | 🌐 C++ | 📅 2025-12-06 - Offline analyser for captured IQ recordings, with cursors for measuring symbol rates and extracting bits from an unknown modulation.
* [Future SDR](https://www.futuresdr.org/) - Supports Blocks with synchronous or asynchronous implementations for stream-based or message-based data processing.
* [GNU Radio](https://www.gnuradio.org/) - Signal processing framework providing the DSP blocks, scheduler, and flowgraph tooling that most open-source RF analysis and attack tools are built on.
* [Gqrx](https://www.gqrx.dk/) - General-purpose SDR receiver built on GNU Radio and Qt, with a waterfall display and AM/FM/SSB demodulation for surveying unknown spectrum.
* [Maia SDR](https://maia-sdr.org/) - Open-source FPGA-based SDR project focusing on the ADALM Pluto.
* [SDR++](https://www.sdrpp.org/) - Cross-platform SDR receiver with a modular plugin architecture.
* [SDRangel](https://www.sdrangel.org/) - Multi-mode SDR frontend with transmit support and decoders for ADS-B, AIS, DMR, POCSAG, and other protocols encountered in embedded and IoT radio work.

### Wi-Fi Tools

* [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder) ⭐ 13,306 | 🐛 203 | 🌐 C++ | 📅 2026-12-02 - A suite of WiFi/Bluetooth offensive and defensive tools for the ESP32.
* [openwifi](https://github.com/open-sdr/openwifi) ⭐ 4,892 | 🐛 98 | 🌐 C | 📅 2026-11-16 - Open-source IEEE 802.11 Wi-Fi baseband implementation for FPGA and SDR platforms, enabling low-level wireless research and custom access-point builds.
* [GhostESP](https://github.com/GhostESP-Revival/GhostESP) ⭐ 1,204 | 🐛 90 | 🌐 C | 📅 2026-11-16 - ESP-IDF-native Wi-Fi and BLE assessment firmware for ESP32 boards, with live capture streaming to Wireshark, on-device PCAP handling, and wardriving support across a wide range of board targets.
* [wifisting](https://github.com/yslxotwod/wifisting) ⭐ 35 | 🐛 0 | 🌐 C | 📅 2026-10-14 - GTK4 wireless security toolkit for Linux bundling 58 modules across Wi-Fi, Bluetooth, RF, and router/network MITM workflows in one interface.
* [Pwnagotchi](https://pwnagotchi.ai/) - A2C-based “AI” powered by bettercap and running on a Raspberry Pi Zero W that learns from its surrounding WiFi environment in order to maximize the crackable WPA key material it captures.

## Further Learning and Training

* [HardwareAllTheThings](https://github.com/swisskyrepo/HardwareAllTheThings) ⭐ 1,021 | 🐛 1 | 🌐 HTML | 📅 2026-08-09 - Actively maintained hardware and IoT pentesting wiki by swisskyrepo covering fault injection, JTAG/SWD/UART exploitation, firmware dumping, side-channel attacks, and RF attacks with practical tooling references.
* [DVRF](https://github.com/praetorian-inc/DVRF) ⚠️ Archived 🗄️ - Damn Vulnerable Router Firmware: modified Linksys firmware containing intentional MIPS/ARM binary exploitation challenges (buffer overflows, format strings, heap bugs) runnable under QEMU without physical hardware.
* [Embedded-Hacking](https://github.com/mytechnotalent/Embedded-Hacking) ⭐ 235 | 🐛 0 | 🌐 C | 📅 2026-12-01 - Free step-by-step course and PDF book building from bare-metal C on the Raspberry Pi Pico 2 through to reverse engineering the resulting firmware, published lesson by lesson.
* [DVID](https://github.com/Vulcainreo/DVID) ⭐ 229 | 🐛 3 | 🌐 C | 📅 2024-02-12 - Damn Vulnerable IoT Device: open hardware ATmega328p board (Gerbers published) purpose-built for practicing UART extraction, firmware dumping, and Bluetooth sniffing attacks on physical hardware.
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

* [Breaking the Root of Trust: Practical Side-Channel Key Extraction from a TPM](https://youtu.be/hk-Yyuh4cM8) - Hardwear.io USA 2026 talk by Roman Korkikian: power side-channel extraction of ECDH private keys from a commercial TPM using a roughly $2,000 measurement setup, plus SPI bus sniffing of vault keys and PCR values.
* [BREAKMEIFYOUCAN!: Exploiting Keyspace Reduction and Relay Attacks in 3DES and AES-Protected NFC Technologies](https://youtu.be/KtDusaUZw5o) - Hardwear.io USA 2026 talk by Nathan Nye and Philippe Teuwen: relay attacks, partial key overwrites, and EEPROM tearing cut the 3DES keyspace of MIFARE Ultralight C tags from 2^112 to 2^28, with similar weaknesses in Ultralight AES and NTAG DNA tags.
* [Hacking Hearts by Reverse Engineering Pacemaker Firmware](https://media.defcon.org/DEF%20CON%2034/DEF%20CON%2034%20villages%20and%20creators/DEF%20CON%2034%20-%20Biohacking%20Village%20-%20Hacking%20Hearts%20by%20Reverse%20Engineering%20Pacemaker%20Firmware%20-%20Panel.mp4) - DEF CON 34 Biohacking Village talk by Marie Moe, Shayan Alinejad, and Kristian Karlsen: reverse engineering the Biotronik pacemaker ecosystem (implant, home monitoring unit, and external programmer), covering firmware extraction from life-critical hardware and the vulnerabilities found.
* [Pedal to the Bare Metal: Rehosting and Fuzzing the Tesla Wall Connector to Start a Worm](https://i.blackhat.com/BH-USA-26/Presentations/US-26-Scharnowski-Pedal_to_the_Bare_Metal.pdf) - Black Hat USA 2026 talk by Tobias Scharnowski and Kristian Covic: rehosting and fuzzing the bare-metal FreeRTOS firmware of the Tesla Universal Wall Connector, finding a signature-verification integer bug that enables a wormable exploit chain across EV chargers.
* [Reverse Engineering a Ledger Nano X Hardware Implant](https://youtu.be/WNpW52x-EWY) - Hardwear.io USA 2026 talk by Joe Grand: reverse engineering a real hardware implant found inside a secondhand Ledger Nano X, covering decapsulation, firmware extraction, and RF analysis of a supply-chain attack on a cryptocurrency wallet.

### Security Assessment and Design Guidance

* [Anti-Crime Ecosystem Research](https://github.com/GainSec/anti-crime-ecosystem-research) ⭐ 253 | 🐛 2 | 📅 2026-09-17 - Independent white paper documenting 51 security findings, 22 with assigned CVEs, across gunshot detection systems, license plate readers, and compute modules.
* [OWASP IoT Security Verification Standard](https://github.com/OWASP/IoT-Security-Verification-Standard-ISVS) ⭐ 164 | 🐛 19 | 🌐 TeX | 📅 2026-08-02 - Open standard of security requirements for IoT ecosystems, spanning hardware platforms, software platforms, communications and user-space applications, for use across design, development and testing.
* [OWASP IoT Security Testing Guide](https://github.com/OWASP/owasp-istg) ⭐ 148 | 🐛 21 | 🌐 Python | 📅 2026-08-02 - Methodology and test catalog for repeatable IoT penetration testing and security assessments.
* [PSA Certified](https://www.psacertified.org/) - IoT security framework, certification scheme, and developer resources for device, silicon, software, and root-of-trust security.

### Standards and Regulation

* [Hardware Compliance Handbook](https://github.com/Platanor/hardware-compliance-handbook) ⭐ 33 | 🐛 1 | 📅 2026-11-23 - Fact-checked guides to the EU regulations governing hardware and IoT cybersecurity — the Cyber Resilience Act, Radio Equipment Directive, NIS2, and Cybersecurity Act — alongside the full primary texts.
* [Common Criteria](https://www.commoncriteriaportal.org/) - ISO/IEC 15408 security evaluation framework, with the public database of certified products and the protection profiles they were evaluated against.
* [ETSI EN 303 645](https://www.etsi.org/deliver/etsi_en/303600_303699/303645/02.01.01_60/) - Consumer IoT security baseline of 33 provisions, used as the basis for national schemes in the UK, Singapore, Finland, and Australia.
* [EU Cyber Resilience Act](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act) - Regulation 2024/2847, setting security requirements and vulnerability reporting obligations for products with digital elements sold in the EU.
* [FIPS 140-3](https://csrc.nist.gov/pubs/fips/140-3/final) - US federal requirements for cryptographic modules across four security levels, including the embedded single-chip and multi-chip categories.
* [GSMA IoT Security Guidelines](https://www.gsma.com/solutions-and-impact/technologies/internet-of-things/iot-security/iot-security-guidelines/) - Industry guidance covering endpoint, network, and service security across the IoT device lifecycle, endorsed by major mobile operators.
* [ISA/IEC 62443](https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards) - Industrial automation and control systems security series; part 4-2 defines the component-level requirements that apply to embedded devices.
* [Matter](https://csa-iot.org/all-solutions/matter/) - Smart home connectivity standard whose specification mandates device attestation, secure boot, and signed over-the-air updates.
* [NIST IR 8259A](https://csrc.nist.gov/pubs/ir/8259/a/final) - Baseline technical capabilities expected of IoT devices, referenced by US federal procurement under the IoT Cybersecurity Improvement Act.
* [NIST SP 800-193](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-193.pdf) - Platform Firmware Resiliency Guidelines covering firmware protection, corruption detection, and recovery to a known good state.
* [UNECE R155](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A42021X0387) - UN vehicle regulation requiring a certified cybersecurity management system for type approval, mandatory for new EU vehicle types since July 2022.
* [UNECE R156](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A42021X0388) - Companion regulation to R155, requiring a software update management system covering over-the-air updates for the life of the vehicle.

## Other Awesome Lists

List of security lists.

* Domain Specific
  * Automotive
    * [CANbus](https://github.com/iDoka/awesome-canbus) ⭐ 3,596 | 🐛 8 | 📅 2026-11-16 - CAN bus tooling, adapters, protocol documentation, and reverse engineering resources.
    * [CAN IDs](https://github.com/iDoka/awesome-automotive-can-id) ⭐ 1,039 | 🐛 2 | 📅 2026-11-16 - Catalogue of decoded CAN bus identifiers and message formats across vehicle makes and models.
    * [Awesome Automotive Security](https://github.com/hexsecs/awesome-automotive-security) ⭐ 35 | 🐛 4 | 🌐 Python | 📅 2026-12-01 - Vehicle security research covering CAN, ECUs, telematics, and automotive standards.
  * Industrial Control Systems
    * [Awesome ICS/SCADA Writeups](https://github.com/neutrinoguy/awesome-ics-writeups) ⭐ 215 | 🐛 1 | 📅 2025-10-19 - Collection of ICS/SCADA security writeups: exploitation research, vendor blogs, talks, and CTF write-ups covering OT and IIoT.
* Embedded
  * [General Embedded](https://github.com/nhivp/Awesome-Embedded) ⭐ 9,384 | 🐛 41 | 📅 2026-10-10 - Embedded development resources: RTOSes, toolchains, libraries, and hardware platforms.
  * [Connected Things](https://github.com/V33RU/awesome-connected-things-sec) ⭐ 3,585 | 🐛 11 | 📅 2026-10-16 - Security resources for connected devices spanning IoT, automotive, medical, and SCADA, covering hardware, firmware, and radio tooling alongside research write-ups.
  * [Embedded and IoT Security](https://github.com/fkie-cad/awesome-embedded-and-iot-security) ⭐ 2,546 | 🐛 4 | 📅 2023-10-17 - Firmware analysis, emulation, and IoT security research, maintained by Fraunhofer FKIE.
  * [TEE-reversing](https://github.com/enovella/TEE-reversing) ⭐ 1,055 | 🐛 0 | 📅 2026-01-07 - Curated list of public resources for learning to reverse-engineer TEEs and achieve trusted code execution on ARM devices.
  * [Awesome Bluetooth Security](https://github.com/engn33r/awesome-bluetooth-security) ⭐ 626 | 🐛 1 | 📅 2025-10-03 - Bluetooth BR/EDR, LE, and Mesh security resources, including a vulnerability table, conference talks, and tools.
  * [Awesome UEFI Security](https://github.com/river-li/awesome-uefi-security) ⭐ 240 | 🐛 0 | 📅 2025-09-04 - Curated collection of UEFI security papers, tools, exploits, talks, and CTF challenges.
* General Security
  * [OSINT](https://github.com/jivoi/awesome-osint) ⭐ 31,521 | 🐛 3 | 📅 2026-11-29 - Open source intelligence tooling for reconnaissance across people, infrastructure, and internet-exposed devices.
  * [Hacking](https://github.com/carpedm20/awesome-hacking) ⭐ 17,627 | 🐛 72 | 📅 2024-06-02 - Broad collection of offensive security tools, courses, and reference material.
  * [Security](https://github.com/sbilly/awesome-security) ⭐ 15,194 | 🐛 441 | 📅 2026-01-11 - General-purpose security resources spanning network, host, web, and cryptography.
  * [Malware Analysis](https://github.com/rshipp/awesome-malware-analysis) ⭐ 14,483 | 🐛 25 | 📅 2024-06-07 - Static and dynamic malware analysis tools, sandboxes, and sample sources.
  * [Capture the Flag](https://github.com/apsdehal/awesome-ctf) ⭐ 12,042 | 🐛 75 | 🌐 JavaScript | 📅 2024-07-22 - CTF frameworks, practice platforms, wargames, and write-up archives.
  * [Honeypots](https://github.com/paralax/awesome-honeypots) ⭐ 10,704 | 🐛 41 | 🌐 Python | 📅 2026-06-01 - Deception tooling and honeynets spanning network, application, and industrial protocols.
  * [Android Security](https://github.com/ashishb/android-security-awesome) ⭐ 9,873 | 🐛 1 | 🌐 Makefile | 📅 2026-11-30 - Android reverse engineering, exploitation, and mobile application security tooling.
  * [Incident Response](https://github.com/meirwah/awesome-incident-response) ⭐ 9,626 | 🐛 126 | 📅 2026-11-26 - Digital forensics and incident response tooling, playbooks, and training material.
  * [Application Security](https://github.com/paragonie/awesome-appsec) ⭐ 7,161 | 🐛 54 | 🌐 PHP | 📅 2026-11-25 - Secure development practices, code analysis, and application security testing.
  * [Fuzzing](https://github.com/cpuu/awesome-fuzzing) ⭐ 1,029 | 🐛 2 | 🌐 Python | 📅 2026-09-14 - Fuzzers, harnesses, corpora, and research on automated test generation.
* Meta
  * [awesome](https://github.com/sindresorhus/awesome) ⭐ 546,165 | 🐛 102 | 📅 2026-09-02 - The root Awesome list, indexing curated lists across every topic.
  * [lists](https://github.com/jnv/lists) ⭐ 11,694 | 🐛 16 | 📅 2026-11-05 - Index of curated lists of lists, broader in scope than Awesome itself.

## Contribute

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-02._

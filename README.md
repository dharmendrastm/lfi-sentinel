<div align="center">

```
██╗     ███████╗██╗      ███████╗███████╗███╗   ██╗████████╗
██║     ██╔════╝██║      ██╔════╝██╔════╝████╗  ██║╚══██╔══╝
██║     █████╗  ██║█████╗███████╗█████╗  ██╔██╗ ██║   ██║
██║     ██╔══╝  ██║╚════╝╚════██║██╔══╝  ██║╚██╗██║   ██║
███████╗██║     ██║      ███████║███████╗██║ ╚████║   ██║
╚══════╝╚═╝     ╚═╝      ╚══════╝╚══════╝╚═╝  ╚═══╝   ╚═╝
```

# LFI-SENTINEL v3.0
### Advanced Local File Inclusion Framework

![Bash](https://img.shields.io/badge/Language-Bash-green?style=for-the-badge&logo=gnubash)
![Version](https://img.shields.io/badge/Version-3.0.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS-lightgrey?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-DharmendraStm-red?style=for-the-badge)

> ⚠️ **For authorized security testing and educational purposes only.**

</div>

---

## 📖 Table of Contents

- [Features](#-features)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [Usage](#-usage)
- [Modes](#-modes)
- [Options & Flags](#-options--flags)
- [Examples](#-examples)
- [Output Structure](#-output-structure)
- [LFI Signatures Detected](#-lfi-signatures-detected)
- [Disclaimer](#-disclaimer)
- [Author](#-author)

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| 🔍 **Single URL Scan** | Test one URL with full payload list |
| 📋 **Mass URL Scan** | Scan hundreds of URLs from a file |
| 🕷️ **Web Crawler** | Auto-discover injectable URLs on a domain |
| 💉 **Smart Injection** | Inject payloads into every parameter automatically |
| 📦 **Payload Generator** | Generate 60+ ready-to-use LFI payloads |
| 📊 **Progress Bar** | Real-time visual scan progress |
| 🎨 **Colored Output** | Status-coded terminal output (VULN / SAFE / INFO) |
| 📁 **Structured Logging** | Separate files for vulns, crawled URLs, errors, logs |
| 🔇 **Quiet / Verbose Mode** | Control output verbosity |
| 🚫 **Input Validation** | URL format, file existence, integer range checks |

---

## 📋 Requirements

- **OS:** Linux / macOS
- **Shell:** Bash 4.0+
- **Dependencies:**

```bash
curl  grep  sed  awk  python3
```

Install missing deps on Debian/Ubuntu:

```bash
sudo apt install curl grep gawk python3
```

---

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/DharmendraStm/lfi-sentinel.git

# Enter directory
cd lfi-sentinel

# Give execute permission
chmod +x lfi_scanner.sh

# Optional: move to PATH for global use
sudo cp lfi_scanner.sh /usr/local/bin/lfi-sentinel
```

---

## 💻 Usage

```
./lfi_scanner.sh <mode> [options]
```

```
MODES:
  single    Scan a single URL
  mass      Scan multiple URLs from a file
  crawl     Crawl a domain then auto-scan discovered URLs
  smart     Smart per-parameter injection on a URL
  gen       Generate a default payload list
```

---

## 🧩 Modes

### 1. `single` — Single URL Scan
Scans one URL against every payload in your list.
```bash
./lfi_scanner.sh single -u "https://target.com/page.php?file=" -p payloads.txt
```

### 2. `mass` — Mass URL Scan
Reads a file of URLs and tests each against all payloads.
```bash
./lfi_scanner.sh mass -l urls.txt -p payloads.txt -t 20
```

### 3. `crawl` — Crawl + Auto LFI Scan
Spiders the target domain up to specified depth, collects URLs with GET parameters, then scans them all.
```bash
./lfi_scanner.sh crawl -u "https://target.com" -d 3 -p payloads.txt
```

### 4. `smart` — Smart Parameter Injection
Injects each payload into **every GET parameter** of the URL simultaneously.
```bash
./lfi_scanner.sh smart -u "https://site.com/page.php?id=1&lang=en" -p payloads.txt
```

### 5. `gen` — Generate Payload List
Creates a ready-to-use `lfi_payloads.txt` with 60+ payloads covering Linux, Windows, encoding variants, and log poisoning paths.
```bash
./lfi_scanner.sh gen
```

---

## ⚙️ Options & Flags

| Flag | Long Form | Description | Default |
|------|-----------|-------------|---------|
| `-h` | `--help` | Show help message | — |
| `-v` | `--version` | Print version | — |
| `-V` | `--verbose` | Verbose / debug output | off |
| `-q` | `--quiet` | Suppress non-essential output | off |
| `-u` | `--url URL` | Target URL | — |
| `-l` | `--list FILE` | File with list of URLs | — |
| `-p` | `--payloads FILE` | Payload list file | — |
| `-o` | `--output DIR` | Custom output directory | auto |
| `-t` | `--threads N` | Concurrent threads | `10` |
| `-T` | `--timeout N` | Request timeout (seconds) | `8` |
| `-d` | `--depth N` | Crawl depth | `2` |
| — | `--no-color` | Disable colored output | off |
| — | `--no-internet` | Skip internet check | off |

---

## 📌 Examples

```bash
# Quick single test
./lfi_scanner.sh single -u "https://target.com/view.php?page=" -p lfi_payloads.txt

# Mass scan with verbose output and 20 threads
./lfi_scanner.sh mass -l targets.txt -p lfi_payloads.txt -t 20 -V

# Deep crawl + scan (depth 4), custom output folder
./lfi_scanner.sh crawl -u "https://target.com" -d 4 -p lfi_payloads.txt -o my_results

# Smart inject on multi-param URL, quiet mode
./lfi_scanner.sh smart -u "https://site.com/app.php?cat=news&id=5" -p lfi_payloads.txt -q

# Generate payload list first, then scan
./lfi_scanner.sh gen
./lfi_scanner.sh single -u "https://target.com/index.php?file=" -p lfi_payloads.txt

# Disable color for logging to file
./lfi_scanner.sh mass -l urls.txt -p payloads.txt --no-color 2>&1 | tee scan_output.log
```

---

## 📁 Output Structure

Every scan creates a timestamped directory:

```
lfi_results_20250223_143012/
├── vulnerable.txt      ← All confirmed vulnerable URLs + snippets
├── crawled_urls.txt    ← URLs discovered by the crawler
├── scan.log            ← Structured scan log with timestamps
└── errors.log          ← curl / python errors (for debugging)
```

**`vulnerable.txt` sample:**
```
[VULNERABLE] https://target.com/page.php?file=../../../../etc/passwd
  Signature : root:x:
  Timestamp : 2025-02-23T14:30:45+00:00
  Snippet   :
    root:x:0:0:root:/root:/bin/bash
---
```

---

## 🔎 LFI Signatures Detected

The scanner looks for these indicators in HTTP responses:

| Category | Signatures |
|----------|-----------|
| **Linux /etc/passwd** | `root:x:`, `bin:x:`, `daemon:x:`, `nobody:x:` |
| **Windows ini** | `[boot loader]`, `[extensions]`, `[fonts]`, `for 16-bit app support` |
| **PHP Errors** | `PHP Warning`, `include_path`, `open_basedir`, `Warning: include`, `Warning: require`, `failed to open stream` |
| **Path Disclosure** | `No such file or directory`, `DOCUMENT_ROOT`, `PATH_INFO` |

---

## 🧪 Payload Categories (generated by `gen`)

- ✅ Basic Unix paths (`/etc/passwd`, `/etc/shadow`, `/proc/self/environ` …)
- ✅ Directory traversal (`../`, `../../`, up to 15 levels)
- ✅ Null-byte injection (`%00`)
- ✅ URL encoding variants (`%2F`, `%252F`, `....//`)
- ✅ Windows paths (`c:\windows\win.ini`, `../windows/win.ini` …)
- ✅ Web server log paths (Apache, Nginx, auth.log, syslog)
- ✅ PHP config files (`php.ini`, `httpd.conf`, `.env`)

---

## ⚠️ Disclaimer

> This tool is intended **only** for:
> - Authorized penetration testing
> - Bug bounty programs (in scope targets)
> - CTF challenges
> - Security research and education
>
> **Unauthorized use against systems you do not own or have explicit permission to test is illegal and unethical.**
> The author **DharmendraStm** takes no responsibility for any misuse of this tool.

---

## 👤 Author

<div align="center">

**DharmendraStm**

[![GitHub](https://img.shields.io/badge/GitHub-DharmendraStm-black?style=for-the-badge&logo=github)](https://github.com/DharmendraStm)
[![YouTube](https://img.shields.io/badge/YouTube-DharmendraCyberHacks-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/@DharmendraCyberHacks)

*"Hack Ethically. Learn Continuously."*

</div>

---

<div align="center">

Made with ❤️ by **DharmendraStm** &nbsp;|&nbsp; LFI-SENTINEL v3.0

</div>

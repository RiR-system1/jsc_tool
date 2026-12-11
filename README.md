<div align="center">

# 🔥 JSC Decryptor Tool

### The All-in-One Command-Line Toolkit — **80 Built-in Systems**

*Decrypt `.jsc` game scripts, process files, encode & hash data, and inspect websites — all from one clean terminal menu.*

<br>

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Termux-blueviolet?style=for-the-badge)
![Systems](https://img.shields.io/badge/Systems-80-orange?style=for-the-badge)
![Interface](https://img.shields.io/badge/Interface-CLI-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

<br>

[**Features**](#-features) •
[**Installation**](#-installation) •
[**Usage**](#-usage) •
[**All 80 Systems**](#-all-80-systems) •
[**Examples**](#-examples) •
[**FAQ**](#-faq) •
[**Contributing**](#-contributing)

</div>

---

## 📖 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Preview](#-preview)
- [Installation](#-installation)
- [Usage](#-usage)
- [All 80 Systems](#-all-80-systems)
- [Examples](#-examples)
- [Project Architecture](#-project-architecture)
- [Requirements](#-requirements)
- [Important Notes & Limitations](#-important-notes--limitations)
- [Legal Disclaimer](#-legal-disclaimer)
- [FAQ](#-faq)
- [Contributing](#-contributing)
- [Credits](#-credits)
- [License](#-license)

---

## 🌟 About

**JSC Decryptor Tool** is a single-file Python application with a colorful, menu-driven terminal interface.
Its main purpose is to **decrypt `.jsc` files** (XXTEA-encrypted, optionally GZIP-compressed JavaScript bytecode/script files commonly found in games built with Cocos2d-x), but it also ships with **79 additional utilities** so you never need to switch between different tools.

Everything is organized into **80 independent "systems"**, each reachable by typing its number in the main menu.

> 💡 **Why this tool?**
> One script. One menu. Zero complicated setup. Only **one** external dependency (`xxtea`) — everything else uses Python's standard library.

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🔓 | **JSC Decryption** | Decrypt `.jsc` files with an XXTEA key and auto-decompress GZIP data |
| 🔐 | **Crypto Utilities** | File lock/unlock, text encryption (XXTEA), XOR cipher, ROT13, ROT47 |
| 🧮 | **Encoding & Hashing** | Base64, HEX, URL encode/decode and hash generation |
| 📁 | **File Management** | Read, write, copy, move, rename, delete, split, merge, patch, zip, backup |
| 🔍 | **File Analysis** | Compare files, find duplicates, count lines/words/characters, view attributes |
| 🌐 | **Web Inspection** | Status, headers, title, meta tags, links, images, emails, phones, CSS, JS |
| 🛰️ | **Network Tools** | DNS lookup, IP lookup, SSL check, subdomain finder, port scanner |
| 🔄 | **Data Converters** | XML ⇄ JSON, CSV ⇄ JSON |
| 📦 | **Code Minifiers** | HTML / CSS / JS minify and HTML beautify |
| 🎨 | **Beautiful CLI** | Colorful ANSI interface with emoji icons and a boxed menu |

---

## 🖼️ Preview

```text
======================================================================
   🔥  JSC DECRYPTOR  •  80 SYSTEMS  🔥
======================================================================
     Systems 1-50: File & Crypto • Systems 51-80: Web Tools

╔══════════════════════════════════════════════════════════════════════╗
║   1. JSC Decrypt     2. File Lock      3. File Unlock    4. Text Encrypt
║   5. Text Decrypt    6. Hash Generate  7. Base64 Encode  8. Base64 Decode
║   9. JSON Format    10. File Reader   11. File Writer   12. File Copy
║                                  . . .
║  77. HTML Minify    78. HTML Beautify 79. CSS Minify    80. JS Minify
║   0. Exit
╚══════════════════════════════════════════════════════════════════════╝

👉 Enter system number (0 to exit):
```

---

## 🚀 Installation

### 1️⃣ Prerequisites

- **Python 3.8** or newer — [Download Python](https://www.python.org/downloads/)
- **pip** (comes with Python)
- A terminal that supports ANSI colors (Windows Terminal, PowerShell, CMD on Windows 10+, any Linux/macOS terminal, Termux)

### 2️⃣ Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

### 3️⃣ Install the dependency

```bash
pip install xxtea
```

> 🪟 **Windows note:** if `pip install xxtea` fails because of a missing C compiler, install the
> [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and try again.
>
> 📱 **Termux (Android) note:**
> ```bash
> pkg update && pkg install python clang
> pip install xxtea
> ```

### 4️⃣ Run the tool

```bash
python jsc_tool.py
```

On Linux / macOS you may need to use `python3`:

```bash
python3 jsc_tool.py
```

---

## 🎮 Usage

1. Launch the program: `python jsc_tool.py`
2. The main menu appears with all 80 systems.
3. Type the **number** of the system you want and press **Enter**.
4. Follow the on-screen prompts.
5. Press **Enter** to return to the main menu.
6. Type **`0`** to exit.

### 🔓 Quick start — decrypting a `.jsc` file

```text
👉 Enter system number (0 to exit): 1

📂 JSC Decrypt System
========================================

[?] .jsc file path: ./game/main.jsc
[?] Encryption key: your-secret-key
[?] Output name: main_decrypted.js

✅ GZIP decompressed
✅ Saved: main_decrypted.js
```

> If you leave **Output name** empty, the result is saved as `decrypted_output.js`.

---

## 🧰 All 80 Systems

### 🔐 Group 1 — Crypto & Encoding (1 – 8, 20 – 26)

| # | System | What it does |
|:-:|---|---|
| 1 | **JSC Decrypt** | Decrypts a `.jsc` file using an XXTEA key; auto-decompresses GZIP output |
| 2 | **File Lock** | Encrypts any file with a password (SHA-256-derived XOR key) → `<file>.locked` |
| 3 | **File Unlock** | Restores a locked file using the same password → `<file>.unlocked` |
| 4 | **Text Encrypt** | Encrypts text with XXTEA and outputs Base64 |
| 5 | **Text Decrypt** | Decrypts Base64 XXTEA text with the key |
| 6 | **Hash Generate** | Generates hashes of a given text |
| 7 | **Base64 Encode** | Text → Base64 |
| 8 | **Base64 Decode** | Base64 → Text |
| 20 | **URL Encode** | Percent-encodes a string |
| 21 | **URL Decode** | Decodes a percent-encoded string |
| 22 | **HEX Encode** | Text → hexadecimal |
| 23 | **HEX Decode** | Hexadecimal → text |
| 24 | **ROT13** | ROT13 cipher |
| 25 | **ROT47** | ROT47 cipher |
| 26 | **XOR Cipher** | Symmetric XOR cipher with a custom key |

### 📁 Group 2 — File Operations (9 – 17, 31 – 49)

| # | System | What it does |
|:-:|---|---|
| 9 | **JSON Format** | Pretty-prints JSON |
| 10 | **File Reader** | Displays a file's content |
| 11 | **File Writer** | Writes text into a file |
| 12 | **File Copy** | Copies a file |
| 13 | **File Move** | Moves a file |
| 14 | **File Delete** | Deletes a file |
| 15 | **Create Folder** | Creates a new directory |
| 16 | **File Size** | Shows the size of a file |
| 17 | **File Exists** | Checks whether a path exists |
| 31 | **File Rename** | Renames a file |
| 32 | **Attribute** | Shows file attributes / metadata |
| 33 | **Dir List** | Lists the contents of a directory |
| 34 | **Duplicate Finder** | Finds duplicate files |
| 35 | **File Compare** | Compares two files |
| 36 | **Line Count** | Counts lines in a file |
| 37 | **Word Count** | Counts words in a file |
| 38 | **Char Count** | Counts characters in a file |
| 39 | **Reverse Str** | Reverses a string |
| 40 | **Reverse File** | Reverses a file's content |
| 41 | **File Embed** | Embeds one file inside another |
| 42 | **File Extract** | Extracts an embedded file |
| 43 | **Zip File** | Creates a ZIP archive |
| 44 | **Unzip File** | Extracts a ZIP archive |
| 45 | **File Merge** | Merges multiple files into one |
| 46 | **File Split** | Splits a file into parts |
| 47 | **File Patch** | Patches bytes inside a file |
| 48 | **Backup** | Creates a backup copy of a file |
| 49 | **Restore Backup** | Restores a file from its backup |

### 🛠️ Group 3 — Utilities (18, 19, 27 – 30, 50)

| # | System | What it does |
|:-:|---|---|
| 18 | **Random String** | Generates a random string |
| 19 | **Password Gen** | Generates a random password |
| 27 | **Calculator** | Evaluates math expressions |
| 28 | **Date Time** | Shows the current date and time |
| 29 | **Timer** | Countdown timer |
| 30 | **Stopwatch** | Simple stopwatch |
| 50 | **System Info** | OS, platform, working directory, Python version, disk space |

### 🌐 Group 4 — Website Tools (51 – 62)

| # | System | What it does |
|:-:|---|---|
| 51 | **Website HTTP** | Fetches a site over HTTP |
| 52 | **Website HTTPS** | Fetches a site over HTTPS |
| 53 | **Website Status** | Shows the HTTP status code |
| 54 | **Website Headers** | Prints the HTTP response headers |
| 55 | **Website Title** | Extracts the page `<title>` |
| 56 | **Meta Tags** | Extracts `<meta>` tags |
| 57 | **Extract Links** | Lists all links on a page |
| 58 | **Extract Images** | Lists all images on a page |
| 59 | **Extract Emails** | Finds email addresses on a page |
| 60 | **Extract Phone** | Finds phone numbers on a page |
| 61 | **Extract CSS** | Lists CSS resources |
| 62 | **Extract JS** | Lists JavaScript resources |

### 🛰️ Group 5 — Network & Online Services (63 – 72)

| # | System | What it does |
|:-:|---|---|
| 63 | **Domain Info** | Basic information about a domain |
| 64 | **IP Lookup** | Resolves a domain to its IP address |
| 65 | **SSL Check** | Inspects a site's SSL/TLS certificate |
| 66 | **DNS Lookup** | Resolves DNS records / addresses |
| 67 | **WHOIS** | Resolves the domain and gives a link to an online WHOIS lookup |
| 68 | **Subdomain** | Checks ~26 common subdomains (`www`, `mail`, `dev`, `admin`, …) |
| 69 | **Port Scanner** | Checks ports `80, 443, 21, 22, 25, 3306, 8080` |
| 70 | **Website Screenshot** | Gives a ready-to-open screenshot service link |
| 71 | **URL Shortener** | Gives ready-to-open shortener service links |
| 72 | **QR Code** | Gives a ready-to-open QR code image link |

### 🔄 Group 6 — Converters & Minifiers (73 – 80)

| # | System | What it does |
|:-:|---|---|
| 73 | **XML to JSON** | Converts XML to JSON |
| 74 | **JSON to XML** | Converts JSON to XML |
| 75 | **CSV to JSON** | Converts CSV (file or pasted data) to JSON |
| 76 | **JSON to CSV** | Converts a JSON array to CSV |
| 77 | **HTML Minify** | Removes comments & whitespace from HTML |
| 78 | **HTML Beautify** | Adds line breaks to make HTML readable |
| 79 | **CSS Minify** | Compresses CSS |
| 80 | **JS Minify** | Basic JavaScript minification |

---

## 💡 Examples

### 🔒 Lock and unlock a file

```text
👉 2                                   # File Lock
File path: secret.txt
Set password: MyStrongPass123
✅ File locked: secret.txt.locked

👉 3                                   # File Unlock
Locked file path: secret.txt.locked
Password: MyStrongPass123
✅ Unlocked: secret.txt.unlocked
```

### 🔐 Encrypt and decrypt text (XXTEA)

```text
👉 4
Enter text: Hello World
Key: mykey
✅ Encrypted: <base64-output>

👉 5
Encrypted text: <base64-output>
Key: mykey
✅ Decrypted: Hello World
```

### 🌐 Check a website

```text
👉 53
Enter website URL: example.com
✅ Status: 200
```

### 🔄 Convert CSV to JSON

```text
👉 75
Enter CSV file path or data: users.csv
✅ Converted:
[
  { "name": "Ali", "age": "25" },
  { "name": "Sara", "age": "30" }
]
```

---

## 🏗️ Project Architecture

The tool follows a clean **Dispatcher Pattern**: a dictionary maps each menu number to a function, and the main loop simply looks up and runs the chosen system.

```text
┌──────────────────────────┐
│        main()            │   ← infinite menu loop
└────────────┬─────────────┘
             │  user types a number
             ▼
┌──────────────────────────┐
│   systems = { '1': ... } │   ← dictionary dispatcher
└────────────┬─────────────┘
             │
   ┌─────────┴──────────┐
   ▼                    ▼
Systems 1 – 50      Systems 51 – 80
File & Crypto       Web Tools & Online Services
```

```text
📦 repository
 ┣ 📜 jsc_tool.py      # The complete tool (all 80 systems)
 ┗ 📜 README.md        # This documentation
```

**Adding your own system is easy:**

```python
# 1) write a function
def system_81_my_tool():
    print("\n\033[1;36m⭐ My New Tool\033[0m")
    value = input("Enter something: ").strip()
    print(f"✅ You entered: {value}")

# 2) register it inside main() -> systems = { ... }
'81': system_81_my_tool,

# 3) add it to print_menu() so it appears in the menu
```

---

## 📋 Requirements

| Requirement | Version | Purpose |
|---|---|---|
| **Python** | 3.8+ | Runtime |
| **xxtea** | latest | XXTEA encryption/decryption (systems 1, 4, 5) |

Everything else (`gzip`, `hashlib`, `base64`, `json`, `urllib`, `socket`, `ssl`, `zipfile`, `shutil`, `re`, …) is part of Python's **standard library**.

You can also create a `requirements.txt`:

```text
xxtea
```

```bash
pip install -r requirements.txt
```

---

## ⚠️ Important Notes & Limitations

- 🔑 **You must know the encryption key** to decrypt a `.jsc` file. This tool does **not** crack or guess keys.
- 🔒 **File Lock (system 2)** uses a simple XOR cipher derived from a SHA-256 password hash. It is great for casual protection, but it is **not** a replacement for professional encryption such as AES.
- 🧮 **Calculator (system 27)** evaluates the expression you type. Only enter expressions you trust.
- 🌍 **Systems 67, 70, 71, 72** do not call an online API directly — they resolve what they can locally and print helpful **links** to online services.
- 🗜️ **Minifiers (77, 79, 80)** are *basic*, regex-based tools. For production builds, use dedicated minifiers.
- 📡 **Web tools (51 – 66)** require an active internet connection.
- 🗑️ **File Delete (system 14)** and **File Patch (system 47)** modify data — keep backups (use system 48).

---

## 🛡️ Legal Disclaimer

This project is provided **for educational purposes, personal use, research and interoperability**.

- Only decrypt, modify or analyze files that **you own** or have **explicit permission** to work with.
- Only use the **Port Scanner**, **Subdomain Finder** and other network tools on systems **you own or are authorized to test**. Unauthorized scanning may be illegal in your country.
- The author(s) take **no responsibility** for misuse of this software or for any damage or data loss caused by using it.

**You are solely responsible for how you use this tool.**

---

## ❓ FAQ

<details>
<summary><b>What is a <code>.jsc</code> file?</b></summary>
<br>
A <code>.jsc</code> file is a compiled/encrypted JavaScript file, typically used by games built with the Cocos2d-x engine. It is usually encrypted with XXTEA and may be GZIP-compressed.
</details>

<details>
<summary><b>Where do I get the encryption key?</b></summary>
<br>
The key is defined by the application/game developer. This tool cannot discover it for you — you must already have it.
</details>

<details>
<summary><b>I get "ModuleNotFoundError: No module named 'xxtea'"</b></summary>
<br>
Install the dependency with <code>pip install xxtea</code>. If you have multiple Python versions, try <code>python3 -m pip install xxtea</code>.
</details>

<details>
<summary><b>The colors look broken in my terminal</b></summary>
<br>
Use a terminal with ANSI color support: Windows Terminal, PowerShell, or any modern Linux/macOS terminal. Old Windows CMD versions may not render colors and emoji correctly.
</details>

<details>
<summary><b>"Decryption failed!" — what now?</b></summary>
<br>
The most common reasons are a wrong key, a file that is not XXTEA-encrypted, or a file that has extra header bytes. Double-check your key and file.
</details>

<details>
<summary><b>Does it work on Android?</b></summary>
<br>
Yes! Install <b>Termux</b>, then follow the Termux instructions in the <a href="#-installation">Installation</a> section.
</details>

---

## 🤝 Contributing

Contributions, bug reports and feature requests are welcome!

1. 🍴 **Fork** the repository
2. 🌿 Create your feature branch: `git checkout -b feature/amazing-feature`
3. 💾 Commit your changes: `git commit -m "Add amazing feature"`
4. 📤 Push to the branch: `git push origin feature/amazing-feature`
5. 🔁 Open a **Pull Request**

**Ideas for future improvements:**

- [ ] Command-line arguments (non-interactive mode)
- [ ] Batch decryption of whole folders
- [ ] Stronger file encryption (AES)
- [ ] Safer expression parser for the calculator
- [ ] Multi-threaded port scanner & larger subdomain wordlist
- [ ] Config file and logging
- [ ] Multi-language interface

---

## 🙏 Credits

- 🧠 **Original `.jsc` decryption logic:** [Bartłomiej Duda](https://github.com/bartlomiejduda)
- 🎨 **UI & Systems:** Community
- 🔐 **XXTEA library:** [`xxtea`](https://pypi.org/project/xxtea/) on PyPI

---

## 📜 License

This project is released under the **MIT License**.
Replace this section with your own license text, or add a `LICENSE` file to the repository.

---

<div align="center">

### ⭐ If you like this project, please give it a star! ⭐

Made with ❤️ and Python 🐍

**[⬆ Back to top](#-jsc-decryptor-tool)**

</div>

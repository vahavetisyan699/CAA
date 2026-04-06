# CAA_E_V

# ProtectUSB 

A simple command-line tool to encrypt and decrypt files on USB drives using C++17 (Windows only).

---

##  Features

* AES-256 encryption (Windows BCrypt API)
* Optional file compression
* Multi-threaded processing
* USB drive detection
* Encrypt/decrypt entire drives or single files

---

## Requirements

* Windows 10+
* Visual Studio 2022
* x64 platform

---

## Build

1. Open `Lab5.sln` in Visual Studio
2. Select **Release | x64**
3. Build (Ctrl + Shift + B)

---

##  Usage

```bash
protectusb [command] [path] [options]
```

### Commands

* `scan` → detect USB drives
* `protect <path>` → encrypt files
* `unprotect <path>` → decrypt files
* `encrypt <file>` → encrypt one file
* `decrypt <file>` → decrypt one file
* `info <path>` → show drive info

### Options

* `--compress` → compress before encryption
* `--parallel` → faster processing
* `--key-file <path>` → read key from file

---

##  Examples

```bash
protectusb scan
protectusb protect D:\
protectusb protect D:\ --compress --parallel
protectusb encrypt file.txt
protectusb decrypt file.txt.encrypted
```

---

##  Structure

* `src/` → source code
* `.sln / .vcxproj` → project files

---

##  Notes

* Uses AES-256-CBC encryption
* Each file has a unique IV
* Build files are ignored via `.gitignore`

---

##  License

Educational project

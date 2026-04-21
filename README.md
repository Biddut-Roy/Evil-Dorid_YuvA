# Evil-Droid Framework v1.0

## ðŸ”’ Legal Disclaimer

The author and contributors do not hold any responsibility for the bad use of this tool. This framework is intended **ONLY FOR EDUCATIONAL PURPOSES** and authorized penetration testing. Users are solely responsible for compliance with applicable laws and regulations.

---

## ðŸ“‹ Description

Evil-Droid is an advanced framework designed to create, generate, and embed APK payloads for Android penetration testing. This version (v1.0) includes **Cloud/SSH/Server Support**, improved dependency management, better error handling, enhanced AV evasion techniques, and robust APK signing capabilities.

---

## âœ¨ Features in v1.0

| Feature                          | Description                        |
| -------------------------------- | ---------------------------------- |
| ðŸ–¥ï¸ **Cloud/SSH Support**     | Works on all servers without GUI   |
| âŒ¨ï¸ **Text-Based Menu**        | No zenity/GUI required             |
| ðŸ”§ **Auto Dependencies**       | Missing tools auto-install         |
| ðŸ”„ **Fallback Mode**           | Works when xterm unavailable       |
| ðŸ›¡ï¸ **Better Error Handling** | Graceful exits and recovery        |
| ðŸ“ **Progress Indicators**      | Visual feedback for all operations |

---

## ðŸ› ï¸ Dependencies

### Auto-Install (No Manual Setup Required)

The script will automatically detect and install missing dependencies:

- **metasploit-framework** - Payload generation engine
- **msfvenom** - Metasploit payload generator
- **xterm** - Terminal emulator (optional)
- **zenity** - GUI dialog (optional, fallback available)
- **aapt** - Android Asset Packaging Tool
- **apktool** - APK reverse engineering tool
- **zipalign** - APK optimization tool
- **apksigner** - APK signing tool
- **keytool** - Java keystore management (JDK)
- **java** - Java Runtime Environment
- **wget** - Website cloning utility
- **curl** - HTTP client
- **unzip** - Archive extraction utility

---

## Installation & Setup

### Quick Install

```bash


# OR clone from repo
git clone https://github.com/Biddut-Roy/Evil-Dorid_YuvA
cd Evil-Droid

# Set permissions
chmod +x evil-droid

# Run (MUST run as root)
sudo ./evil-droid
```

### Manual Dependency Install (Optional)

```bash
sudo apt update
sudo apt install -y metasploit-framework xterm zenity aapt apktool zipalign default-jdk wget curl unzip
```

---

## Usage

### Main Menu

```
    ____             __        __
   / __ )__  ____  / /_  ___ / /___  __
  / __  / _ \/ _ \/ __ \/ _ \/ / __ \/ _ \
 / /_/ /  __/  __/ /_/ /  __/ / /_/ /  __/
/_____/\___/\___/_.___/\___/_/\____/\___/

â•”â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•—
|          Evil-Droid Framework v1.0            |
|        Fixed For Cloud/SSH/Server            |
â•šâ•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•

[1] APK MSF - Create Metasploit Payload APK
[2] BACKDOOR APK ORIGINAL - Embed in Original APK
[3] START LISTENER - Start Metasploit Handler
[c] CLEAN - Remove Generated Files
[q] QUIT - Exit
```

### How to Use

1. **Select Option** - Type number (1, 2, 3, etc.) and press Enter
2. **Enter LHOST** - Your server IP address
3. **Enter LPORT** - Port number (default: 4444)
4. **Select Payload** - Choose Android payload type
5. **Get APK** - Generated APK saved in `evilapk/` folder

---

## ðŸ“Š Supported Payloads

| #   | Payload                             | Description               |
| --- | ----------------------------------- | ------------------------- |
| 1   | `android/shell/reverse_tcp`         | Basic shell reverse TCP   |
| 2   | `android/meterpreter/reverse_tcp`   | Meterpreter reverse TCP   |
| 3   | `android/meterpreter/reverse_http`  | Meterpreter reverse HTTP  |
| 4   | `android/meterpreter/reverse_https` | Meterpreter reverse HTTPS |

---

## Use Cases

- **Authorized Penetration Testing** - With proper permission
- **Educational Research** - Learning Android security
- **Security Awareness Training** - Demonstrate vulnerabilities
- **Red Team Operations** - With authorization

---

## âš ï¸ Ethical Usage

### DO USE FOR:

- Authorized security testing
- Educational purposes
- Your own devices
- Penetration testing labs

### DO NOT USE FOR:

- Unauthorized access
- Malicious activities
- Privacy violations
- Illegal purposes

---

## ðŸ› Troubleshooting

### Common Issues

| Issue                 | Solution                          |
| --------------------- | --------------------------------- |
| "You must be root"    | Run with `sudo`                   |
| "Command not found"   | Script auto-installs dependencies |
| "Connection failed"   | Check LHOST/LPORT settings        |
| "Port already in use" | Use different LPORT               |

### Debug Mode

```bash
bash -x ./evil-droid 2>&1 | head -50
```

---

## ðŸ”§ Technical Details

### APK Signing Process

```
1. Generate Payload (msfvenom)
2. Decompile (apktool)
3. Obfuscate (variable renaming)
4. Rebuild (apktool)
5. Align (zipalign)
6. Sign (apksigner)
7. Verify (apksigner)
```

### Output Location

All generated APKs are saved to:

```
./evilapk/
```

---

## Changelog

### Version 1.0 (Current)

- Cloud/SSH/Server Support
- Text-based menu (no GUI required)
- Auto dependency installation
- zenity fallback mode
- xterm fallback mode
- Better error handling
- Fixed exit issues

### Version 0.4 (Previous)

- Enhanced dependency management
- Modern APK signing
- AV evasion techniques

---

## Credits

- **Original Author**: Biddut Roy
- **Enhanced By**: YuvA

---

## ðŸ“„ License

This is an open-source tool. For educational purposes only.

---

**Remember**: Always use responsibly and only on systems you own or have explicit permission to test.

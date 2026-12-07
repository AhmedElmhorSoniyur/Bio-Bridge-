<p align="center">
  <img src="logo.png" alt="BioBridge" width="220">
</p>

<h1 align="center">BioBridge</h1>

<p align="center">
  <b>Fingerprint lock screen and website sign-in for old ThinkPad fingerprint sensors</b><br>
  Made in Egypt · Free and open source (LGPL-2.1-or-later)
</p>

<p align="center">
  <a href="README.ar.md">العربية</a> · English
</p>

---

## Why BioBridge?

Many older laptops, such as the **Lenovo ThinkPad W530**, have a working fingerprint sensor, but modern Windows no longer has a driver for it. Windows Hello can't see it, and the fingerprint reader just sits there unused.

BioBridge brings that sensor back to life. It talks to the sensor directly over USB (no vendor driver needed) and gives you:

- a full-screen fingerprint lock right after Windows starts,
- fingerprint sign-in for websites that support it,
- an encrypted file vault opened by your fingerprint,
- your keys protected by the laptop's own TPM chip.

## Supported hardware

| Sensor | USB ID | Status |
|---|---|---|
| UPEK / AuthenTec TouchChip | `147E:2020` | ✅ Tested on ThinkPad W530 |
| Any other sensor | — | ❌ Not supported |

**Check your sensor first:** open Device Manager, then the fingerprint device, then **Properties › Details › Hardware Ids**. It must show `VID_147E&PID_2020`. If it shows anything else, BioBridge will not work on your laptop.

## Features

### 🔒 Full-screen lock screen
- Covers every monitor and stays in front. Alt+Tab, Alt+F4, the Windows key, Ctrl+Esc and Ctrl+Shift+Esc are blocked.
- Unlocks only with your **fingerprint** or your **5-character PIN**.
- Shows a Caps Lock indicator while you type the PIN.
- Opens right at Windows sign-in, before the desktop, on battery or on AC power.
- Locks again when the PC wakes from sleep, after Win+L, or when you switch back to your user.

### 🌐 Fingerprint sign-in for websites
- A local API on `http://127.0.0.1:47321` lets websites ask for your fingerprint.
- Each website is **linked once** and gets its own private **ECDSA P-256** key.
- When you sign in, the site's server sends a one-time challenge. BioBridge signs it only after your fingerprint matches, and the server checks the signature. A fake "yes" cannot open anything.
- Linked sites are listed in Settings, where you can unlink any of them.

### 🛡️ TPM protection (TPM 1.2 and 2.0)
- **Key lock:** your PIN file, fingerprints, vault key and site keys get a second lock that only **this laptop's TPM chip** can open. A copied or stolen disk can't be opened on another machine.
- **Emergency recovery:** a backup sealed by the chip and your PIN, so you don't need a flash drive.
- Flash-drive backup is still available. It is recommended before turning on the TPM key lock.

### 🗄️ Encrypted vault
- Keep private files in an encrypted vault that opens with your fingerprint.

### ⚡ Fast start
- The lock covers the screen first. The TPM and fingerprints are prepared in the background.
- BioBridge installs itself in `C:\Program Files\BioBridge` and is precompiled (NGen) so it starts faster.

### 🌍 Arabic and English
- Full interface in both languages, with right-to-left layout for Arabic.

## Requirements

- Windows 10 (64-bit)
- .NET Framework 4 (already built into Windows)
- [Zadig](https://zadig.akeo.ie), to install the WinUSB driver
- The `147E:2020` fingerprint sensor

## Installation

**1. Install the WinUSB driver with Zadig**
- Run Zadig, then turn on **Options › List All Devices**.
- Pick the fingerprint sensor (`147E 2020`).
- Choose **WinUSB** and press **Replace Driver**.

> This replaces the Lenovo/Windows fingerprint driver. That driver doesn't work on modern Windows anyway.

**2. Build BioBridge**
- Double-click `build.bat`. It uses the C# compiler already in Windows, so you don't need Visual Studio.
- It creates `BioBridge.exe`. If something fails, check `build_log.txt`.
- *Or download the ready `BioBridge.exe` from the Releases page.*

**3. First run**
- Run `BioBridge.exe` and create a 5-character PIN (letters and digits).
- Add your fingerprint by swiping it 4 times.

**4. Open with Windows**
- Go to **Settings › Open with Windows** and accept the admin prompt (asked once).
- From then on, BioBridge opens right at sign-in.

**5. Optional**
- **Full-lock mode:** Windows signs in by itself and BioBridge is the first screen. Your Windows password is stored the secure Windows way (LSA secret), never in plain text.
- **TPM key lock:** make a flash-drive backup first.
- **Compatibility:** turns on fingerprint sign-in for websites.

## Security notes

- All your data (PIN hash, fingerprint templates, keys) stays **on your PC** in `%APPDATA%\TouchChipFP`. Nothing is uploaded anywhere.
- The PIN is stored as a salted PBKDF2-SHA256 hash and protected with Windows DPAPI, plus the TPM if you turn on the key lock.
- BioBridge is a **soft lock that runs on top of Windows sign-in**. It does not replace your Windows password:
  - Ctrl+Alt+Del and Safe Mode still work, because Windows protects them.
  - Always keep your Windows password.
- If the TPM chip is cleared or the motherboard is replaced, keys locked by the TPM can only be recovered from a **flash-drive backup**.

## Troubleshooting

The log is at `%APPDATA%\TouchChipFP\log.txt`.

| Log line | Meaning |
|---|---|
| `sensor activated` | The sensor is working through WinUSB |
| `fingerprints ready: N samples in X ms` | Time the TPM and fingerprint loading took |
| `logon task: C:\Program Files\BioBridge\BioBridge.exe ... ok` | Fast start at sign-in is set up |
| `since boot: N s` | How long after boot Windows started BioBridge |

## Credits

- The USB protocol for the sensor is a port of the **libfprint** `upektc_img` driver, Copyright (C) 2013 Vasily Khoruzhick.
- Designed and directed by **Ahmad elmhor ess**, Egypt.

## License

BioBridge is licensed under the **GNU Lesser General Public License v2.1 or later**. See [LICENSE.txt](LICENSE.txt).

This software comes with **no warranty**. Use it at your own risk and always keep your Windows password.

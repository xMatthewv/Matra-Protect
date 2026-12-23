# Matra Protect

**Your files. Your keys. Your control.**

Keep private files and notes in encrypted vaults on your own PC, and turn any file into a password-protected `.matra` file you can store or send anywhere.

![Matra Protect](shots/protect-1.png)

## Download

**On its own:** download **`Matra-Protect-Setup.exe`** from the [latest release](https://github.com/xMatthewv/Matra-Protect/releases/latest) and run it. You don't need any other Matra app.

**Or:** install it from **[Matra Hub](https://github.com/xMatthewv/Matra-Hub)**, which also keeps it up to date.

Windows 10 or 11 (64-bit). No ads, no tracking, nothing extra.

> The installer isn't code-signed yet, so Windows may show a "Windows protected your PC" message. Click **More info**, then **Run anyway**.

## Features

- **Vaults:** make as many as you like, each with its own name, icon, folder and auto-lock time. Open them with a PIN, a password or Windows Hello.
- **Recovery key:** every vault gets one, so a forgotten PIN doesn't mean lost files
- **Private notes:** stored encrypted inside each vault
- **Preview without unpacking:** pictures, video, audio, PDFs and text open from memory
- **Search:** finds file names, notes and the text inside documents
- **Encrypt Files:** turn any file or folder into a password-protected `.matra` file. Double-click one to open it.
- **Secure Share:** make files that only the people you choose can open, with no password to pass on
- **Backups:** copy a vault, still encrypted, to a USB or external drive, then check the copy
- **Locks itself:** after inactivity, when you lock Windows, when the PC sleeps and when you close the app
- **Hidden from screenshots** and screen sharing unless you turn that off

![Encrypt Files](shots/protect-2.png)

![Secure Share](shots/protect-3.png)

## How to use

1. Open **My Vaults** and create a vault. Choose a PIN, a password or both.
2. **Save the recovery key somewhere safe, away from the PC.** It's shown once.
3. Click **Add files**, or drag files onto the window.
4. Click **Lock** when you're done, or let it lock by itself.

The **Guide** inside the app has step-by-step instructions with pictures.

## How your files are protected

- Files, file names and notes are encrypted with **AES-256-GCM**.
- PINs and passwords go through **Argon2id**, which makes guessing slow. If your PC has a TPM security chip, the PIN is tied to it too.
- Wrong tries make you wait longer each time. Your files are never deleted because of wrong tries.
- Everything stays on your PC. The only thing the app looks up online is whether a new version is out, and you can turn that off.

**What it can't protect against:** malware already running on your PC while a vault is unlocked, or someone who has both a copy of your vault and your recovery key.

**There's no back door.** If you lose your PIN or password *and* the recovery key, nobody can open the vault. `.matra` files have no recovery key, so keep their passwords safe. Resetting Windows, clearing the TPM or replacing the motherboard means you'll need the recovery key.

## Uninstall

Uninstall it from Matra Hub or Windows Settings → Apps. Your vaults and your Matra ID are kept, so nothing is lost if you install it again.

## Problems

Go to **About Matra → Copy a problem report** and paste it into a [new issue](https://github.com/xMatthewv/Matra-Protect/issues/new). Reports never include file names, PINs or passwords.

## Credits

Made by **xMatthewv**: [TikTok](https://www.tiktok.com/@xmatthewv) · [YouTube](https://www.youtube.com/@xMatthewv)

Built with [cryptography](https://github.com/pyca/cryptography), [argon2-cffi](https://github.com/hynek/argon2-cffi), [Pillow](https://python-pillow.org), [pywebview](https://pywebview.flowrl.com), [pystray](https://github.com/moses-palmer/pystray) and [Flask](https://flask.palletsprojects.com). Licence details are included with the app, in its `licenses` folder.

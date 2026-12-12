# Cipherfinity

**Zero-server, offline-first client-side encryption for text, files, images, and voice memos.**

Live App: [cipherfinity.netlify.app](https://cipherfinity.netlify.app/) · Help & Docs: [cipherhelp.netlify.app](https://cipherhelp.netlify.app/)

---

## Why Cipherfinity?
Everything runs **100% locally inside your browser** using the native Web Crypto API. No accounts, no servers, no analytics, no external scripts, and no uploaded keys. Once installed as a PWA, it works completely offline.

## Key Features
- **Text Encryption + Secret Links & QR**: Encrypt messages locally, share them as one-tap `#m=...` Secret Links or high-res branded QR codes, and scan Cipherfinity QRs directly in-app.
- **File Encryption & Multi-File Auto-ZIP**: Encrypt single files or select multiple files (up to 250 MB total) to auto-pack into `cipherfinity.zip` before locking. Includes automatic photo EXIF/GPS stripping, a built-in Photo Redactor, and inline media preview on decrypt.
- **StegoVault (Hide in Image)**: Invisibly embed encrypted messages inside normal PNG pixels.
- **AudioLock (Encrypted Voice Memos)**: Record private voice notes in-browser, encrypt locally, and play back securely after unlocking.
- **Advanced Security Controls**:
  - Optional `.cfkey` Keyfile 2FA generator
  - Time-Capsule unlock dates & self-expiring payloads
  - Passphrase generator with 30s clipboard auto-clear
  - One-tap **Quick Wipe** (mobile) & double-`Esc` instant memory scrub

## Security Architecture
| Layer | Implementation |
| :--- | :--- |
| **Cipher** | AES-256-GCM (authenticated encryption) |
| **Key Derivation** | PBKDF2-SHA256 (600,000 iterations) |
| **Randomness** | `crypto.getRandomValues()` per-message salt & IV |
| **Network Calls** | Zero (`Content-Security-Policy: default-src 'none'`) |
| **Offline Support** | Installable PWA with local Service Worker cache |

## Roadmap
- **CipherSDK**: Zero-dependency client-side encryption library for developers
- **Public / Private Key Mode**: Password-less encrypted sharing
- **Encrypted Ecosystem**: Expanding toward zero-knowledge Mail & Drive

## Author
Built by [Priyank Sharma](https://github.com/ZeroPriyank)

# Password Vault

An encrypted password vault that runs entirely in your browser — learn how real password managers protect secrets. No server, no account, no plain text: your master password derives a 256-bit key (PBKDF2-HMAC-SHA-256, 310,000 rounds, random salt) and seals the vault with AES-GCM-256 via WebCrypto.

## Features
- Master password unlock with a spinning safe-dial UI and a live in-browser crypto self-test
- Add / edit / delete credentials with search, category filters, favorites, and sorting
- Weak / reused password health stats
- Cryptographic password generator with length/class controls and an entropy strength meter
- Reveal with auto re-hide; copy-to-clipboard with 20-second auto-clear
- Configurable auto-lock (1–10 min) with visible countdown; change master password
- Encrypted export / import backup (`.vault.json`, fresh IV per export) that only your master password can open

## Important
The vault lives in the tab's memory. Export your encrypted backup before locking or closing the tab — that file is how you reopen your vault. The app warns you about unexported changes.

## Run it
Open `index.html` in a browser — a single self-contained file, no build step.

## Deploy
Static site: import this repo into Vercel (Hobby) with no framework preset and no build command; the root `index.html` is served as-is.

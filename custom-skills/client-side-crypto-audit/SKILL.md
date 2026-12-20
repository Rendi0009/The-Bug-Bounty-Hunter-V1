---
name: client-side-crypto-audit
description: Use when a target's frontend JavaScript contains client-side encryption (CryptoJS AES etc.) — check for hardcoded keys/IVs, static IVs, and CBC without integrity, and test whether API traffic can be decrypted or forged.
---

# Client-side crypto audit (hardcoded AES keys)

Reference pattern shared by the user 6 Dec 2026 — CryptoJS AES decryption found in frontend code:

```js
import CryptoJS from 'crypto-js';

const key = CryptoJS.enc.Utf8.parse('your-32-char-key-here!!');
const iv = CryptoJS.enc.Utf8.parse('your-16-char-iv!!');

const decrypted = CryptoJS.AES.decrypt(encryptedBody, key, {
  iv,
  mode: CryptoJS.mode.CBC,
  padding: CryptoJS.pad.Pkcs7
}).toString(CryptoJS.enc.Utf8);
```

## What to look for

- **Hardcoded key/IV in JS bundles.** A 32-char key = AES-256, a 16-char IV = 128-bit block. If the real key sits in a bundle anyone can download, the encryption protects nothing — anyone can decrypt traffic and encrypt their own payloads.
- **Static IV.** An IV must be random per message. A fixed IV (or one derived from the key) leaks patterns and weakens CBC.
- **CBC without integrity.** CBC + PKCS7 with no HMAC/MAC means no tamper detection — padding-oracle attacks become possible where the server leaks padding errors.
- **What the ciphertext protects.** Find where `encryptedBody` comes from: API responses, request bodies, local storage, tokens. The impact depends entirely on what the payload controls (prices, roles, user IDs, session data).

## How to test (in scope, own accounts only)

1. Extract the real key/IV from the bundle (search for `CryptoJS`, `AES.decrypt`, `enc.Utf8.parse`).
2. Capture an encrypted response/request with the same key/IV and decrypt it locally (Node with `crypto-js`, or Python `pycryptodome` with the same CBC/PKCS7 parameters). A successful decrypt proves the key is live.
3. Test forgery: modify a decrypted payload (e.g. change a role, price, or user ID), re-encrypt with the same key/IV, send it, and see if the server accepts it. This separates "can read traffic" from "can tamper with it".
4. Check for padding-oracle signals: vary the last bytes of a ciphertext and watch for distinct error responses/timing.

## Impact ladder

Decrypting your own traffic < reading other users' encrypted data < forging requests the server trusts < bypassing client-side validation the server never re-checks. Severity follows what the encrypted payload controls, not the crypto alone.

## Rules

- Only test in-scope targets, with your own accounts, under the program's rules.
- A hardcoded key is a weakness, not automatically a critical finding — prove what it unlocks before reporting.
- Never use decrypted material beyond proving the issue; never read or exfiltrate other users' data.
- Report with the standard structure: where the key lives (bundle URL), the decrypt/forgery proof, and the concrete impact.

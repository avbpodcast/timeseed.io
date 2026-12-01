# Sovereign Encryption

A single-file, browser-based, post-quantum encryption tool. Use it as a private second layer on top of any messenger — WhatsApp, Signal, Telegram, email, even paper.

No accounts. No servers. No tracking. Your private key never leaves the device.

[Support development → allesvoorbitcoin.be/donate](https://allesvoorbitcoin.be/donate)

---

## What it is

`Sovereign_Encryption_076.html` is a self-contained web page. Open it in a modern browser and you get:

- A **post-quantum keypair generator** (ML-KEM-768, FIPS 203).
- A **text encryptor** that produces a hex blob you can paste into any chat.
- A **file encryptor** that produces a `.locked` file you can attach anywhere (streamed in 1 MiB chunks).
- An optional **contact secret** per recipient (new in 2.0): 12 or more words you exchange once, in person. Messages then need both ML-KEM and the secret.
- A **local address book** for your recipients' public keys, stored in your browser's `localStorage` only.
- An **Identity Passport** view for visually comparing fingerprints before trusting a public key.

Everything is inert HTML, CSS, and JavaScript. There is no network call, no analytics, no telemetry, no external font, no CDN. The Argon2 WebAssembly blob and the ML-KEM-768 library are inlined in the file.

## Why

End-to-end encryption in mainstream messengers is good. It is also opaque, easy to lose track of, and increasingly threatened by "client-side scanning" and similar proposals that erode E2E from the inside.

Sovereign Encryption sits **outside** any messenger. You encrypt in your browser, paste the ciphertext into whatever messenger you happen to be using, and the recipient pastes it back into their browser to decrypt. The messenger sees only ciphertext. If the messenger is compromised, replaced, or backdoored, the content stays private — the only party that can read it is the holder of the matching private key.

The cryptography is **post-quantum** by design: it uses ML-KEM-768, which is built to withstand a quantum computer that breaks RSA and elliptic-curve key exchange. ML-KEM is young and research on it continues, so version 2.0 adds an optional contact secret. With a contact secret set, breaking ML-KEM alone is not enough to read a message.

## Quick start

1. **Open the file.** Double-click `Sovereign_Encryption_076.html` or open it from any folder. It is software you run yourself, not an online service: opened from a website (anything other than a local file or `localhost`) it shows a download notice and does not run.
2. **Step 1 — Create your identity.** Click *Generate new identity*. A keypair appears. Download the `.se.key` (private) file and keep it somewhere safe — there is no recovery. Share your public key with anyone who wants to send you messages.
3. **Step 2 — Send.** Paste your recipient's public key (or upload their `.se.pub` file). Type a message or pick a file. Click *Encrypt*. Copy the blob or take the `.locked` file and send it through any channel.
4. **Step 3 — Read.** Paste a blob you received (or upload a `.locked` file). Click *Decrypt*.
5. **Optional — Contact secret.** Select a saved recipient, click *Generate words*, and give the 12 words to that person in person or on a trusted call (never through the messenger). You both type them in and click *Set secret*. The tool warns about words that are not on its list (usually a typo). The recipient turns green and shows a 4-digit *match code*; the same code on both sides means you typed the same words. The tool then reports "ML-KEM + contact secret" on every message between you. Keep the words somewhere safe: you need them again if you clear your browser data or move to another device.

The Welcome modal walks you through the same flow on first launch and can be re-opened from local storage if needed.

## How it works (cryptography)

| Step               | Primitive                                                     |
| ------------------ | ------------------------------------------------------------- |
| Key exchange       | **ML-KEM-768** (FIPS 203)                                     |
| Symmetric cipher   | **AES-256-GCM** with a random 12-byte IV per message          |
| Key derivation     | **HKDF-SHA-256** over the ML-KEM shared secret, followed by the 32-byte contact key when a contact secret is set; salt = SHA-256(header) |
| Contact secret     | 12+ words → **Argon2id** (t=5, m=128 MiB, p=1), salt = SHA-256 over both public keys → 32-byte contact key (optional) |
| Private-key wrap   | **Argon2id** (t=5, m=128 MiB, p=1) + AES-256-GCM (optional)   |
| Fingerprint        | First 8 bytes of `SHA-256(public_key)`; the Identity Passport also shows the first 16 bytes |

A new ephemeral KEM ciphertext + IV are generated for every message, so the same plaintext encrypts to a different blob every time.

The contact key is stored in the address book only in encrypted form (AES-256-GCM under a key derived from your private key). The words themselves are never stored.

**Why 12 words are enough.** 12 random words from a list of 10,000 give 10,000^12 combinations, about 159 bits. That is out of reach for guessing, even with a quantum computer, as long as the words come from the *Generate words* button; self-chosen words are much weaker. The list is the public [beyond-10k-wordlist](https://github.com/avbpodcast/beyond-10k-wordlist), built into the file. Its being public does not matter: the strength comes from the random pick.

The **match code** is 4 digits derived from the contact key with HKDF-SHA-256. It is a typo check, not a security feature; reading it aloud gives away about 13 of those 159 bits.

**Authenticity** is *not* built in. ML-KEM, like ECDH and RSA, provides confidentiality of the shared secret to whoever holds the matching secret key, but it does *not* by itself tell you which public key belongs to whom. Compare fingerprints by sight (the Identity Passport view) or over a channel you already trust. A message reported as "ML-KEM + contact secret" can only come from someone who knows that secret.

## Versions and compatibility

| Build | Status | Writes | Reads |
| ----- | ------ | ------ | ----- |
| **076** (version 2.0) | current, runs only as a downloaded file | text v9, file v9 | text v6, v7, v9; files v6, v7, v8, v9 |
| 075, 074, 073, 072 (version 2.0) | superseded by 076, fully compatible with it | text v9, file v9 | text v6, v7, v9; files v6, v7, v8, v9 |
| 071 | kept for compatibility, no longer updated | text v7, file v8 | text v6, v7; files v6, v7, v8 |

Version 2.0 (builds 072 to 075) opens everything earlier builds produced. Build 071 cannot open messages written by version 2.0. Builds 073 to 075 differ from 072 only in the contact-secret controls: readable words, a copy button, a clear colour when a secret is set, a typo check, a match code and a short "Why 12 words?" explanation. Builds 072 to 074 show "BUILD 071" in their header by mistake (the browser tab title shows the real number); build 075 corrects the label. Use build 071 only to write to a contact who has not upgraded yet. Identities (`.se.key`, `.se.pub`) are the same in both.

## Terms, privacy, third-party licences

- [Terms of use](https://timeseed.io/terms.html): free software you run yourself, provided without warranty.
- [Privacy notice](https://timeseed.io/privacy.html): the tool sends nothing anywhere; the website has no cookies, analytics or tracking.
- [Third-party notices](THIRD-PARTY-NOTICES.md): the licences of the bundled libraries.

## Verify the download

```
sha256sum -c SHA256SUMS
```

## Wire formats

### Text format (v9)

```
"TS4" (3 B)  +  0x09 (version)  +  0x01 (kemId = ML-KEM-768)
  +  IV (12 B)
  +  ctKemLen (u16 BE)  +  ctKem (1088 B)
  +  AES-256-GCM ciphertext
```

The whole thing is then hex-encoded for paste-into-chat use. AES-GCM additional-data (AAD) is the 1107-byte header before the ciphertext, and the HKDF salt is `SHA-256(header)`, so any tampering with the header is detected. The header does not say whether a contact secret was used.

### File format (TS4F v9, binary, streaming)

```
"TS4F" + 0x09 + 0x01 (kemId)
  + ctKemLen (u16 BE) + ctKem (1088 B)
  + baseNonce (8 B) + chunkSize (u32 BE = 1 MiB)
  + totalSize (u64 BE) + numChunks (u32 BE)
  + flags (1 B) + fname / mime
  + encrypted meta block (16 B, or 1200 B with the sender's public key)
  + AES-256-GCM ciphertext chunks
```

Each chunk uses nonce = `baseNonce || u32be(i)` and AAD = `SHA-256(header) || u32be(i) || lastFlag`. The sender's public key ("Let the recipient reply to me") travels inside the encrypted meta block, not in the clear header. File name and type are readable in the header.

### Key armor

`-----BEGIN SOVEREIGN PUBLIC KEY-----` and `-----BEGIN SOVEREIGN PRIVATE KEY-----` blocks with `Version: 3.1`, `Scheme: ML-KEM-768`, and `Fingerprint: sha256/8: <fp>`. Private-key blocks can be passphrase-wrapped with Argon2id + AES-256-GCM, in which case the BEGIN line reads `... PRIVATE KEY (ENCRYPTED)`.

**Backward compatibility:** the parser also reads the older `-----BEGIN TIMESEED PUBLIC KEY-----` / `-----BEGIN TIMESEED SECRET KEY-----` blocks produced by earlier prototype builds, so existing `.timeseed.pub` / `.timeseed.key` files still load. Older message and file formats (text v6 / v7, armored files v6 / v7, binary files v8) still decrypt.

## Privacy

- No network requests. Verify in DevTools → Network: there should be zero entries when you load and use the page.
- No analytics, no fonts from CDNs, no remote anything.
- The address book is stored under the key `ts31-address-book-v1` in your browser's `localStorage`. Clear browser storage to wipe it; it does not sync. Contact secrets live in the same place, encrypted, so clearing browser storage removes them too: set them again from the words you kept.
- The self-test cache flag is stored under `ts31-self-test-passed-v1`, again purely in `localStorage`.

## Browser support

Version 2.0 has so far been tested in Chrome. Earlier builds were tested on recent Firefox, Chromium, and Safari. The page uses `crypto.subtle`, `crypto.getRandomValues`, WebAssembly, and `localStorage`. The startup self-test verifies that all three are present and working before letting you encrypt anything — if any check fails, the squares at the top of the page turn oxblood and the failure is shown verbatim.

## Build status / verification

Click **Test section** at the top of the page and then **Run checks** to run a live self-test of every embedded primitive: RNG, SHA-3, AES-GCM, HKDF, ML-KEM-768, Argon2id, and the 10,000-word Amulet passphrase wordlist used by the dice button in Step 1.

The lightweight 3-square startup self-test runs automatically on first page load in a session and is cached afterward.

## Building / contributing

There is nothing to build — the file is the artifact. Edits go directly into `Sovereign_Encryption_NNN.html`. The convention used during development is one numbered file per change; the highest number is the active build.

When sending a pull request, please describe the behavioural change in plain language and explain why a user would want it. Don't change the wire format or storage keys without bumping the version byte; existing messages and address books must continue to decrypt and load.

## License

MIT, with a non-binding request that any redistribution or derivative give visible credit to *Sovereign Encryption — Kim De Vos*. See [licence.md](licence.md) for the exact terms.

## Support development

If this tool helps you, please consider supporting development:

**[allesvoorbitcoin.be/donate](https://allesvoorbitcoin.be/donate)**

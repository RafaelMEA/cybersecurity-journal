# Introduction to Cryptology

**Platform:** LetsDefend | **Path:** Career Switch | **Status:** Completed (12 lessons + quiz)
**Goal:** Understand the building blocks of encryption, hashing, and TLS, because analysts meet them constantly in alerts and investigations.

---

## 1-2. Introduction and Basic Concepts
**Cryptology** = cryptography (making secrets) + cryptanalysis (breaking them).
Key terms: **plaintext** (readable), **ciphertext** (scrambled), **algorithm/cipher**, **key**, **encryption/decryption**.

## 3. Types of Cryptography
| Type | Keys | Use |
|------|------|-----|
| **Symmetric** | One shared key | Fast, bulk data encryption |
| **Asymmetric** | Public + private key pair | Key exchange, signatures |
| **Hashing** | No key (one-way) | Integrity, password storage |

## 4. Symmetric Algorithms
Same key encrypts and decrypts. **Block ciphers** (AES, 3DES) work on chunks of data; **stream ciphers** (e.g., ChaCha20) work bit by bit. **AES** is the modern standard; **DES** is obsolete. The challenge is sharing the key safely.

## 5. Historical Ciphers
Caesar (shift letters), substitution, Vigenere, transposition, Enigma. They are easy to break today, but they teach the ideas of keys, patterns, and why frequency analysis works.

## 6. Objectives of Cryptography
- **Confidentiality:** only the right people can read it
- **Integrity:** it hasn't been changed
- **Authentication:** you know who it's from
- **Non-repudiation:** the sender can't deny sending it

## 7. Random Number Generators
Keys depend on randomness. **PRNG** (pseudo-random) vs **TRNG** (true random). Weak or predictable randomness can break otherwise strong encryption.

## 8. Base64 Encoding/Decoding
**Base64 is encoding, not encryption.** It just converts data into text characters and anyone can reverse it.
```bash
echo -n "hello" | base64        # encode: aGVsbG8=
echo "aGVsbG8=" | base64 -d     # decode
```
(`-n` stops `echo` adding a newline, which would change the result.)
**Why it matters:** attackers hide commands and payloads in Base64 (for example PowerShell `-EncodedCommand`). Analysts decode them to see the real command.

## 9. Hash Functions
A hash turns any input into a fixed-length "fingerprint." It is **one-way** and a tiny change creates a completely different hash.
- **MD5 and SHA-1:** broken (collisions found), avoid for security
- **SHA-256:** current standard
- Uses: **file integrity**, **password storage** (with **salt**), and **malware identification**
```bash
sha256sum suspicious_file.exe   # get the fingerprint to search on VirusTotal
```

## 10. Digital Signatures
Sign a hash of the message with the **private key**; anyone verifies with the **public key**. This provides **integrity, authenticity, and non-repudiation**.

## 11. SSL/TLS Protocol
TLS secures HTTPS. In short: the client and server agree on settings, the server proves its identity with a **certificate** (issued by a **CA**), they exchange keys using asymmetric crypto, then encrypt the session with fast symmetric crypto. **SSL** is deprecated; use **TLS 1.2 or 1.3**.

## 12. Cryptographic Attacks
- **Brute force / dictionary:** guessing keys or passwords
- **Rainbow tables:** precomputed hashes (defeated by salting)
- **Collision / birthday attacks:** finding two inputs with the same hash
- **Man-in-the-middle and downgrade attacks:** intercepting or forcing weaker encryption
- **Known-plaintext and side-channel attacks:** exploiting patterns or leaks

---

## Course reflections

### Takeaways
- **Encoding is not encryption.** Base64 hides nothing, and seeing it in a command line is a cue to decode it.
- Hashing is the analyst's everyday tool: hash a file, search the hash, and compare against known malware.
- Symmetric is fast but needs a shared key, and asymmetric solves key sharing. TLS uses both.
- MD5 and SHA-1 aren't trusted for security anymore, so seeing them guarding anything important is a weakness.
- Encrypted traffic (HTTPS) hides content, but metadata (domains, certificates, timing) still helps investigations.

## Related notes
- [Network Protocols](../04-network-protocols/README.md)
- [Phishing Email Analysis](../../soc-analyst-path/02-phishing-email-analysis/README.md)

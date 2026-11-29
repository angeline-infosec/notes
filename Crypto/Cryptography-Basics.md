# Cryptography Basics

![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | Prerequisite for [CyberChef: The Basics Write-up](https://github.com/angeline-infosec/notes/blob/main/SOC-tools/CyberChef-The-Basics.md) 

## Why cryptography matters

Cryptography exists so that two parties can communicate securely even when an adversary is watching. In practice that covers confidentiality (nobody else can read the data), integrity (nobody can alter it unnoticed) and authenticity (you are talking to who you think you are). You rely on it constantly without seeing it: logging in to a website, an SSH session, a browser checking a bank's certificate, or a hash confirming a download is intact.

Regulation often makes it mandatory. PCI DSS is the standard for handling credit card data, and it requires encryption both at rest (stored in a database) and in transit (moving over a network). Medical records fall under HIPAA and HITECH in the USA, GDPR in the EU and the DPA in the UK.

## Key terms

The plaintext is the original readable data, and the ciphertext is the scrambled result. A cipher is the algorithm that converts between the two, and the key is the secret value the cipher uses. Encryption turns plaintext into ciphertext, and decryption reverses it. The cipher is normally public knowledge, so all of the security rests on keeping the key secret (with the exception of the public key in asymmetric encryption).

## Caesar cipher

The Caesar cipher shifts every letter by a fixed number. With a key of 3, `TRYHACKME` becomes `WUBKDFNPH`, and decrypting means shifting back by 3. There are only 25 usable keys, since a shift of 26 returns the original letter, so an attacker can simply try all of them and read whichever result makes sense. That makes it insecure by modern standards. Other historical ciphers the room mentions are Vigenère, the Enigma machine and the one-time pad.

## Symmetric encryption

Symmetric encryption uses the same key to encrypt and decrypt. It is fast, but the hard part is getting the key to the other person safely. Emailing an encrypted file and its password through the same mailbox defeats the purpose, so the key needs a separate channel.

| Cipher | Key size | Status per the room |
|---|---|---|
| DES | 56-bit | Adopted 1977, broken in under 24 hours in 1999, no longer secure |
| 3DES | 168-bit (112-bit effective) | DES applied three times, deprecated in 2019, only seen in legacy systems |
| AES | 128, 192 or 256-bit | Adopted 2001, the standard to use |

## Asymmetric encryption

Asymmetric encryption uses a key pair. Anyone can have the public key, and data encrypted with it can only be decrypted with the matching private key, which stays secret. It is slower than symmetric encryption and uses larger keys. RSA uses 2048, 3072 or 4096-bit keys, with 2048 as the recommended minimum. ECC reaches comparable security with shorter keys, so a 256-bit ECC key is roughly equal to a 3072-bit RSA key. Diffie-Hellman is a key exchange protocol rather than a cipher: two parties use it to agree on a shared secret over an open channel, then switch to symmetric encryption with that secret.

## XOR and modulo

XOR returns 1 when two bits differ and 0 when they match. Because `A ⊕ A = 0` and `A ⊕ 0 = A`, XORing with the same key twice restores the original, so one operation both encrypts and decrypts. With plaintext `1100` and key `1010`, the ciphertext is `0110`, and XORing that with `1010` gives `1100` again.

Modulo (`%`) gives the remainder after division, for example `23 % 6 = 5`. The result is always between 0 and the divisor minus 1, and it cannot be reversed, because many different inputs give the same remainder. Python is handy for checking both: `0b1100 ^ 0b1010` returns `6`, and `23 % 6` returns `5`.

## Room answers

| Question | Answer |
|---|---|
| Standard for handling credit card information | PCI DSS |
| Name for the encrypted plaintext | Ciphertext |
| Process that returns the plaintext | Decryption |
| Caesar cipher plaintext for `XRPCTCRGNEI` | `ICANENCRYPT` (shift of 15) |
| Is DES still secure enough today | Nay |
| Year AES was adopted | 2001 |
| `1001 ⊕ 1010` | `0011` |
| `118613842 % 9091` | `3565` |
| `60 % 12` | `0` |

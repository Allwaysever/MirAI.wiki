# MirAI Encrypted Data Files (.medf)
### Specification Guide
#### Version: 1.0.0
#### Status: Stable Implementation (MirAI Ecosystem)
#### Author: Yoga (MirAI Development)

---

# Table of Contents
- [Introduction](#1-introduction)
- [Security Philosophy](https://www.google.com/search?q=%232-security-philosophy)
- [Technical Specifications](#2-technical-specifications)
- 3.1 [Encryption Algorithm](#3.1-encryption-algorithm)
- 3.2 [Data Structure (Anatomy)](https://www.google.com/search?q=%2332-data-structure-anatomy)
- 3.3 [Double Header Verification](https://www.google.com/search?q=%2333-double-header-verification)
- [Media-as-Code Concept](https://www.google.com/search?q=%234-media-as-code-concept)
- [Client-Side Implementation](https://www.google.com/search?q=%235-client-side-implementation)
- [Primary Use Cases](https://www.google.com/search?q=%236-primary-use-cases)
- [Glossary & Terminology](https://www.google.com/search?q=%237-glossary--terminology)

---

# 1. Introduction
MirAI Encrypted Data Files (.medf) is a **text-based encrypted data storage format** designed for secure data exchange within untrusted frontend environments. This format allows developers to store sensitive information locally without relying on backend infrastructure for the encryption process.

# 2. Security Philosophy
The *.medf* format is built upon the **Zero-Knowledge Architecture principle**. This means:
- **``Data Sovereignty``:** The encryption key **(password)** is entirely managed by the user or creator.
- **``Browser Autonomy``:** **All processes utilize Vanilla JS (Web Crypto API)**, ensuring raw data never touches the network.
- **``String Consistency``:** Data is **handled as JSON Strings** to ensure compatibility across different web environments before being locked by encryption.

# 3. Technical Specifications
## 3.1 Encryption Algorithm
The system utilizes AES-GCM (Advanced Encryption Standard - Galois/Counter Mode) with a 256-bit key length. AES-GCM was selected for:
- Confidentiality: Keeping the content private.
- Authenticity: Ensuring the data has not been modified by third parties (tamper-proof).
## 3.2 Data Structure (Anatomy)
Post-decryption, the .medf file contents follow this structure:
``` JSON
{
  "headerName": {MirAI Encrypted Data Files v1.0 by Allwaysever},
  "headerCode":
  "metadata": {
    "timestamp": "2023-10-27T10:00:00Z",
    "type": "backup/api-key",
    "version": "1.0.0"
  },
  "payload": "BASE64_OR_STRING_CONTENT",
  "tag": "GCM_AUTHENTICATION_TAG"
}
```
3.3 Double Header VerificationTo prevent file-type spoofing or injection attacks, .medf employs two layers of identification:Primary Header: Identifies the file as an authentic part of the MirAI ecosystem.Secondary Header: Validates the specific content type (e.g., distinguishing between a backup file and an API Key configuration).4. Media-as-Code ConceptUnlike traditional binary storage, .medf treats visual assets as text data:Assets/Images: Converted into Base64 Strings or SVG Code.Advantage: Entire datasets, including visual assets, can be bundled into a single self-contained file, eliminating the need for complex multi-file management.5. Client-Side ImplementationImplementation is achieved using Vanilla JavaScript (specifically the window.crypto.subtle API) without third-party libraries like CryptoJS. This minimizes the attack surface and ensures maximum performance.Key Methods:crypto.subtle.deriveKey(): Transforms user passwords into cryptographic keys using PBKDF2 or similar.crypto.subtle.encrypt(): Encrypts the stringified JSON payload.crypto.subtle.decrypt(): Reverts the ciphertext back to readable data after password verification.6. Primary Use CasesEncrypted Frontend Environment: Securing API Keys (serving as an encrypted ".env") within the browser environment.Secure Backup System: A dedicated storage container for MirAI application data backups.Private Data Exchange: Allowing MirAI users to share sensitive data through public channels with end-to-end encryption.7. Glossary & TerminologyAES-GCM: The current gold standard for symmetric encryption, providing both speed and security.Vanilla JS: Pure JavaScript code without external frameworks or libraries.Base64: A binary-to-text encoding scheme used to represent images as strings.Ciphertext: The encrypted version of the data, unreadable without the correct key.© 2023 MirAI Project. Developed by Yoga. Documented for the open-source community.
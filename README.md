# RSA Digital Signature Simulator 🔐

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen.svg)](https://rsa-signature-tool-sign-and-verify.vercel.app/)

An interactive web application designed to help you quickly grasp how RSA digital signatures work. It breaks down complex cryptographic concepts into a simple, hands-on, three-step process—ideal for quick review before a test.

## 🚀 Live Demo
Try the application live: [RSA Signature Tool](https://rsa-signature-tool-sign-and-verify.vercel.app/)

## 📚 What You Will Learn
This tool simplifies three core concepts:
1. **Asymmetric Cryptography:** See firsthand how a Private Key (kept secret) and a Public Key (shared) work together as a pair.
2. **Authentication:** Understand how signing a document with a Private Key proves the sender's identity.
3. **Integrity & The Avalanche Effect:** Discover why changing even a single space or letter in a signed document completely alters its cryptographic hash, instantly causing verification to fail.

## 🛠️ Features
* **100% Client-Side:** Uses your browser's native `Web Crypto API`. No backend servers are involved, and keys never leave the device.
* **Integrated Study Notes:** Contextual hints explain the *why* behind every button click directly in the interface.
* **Tamper Simulation:** An interactive text box lets you manipulate a signed document to instantly see how tampering breaks a digital signature.

## 💻 Local Setup
Because this is a vanilla HTML/JS application, there is no build step or package installation required.
1. Clone this repository.
2. Open `index.html` directly in any modern web browser.

## 🏗️ Built With
* HTML5 & CSS3
* Vanilla JavaScript
* [SubtleCrypto (Web Crypto API)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)

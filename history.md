# Changelog

## 1.0.1 — 27 January 2025

### Protocol and security

- Added Diffie–Hellman-based forward secrecy.
- Added configurable key rotation after a defined number of blocks.

### Reliability

- Expanded centralized constants and error messages.
- Improved network error reporting.

## 1.0.0 — 19 December 2024

### Architecture

- Extracted cryptographic helpers into `crypto_utils.c` and `crypto_utils.h`.
- Extracted networking helpers into `siete.c` and `siete.h`.
- Centralized shared values in `constants.h`.
- Refactored shared client and server logic into focused modules.

### Security and reliability

- Improved key derivation for the client and server.
- Standardized management of cryptographic material.
- Standardized error messages and corrected error-output handling.
- Improved detection and reporting of network communication failures.

### Compatibility

- Added a Windows build script.
- Standardized platform-specific networking operations.

# Secure TCP File Transfer

This project is a C implementation of an encrypted client-server file transfer tool over TCP. It was developed as part of a bachelor's degree project and focuses on practical networking, authenticated encryption, password-based key derivation, ephemeral key exchange, key rotation, and cross-platform support.

The implementation is intended as an academic and portfolio project. It demonstrates security engineering concepts, but it has not been independently audited and should not be treated as production cryptography.

## Features

- TCP client-server file transfer.
- Password-based authentication using Argon2.
- Ephemeral X25519 key exchange for session setup.
- ChaCha20-Poly1305 authenticated encryption for transferred file chunks.
- Unique nonce handling per encrypted block.
- Key validation and coordinated key rotation during long transfers.
- Timeout, keepalive, retry, and acknowledgement handling in the networking layer.
- Cross-platform support for Linux and Windows with GCC/MinGW.

## Tech Stack

- Language: C
- Crypto library: Monocypher 4.0.2, included in the repository
- Networking: TCP sockets
- Linux dependencies: GCC, Make, pthread
- Windows dependencies: MinGW, Winsock2, BCrypt

## Repository Structure

```text
client.c          Client entry point and file sending flow
server.c          Server entry point and file receiving flow
siete.c/.h        Socket setup, reliable send/receive helpers, protocol sync
crypto_utils.c/.h Key derivation, random bytes, key rotation, session helpers
platform.c/.h     Cross-platform random generation and password input helpers
constants.h       Protocol, crypto, timeout, and buffer constants
errors.h          Centralized error messages
monocypher.c/.h   Embedded Monocypher dependency
Makefile          Linux/MinGW build targets
build.bat         Windows build helper
history.md        Original development changelog
```

## Build

### Linux

```bash
make all
```

### Windows with MinGW

```powershell
mingw32-make all
```

or:

```powershell
.\build.bat
```

Useful targets:

```bash
make server
make client
make clean
make help
```

## Run

Start the server in one terminal:

```bash
./server
```

Start the client in another terminal:

```bash
./client
```

The client asks for the server IP address, port, password, and file name. The server asks for the matching password and writes received files with the `received_` prefix.

On Windows, run `server.exe` and `client.exe`.

## Protocol Overview

1. The client connects to the server over TCP.
2. Both sides establish an encrypted session using ephemeral X25519 keys.
3. A password-derived master key is created with Argon2 and validated on both sides.
4. The client splits the selected file into chunks.
5. Each chunk is encrypted and authenticated with ChaCha20-Poly1305.
6. The server verifies, decrypts, and writes each chunk to disk.
7. Long transfers trigger coordinated key rotation after a configured number of blocks.

## Security Notes

- This is an educational implementation, not an audited secure file transfer product.
- Do not reuse this protocol in production without professional review.
- Debug printing of raw cryptographic material is disabled by default. Compile with `-DCRYPTO_DEBUG` only when intentionally inspecting internals in a safe local environment.
- Received files and compiled binaries are ignored by Git.

## What This Demonstrates

- Low-level socket programming in C.
- Careful handling of partial sends/receives and network timeouts.
- Practical use of authenticated encryption and key derivation APIs.
- Cross-platform abstractions for networking, randomness, and password input.
- Structuring a C project into focused modules instead of keeping all logic in one file.

## Limitations

- Single-client flow; the server is not designed for concurrent clients.
- No resume support for interrupted transfers.
- No GUI.
- The custom protocol is suitable for learning and demonstration, not production deployment.

## License

No license file is currently included. Treat the code as all rights reserved unless a license is added.

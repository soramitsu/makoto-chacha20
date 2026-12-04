# ChaCha20 for Makoto

This Apache-2.0 Kamotsu library supplies the ChaCha20 block function, bounded IETF stream encryption and HChaCha20 subkey derivation. The SoraNet record layer uses the IETF 32-bit counter and a 96-bit nonce. The extended-nonce construction uses HChaCha20 with the first 16 nonce bytes.

`block` takes a 32-byte key, 12-byte nonce and starting block counter. `xor_prefix` transforms exactly the initialized input bytes into a caller buffer. It checks both capacities and counter exhaustion before writing. `hchacha` returns the 32-byte subkey. The cipher uses wrapping 32-bit additions, rotations and the standard 20 rounds.

Run `kamotsu --package . test --native` for the known answers and counter boundary. The [independent Rust comparison](https://github.com/soramitsu/makoto-chacha20poly1305/tree/main/conformance) exercises complete buffers up to 524,288 bytes against RustCrypto chacha20 0.10.2. The checked build runs portable scalar code.

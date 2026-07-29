# BLAKE3 for z/OS

BLAKE3 is a fast, secure, and highly parallelizable cryptographic hash function.
Nix uses BLAKE3 for hashing entries in the Nix store.

## Installation

```bash
zopen install blake3
```

## Building from Source

```bash
git clone https://github.com/zopencommunity/blake3port.git
cd blake3port
zopen build -vv
```

## Version

Tracks upstream [BLAKE3-team/BLAKE3](https://github.com/BLAKE3-team/BLAKE3).

## z/OS Notes

- SIMD acceleration is disabled (`BLAKE3_SIMD_TYPE=none`) — z/OS uses the
  portable C fallback, which is still fast on s390x hardware.
- Built as a shared library (`libblake3.so`).
- The upstream `c/` subdirectory is used (the Rust and other language
  components are not needed for the C library).

## License

CC0-1.0 / Apache-2.0 / Apache-2.0 with LLVM Exceptions

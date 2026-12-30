# Third-Party Notices and Attribution

This package (`tiktoken`) is an independent, clean-room implementation of an OpenAI-compatible
Byte-Pair Encoding (BPE) tokenizer written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`,
zero I/O, compatible with native targets, the Blood BIR VM, and freestanding
`wasm32-unknown-unknown`).

## Upstream Reference Studied

- **Project:** `tiktoken` (`openai/tiktoken`)
- **Repository:** <https://github.com/openai/tiktoken>
- **Commit studied:** `79dc2c0533685b893616c78160b5d9e40876e724`
- **Original License:** MIT License
- **Original Copyright:** Copyright (c) 2022 OpenAI, Shantanu Jain

The dual-path BPE merge algorithm (`_byte_pair_merge` linear scan for short pieces and
`_byte_pair_merge_large` `O(n log n)` min-heap merge for long pieces), `.tiktoken` Base64
vocabulary format, official pre-tokenization patterns (`r50k_base`, `p50k_base`, `p50k_edit`,
`cl100k_base`, `o200k_base`, `o200k_harmony`), model-to-encoding mappings, special token
policies, UTF-8 character offset decoding, unstable completion enumeration, and conformance test
vectors were studied from `openai/tiktoken` and re-implemented idiomatically in pure Blood.

## Runtime Dependency

- Official Blood package `regex` (`source: .Blood`), used purely in memory (`caps: []`) for
  UCD 16.0.0 Unicode General Category tables in the built-in zero-allocation pre-tokenizer
  scanners and for `PreTokenizer.CustomRegex`.

# tiktoken

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/tiktoken/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/tiktoken/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/tiktoken@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/tiktoken/](https://blood-libs.github.io/tiktoken/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.121 ms | 5.112 ms | **Blood 4.56× faster** |
| WASM32 `Oz` gz | 50.8 KiB | 345.5 KiB | -85% |
| Native ELF / RSS | 679.8 KiB / 2976 KiB | 1927.5 KiB / 4796 KiB | -65% ELF |
| LLVM Tests | 22/22 passed (2.48s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

A fast, pure-Blood (`v0.0.26`) Byte-Pair Encoding (BPE) tokenizer for LLMs compatible with OpenAI
[`tiktoken`](https://github.com/openai/tiktoken) (`cl100k_base`, `o200k_base`, `o200k_harmony`,
`p50k_base`, `p50k_edit`, `r50k_base`, `gpt2`, plus custom `.tiktoken` vocabularies and pure-Blood
BPE training).

- **Pure & sandbox-safe (`caps: []`, `0 unsafe`, zero I/O):** runs identically on native targets,
  the Blood BIR VM, and freestanding `wasm32-unknown-unknown` without bundling multi-megabyte
  vocabulary blobs inside the package.
- **Faithful dual-path BPE algorithm:** matches `openai/tiktoken`'s exact merge precedence —
  cache-local linear merge (`piece.len < 100`) and `O(n log n)` min-heap merge
  (`std.BinaryHeap<std.Reverse<Merge>>` for `piece.len >= 100`), with single-token fast-path
  lookup over zero-copy `[u8]` slices in deterministic `std.SecureMap` tables.
- **Zero-allocation OpenAI pre-tokenizers:** dedicated UTF-8 scanners backed by Blood's compile-time
  UCD 16.0.0 General Category table (`regex.ucd.decode_gc`) and `std.text.is_whitespace` —
  differentially verified against the official PCRE regex patterns for `r50k_base`, `p50k_base`,
  `cl100k_base`, and `o200k_base`, plus `CustomRegex`, `Whitespace`, and `Bytes` modes.
- **Complete LLM & `.tiktoken` tooling:** RFC 4648 Base64 `.tiktoken` parser & serializer,
  strict/lossy UTF-8 decoding, Unicode character offsets (`decode_with_offsets`), unstable completion
  enumeration (`encode_with_unstable`), `count_tokens`, UTF-8-safe `truncate_to_tokens`, SHA-256
  verified preset loading (`EncodingSpec.load_verified`), and deterministic `train_bpe`.

## Installation

Add `tiktoken` to your Blood package:

```sh
blood pkg add github:Blood-Libs/tiktoken@v0.1.0
```

Or declare it in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep {
            name: "tiktoken"
            source: .Git { url: "https://github.com/Blood-Libs/tiktoken.git", tag: "v0.1.0" }
        }
    ]
}
```

## Quick Start

### Load an official OpenAI `.tiktoken` vocabulary

Read a `.tiktoken` file in your host layer (`cl100k_base.tiktoken`, `o200k_base.tiktoken`, etc.)
and pass the text to the matching preset:

```blood
// Resolve preset by OpenAI model name or encoding name:
let spec: tiktoken.EncodingSpec = tiktoken.EncodingSpec.for_model("gpt-4o")?
// Use `load_verified` to verify the official SHA-256 checksum via pure std.crypto.sha256,
// or `load` to accept custom/subset `.tiktoken` tables:
let bpe: tiktoken.CoreBPE = spec.load_verified(o200k_bpe_text)?

let tokens: Vec<u32> = bpe.encode_ordinary("hello world")
let text: str = bpe.decode(tokens.view_of())?
let strict: str = bpe.decode_strict(tokens.view_of())?
```

### Special token policies

By default, `CoreBPE.encode` follows OpenAI `tiktoken`'s safety policy and fails with
`Error.DisallowedSpecialToken` if a registered special token appears without being explicitly
allowed:

```blood
// Rejects `<|endoftext|>` when not allowed:
let blocked: Result<Vec<u32>, tiktoken.Error> = try bpe.encode("<|endoftext|>", .None)

// Allow all registered special tokens:
let all_toks: Vec<u32> = bpe.encode("hello <|endoftext|>", .All)?

// Allow only a specific subset (other special tokens still error):
let only_eot: Vec<u32> = bpe.encode("hello <|endoftext|>", .Set(["<|endoftext|>"]))?

// Encode non-allowed special tokens as ordinary text without failing:
let as_text: Vec<u32> = bpe.encode_with_policies(
    "<|endoftext|> hello <|fim_prefix|>",
    .Set(["<|fim_prefix|>"]),
    .None,
)?
```

### LLM context-window helpers

```blood
let n: u64 = bpe.count_tokens(prompt)

// Truncates cleanly to <= 128 tokens without ever splitting multi-byte UTF-8 characters
// or emitting U+FFFD replacement bytes:
let clipped: str = bpe.truncate_to_tokens(prompt, 128u64)

// Inspect per-token raw bytes and Unicode character start offsets:
let pieces: Vec<Vec<u8>> = bpe.decode_tokens_bytes(tokens.view_of())?
let (decoded, offsets) = bpe.decode_with_offsets(tokens.view_of())?
```

### Train a custom byte-level BPE tokenizer and export `.tiktoken`

```blood
let trained: tiktoken.CoreBPE = tiktoken.train_bpe_with_special(
    corpus,
    4096u32,
    ["<|endoftext|>", "<|im_start|>", "<|im_end|>"],
    .O200kBase,
)?

// Export in canonical OpenAI `.tiktoken` format (`<base64_token> <rank>\n`):
let bpe_file: str = trained.to_tiktoken_bpe()

// Reload anywhere (native, VM, or Wasm32):
let reloaded: tiktoken.CoreBPE = tiktoken.CoreBPE.from_tiktoken_bpe(
    bpe_file,
    Map.new(),
    .O200kBase,
)?
```

## Feature & Parity Matrix vs `openai/tiktoken`

| Area | Supported in `tiktoken` (`v0.1.0`) | Notes |
|---|---|---|
| **BPE Merge Engine** | `byte_pair_merge`, `byte_pair_encode`, `try_byte_pair_encode`, `byte_pair_split` | Exact dual-path: linear `< 100 B` + `O(n log n)` min-heap `>= 100 B`, single-token fast path, zero-copy `[u8]` `SecureMap` lookups |
| **Pre-Tokenizers** | `R50kBase`, `P50kBase`, `Cl100kBase`, `O200kBase`, `CustomRegex(str)`, `Whitespace`, `Bytes` | Native UCD 16.0.0 zero-alloc scanners differentially verified against official OpenAI PCRE regexes |
| **Encoding APIs** | `encode_ordinary`, `try_encode_ordinary`, `encode`, `encode_with_policies`, `encode_with_special_tokens`, `encode_single_token`, `encode_single_token_str`, `encode_single_piece`, `encode_bytes`, `encode_with_unstable`, `encode_ordinary_batch`, `encode_batch` | O(N) special-token byte trie with 256-bit first-byte filter (handles `o200k_harmony`'s 1,090 special tokens cleanly) |
| **Decoding APIs** | `decode_bytes`, `decode` (lossy UTF-8), `decode_strict`, `decode_single_token_bytes`, `decode_tokens_bytes`, `decode_with_offsets`, `decode_batch`, `decode_bytes_batch` | Matches upstream UTF-8 continuation-byte character offset rules |
| **`.tiktoken` Format** | `parse_tiktoken_bpe`, `parse_tiktoken_bpe_entries`, `format_tiktoken_bpe`, `CoreBPE.from_tiktoken_bpe`, `CoreBPE.to_tiktoken_bpe` | Built-in RFC 4648 Base64 via `std.enc`; strict line/rank validation |
| **OpenAI Presets & Models** | `gpt2`, `r50k_base`, `p50k_base`, `p50k_edit`, `cl100k_base`, `o200k_base`, `o200k_harmony`, `EncodingSpec.for_name`, `EncodingSpec.for_model`, `encoding_name_for_model`, `list_encoding_names`, `load`, `load_verified` | Full `MODEL_TO_ENCODING` & `MODEL_PREFIX_TO_ENCODING` tables (`gpt-5`, `gpt-4.1`, `gpt-4o`, `o1`/`o3`/`o4-mini`, `gpt-4`, `gpt-3.5-turbo`, `gpt-oss-*`, `text-embedding-3-*`, `ft:*`, etc.) + SHA-256 verification |
| **LLM & Training Extras** | `count_tokens`, `count_tokens_with_special`, `truncate_to_tokens`, `train_bpe`, `train_bpe_with_special` | Pure deterministic byte-level BPE trainer and UTF-8-safe context truncation |

## Known Limitations

- **Zero I/O by design (`caps: []`):** unlike Python `tiktoken`, this package never reads files from
  disk or downloads `.tiktoken` blobs over HTTP/Azure. Callers load `.tiktoken` text in their host
  layer and pass it to `EncodingSpec.load` / `EncodingSpec.load_verified` / `CoreBPE.from_tiktoken_bpe`.
  Vocabulary files are intentionally not embedded so the package stays tiny in `wasm32-unknown-unknown`.
- **Sequential batch APIs:** `encode_batch` / `decode_batch` execute sequentially in pure code rather
  than spawning OS threads (`caps: []`, deterministic on VM and Wasm32). Hosts needing parallelism can
  fan out across immutable `CoreBPE` values with `std.tasks`.
- **Legacy GPT-2 data-gym format (`vocab.bpe` + `encoder.json`):** only the standard `.tiktoken`
  Base64 format is parsed; convert legacy GPT-2 files to `.tiktoken` or use `r50k_base.tiktoken`.
- **`o200k_harmony` rank `200018`:** upstream `openai_public.py` maps both `<|endofprompt|>` and
  `<|reserved_200018|>` to rank `200018`; to preserve strict rank bijection in the decoder table,
  `EncodingSpec.o200k_harmony()` keeps `<|reserved_200018|>` at `200018` (1,090 unique special tokens).
- **HashDoS keying under `caps: []`:** default constructors use a deterministic SipHash-1-3 key so
  the library needs no `.Random` capability. Services exposing untrusted custom vocabularies can pass
  an OS-seeded `std.crypto.SipKey` via `CoreBPE.with_sip_key`.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `openai/tiktoken` 0.14.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`5574816988871301826`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Load a 1,920-token `.tiktoken` BPE vocabulary (`cl100k_base` rules) and encode 80 realistic LLM prompts (112 KiB of prose, code, JSON, Unicode, `>100`-byte heap-merge pieces, and special tokens `<|endoftext|>`/`<|fim_prefix|>`).

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.121 ms/call | 5.112 ms/call | **Blood 4.56× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2976 KiB | 4796 KiB | -38% |
| **Native ELF binary** (stripped release) | 679.8 KiB | 1927.5 KiB | -65% |
| **Release build time** (cold) | 3.2s | 13.1s | 4.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.663 ms/call | 8.588 ms/call | **Blood 5.16× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 137.6 KiB / **56.9 KiB** | 1243.3 KiB / 412.2 KiB | -86% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 105.3 KiB / **50.8 KiB** | 954.2 KiB / 345.5 KiB | -85% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=22 executed=22 passed=22 failed=0 skipped=0 refused=0` (2.48s) | — | 0 failed, 0 refused |

> **Honest note:** Blood is **4.56× faster natively** and **5.16× faster in WASM32**, with **65% smaller ELF**, **85% smaller `Oz` gzipped WASM** (`50.8 KiB` vs `345.5 KiB`, 6.8× smaller!), and 38% lower RSS — with `0 unsafe`. Honest caveat: `one_call` includes `CoreBPE` construction from the `.tiktoken` table; Blood uses a dedicated zero-alloc UCD 16.0.0 pre-tokenizer scanner, whereas upstream Rust `tiktoken` compiles the PCRE `cl100k_base` regex with backtracking `fancy-regex` and clones it 128× per `CoreBPE::new` for thread-local slots (steady-state throughput gap is smaller when `CoreBPE` is reused across many requests).
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution to
`openai/tiktoken` (MIT License, Copyright (c) 2022 OpenAI, Shantanu Jain).

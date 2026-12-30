# tiktoken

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

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution to
`openai/tiktoken` (MIT License, Copyright (c) 2022 OpenAI, Shantanu Jain).

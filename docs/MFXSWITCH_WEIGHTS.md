# MFXSwitch Weights

MFXSwitch Weights defines a standard for sharing model weights across implementations of well-known upscalers. Players can add weights once and reuse them across compatible versions and forks, including those maintained by other developers.

## Verbatim weights

Shared weights must preserve the original model bytes exactly. Catalog each
source weight file or contiguous tensor range verbatim. For example, if a DLL
stores matrices and biases separately, give each distinct tensor its own entry.
Compute the byte count, fingerprint and SHA-256 over those original bytes.
Managers must preserve them unchanged during import and export.

The model implementation must perform any packing at runtime using verified
source bytes. This includes converting precision, transposing tensors,
reordering channels and combining tensors into GPU buffers. A plugin can pack
once during initialization and reuse the buffers across frames. Keep these
layouts private to the implementation. Do not include them in the catalog,
shared store, weight sets or plugin weight requirements.

## macOS storage

On macOS, store each model’s weights in a folder named after its well-known model ID. No registry entry or local manifest is required.

Use a real directory for each model. Name each weight file or final symlink
`word1-word2-word3-<fingerprint>-<sha256>` without an extension. The three words help people
recognize files in Finder. Always compare the full digest to establish identity.

## BIP39-SHA filenames

1. Compute SHA-256 over the file bytes once. Encode all 32 bytes as 64 lowercase hexadecimal characters.
2. Read the first 33 digest bits from left to right, most significant bit first. Split them into three consecutive 11-bit unsigned integers.
3. Use each as a zero-based index into the [BIP39 English list](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt). Keep the three lowercase words in order.
4. Compute the rolling fingerprint described below over the first 64 bytes of the installed file, or all bytes if shorter.
5. Join the three words, the 16-digit fingerprint and the entire 64-digit SHA-256 with ASCII hyphens.

The prefix uses only the BIP39 word list and bit ordering. No mnemonic checksum or seed derivation is needed. For example, 32 zero bits followed by a one bit give indices 0, 0, 1 and the prefix `abandon-abandon-ability-`.

### Rolling fingerprint

Read unsigned bytes in file order. Start with `h = 0`. For each byte `b`, compute
`h = (h * 1000003 + b) mod 2^64`. Format the result as exactly 16 lowercase
hexadecimal digits, most significant digit first, including leading zeros.
Do not pad short files. For example, the four ASCII bytes `test` produce
`49d6dac7d53cbed6`. The bytes 0 through 63 in ascending order produce
`cd7e5e8b9f108f20`. Appending bytes to that 64-byte sequence changes
the digest but leaves the fingerprint unchanged.

A scanner looking for a verbatim file of known length can roll a window of
`n = min(64, bytes)` bytes through a larger container. Precompute
`factor = 1000003^n mod 2^64`. For each one-byte advance, compute
`h = (h * 1000003 + incoming - outgoing * factor) mod 2^64`.
On a match, check that the entire candidate fits and verify its full SHA-256.
Continue scanning after a false match. Identical headers and fingerprint
collisions are allowed. Neither the fingerprint nor the three words establish identity.

### Catalog and offline tools

Run `python3 tools/weight_name.py FILE` or, with both values already known,
`python3 tools/weight_name.py --sha256 DIGEST --fingerprint HEX`.
The [JSON catalog](mfxswitch_weights.json) maps each model ID to these filenames.
Each record gives `bytes`, `sha256`, `fingerprint` and an optional descriptive
`name`. Never use the descriptive name to locate shared weights. A digest alone
cannot supply a fingerprint without a catalog lookup.

```text
/Library/Application Support/MFXSwitch/weights/sha256/
├── mfx.amd.fsr.4.1.1/
│   ├── pipe-increase-episode-056009e9906edc52-a54e552ff69a3f7199861417f7ae461d1f67f636ab532c6ec9d8ea5d2963735a  # initializers.bin
│   └── detail-blood-brick-c50c122c9bc211ff-3c42fc6eabfa9b5b1e489df0e9b2f58e3f9fa22048c584f6839bb27d32a0640e  # initializers-ultraperformance.bin
├── mfx.amd.fsr.4.1.2/
│   ├── entire-shadow-custom-3ab7b680cac025fd-4b9898da719dc2dca5dc45fd71dec5f80bdb9886a580fe3038af59efe637d55e  # initializers-lite.bin
│   └── era-rich-enter-e2079488e6468028-4c57292d9963e82dec86134060eef0c2b66214cd1a31a9e9bc73739b5fe2d1d7  # initializers-lite-ultraperformance.bin
├── mfx.intel.xess.2.0.2.68/
│   └── snake-around-congress-fe9c7433d1c6f744-cd2184bc24e866b9fec40cfcde65ccaf73928d9a39ebd1efdbfffa6d528aec5f  # xess-xmx.bin
├── mfx.nvidia.dlss-sr.310.7.0.preset-e/
│   ├── clock-drop-myth-abd12bd357ec1a63-2b686e4a342f811c1a7b1f91f33616411c9800ea5b932b25bbe331f8fa1b0626  # body.bin
│   └── camp-focus-again-92b2a2dcf2f9cd50-20cb44128c9aebdd8cdf3ef05f9b9aee70806fae291435276c19f1f67398b99f  # head.bin
└── mfx.nvidia.dlss-sr.310.8.0.preset-k/
    └── weekend-giggle-rent-5c09d1e158411663-f90c3ed97e346be6700fb2dde9e8342e285d6f87846bd24921d0c24ab0073491  # preset-k.tensors.base64
```

### Intel XeSS Super Resolution XMX

`mfx.intel.xess.2.0.2.68` identifies the XMX network in Intel XeSS SDK 3.0.2.
The reference `bin/libxess.dll` has version 2.0.2.68 and SHA-256
`251659dd84a3e84de67c886a4186e01f3eca49b00641906fe38bb6b807e5d5b7`.
Preserve the 291,744 bytes starting at file offset `0x355730` in this build.
This contiguous bank contains INT8 filters, FP32 biases and FP32 scales.
Verify the complete bank against the catalog before use. A plugin can
repack it for its compute backend at runtime. This entry excludes the
separate DP4a path.

### NVIDIA DLSS Super Resolution Preset E

The `mfx.nvidia.dlss-sr.310.7.0.preset-e` entries identify the packed FP16 files used by
[DLSS3-MFXSwitch](https://github.com/mfxswitch/dlss3-mfxplugin).
They were prepared from NGX 310.7.0. The digests cover the converted CNN
layers and biases (`body.bin`) and reconstruction head (`head.bin`).
They do not identify a DLL or imply compatibility with other DLSS revisions.
Import both files locally using their catalog digests.

### NVIDIA DLSS Super Resolution Preset K
For `mfx.nvidia.dlss-sr.310.8.0.preset-k`, preserve the contiguous
4,325,996-byte tensor block from the 310.8.0.0 `nvngx_dlss.dll`
(SHA-256 `c85f971ce023c9f3492fc7455f0b01a24ba18ea39636407a846902c4360b0b7e`).
In this build it spans file offsets [`0x5612d0`, `0x98153c`).
Include all 134 Base64 strings with their original intervening zero
padding. Stop after the final encoded character. Verify the complete
block by digest. The plugin decodes and packs the tensors at activation.
The earlier GPU upload dumps are incompatible with this source format.

## Reading weights

Use the model ID, byte count and digest your implementation expects. Take the fingerprint from the catalog or plugin manifest. Try a local resource first if you have one. For a shared resource, open the complete path to the BIP39–SHA filename in one operation, following the final symlink. Do not require directory enumeration, a successful parent directory open or a separate readability check. The [reference reader](../src/common/mfxswitch_weights.h) accepts both regular files and links.

Check the open descriptor for a regular file and the expected size. Read at most that size and verify the SHA-256 of the bytes you will use. Keep those verified bytes rather than reopening the path. Treat missing, inaccessible, broken or mismatched entries as unavailable. Readers leave the store unchanged. On ENOENT, try `word1-word2-word3-<sha256>` and then the bare SHA-256 in the same directory. If no fingerprint is known, start with the first legacy name. Apply the same checks at each step and stop on any error other than ENOENT. Never substitute a legacy file for an opened file that failed verification.

## Installing shared weights

Use the [machine-wide registry directory](MFXSWITCH_REGISTRY.md#machine-wide-access). All accounts share this store. FSR4Mac verifies and copies the Full and Lite common and Ultra Performance initializers on first launch by an administrator. Regular files remain available when the supplying app moves or is removed.

Use the new names for new files, including root entries in ZIP weight sets. Importers should also accept both legacy names. Preserve existing files for older readers. Publish complete entries atomically. Reuse matching files and valid links. Report conflicts without overwriting them. Never write through a symlink. Keep the files readable by all accounts and restrict changes to administrators.

On macOS 27, a sandboxed test game could read regular files under `/Library/Application Support/`. Access to a provider does not guarantee access to every weight or symlink target. Treat inaccessible weights as unavailable. iOS games use packaged resources and never consult this store.

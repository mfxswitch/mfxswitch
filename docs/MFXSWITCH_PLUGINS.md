# Upscaler plugins for macOS

**Draft, manifest schemas 1 and 2, plugin ABI 1.** An upscaler plugin supplies one temporal upscaling model to a [provider](MFXSWITCH_PROVIDER.md). Support is optional. The manager installs and updates the plugin for its own provider. Games use the ordinary Runtime SDK model list and selection calls. A game can use a plugin upscaler alongside the provider’s frame generator.

There is no shared plugin directory or plugin registration in MFXSwitch. Two managers can install different versions independently. A plugin never installs MetalFX hooks or selects the default provider.

## Package a model

Build a macOS loadable bundle with hidden symbols. Include an executable slice for every game architecture you support. A game running under Rosetta needs an x86_64 slice. Put private resources under `Contents/Resources` and sign the finished bundle, including the manifest.

```text
Example.mfxplugin/
  Contents/
    Info.plist
    MacOS/Example
    Resources/manifest.json
    _CodeSignature/CodeResources
```

Set `CFBundlePackageType` to `BNDL`, `CFBundleExecutable` to the executable filename, `CFBundleVersion` to a build version string and `CFBundleIdentifier` to a stable reverse-DNS plugin ID. Keep that ID across updates. The model ID identifies the renderer in the game’s catalog and may differ from the plugin ID.

For GitHub projects, use `io.github.<owner>.<repo>` as the plugin bundle ID.
For example, `example/upscaler` produces
`io.github.example.upscaler`. When one repository produces
multiple plugins, append a stable suffix for each plugin, such as
`io.github.owner.repo.full` and `io.github.owner.repo.lite`.
Keep IDs stable within a publisher namespace. A fork or transferred project
publishing under a different repository or domain must choose a new plugin ID.
See [Publisher matching](#publisher-matching) for Sparkle distribution.
Return the same ID in the plugin ABI. Choose the model ID separately
using the [model ID rules](MFXSWITCH_REGISTRY.md#upscaler-models).

This example uses the four ASCII bytes `test` as a shared file. The base and reduced-grid plugins can declare the same weight entry. List every required [verbatim weight](MFXSWITCH_WEIGHTS.md#verbatim-weights), including ones needed only for certain quality modes. Use the original byte counts and digests in the manifest. Perform any conversion or packing inside the plugin at runtime using the verified bytes returned by the provider.

```json
{
  "schemaVersion": 2,
  "type": "upscaler",
  "abi": 1,
  "experimental": true,
  "model": {
    "id": "com.example.upscaler.rg",
    "name": "Example RG",
    "derivedFrom": "com.example.upscaler"
  },
  "minimumOSVersion": "26.0",
  "minimumAppleGPUFamily": 7,
  "dllSources": {
    "com.example.upscaler": {
      "source": "Example SDK",
      "url": "https://example.com/sdk",
      "path": "bin/example.dll",
      "builds": [
        { "filename": "example.dll", "version": "1.2.0" }
      ]
    }
  },
  "weights": [
    {
      "modelID": "com.example.upscaler",
      "fingerprint": "49d6dac7d53cbed6",
      "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
      "bytes": 4,
      "name": "example.bin"
    }
  ]
}
```

### Manifest compatibility

Use `schemaVersion: 2` for new releases that should only install on managers with schema 2 support. Schema 1 and schema 2 use the same fields and plugin ABI 1. The version change allows publishers to exclude older readers that reject unfamiliar schemas. It requires no new binary exports or changes to model IDs.

Managers and providers implementing schema 2 must continue to accept valid schema 1 plugins. Apply the same checks to local files, downloads, updates and installed plugins. Reject unsupported manifests before installing or loading code. If an update is incompatible, keep the previously active plugin.

* Require an integer `schemaVersion` of 1 or 2, the string `"upscaler"` for `type` and an integer `abi` of 1. Reject missing values, booleans, floating-point numbers and numeric strings for both version fields. Ignore unknown optional fields.
* Use a case-sensitive `model.id` and a nonempty display `model.name`. Follow the [model ID rules](MFXSWITCH_REGISTRY.md#upscaler-models). Use letters, digits, underscores or hyphens in nonempty dot-separated components. Reserve `system` for MetalFX. Optional `derivedFrom` names a different model and never causes an automatic substitution.
* Optional top-level `experimental` is a JSON Boolean. Omission means `false`. When true, managers should label the plugin as experimental and exclude it from automatic recommendations and default selection. Honor explicit choices, including saved selections, subject to the usual compatibility and weight checks. This flag does not change the plugin ABI or model identity.
* Optional `minimumOSVersion` is a string of one to three decimal components. Optional `minimumAppleGPUFamily` is a positive integer. Check the corresponding Metal family with `supportsFamily:`. A plugin can still decline an unsupported device or input at encode time.
* Omitting `weights` means the plugin requires no shared files. Each entry identifies a [weight directory](MFXSWITCH_WEIGHTS.md), a unique lowercase SHA-256 digest and an exact positive byte count. The optional `fingerprint` is the [rolling fingerprint](MFXSWITCH_WEIGHTS.md#rolling-fingerprint) of the installed file. Include it so managers can scan containers and providers can open the current filename directly. If a legacy manifest supplies no fingerprint, use the legacy lookup order described in [Reading weights](MFXSWITCH_WEIGHTS.md#reading-weights). Both the manifest and the weight callback use the bare digest. The optional `name` is a display hint. Never interpret it as a path. Managers import shared weights separately. Installing a plugin must leave the shared weight store unchanged.

### Optional DLL sources

A plugin can provide import guidance in the top-level `dllSources` object. Each key must match a `weights[].modelID` in this manifest. In the example the reduced-grid plugin uses the base model’s weight directory, so the key is `com.example.upscaler`. Plugins sharing a weight set can repeat the same guidance. Managers should show identical entries once.

Each value contains a nonempty `builds` array. Each build requires a `filename` (a DLL basename without directory components). Optional `version` is a display string. Optional `sha256` is the lowercase 64-digit hexadecimal digest of the **entire DLL**. A filename alone is sufficient.

The source object can also include a display label (`source`), an absolute HTTPS link without credentials (`url`) and a display-only hint for locating a DLL inside a distribution (`path`). Treat all fields as publisher-supplied hints. Never resolve paths, fetch URLs automatically or execute DLLs based on these fields. Managers should show the link destination to the user.

Ignore missing or malformed guidance and keys unrelated to declared weights. A DLL need not match a listed filename, version or whole-file digest. Use rolling fingerprints to find candidate bytes and verify each weight’s exact size and SHA-256 as described in [Shared weights](MFXSWITCH_WEIGHTS.md). Guidance has no effect on plugin availability, the plugin ABI or signature requirements.

## Implement the entry point

Include [MFXSwitchPlugin.h](../src/runtime/MFXSwitchPlugin.h). Export only `mfxswitch_get_upscaler` with C linkage. Keep Objective-C class names unique across the entire process, including other plugins. Resolve the entry against each bundle’s own handle using `RTLD_LOCAL | RTLD_FIRST | RTLD_NOW` and `dlsym`.

1. The provider checks the installed build, compatibility and required weight bytes before loading native code. Missing or corrupt weights should leave the plugin visible in the manager with activation disabled.
2. The provider calls the entry with `MFXSWITCH_UPSCALER_ABI` and a read-only context. Check `structSize` through the last field you read with `MFXSWITCH_FIELD_END`. Return null to decline. Otherwise return an immutable table with its size, ABI, plugin ID, model ID and both callbacks. The provider checks these fields against the manifest and bundle.
3. Resolve private files relative to `resourceDirectory`. Call `weight(context, sha256, &bytes)` for verified shared bytes. Undeclared digests return null and zero bytes. The provider owns these pointers and keeps them valid for the accepted plugin’s lifetime.
4. Each scaler starts with null state. Encode on the supplied command buffer and respect `metal4` and `reset`. Borrow frame fields only during the call. Never commit the buffer or invoke the provider’s system fallback. Return false **before** encoding work if fallback is necessary. Separate scalers can encode concurrently.
5. The provider calls `releaseState` once for each non-null state on failure, route change or scaler destruction. Keep any resources needed by in-flight GPU work alive independently.

## Installation and updates

Inspect metadata without executing plugin code. Native plugins run with the game’s access. A valid code seal alone does not authenticate a publisher. Managers choose their approval and signing policies.

Publish only verified builds and expose each model ID at most once per provider. Snapshot the available catalog when the provider loads. Existing games can switch among those implementations. Installing, replacing or removing a bundle affects future launches. Keep loaded code, its original resources and verified weights available to running games. Never replace an active bundle in place.

### Optional Sparkle update feeds

Updates are a manager feature. They do not change ABI 1 or require a framework in a game, provider or plugin. A plugin without an update feed remains installable from disk.

Before code signing, put the following [Sparkle settings](https://sparkle-project.org/documentation/) in the plugin’s `Contents/Info.plist`. Use one stable HTTPS appcast URL per plugin ID. Replace the placeholders with the publisher’s URL and base64-encoded 32-byte Ed25519 public key.

```xml
<key>SUFeedURL</key>
<string>https://example.org/plugins/full/appcast.xml</string>
<key>SUPublicEDKey</key>
<string>PUBLIC_KEY_BASE64</string>
<key>SUVerifyUpdateBeforeExtraction</key>
<true/>
<key>SUAllowsKeyRotationBeforeExtraction</key>
<false/>
<key>SUAllowsPackageUpdates</key>
<false/>
```

These settings let a manager using Sparkle 2.11 or later require archive verification with the existing key before extraction and disable installer packages. Include them in the initial bundle and every update. The manager controls scheduling and user consent.

1. Increase `CFBundleVersion` for every build. For interoperable comparisons use one to three decimal integers separated by dots, each from 0 through 999999999. Compare components numerically, treating missing components as zero. Use `CFBundleShortVersionString` for an optional display version.
2. ZIP a single signed `.mfxplugin` at the archive root. Include only directories and regular files. Exclude symlinks, Finder metadata and wrapper directories. Do not include an installer or scripts to run during installation.
3. Sign the final ZIP with Sparkle’s `sign_update`. Keep the private key outside the bundle and source repository. Publish the ZIP first, then the [Sparkle RSS appcast](https://sparkle-project.org/documentation/publishing/). Use an HTTPS enclosure URL and the signature and byte length returned by the tool.

```xml
<rss version="2.0" xmlns:sparkle="http://www.andymatuschak.org/xml-namespaces/sparkle">
  <channel>
    <title>Example Full</title>
    <item>
      <sparkle:version>42</sparkle:version>
      <sparkle:minimumSystemVersion>26.0</sparkle:minimumSystemVersion>
      <enclosure url="https://example.org/plugins/full/42.zip"
                 length="123456" type="application/octet-stream"
                 sparkle:edSignature="ZIP_SIGNATURE_BASE64"/>
    </item>
  </channel>
</rss>
```

The portable subset uses stable full ZIP releases. Managers may skip channels, deltas and unsupported restrictions. The optional minimum system version is a filter. The signed plugin’s own compatibility requirements still apply.

Managers must use the **installed** plugin’s trusted key to verify the exact archive bytes before extraction. Treat the feed as untrusted, bound downloads, enforce HTTPS through redirects and extract into a private directory. Reject malformed packages and unsafe paths. Validate the extracted bundle and its code signature without loading it. Require the same plugin ID, model ID, key and feed URL, a strictly newer build matching the appcast, and compatibility with the current system. Changes of publisher, key or feed require separate approval through manual installation. Do not silently weaken code signing trust.

Recheck the installed version before activation. If the plugin changed or was removed during download, discard the update. Activate through the provider’s own installation mechanism, including when updating a bundled plugin. Preserve the original app signature and the running games’ snapshots. On failure keep the previous version active. Never import shared weights as a side effect of updating.

### Publisher matching

For network installation and Sparkle updates, bind the plugin’s `CFBundleIdentifier` to the publisher. Check the original discovery appcast URL, the signed bundle’s `SUFeedURL` and the selected ZIP enclosure URL. All three must identify the same publisher. During updates, check the installed feed and enclosure before downloading the ZIP, then verify the replacement’s embedded feed. Use the declared HTTPS URLs before delivery redirects. A CDN redirect does not change the publisher. Compare complete labels and path components case-insensitively for DNS names and GitHub owner and repository names.

- **GitHub.** Reserve `io.github.<owner>.<repo>` and its dot-separated suffixes for release assets of that exact GitHub repository. Both `https://github.com/owner/repo/releases/latest/download/name.mfxplugin.xml` and the corresponding `/releases/download/tag/name.mfxplugin.xml` identify the same repository. Publish the ZIP at a versioned release URL. A fork at `other/repo` uses `io.github.other.repo` and its own update feed. Reject ambiguous paths, including traversal components or encoded path separators. Other ID prefixes cannot claim GitHub release assets.
- **Other publishers.** Use the registrable domain of the HTTPS host, including the private rules in the [Public Suffix List](https://publicsuffix.org/list/). Reverse its DNS labels to form the required ID prefix. Accept that prefix alone or followed by a dot and a plugin suffix. For example, `uk.co.example.renderer.lite` can use `example.co.uk` and `cdn.example.co.uk`. A public suffix alone, an IP address or an unrelated domain cannot identify the publisher.

Reject a mismatch on URL installation or update. Managers may still install local files with arbitrary valid IDs. Keep manual installation and use available when a feed fails publisher matching, and disable network updates from that feed. A matching namespace does not authenticate a signer. Keep the signature, identity, version and approval checks above. A change of publisher namespace requires a separate installation, even when the model ID stays the same.

### Optional GitHub plugin discovery

Publish one Sparkle appcast per offered plugin as a release asset named `<name>.mfxplugin.xml`, for example `Full.mfxplugin.xml`. Give the RSS channel a human-readable title. Upload all signed plugin ZIPs and feeds to a draft release, then publish it as **Latest**. Each enclosure URL must identify the exact signed ZIP for that build, for example `https://github.com/owner/project/releases/download/plugins-4/Full-4.zip`. Keep the archives available. Mark betas as prereleases.

Managers can accept either a direct HTTPS appcast URL ending in `.xml` or a base repository URL such as `https://github.com/owner/project`. For a repository:

1. Use GitHub’s [latest release endpoint](https://docs.github.com/en/rest/releases/releases#get-the-latest-release) (`GET /repos/{owner}/{repo}/releases/latest`). Only use the returned published release. Exclude drafts and prereleases.
2. Offer only uploaded assets with a nonempty name before the exact suffix `.mfxplugin.xml`. Fetch them using their HTTPS `browser_download_url`. Ignore other XML, app feeds, ZIPs and older releases. No separate index or repository directory is required.
3. Let the user choose which plugins to install. Omitting a feed from a later release stops discovery without removing installed plugins. Include all currently offered feeds in **every** latest release, even when only one plugin changed.

Use a stable `SUFeedURL` such as `https://github.com/owner/project/releases/latest/download/Full.mfxplugin.xml`. Use that single XML asset for discovery and subsequent updates. The installed bundle’s feed remains authoritative for updates. Direct XML links do not require the discovery suffix or GitHub hosting.

**First installation.** Treat discovery as a manual installation. Let users choose plugins and review the actual plugin ID, build and signing status before activation. Validate the embedded update URL and make its host available in plugin management. The feed and a key supplied by the same download cannot establish publisher identity. If a trusted key is available, verify the ZIP before extraction. Otherwise inspect it in private staging without executing code, validate the bundle signature and verify the ZIP signature with the embedded key before asking for approval. Enforce size and path limits, HTTPS through redirects, and agreement between the enclosure and the plugin build. A discovery entry grants no permission to install, change an existing trust decision or enable automatic updates. Subsequent updates use the approved bundle’s pinned settings and the update rules above.

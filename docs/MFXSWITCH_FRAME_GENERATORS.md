# Frame generator plugins for macOS

**Draft, manifest schema 1, plugin ABI 1.** A frame generator plugin supplies one 2× frame generator to a [provider](MFXSWITCH_PROVIDER.md). It replaces MetalFX frame interpolation in games that already use it. Support is optional. The manager installs the plugin for its own provider, and games need no changes. Players can combine a frame generator with any upscaler and switch generators while a game runs.

The game schedules the additional presentation. A plugin never presents frames, installs MetalFX hooks or adds frame generation to a game that doesn’t call it. The interface covers one generated frame per rendered frame.

There is no shared plugin directory or plugin registration in MFXSwitch. Two managers can install different versions independently.

## Package a generator

```text
Example.mfxframegen/
  Contents/
    Info.plist            (optional, for updates)
    MacOS/Generator
    Resources/manifest.json
```

Name the bundle with the `.mfxframegen` extension. [Upscaler plugins](MFXSWITCH_PLUGINS.md) use `.mfxplugin`. `Contents/MacOS/Generator` is a signed Mach-O dylib with hidden symbols. An ad hoc signature is enough for local testing. Include an executable slice for every game architecture you support. A game running under Rosetta needs an x86_64 slice.

Put private resources under `Contents/Resources` and find them relative to the executable, for example with `dladdr`. Include only directories and regular files, up to 4096 files and 256 MB in total. Symbolic links are rejected.

```json
{
  "schemaVersion": 1,
  "type": "frame-generator",
  "abi": 1,
  "id": "io.github.example.generator",
  "name": "Example",
  "version": "1.0.0",
  "multiplier": 2,
  "experimental": true
}
```

* `schemaVersion`, `abi` and `multiplier` are integers. ABI 1 requires the values shown. `type` is `"frame-generator"`.
* `id` is a stable reverse-DNS plugin ID. Keep it across updates and return the same string as `identifier` in the plugin table. Follow the [plugin ID conventions](MFXSWITCH_PLUGINS.md#package-a-model) for GitHub projects.
* `name` is a display name of 1 to 80 characters without control characters. `version` is a nonempty display string.
* Optional `experimental` is a JSON Boolean. Omission means `false`. When true, managers label the generator as experimental and don’t select it automatically.

## Implement the entry point

Include [MFXSwitchFrameGenerator.h](../src/runtime/MFXSwitchFrameGenerator.h) and export only `mfxswitch_get_frame_generator` with C linkage. Return an immutable table that stays valid until the process exits, or `NULL` for an ABI you don’t support.

| Member | Purpose |
| --- | --- |
| `identifier` | The manifest `id`. |
| `encode` | Writes the generated frame into the game’s command buffer. |
| `releaseState` | Frees one stream’s state. |
| `prepare` | Optional. Compiles shaders and loads resources before the first frame. |

This example averages two frames. It shows the structure of a plugin and is no substitute for motion-compensated interpolation.

```objc
#import <MetalFX/MetalFX.h>
#import "MFXSwitchFrameGenerator.h"

static id<MTLComputePipelineState> pipeline; // written once, before any encode

static bool prepare(const MFXSwitchFrameGeneratorSetup *setup) {
    @autoreleasepool {
        id<MTLDevice> device = (__bridge id)setup->device;
        if (setup->metal4) return false;
        if (pipeline) return pipeline.device == device;
        NSString *source = @"#include <metal_stdlib>\n"
            "using namespace metal;\n"
            "kernel void average(texture2d<float> a [[texture(0)]], texture2d<float> b [[texture(1)]],\n"
            "    texture2d<float, access::write> out [[texture(2)]], uint2 p [[thread_position_in_grid]]) {\n"
            "    out.write((a.read(p) + b.read(p)) * 0.5f, p);\n"
            "}";
        id<MTLLibrary> library = [device newLibraryWithSource:source options:nil error:nil];
        id<MTLFunction> function = [library newFunctionWithName:@"average"];
        if (function) pipeline = [device newComputePipelineStateWithFunction:function error:nil];
        return pipeline != nil;
    }
}

static MFXSwitchInterpolationResult encode(const MFXSwitchFrameGeneratorFrame *frame, void **state) {
    @autoreleasepool {
        id<MTLFXFrameInterpolator> fg = (__bridge id)frame->interpolator;
        id<MTLTexture> output = fg.outputTexture;
        if (frame->distortion || fg.uiTexture || !fg.prevColorTexture || !(output.usage & MTLTextureUsageShaderWrite))
            return MFXSwitchUseSystem;
        // The previous image belongs to another scene after a reset.
        if (frame->reset) return MFXSwitchPriming;
        id<MTLComputeCommandEncoder> encoder = [(__bridge id<MTLCommandBuffer>)frame->commandBuffer computeCommandEncoder];
        if (fg.fence) [encoder waitForFence:fg.fence];
        [encoder setComputePipelineState:pipeline];
        [encoder setTexture:fg.prevColorTexture atIndex:0];
        [encoder setTexture:fg.colorTexture atIndex:1];
        [encoder setTexture:output atIndex:2];
        [encoder dispatchThreads:MTLSizeMake(fg.outputWidth, fg.outputHeight, 1)
            threadsPerThreadgroup:MTLSizeMake(8, 8, 1)];
        if (fg.fence) [encoder updateFence:fg.fence];
        [encoder endEncoding];
        return MFXSwitchGenerated;
    }
}

static void releaseState(void *state) {} // this example keeps no history

const MFXSwitchFrameGenerator *mfxswitch_get_frame_generator(uint32_t abi) {
    static const MFXSwitchFrameGenerator api = {
        .structSize = sizeof(api), .abiVersion = MFXSWITCH_FRAME_GENERATOR_ABI,
        .identifier = "io.github.example.generator",
        .encode = encode, .releaseState = releaseState, .prepare = prepare
    };
    return abi == MFXSWITCH_FRAME_GENERATOR_ABI ? &api : NULL;
}
```

### Encode a frame

Read the textures, motion scale, depth convention and content sizes from the MetalFX interpolator. Check `frame->metal4` before casting the command buffer. Objects in the frame are borrowed for the call. Never retain the interpolator, commit the command buffer or present a drawable. Ignore the reserved bytes.

Calls for one stream are serialized on the game’s rendering thread. Each stream starts with `*state == NULL` and `reset` set. Keep its history in `*state`, and discard that history whenever `reset` is set.

| Result | Meaning |
| --- | --- |
| `MFXSwitchGenerated` | You encoded the complete output. |
| `MFXSwitchPriming` | You only captured history. MetalFX draws this frame with a reset. |
| `MFXSwitchUseSystem` | You can’t handle this frame and encoded nothing. MetalFX draws it and the provider releases your state. |

`releaseState` is called once for each non-null state, after a fallback, when the player switches generators or when the stream ends. The GPU may still be running command buffers that use it. Keep resources needed by in-flight work alive until that work finishes. Metal 4 command buffers don’t retain them for you.

### Prepare in the background

Compile shaders and load files in `prepare`. `encode` runs on the rendering thread, so a pipeline compiled there freezes the game.

Players can switch generators at any time. The previous generator or MetalFX keeps drawing until `prepare` returns, then your plugin starts with a null state. At launch, and when the game changes its output size or formats, MetalFX draws until `prepare` returns.

The setup describes the device, output size, texture formats and command buffer type of a stream. It leaves out the render resolution, which games can change every frame. Return `true` once `encode` can start immediately with that setup, or `false` to leave the setup to MetalFX.

* `prepare` may block. Calls are serialized and never run on the rendering thread.
* `encode` can run at the same time for a setup that is already prepared.
* The same setup can arrive again after the player switches away and back. Return quickly if it is still ready.
* The game may never use a prepared setup. Avoid holding large allocations for it indefinitely.
* Open bundle files only in `prepare`. The manager can remove or replace the bundle while a game still runs the loaded code, so a later call may not find them.

If the table has no `prepare`, `encode` can be called right away.

Loaded images stay mapped until the process exits, and two versions of a plugin can be loaded together. Objective-C class names are global to the process, so make them unique to each build or avoid defining classes.

## Publish updates

Updates are optional and handled by the manager. A generator without update settings can still be installed from disk.

Add `Contents/Info.plist` with these keys, then sign the whole bundle:

| Key | Value |
| --- | --- |
| `CFBundleIdentifier` | The manifest `id`. |
| `CFBundleExecutable` | `Generator` |
| `CFBundlePackageType` | `BNDL` |
| `CFBundleName` | The display name. |
| `CFBundleVersion` | The build number. Increase it for every release. The manifest `version` is only shown to players. |

Include the five Sparkle settings from [Optional Sparkle update feeds](MFXSWITCH_PLUGINS.md#optional-sparkle-update-feeds). The rules there for build numbers, archives, signatures and appcasts apply, and so does [publisher matching](MFXSWITCH_PLUGINS.md#publisher-matching). Put a single `.mfxframegen` bundle in the ZIP and name the feed `<name>.mfxframegen.xml`. A generator released from `https://github.com/owner/repo` uses the ID `io.github.owner.repo` or adds a suffix to it.

An update must keep the plugin ID, key and feed URL, and have a higher build number. A stable generator can’t update to an experimental one. The manager keeps the current version if any check fails. An updated generator stays selected, so running games can switch to it without a restart.

## Compatibility

ABI 1 tables can grow at the end. New members are optional, and `structSize` tells which ones exist. `prepare` was added this way, so plugins built against the original table, which ended at `releaseState`, keep working. Check `structSize` with `MFXSWITCH_FIELD_END` before reading a frame or setup field added after this version. Incompatible changes require a new ABI version.

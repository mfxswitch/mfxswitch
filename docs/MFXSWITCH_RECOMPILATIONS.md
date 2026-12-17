# Building a Mac app and an IPA for personal use

An MFXSwitch provider supplies libraries for personal builds of Mac and iOS games, including recompilations built with nxnative. This guide assumes you’re building the game for your own use and don’t intend to distribute it.

Advanced upscalers such as DLSS and FSR can require model weights or other resources that you can’t redistribute through a source repository. A provider can bundle these resources in its iOS framework so your build can use them directly from the local installation.

On iOS, MFXSwitch’s [model discovery and selection API](MFXSWITCH_MODEL_SELECTION.md) lets the game list the models included in the build and offer an in-game picker.

## Provider directory layout

MFXSwitch specifies a [standard layout](MFXSWITCH_REGISTRY.md#provider-files) relative to the **provider root**. The example below uses the expected location on the build Mac.

```text
/Library/Application Support/MFXSwitch/default/
├── manifest.json
├── lib/
│   ├── libMFXSwitchProvider.dylib     # Loaded by the Mac runtime
│   └── libMFXSwitchRuntime.dylib      # Optional launcher library, unused here
├── macOS/
│   └── MFXSwitchRuntime.framework/   # Static runtime without models
└── iOS/                              # Optional device support
    └── MFXSwitchRuntime.framework/
        ├── Headers/
        ├── Modules/
        ├── Info.plist
        ├── MFXSwitchRuntime          # Static library
        └── MFXSwitch.bundle          # Resources for bundled models
```

| Path relative to the root | How to use it |
| --- | --- |
| `manifest.json` | Read the platform capabilities and iOS compatibility requirements. |
| `lib/libMFXSwitchProvider.dylib` | Loaded by the runtime framework at launch. |
| `macOS/MFXSwitchRuntime.framework` | Compile against its headers and link the static runtime into the Mac game. |
| `iOS/MFXSwitchRuntime.framework` | Compile against its headers and link its static library into the iPhone game. |
| `iOS/MFXSwitchRuntime.framework/MFXSwitch.bundle` | Copy the model resources into the iPhone app. |

At a minimum, accept the provider root as an argument to your build script. If the caller omits it, you can optionally [locate the default provider and find a compatible fallback](MFXSWITCH_REGISTRY.md#provider-discovery-for-build-tools). Use the same root throughout the build.

## Link the game executable

Link the static `MFXSwitchRuntime.framework` from the provider’s `macOS/` or `iOS/` directory directly into the game executable. Both targets use the same public headers.

### Mac app

Target macOS 26 or later. The framework contains no models. At launch, the runtime loads the installed provider or falls back to system MetalFX. Relaunch the game to pick up provider updates.

### iPhone app

Target arm64 devices running iOS 26 or later. Check the [iOS manifest fields](MFXSWITCH_REGISTRY.md#ios-manifest-fields) for runtime ABI 4, temporal upscaling support and any higher minimum OS version.

**Copy `MFXSwitch.bundle` from the framework to the root of the iOS app.** It contains the model resources the game needs to run independently of the Mac.

## Start the renderer on either platform

Call this once in the game host before creating any MetalFX scalers or interpolators.

```c
#include <MFXSwitchRuntime/MFXSwitchRuntime.h>

void startRenderer(void) {
    MFXSwitchInitialize();
}
```

Keep the renderer’s normal MetalFX calls. For nxnative, test a path that creates an `MTLFXTemporalScalerDescriptor`. The presentation upscaler uses an `MTLFXSpatialScalerDescriptor`, so changing the temporal model won’t change that output.

**On macOS**, `MFXSwitchInitialize()` is the only call the game needs.

**On iOS**, initialization uses the bundled default. To offer an in-game picker and restore a saved choice before creating the first scaler, see the [model selection API](MFXSWITCH_MODEL_SELECTION.md).

# Temporal upscaler model selection API

Call `MFXSwitchInitialize()` once before creating MetalFX objects. If you want the default upscaler, that’s the only call you need. To choose a model, **display its name and select it by ID**.

## List available models

Include `<MFXSwitchRuntime/MFXSwitchRuntime.h>` and, for this example, `<stdio.h>`. Run initialization, enumeration and selection on the application thread.

```c
MFXSwitchInitialize();

uint32_t count = MFXSwitchGetModelCount();
for (uint32_t i = 0; i < count; ++i) {
    const MFXSwitchModel *model = MFXSwitchGetModel(i);
    if (model) {
        printf("%s (%s)\n", model->name, model->identifier);
    }
}
```

The list contains each case-sensitive ID once. If a provider and the app supply the same ID, the provider takes precedence. **MFXSwitch Default** and **System MetalFX** are always available separately, even when the count is zero.

## Select a model

Pass the chosen model’s `identifier` to `MFXSwitchSelectModel()`. For example, if the list includes `FSR 4 Full RG (fsr.4.1.1.rg)`, select it with this call.

```c
if (!MFXSwitchSelectModel("fsr.4.1.1.rg")) {
    fprintf(stderr, "Model selection failed. Keeping the previous choice.\n");
}
```

| Choice | C call |
| --- | --- |
| Any listed model | `MFXSwitchSelectModel(model->identifier)` |
| MFXSwitch Default | `MFXSwitchSelectModel(MFXSWITCH_MODEL_DEFAULT)` |
| System MetalFX | `MFXSwitchSelectModel(MFXSWITCH_MODEL_SYSTEM)` |

The call returns `true` on success. If it returns `false`, the previous choice stays active. To restore a choice across launches, save the ID after a successful selection. For provider-specific IDs, also save and check the provider ID.

## Check the current selection

`MFXSwitchGetSelectedModel()` returns the requested ID, `NULL` for Default or `"system"` for System MetalFX. It reports the requested setting even if a particular frame falls back to MetalFX.

`MFXSwitchGetModelSource(i)` identifies the source of a listed model. `MFXSwitchGetSelectedModelSource()` returns `MFXSwitchSourceProvider` or `MFXSwitchSourceBundled` for a named selection and `MFXSwitchSourceAutomatic` for either special choice.

Selection affects ordinary temporal upscaling only. Spatial scaling, denoising and frame generation are independent.

See the [public C header](../src/runtime/MFXSwitchRuntime.h) for the complete API and the [personal build guide](MFXSWITCH_RECOMPILATIONS.md) for linking and resources.

# SoundDecibelMeter

Smart wearable (HarmonyOS watch) sound level meter. A splash screen requests the microphone permission (and notification permission), then opens the dashboard, which captures raw mono 16-bit PCM at 44.1 kHz with an `AudioCapturer`, computes an RMS level per buffer and shows it twice a second as a number and a `Progress` ring. A settings screen stores a "Max Decibel Value" in Preferences. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `Navigation` with a `navDestination` builder; MVVM per feature (view, view model, immutable state with `with()`, listener callbacks) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Audio Kit (`audio.createAudioCapturer`), Ability Kit (`abilityAccessCtrl`), Notification Kit, ArkData (`@ohos.data.preferences`), Basic Services Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.MICROPHONE` (`usedScene` `EntryAbility`, `inuse`) |
| Modules | `entry` (HAP), `core` (HSP, `type: shared`), `feature/splash`, `feature/dashboard`, `feature/setting` (HARs); all wired with `file:` dependencies |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Initializes `StorageManager` and loads `pages/Index` |
| `entry/src/main/ets/pages/Index.ets` | Root `Navigation` on `NavigationManager.pageInfos`; routes `splash`, `dashboard`, `settings` |
| `core/src/main/ets/permission/PermissionManager.ets` | Permission check and request (`PermissionType.MIC` and others) |
| `core/src/main/ets/notification/NotificationManager.ets` | Notification enable request; simple and progress notification helpers |
| `core/src/main/ets/storage/StorageManager.ets` | Preferences wrapper with model save/load and expiry (`saveModelWithExpiry`, `getModelWithExpiry`) |
| `core/src/main/ets/navigation/NavigationManager.ets` | Singleton `NavPathStack` |
| `core/src/main/ets/logger/LogManager.ets` | Logging helper |
| `feature/splash/src/main/ets/` | `SplashView`, `SplashViewModel` (permission requests, then push `dashboard`) |
| `feature/dashboard/src/main/ets/viewmodel/DashboardViewmodel.ets` | Audio capturer setup, interrupt handling, `calculateDecibel()` |
| `feature/dashboard/src/main/ets/view/DashboardView.ets`, `component/AnimatedProgressButton.ets` | Level text and ring (`Progress`, total 120); arrow button to settings |
| `feature/setting/src/main/ets/` | `SettingsView` (text input and save), `SettingsViewModel`, `SettingsModel` (`maxValue`, stored for 365 days under key `settings`) |

## How the level is computed

- `calculateDecibel()` returns `20 * log10(rms)` of the normalized samples (dBFS, -100 to 0) mapped to 0-100. It is a relative level, not a calibrated dB SPL value, though the UI labels it "db".
- The UI updates at most every 500 ms; `readData` fires per buffer.
- The capturer is started when `createAudioCapturer` returns, stopped only on a forced audio interrupt; nothing calls `release()`. Stop and release it when the dashboard leaves the stack or the app goes to the background if you extend this.
- The stored `maxValue` is read in `DashboardViewmodel.ets` but not used; the ring total is fixed at 120.
- `SplashView` takes the ability context from `globalThis.getUIContext`, which nothing sets; use `this.getUIContext().getHostContext()` when touching the permission flow.
- Feature modules import `core` sources by deep path (`core/src/main/ets/...`) as well as through `core/Index.ets`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` for all modules.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`. The `core` HSP is installed together with the entry HAP.
4. Run on a physical watch for real microphone input; grant the microphone permission on first launch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Request the microphone permission before creating the capturer; keep the `reason` string resource in sync with what the app does.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.

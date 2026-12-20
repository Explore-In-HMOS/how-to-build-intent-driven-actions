# How To Build Intent Driven Actions

HarmonyOS smart watch codelab for InsightIntent: three `@InsightIntentEntry` executors (StartWorkout, CallHome, SetTimer) that the system can invoke, each launching `EntryAbility` in the foreground on the matching page and returning a structured `IntentResult`. An `ArcList` action hub on the home screen opens the same pages by hand. Workout, call and timer behavior is mocked: no tracking, no real call, no alarm. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | Ability Kit (`InsightIntentEntry`, `InsightIntentEntryExecutor`, `insightIntent`), ArkUI (`@ohos.arkui.ArcList`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/insightintents/StartWorkoutIntentEntry.ets` | `StartWorkout` intent, optional `workoutType` (default `walk`) |
| `entry/src/main/ets/insightintents/CallHomeIntentEntry.ets` | `CallHome` intent, optional `contactLabel` (default `home`) |
| `entry/src/main/ets/insightintents/SetTimerIntentEntry.ets` | `SetTimer` intent, required `durationMinutes` (falls back to 5) |
| `entry/src/main/ets/insightintents/IntentActionRouter.ets` | `openActionPage`: `startAbility` with an `intentaction://<action>?...` URI |
| `entry/src/main/ets/insightintents/IntentActionTypes.ets` | Bundle and ability names, action ids, page names, `AppStorage` keys, result types |
| `entry/src/main/ets/insightintents/IntentResultFactory.ets` | `successResult` (code 0) and `failureResult` (code 1) |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Parses the want (parameters first, then URI query) into `AppStorage`; imports the three intent entries; `onNewWant` reloads `pages/Index` |
| `entry/src/main/ets/pages/Index.ets` | `ArcList` action hub; pushes the page for the stored action on `aboutToAppear` |
| `entry/src/main/ets/pages/WorkoutPage.ets`, `CallHomePage.ets`, `TimerPage.ets` | `NavDestination` pages with elapsed time, contact label and countdown |

## How an intent reaches a page

- All intents share `domain: 'watch.actions'`, `abilityName: 'EntryAbility'` and `ExecuteMode.UI_ABILITY_FOREGROUND`.
- Executor fields named like the parameters (`workoutType`, `contactLabel`, `durationMinutes`) receive the intent input; keep names in sync with the `parameters` schema.
- `APP_BUNDLE_NAME` in `IntentActionTypes.ets` must equal `bundleName` in `AppScope/app.json5`, or `startAbility` fails.
- Page state travels through `AppStorage` keys (`intentAction`, `intentWorkoutType`, ...) read with `@StorageProp`.
- Logs use the tag `IntentActions`; filter hilog with it to follow input, URI, routing and result codes.

## Before it runs

- Real voice, shortcut or suggestion triggers depend on the device's system InsightIntent integration; without it, use the in-app buttons.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.

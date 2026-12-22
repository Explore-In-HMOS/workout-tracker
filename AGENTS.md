# Workout Tracker

Smart wearable (HarmonyOS watch) strength-session logger. A starter page leads to an `ArcList` of four built-in workouts (chest, back, legs, shoulders); opening one shows its exercises in a `Swiper`, with `-`/`+` buttons that change the weight in 2.5 kg steps and an `ArcButton` that saves it. The saved weight is preloaded the next time the exercise is shown. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder and a `@Provide('pageStack')` stack |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`ArcList`, `ArcListItem`, `ArcButton`), ArkData preferences through `@ohos.data.preferences` |
| Permissions | None |
| Tested on | Huawei Watch 5 (README) |
| Bundle | `com.hmosdemos.wearable.workout_tracker` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `@Entry`: `Navigation` host, pushes `Starter` on first appear; routes `Starter`, `Home`, `WorkoutDetail` |
| `entry/src/main/ets/pages/StarterPage.ets` | Welcome page, button to `Home` |
| `entry/src/main/ets/pages/HomePage.ets` | `ArcList` of `sampleWorkouts`; passes the `Workout` as the route param |
| `entry/src/main/ets/pages/WorkoutDetailPage.ets` | Exercise swiper, weight stepper, Save `ArcButton` |
| `entry/src/main/ets/model/Workout.ets` | `Workout`, `Exercise`, `SetEntry` types and the hard-coded `sampleWorkouts` |
| `entry/src/main/ets/storage/LocalStore.ets` | Preferences file `workout_prefs`, one key per exercise name holding the last weight |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Calls `LocalStore.init(context)` before the window loads |

## Data model

- Workouts are static (`sampleWorkouts`); only the last weight per exercise is persisted, keyed by `Exercise.name`. Renaming an exercise loses its saved weight.
- `LocalStore` methods return the default when `init` has not finished, so keep the `init` call in `EntryAbility.onCreate`.
- Labels such as "Save" and the workout names are literals in code, not string resources.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
